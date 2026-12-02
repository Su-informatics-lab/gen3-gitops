# GAIPO production GitOps

This directory adopts the existing GAIPO production environment into GitOps without changing its external identity.

## Environment identity

- Repository/Argo name: `gaipo1prd`
- EKS cluster and Gen3 environment: `gaipo-prod-one`
- AWS account: `066964538924`
- AWS region: `us-east-1`
- Public hostname: `ipo.sulab.io`
- Kubernetes namespace: `default`
- Gen3 Helm release: `gen3`
- aws-es-proxy Helm release: `aws-es-proxy`

Anagine is not used in GAIPO. It is unique to ARDaC and must not be added to this environment during adoption or upgrades.

Terraform and the bastion's historical Terraform state are outside this GitOps boundary. Existing databases, buckets, queues, IAM roles, Route 53 records, ACM certificate, VPC, ALB, and other AWS resources remain externally managed.

## Layout

- `cluster-level-resources/` defines a manually gated app-of-apps and the live Karpenter resources.
- `cluster-values/` contains component values reconstructed from the live cluster.
- `ipo.sulab.io/` contains the sanitized Gen3 values and ExternalSecret mappings.
- `aws-es-proxy/` preserves the separate aws-es-proxy release.

All Argo applications intentionally omit automated sync and pruning during adoption. Do not add pruning until a later cleanup review.

## Secret ownership

Sensitive data is stored in AWS Secrets Manager under `gaipo-prod-one-*` names. The namespaced `gen3-secret-store` SecretStore authenticates with:

`arn:aws:iam::066964538924:role/gen3_service/gaipo-prod-one-default-external-secrets-sa`

Gen3 0.2.72 creates the database ExternalSecrets directly. It also renders several other Secret objects unconditionally. During adoption, Argo ignores only the verified Secret names' `data` and `stringData` fields, while supplemental ExternalSecrets use `creationPolicy: Merge` to preserve those names and populate their verified AWS values.

The initial Gen3 application also ignores six checksum annotations whose only diff is caused by moving the same data from inline values to External Secrets. This prevents an adoption-only rollout. Review and remove those checksum ignores after the first healthy GitOps reconciliation so later configuration changes can trigger normal rollouts.

## Bootstrap and adoption

Always select the context explicitly. The expected context is `gaipo`; confirm it before use:

```powershell
kubectl config get-contexts gaipo
kubectl --context gaipo get namespace argocd
```

Apply the three top-level applications without syncing their workloads:

```powershell
kubectl --context gaipo apply -f gaipo1prd/cluster-level-resources/app.yaml
kubectl --context gaipo apply -f gaipo1prd/ipo.sulab.io/app.yaml
kubectl --context gaipo apply -f gaipo1prd/aws-es-proxy/app.yaml
```

The cluster-level application creates child Application objects only. Sync those children manually and one at a time after reviewing the Argo diff. The required order is External Secrets, the AWS load balancer controller, aws-es-proxy, Gen3, Karpenter, and then networking/storage components.

Before every sync, require:

- no unexpected deletions or immutable-field replacements;
- no ALB, Service, DNS, certificate, or external database identity changes;
- successful YAML lint, Helm rendering, and secret scanning;
- healthy controllers and workloads;
- an explicit rollback commit.

Do not sync the EBS CSI application until its dedicated IRSA role exists. Do not sync CoreDNS, VPC CNI, kube-proxy, gp3, or the Karpenter configuration as part of the initial application adoption.

## Upgrade gates

After adoption, prepare dependencies on EKS 1.34, then upgrade the control plane one minor at a time:

1. EKS 1.34 dependency preparation.
2. Control plane 1.35, followed by the 1.35 data-plane commit and Karpenter drift rollout.
3. Passing 1.36 upgrade insights.
4. Control plane 1.36, followed by the 1.36 data-plane commit and Karpenter drift rollout.

The final Karpenter selector remains `al2023@v20261119`. On EKS 1.36, nodes must resolve `amazon-eks-node-al2023-x86_64-standard-1.36-v20261119` and report kernel `6.18.62-127.179.amzn2023.x86_64` or newer.

## Rollback

Pause Argo sync before reverting to the preceding reviewed commit. Keep pruning disabled. Preserve Helm release-history Secrets and exported values until the EKS 1.36 soak is complete.

Karpenter node rollback must use EC2NodeClass and NodeClaim reconciliation; never delete EC2 instances directly. For a control-plane regression, use the EKS rollback window only for the immediately preceding minor version.
