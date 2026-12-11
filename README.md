# CXL Operator for Kubernetes

This is a Kubernetes Operator built with the Ansible Operator SDK. It manages a strict per-node egress path for proxy workloads: one secondary ENI, one node-local initialization Job, and one `CiliumEgressGatewayPolicy` per proxy node.

The operator currently exposes one node-driven reconciliation loop, an optional event-driven Pod labeler, and a cleanup finalizer:

1. `node_egress_provisioner` watches Kubernetes `Node` resources labeled `cxl.io/vpc-type=proxy`. For each matching node it resolves the EC2 instance, chooses the secondary subnet from node labels, creates or reuses a secondary ENI, stores the ENI ID and IP on the Kubernetes Node, stamps a deterministic `cxl.io/egress-gw` hash label, runs the Bottlerocket-compatible initializer Job, waits for Job success, removes the readiness taint, marks the node `cxl.io/egress-ready=true`, and applies a node-local `CiliumEgressGatewayPolicy`.
2. `pod_topology_labeler` watches Pods and patches the ones scheduled onto proxy nodes only when `egressRouting.model=pod-label`. Once a Pod is scheduled, it reads the scheduled node's `cxl.io/egress-gw` hash and only patches the Pod when the node is also labeled `cxl.io/egress-ready=true`. In `egressRouting.model=static-workload-label` the pod labeler is disabled and workloads opt in with a static label such as `cxl.io/egress-routing=true`.
3. `node_egress_cleanup` runs from the `cxl.io/eni-cleanup` finalizer on `Node` and tears down the ENI and matching egress policy when the node is being removed.

The target model is a strict 1:1 mapping: one proxy node, one secondary ENI, one gateway hash, one egress policy. That avoids cross-node or cross-AZ hops.

The currently recommended operating mode is `egressRouting.model=static-workload-label`. In that mode a workload must opt in explicitly with a static label such as `cxl.io/egress-routing=true`, and the operator generates a node-local `CiliumEgressGatewayPolicy` whose `selectors[].nodeSelector` scopes the workload match to Pods running on the current proxy node.

### Architecture

```text
pod-label mode:
proxy Pod --operator label--> cxl.io/egress-gw=<hash>
  |
  v
CiliumEgressGatewayPolicy cxl-<hash>
  |
  v
gateway Node label cxl.io/egress-gw=<hash>
  |
  v
secondary ENI egressIP + node-local PBR

static-workload-label mode:
proxy Pod --static label--> cxl.io/egress-routing=true
  |
  v
CiliumEgressGatewayPolicy cxl-<hash> + selectors[].nodeSelector=current node
  |
  v
gateway Node label cxl.io/egress-gw=<hash>
  |
  v
secondary ENI egressIP + node-local PBR
```

## Cilium Dependencies

This operator depends on Cilium egress-gateway behavior and was validated against Cilium `1.20.2`. The working configuration depended on the following points:

- `egressGateway.enabled=true`
- `ipam.mode=eni`
- `routingMode=native`
- `kubeProxyReplacement=true`
- `bpf.masquerade=true`
- `enableIPv4Masquerade=true`
- the secondary ENI must be excluded from Cilium ENI management with tag `cxl.io/cilium-ignore=true`
- proxy nodes must not run the Cilium agent until they are marked `cxl.io/egress-ready=true`

The generated `CiliumEgressGatewayPolicy` must use the resolved secondary ENI IP as `egressGateway.egressIP`. Using only `egressGateway.interface` was not sufficient in the validated setup.

This README does not claim compatibility with older Cilium releases. If you change the Cilium version, revalidate the egress-gateway policy behavior, the live agent config, and the pod-to-Internet datapath.

## Installation

The operator is packaged as an OCI Helm chart (plus the multi-arch container image).

```bash
helm upgrade --install cxl-operator oci://ghcr.io/k8stooling/charts/cxl-operator \
  --set awsRegion=us-east-1
```

(Optional) To restrict the operator to a single namespace:

```bash
helm upgrade --install cxl-operator oci://ghcr.io/k8stooling/charts/cxl-operator \
  --set watchNamespace="haproxy-remote"
```

Subnet selection is not a single global operator setting in this version. The proxy nodepool must inject one of these label forms onto the reconciled nodes:

| Labels | Meaning |
|-------|---------|
| `cxl.io/subnet-tag-key` + `cxl.io/subnet-tag-value` | Select candidate secondary subnets by AWS tag. |
| `cxl.io/subnet-ids` | Comma-separated list of candidate subnet IDs. |

The proxy nodepool must also provide `cxl.io/vpc-id` to constrain subnet lookup to the correct VPC and `cxl.io/security-group` to name the security group attached to the secondary ENI.

The operator uses those labels to discover candidate secondary subnets inside the node's VPC and then picks the one matching the node's primary subnet or availability zone.

In `static-workload-label` mode, workloads that should use proxy egress must also carry the static opt-in label configured by `egressRouting.workloadLabelKey` / `egressRouting.workloadLabelValue`. The default is `cxl.io/egress-routing=true`.

### Key values

| Value | Description |
|-------|-------------|
| `awsRegion` | AWS region of the EKS cluster / ENI subnet. |
| `aws.secretName` | *(optional)* Secret with static AWS credentials; otherwise the operator relies on the node's IAM role / instance profile. |
| `nodeInitializerImage` | Image for the node initializer Job (needs `iproute2`, `curl`, and `python3`). |
| `nodeInitializerJobNamespace` | Namespace for the initializer Jobs. Defaults to the operator namespace. |
| `egressRouting.model` | `pod-label` to patch Pods dynamically, or `static-workload-label` to use a static workload opt-in label plus `selectors[].nodeSelector`. |
| `egressRouting.workloadLabelKey` | Static workload label key used in `static-workload-label` mode. |
| `egressRouting.workloadLabelValue` | Static workload label value used in `static-workload-label` mode. |
| `secondaryEniDeviceIndex` | Device index used when attaching the secondary ENI; the validated setup used device index `1`. |
| `kyvernoPolicyException.*` | Controls the pre-install/pre-upgrade Kyverno `PolicyException` allowing the operator Deployment/Pods and initializer Jobs/Pods to bypass `psp-restricted` in policy `kyverno-policies-3.8.2`. |
| `egressPolicyExcludedCidrs` | CIDRs excluded from `0.0.0.0/0` in the generated `CiliumEgressGatewayPolicy`. Defaults to `10.96.0.0/12`; add the cluster VPC CIDR at deploy time. |
| `watchNamespace` | Restrict the operator to one namespace. Empty = all. |

### AWS IAM permissions

The operator's AWS identity is used only for EC2/VPC discovery and secondary
network-interface lifecycle management. It must be available to the operator
Pod through IRSA/workload identity, the node or instance profile, or the
optional static-credentials Secret. The minimum EC2 actions are:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeSubnets",
        "ec2:DescribeRouteTables",
        "ec2:DescribeInternetGateways",
        "ec2:DescribeNetworkInterfaces",
        "ec2:CreateNetworkInterface",
        "ec2:CreateTags",
        "ec2:AttachNetworkInterface",
        "ec2:ModifyNetworkInterfaceAttribute",
        "ec2:DetachNetworkInterface",
        "ec2:DeleteNetworkInterface"
      ],
      "Resource": "*"
    }
  ]
}
```

These permissions support selecting subnets by ID or tag, resolving the
subnet route and internet gateway, finding an existing ENI, creating and
tagging a secondary ENI, attaching it to the node instance, enforcing
`DeleteOnTermination`, and detaching/deleting it during cleanup. The
`DescribeNetworkInterfaces` permission is also required by the cleanup
fallback when the ENI ID is not present on the Kubernetes Node.

The policy can be restricted further with IAM conditions and resource scoping
for the target VPC, subnets, instances, and ENI tags. Keep the describe
actions on `Resource: "*"`, as required by the EC2 API. No IAM permissions are
needed by the node initializer Job: it reads instance metadata locally and
configures routing on the node.

### Supporting manifests

The operator is not tied to one proxy implementation. In `pod-label` mode the pod labeler watches Pods directly and uses the scheduled node's egress labels to decide whether a Pod should receive `cxl.io/egress-gw`. In `static-workload-label` mode, workloads opt in with the static label configured by `egressRouting.workloadLabelKey` / `egressRouting.workloadLabelValue` and no Pod watch is installed. The generated policy still remains node-local: the workload label only opts a Pod into routing, while `selectors[].nodeSelector` constrains the match to the specific proxy node currently being reconciled.

The examples in [examples](examples) show the new proxy workload and nodepool label contract rather than the removed selectorless Service pattern.

### Minimal proxy NodePool example

This is a minimal Karpenter `NodePool` skeleton with the required configuration. The operator uses these labels to discover the subnet, security group, and VPC for the secondary ENI. The startup taint prevents workloads being scheduled on a node that doesn't have the egress interface.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: proxy-xx
spec:
  limits: {}
  weight: 99
  disruption: {}
  template:
    metadata:
      labels:
        cxl.io/netzone: proxy-xx
        cxl.io/security-group: proxy_xx
        cxl.io/subnet-tag-key: type
        cxl.io/subnet-tag-value: private
        cxl.io/vpc-id: vpc-060b3412565b550a2
        cxl.io/vpc-type: proxy
    spec:
      startupTaints:
      - effect: NoSchedule
        key: cxl.io/egress-not-ready
        value: "true"
```

## cxl-routing-agent (ingress NLB health on secondary ENIs)

Pods on a secondary ENI can fail NLB health checks when the probe comes from a peered VPC. Cilium only installs per-pod rules `from <podIP> to <node VPC CIDR> lookup <T>`, so replies to the peer CIDR leave through the main table and the wrong ENI. The `cxl-routing-agent` DaemonSet mirrors each Cilium pod rule onto the peer CIDR, using the same table, at `pref 1500`. It reconciles every 5 s, so there is no watch. Mirror rules live in the kernel, survive pod deletion, and vanish on node reboot until the DaemonSet restarts.

It is deployed by the `deploy_cxl_operator` role (`systems-manage/roles/deploy_cxl_operator`), tag `cxl-routing-agent`. The role creates:

- a Kyverno `PolicyException` in `caas` (the agent needs `hostNetwork`, root, `NET_ADMIN`, which the cluster policies block);
- a ConfigMap `cxl-routing-agent-script` holding the reconcile script;
- a DaemonSet `cxl-routing-agent-<netzone>` selected by `cxl.io/netzone`, using the upstream Cilium image pinned by digest.

Currently only `vpn-milan` is configured (node CIDR `10.1.192.0/18`, peer `100.66.32.0/24`). Add other netzones (`vpn-ratingen`, `digital-pt`) only after verifying they need it.

Example ConfigMap and DaemonSet (rendered; the role templates are the source of truth):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cxl-routing-agent-script
  namespace: caas
data:
  agent.sh: |
    # contents of systems-manage/roles/deploy_cxl_operator/files/cxl-routing-agent.sh
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: cxl-routing-agent-vpn-milan
  namespace: caas
spec:
  selector:
    matchLabels: {app.kubernetes.io/name: cxl-routing-agent, cxl.io/netzone: vpn-milan}
  updateStrategy:
    type: RollingUpdate
    rollingUpdate: {maxUnavailable: 1}
  template:
    metadata:
      labels: {app.kubernetes.io/name: cxl-routing-agent, cxl.io/netzone: vpn-milan}
    spec:
      hostNetwork: true
      nodeSelector: {cxl.io/netzone: vpn-milan}
      tolerations: [{operator: Exists}]
      priorityClassName: system-node-critical
      terminationGracePeriodSeconds: 5
      containers:
        - name: agent
          image: quay.io/cilium/cilium:v1.20.2@sha256:2939231d0d3e3ebddcd80fffa168b7ddcc78fdf0dc864d1c8c126ff523c54f01
          command: ["/bin/sh", "/scripts/agent.sh"]
          env:
            - {name: NODE_VPC_CIDR, value: "10.1.192.0/18"}
            - {name: PEER_CIDRS, value: "100.66.32.0/24"}
            - {name: RULE_PREF, value: "1500"}
            - {name: RECONCILE_INTERVAL, value: "5"}
          securityContext:
            runAsUser: 0
            capabilities: {add: [NET_ADMIN]}
          resources:
            requests: {cpu: 10m, memory: 32Mi}
            limits: {memory: 64Mi}
          volumeMounts:
            - {name: script, mountPath: /scripts, readOnly: true}
      volumes:
        - name: script
          configMap: {name: cxl-routing-agent-script, defaultMode: 0755}
```

Verify: `kubectl -n caas get ds,pods -l app.kubernetes.io/name=cxl-routing-agent -o wide`, then `kubectl -n caas logs <pod>`. The summary line must show `cilium_pod_rules` > 0. Nodes with no pod rules run the agent and do nothing.

## Development

```bash
# Build the image
make docker-build IMG=ghcr.io/k8stooling/cxl-operator:dev

# Multi-arch build & push (amd64 + arm64)
make docker-buildx
```

The GitHub Actions workflow publishes the image and Helm chart to GHCR on tags (`v*`) or manual dispatch.

## Testing

Molecule scenarios are provided under `molecule/`. The `default` scenario expects a kubeconfig and the `OPERATOR_IMAGE` environment variable:

```bash
export OPERATOR_IMAGE=ghcr.io/k8stooling/cxl-operator:dev
molecule test -s default   # or -s kind
```

> Note: reconciling `Node` objects requires the cluster node to be present in
> the test cluster; the ENI provisioning path additionally requires AWS credentials
> and nodepool-injected subnet selector labels on the reconciled nodes.