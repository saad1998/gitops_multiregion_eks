# Infrastructure Helm releases

Installed on **every** cluster via `clusters/<name>/kustomization.yaml`.

| Component | Chart | Namespace | Purpose |
|-----------|-------|-----------|---------|
| AWS EFS CSI Driver | `aws-efs-csi-driver` | `kube-system` | RWX volumes for `wp-content` |
| Secrets Store CSI | `secrets-store-csi-driver` | `kube-system` | Mount AWS Secrets Manager |
| AWS CSI provider | `secrets-store-csi-driver-provider-aws` | `kube-system` | SM backend for CSI |
| cert-manager | `cert-manager` | `cert-manager` | TLS (Let's Encrypt DNS-01) |
| Karpenter | `karpenter` | `karpenter` | Node autoscaling |
| ingress-nginx | `ingress-nginx` | `ingress-nginx` | HTTP(S) ingress + NLB |

IRSA role ARNs are injected from `clusters/<cluster>/cluster-settings.yaml` (Terraform outputs).

Karpenter `EC2NodeClass` / subnet selectors are patched per cluster under `clusters/*/patches/`.
