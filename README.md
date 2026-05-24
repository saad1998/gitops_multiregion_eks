# OPS-4402 GitOps (Flux CD)

GitOps delivery for the multi-region EKS stack in [`terraform_aws_multiregion_eks`](../terraform_aws_multiregion_eks).

**Bootstrap is manual** — run once per cluster after Terraform has created EKS. After that, Flux reconciles this repo automatically; you do not `kubectl apply` day-to-day changes.

## Prerequisites

1. Infra applied (`terraform_aws_multiregion_eks` — both regions).
2. Tools: `aws`, `kubectl`, [Flux CLI](https://fluxcd.io/flux/installation/) v2.x.
3. This repo pushed to GitHub (empty `main` branch is fine).
4. GitHub personal access token with `repo` scope (for bootstrap only).

```bash
export GITHUB_TOKEN=ghp_xxxx          # bootstrap only; do not commit
export GITHUB_OWNER=your-github-user  # or org name
export GITHUB_REPO=gitops_multiregion_eks
```

## Manual bootstrap (once per cluster)

### 1. Primary — us-east-1

```bash
aws eks update-kubeconfig --name ops4402-us-east-1 --region us-east-1
kubectl get nodes   # sanity check

flux bootstrap github \
  --owner="$GITHUB_OWNER" \
  --repository="$GITHUB_REPO" \
  --branch=main \
  --path=clusters/ops4402-us-east-1 \
  --cluster-name=ops4402-us-east-1 \
  --region=us-east-1 \
  --personal
```

`--personal` if the repo is under your user; omit it and use `--owner=your-org` for an org repo.

Bootstrap will:

- Install Flux controllers in `flux-system`
- Commit `clusters/ops4402-us-east-1/flux-system/` to this repo
- Start reconciling `clusters/ops4402-us-east-1/`

Verify:

```bash
flux check
flux get all
kubectl -n flux-system get pods
```

### 2. Secondary — eu-west-1

Same repo, **different path** (second bootstrap):

```bash
aws eks update-kubeconfig --name ops4402-eu-west-1 --region eu-west-1
kubectl get nodes

flux bootstrap github \
  --owner="$GITHUB_OWNER" \
  --repository="$GITHUB_REPO" \
  --branch=main \
  --path=clusters/ops4402-eu-west-1 \
  --cluster-name=ops4402-eu-west-1 \
  --region=eu-west-1 \
  --personal
```

Each cluster has its own `flux-system` deploy key in GitHub (Settings → Deploy keys).

## After bootstrap — configure and push

1. Edit `clusters/<cluster>/cluster-settings.yaml` from Terraform outputs ([docs/CONFIGURE.md](docs/CONFIGURE.md)).
2. Edit `apps/wordpress/overlays/<region>/values.yaml` (Aurora host).
3. Create Secrets Manager secret ([docs/SECRETS.md](docs/SECRETS.md)).
4. Commit and push — Flux reconciles within ~1–2 minutes.

## What gets installed

**Infrastructure** (all clusters): EFS CSI, Secrets Store CSI + AWS provider, cert-manager, Karpenter, ingress-nginx.

**Apps**: WordPress (Bitnami) with EFS persistence, external Aurora, TLS ingress.

## Layout

```text
clusters/
  ops4402-us-east-1/       # cluster-settings + kustomization (flux-system added by bootstrap)
  ops4402-eu-west-1/
infrastructure/            # shared HelmReleases
apps/wordpress/            # base + regional overlays
docs/                      # CONFIGURE.md, SECRETS.md, BOOTSTRAP.md
```

## Re-bootstrap after destroy/recreate

If you destroy EKS and recreate with Terraform:

1. Remove old deploy keys from GitHub (repo → Settings → Deploy keys).
2. Run `flux bootstrap github …` again for that cluster/path.
3. Flux may overwrite `flux-system/` commits — that is expected.

## Portfolio scope notes

- Flux bootstrap is manual; workload delivery is Git-only after that.
- DB credentials live in AWS Secrets Manager (not in Git).
- Promote to eu-west-1 by merging Git changes to the eu-west-1 overlay when ready.

See [docs/BOOTSTRAP.md](docs/BOOTSTRAP.md) for troubleshooting.
