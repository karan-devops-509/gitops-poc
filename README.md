# gitops-poc

GitOps 2.0 POC repository running against a local Minikube cluster (`gitops-poc`).

## Structure
- `clusters/minikube/root-app.yaml`: Root `ApplicationSet` auto-discovering `apps/*/overlays/*`.
- `projects/poc-apps.yaml`: Scoped ArgoCD `AppProject` limited to `poc-dev` and `poc-prod`.
- `components/hardening/`: Shared Kustomize component enforcing `PDB`, `runAsNonRoot`, `allowPrivilegeEscalation: false`, and resource requests/limits.
- `platform/kyverno/policies/`: Kyverno v1.20+ CEL `ValidatingPolicy` enforcing hardening & immutable `@sha256` digests.
- `apps/poc-app/`: Sample app with `dev` (`poc-dev`) and `prod` (`poc-prod`) overlays and namespace-scoped `SealedSecret`s.
- `.github/workflows/gitops-ci.yml`: PR gate (`gitleaks`, `kubeconform -strict`, `kyverno apply`).
- `.github/workflows/deploy.yml`: Reusable CI template (GitHub App 1h token, Trivy, CycloneDX SBOM, Cosign, PR automation).
