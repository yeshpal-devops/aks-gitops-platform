# AKS GitOps Platform — Argo CD promotion reference

![AKS GitOps Promotion — reference architecture](docs/engineering-architecture.svg)

[Engineering design notes](docs/engineering-notes.md) · [Repository files](https://github.com/yeshpal-devops/aks-gitops-platform)

**Portfolio reference lab · standalone repository · sandbox only**

Kustomize base with staging/production overlays and an Argo CD AppProject restricted to the two target namespaces and this source repository. Both Application manifests are manual-sync to prevent accidental deployment. No real AKS cluster, Argo CD installation, ACR, or app image is provisioned.

```bash
kubectl kustomize overlays/staging
kubectl kustomize overlays/production
```

Run these commands in a sandbox with kubectl; they render locally. The digest is deliberately synthetic. Replace the image with the same verified, built OCI digest in staging and production, ensure app listens on 8080 and /health is implemented, validate manifests, create namespaces and install Argo CD using approved permissions. Set targetRevision to a reviewed commit/tag for controlled promotion. Apply AppProject and Applications only after review; sync staging, validate it, then approve production. Use Git revert to restore a reviewed version. Do not enable automatic pruning until a recovery strategy is tested.

Schema/path structure tests in `validate.py` can run with PyYAML installed. These do not replace Kustomize rendering or API-server dry-run. Next: workload identity, ingress/TLS, NetworkPolicy, signed-image admission, SLOs and automated staging promotion with approval.

## Engineering scope

**Problem addressed:** GitOps environment promotion and controlled rollback.

**Technical flow:** Git commit → Kustomize overlays → Argo CD manual sync → staging / production.

**Verification target:** Offline validation tests verify overlay paths, replicas, projects and workload settings.

## Repository layout

- `docs/engineering-architecture.svg` — architecture visual.
- `docs/engineering-notes.md` — design, boundaries and verification.
- `argocd/production.yaml`
- `argocd/project.yaml`
- `argocd/staging.yaml`
- `base/deployment.json`
- `base/kustomization.yaml`
- `base/service.json`
- `overlays/production/kustomization.yaml`
- `overlays/staging/kustomization.yaml`
- `validate.py`
- `requirements.txt`
- `.github/workflows/verify.yml` — validation-only CI, no cloud credentials or deployment.
- `SECURITY.md` — safe use and reporting guidance.

## Reproduce the checks

From the repository root:

```bash
python -m pip install -r requirements.txt
python validate.py -v
```

The CI workflow is intended to run the same validation on pushes and pull requests. A configured workflow is not evidence of a successful run. See the Actions tab for actual results. These files are portfolio lab material, not a claim of customer delivery, certification, or production experience.
