---
name: add-vault-secret
description: Add Vault-secret env vars to a workload in this repo (bank-vaults vault-secrets-webhook pattern). Use when a task involves injecting secrets from Vault into an app's pods.
---

# Injecting Vault secrets into a workload

Secrets reach pods via the bank-vaults `vault-secrets-webhook` on the apps
cluster: pod annotations + `vault:`-prefixed env values. No k8s Secret for the
secret value, no sidecar — `vault-env` resolves refs in-process at startup.
Full background: `platform-gitops/docs/runbook.md` → "Injecting secrets into
workloads".

## Per-app checklist

1. **Pod annotations** on the Deployment template (`metadata.annotations`):

   ```yaml
   vault.security.banzaicloud.io/vault-addr: "https://vault.local:8200"
   vault.security.banzaicloud.io/vault-role: "<vault-k8s-auth-role>"
   vault.security.banzaicloud.io/vault-path: "kubernetes"    # auth mount path
   vault.security.banzaicloud.io/vault-tls-secret: "vault-tls-ca"
   ```

   Copy the exact annotation keys from
   `apps/applications/hello-world/base/deployment.yaml` — do not retype them.

2. **`spec.hostAliases`** mapping `vault.local` → Vault LB IP (platform node
   container IP, currently `172.19.0.3` — verify with
   `kubectl --kubeconfig ~/.kube/local-cluster-0.kubeconfig -n vault get svc vault -o jsonpath='{.status.loadBalancer.ingress[0].ip}'`).

3. **Env refs**: `value: "vault:secret/data/<path>#<key>"` — KV v2 path
   includes `/data/`; `#key` picks one key from the secret.

4. **CA secret**: ensure a Secret named `vault-tls-ca` with key `ca.crt`
   (the private root CA cert — public, safe to commit; copy
   `apps/applications/hello-world/base/vault-ca-secret.yaml`) exists in the
   app's namespace, and is listed in the base `kustomization.yaml`.

5. **Vault-side auth**: the pod's ServiceAccount must be bound to a
   kubernetes-auth role in Vault (Terraform: `platform-gitops/infrastructure/vault/`).
   If the app needs a new role/policy/path, that's a `terraform apply` —
   NOT a git change. The `hello-world` role binds SA `default` in ns
   `hello-world` on the apps cluster; reuse it only if the namespace matches.

6. **AppProject**: if the app deploys resources not yet whitelisted
   (e.g. `Secret`), update `platform-gitops/argocd/app-project.yaml`
   `namespaceResourceWhitelist`.

7. **Rollout**: webhook mutates pods only at creation — after merging,
   `kubectl --kubeconfig ~/.kube/local-cluster-1.kubeconfig -n <ns> rollout restart deploy/<name>`.
   Pods crash-loop if Vault is sealed/unreachable — check
   `kubectl -n vault get pods` on the platform cluster first.

## Verify

```bash
kubectl --kubeconfig ~/.kube/local-cluster-1.kubeconfig -n <ns> get pods   # 1/1 Running
kubectl --kubeconfig ~/.kube/local-cluster-1.kubeconfig -n <ns> exec deploy/<name> -- env | grep <VAR>
# shows the raw vault:... reference — that IS correct; vault-env resolves in-process
```

## Secrets values

Write secret values with the vault CLI (root token from password manager,
`VAULT_ADDR=https://vault.local:8200`, `VAULT_CACERT=~/pki/root-ca.crt`,
port-forward per runbook). Never commit secret values to git.
