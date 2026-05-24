# Configure GitOps after Terraform

Edit **`clusters/<cluster>/cluster-settings.yaml`** and the matching WordPress **`values.yaml`** overlay before expecting a healthy reconcile.

## 1. Terraform outputs → cluster-settings.yaml

From `terraform_aws_multiregion_eks/environments/<region>`:

```bash
tofu output -raw efs_file_system_id
tofu output -raw aurora_writer_endpoint    # us-east-1 primary
tofu output -json irsa_role_arns
tofu output -raw cluster_name
```

From the EKS module (AWS console or `aws iam list-roles | grep node`):

- **nodeRoleName** — worker node role name (for Karpenter `EC2NodeClass.spec.role`)

From `environments/global` (Route 53):

- **route53HostedZoneId** — hosted zone for `domain_name`
- **wordpressHost** — e.g. `app.example.com`

| Key | us-east-1 | eu-west-1 |
|-----|-----------|-----------|
| `efsFileSystemId` | `tofu output -raw efs_file_system_id` | same in eu-west-1 stack |
| `auroraHost` / reader | writer endpoint | **reader** endpoint (RDS console) |
| `irsaSecretsStoreCsi` | `irsa_role_arns.secrets_store_csi` | same pattern |
| `irsaCertManager` | `irsa_role_arns.cert_manager` | same |
| `irsaKarpenter` | `irsa_role_arns.karpenter` | same |

Also set **`cert_manager_hosted_zone_arns`** and **`secrets_manager_secret_arns`** in Terraform if not already (required for IRSA policies to attach).

## 2. WordPress Helm values

Edit:

- `apps/wordpress/overlays/us-east-1/values.yaml` → `externalDatabase.host` = Aurora **writer**
- `apps/wordpress/overlays/eu-west-1/values.yaml` → `externalDatabase.host` = Aurora **reader**

## 3. Secrets Manager

Create secret `ops4402/wordpress/database` (JSON):

```json
{
  "host": "<aurora-endpoint>",
  "username": "admin",
  "password": "<from tofu output aurora_master_password>",
  "database": "appdb"
}
```

Allow the CSI IRSA role (`secrets_manager_secret_arns` in Terraform) to read it.

See [SECRETS.md](SECRETS.md).

## 4. Reconcile

After `flux bootstrap` and a git push:

```bash
flux reconcile kustomization flux-system --with-source
flux get helmreleases -A
```

## 5. Route 53 (post-ingress)

```bash
kubectl -n ingress-nginx get svc ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Put that hostname in Terraform `environments/global` `latency_aliases`, then `tofu apply` global stack.
