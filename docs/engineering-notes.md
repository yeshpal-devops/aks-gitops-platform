# AKS GitOps Promotion — engineering design

![Reference architecture](engineering-architecture.svg)

## Design and scope

Kustomize overlays adjust namespaces and replica counts; base workload uses a synthetic immutable image digest.

## Security boundaries

Argo CD Application manifests restrict source repository and destination namespaces, with manual sync.

No actual AKS cluster, Argo CD installation, registry or deployable application image is included.

## Verification and failure behavior

Structure tests are offline; use Kustomize rendering and API dry-run on an authorized cluster.

Review the README and CI results for reproducible commands. Do not present a passing static or mock test as evidence of production deployment or live control effectiveness.

## Production evolution

Add workload identity, signed-image admission, ingress/TLS, networking, SLOs, reproducible image and rollback exercises.
