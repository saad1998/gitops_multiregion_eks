# Secrets (AWS Secrets Manager + CSI)

WordPress DB credentials are **not** stored in Git.

1. Create a secret in each region (or replicate) named **`ops4402/wordpress/database`**.
2. Add its ARN to Terraform `secrets_manager_secret_arns` and re-apply the regional stack so the CSI IRSA policy allows `GetSecretValue`.
3. `SecretProviderClass` `wordpress-db` mounts the secret and syncs Kubernetes secret **`wordpress-db`** in namespace **`wordpress`**.
4. Bitnami WordPress uses `externalDatabase.existingSecret: wordpress-db` for the password; host/user/database come from SM via sync + Helm values.

Example (us-east-1):

```bash
aws secretsmanager create-secret \
  --name ops4402/wordpress/database \
  --secret-string '{
    "host": "ops4402-aurora-primary.xxxx.us-east-1.rds.amazonaws.com",
    "username": "admin",
    "password": "REPLACE_ME",
    "database": "appdb"
  }' \
  --region us-east-1
```

Repeat or replicate for eu-west-1 if the secondary cluster uses a regional secret.
