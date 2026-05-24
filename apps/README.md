# Applications

## WordPress (`apps/wordpress/`)

| Resource | Description |
|----------|-------------|
| HelmRelease `wordpress` | Bitnami chart, external Aurora, EFS persistence |
| StorageClass `efs-sc` | Regional EFS file system (from Terraform) |
| SecretProviderClass `wordpress-db` | DB creds from Secrets Manager |
| Ingress `wordpress` | NGINX + cert-manager TLS |

Regional overlays:

- `overlays/us-east-1` — Aurora **writer**, primary EFS
- `overlays/eu-west-1` — Aurora **reader**, regional EFS replica

Configure hosts and DB endpoints: [docs/CONFIGURE.md](../docs/CONFIGURE.md)
