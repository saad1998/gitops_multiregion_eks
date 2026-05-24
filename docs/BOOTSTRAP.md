# Flux manual bootstrap — troubleshooting

## Timeline

```text
Terraform apply  →  flux bootstrap (manual, once)  →  git commit  →  Flux reconciles (automatic)
```

Bootstrap does **not** run when Terraform creates the cluster. You run it yourself when the cluster is ready.

## Common issues

### `Unable to connect to the server`

- Run `aws eks update-kubeconfig` for the correct region/cluster.
- EKS API must be reachable from your machine (public endpoint enabled by default in the infra module).

### `repository already contains flux-system`

You already bootstrapped this path. Either:

- Use the existing cluster and skip bootstrap, or
- Delete the cluster, remove the GitHub deploy key, delete `clusters/<name>/flux-system/` from Git, and bootstrap again.

### `authentication required` / Git push failed

- Export `GITHUB_TOKEN` with `repo` scope before bootstrap.
- For org repos, ensure you have write access and omit `--personal`.

### Two clusters, one repo

This is normal. Each bootstrap:

- Uses path `clusters/<cluster-name>/`
- Adds a **separate** deploy key to the same GitHub repo

Do not reuse the same `--path` for both clusters.

## Useful commands

```bash
flux check
flux get sources git
flux get kustomizations
flux logs --all-namespaces --follow
kubectl -n flux-system get all
```

## Next steps after bootstrap

1. Add `infrastructure/` HelmReleases (EFS CSI driver, ingress, cert-manager).
2. Add `apps/wordpress/` with region-specific values overlays.
3. Point Route 53 latency records at ingress hostnames (Terraform global stack).
