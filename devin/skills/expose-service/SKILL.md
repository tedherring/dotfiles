---
name: expose-service
Description: Give a k8s service a browser URL like http://<name>.lab via Traefik Ingress on the k3d lab clusters
argument-hint: "<service-name> [namespace] [cluster]"
allowed-tools:
  - read
  - edit
  - grep
  - glob
  - exec
---

Expose a service running on the `apps` or `platform` k3d cluster at a
`*.lab` hostname. Full background: `docs/local-access.md`.

## How it works (do not re-derive)

- dnsmasq wildcard `*.lab -> 127.0.0.1` is already configured on the Mac —
  NO DNS work is ever needed per service.
- apps cluster Traefik is published on Mac `:80`/`:443`; platform cluster
  Traefik on `:8080`/`:8443`. So:
  - apps cluster service -> `http://<name>.lab`
  - platform cluster service -> `http://<name>.lab:8080`
- Traefik routes by HTTP Host header via `Ingress` resources. A service
  with no Ingress returns Traefik's bare `404 page not found`.

## Steps

1. Determine which cluster hosts the service:
   - `kubectl --kubeconfig ~/.kube/local-cluster-0.kubeconfig get svc -A`
     (platform) / `~/.kube/local-cluster-1.kubeconfig` (apps)
2. Write an Ingress in the app's manifests (alongside its Service), e.g.
   `apps/applications/<app>/base/ingress.yaml` in apps-gitops:

   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: <app>
   spec:
     rules:
       - host: <name>.lab
         http:
           paths:
             - path: /
               pathType: Prefix
               backend:
                 service:
                   name: <service>
                   port:
                     number: <port>
   ```

3. AppProject gates (platform-gitops `argocd/app-project.yaml`):
   - `namespaceResourceWhitelist` must allow `networking.k8s.io/Ingress`
     (already added) — new resource kinds need adding here.
   - `destinations` must list the target `server` + `namespace`. For a new
     app namespace, add BOTH the `https://kubernetes.default.svc` and
     `https://k3d-apps-serverlb:6443` entries (match existing hello-world
     pattern) or sync fails with a project permission error.
4. Commit + push both repos. Argo CD has NO repo webhook — after pushing,
   the affected Application sits OutOfSync until its poll (~3 min) or a
   manual sync:

   ```bash
   kubectl --kubeconfig ~/.kube/local-cluster-0.kubeconfig -n argocd \
     patch application <app>-<cluster> --type merge \
     -p '{"operation":{"initiatedBy":{"username":"cli"},"sync":{}}}'
   ```

   If the AppProject itself changed, sync `gitops-root` first so the new
   revision is picked up.

5. Verify:

   ```bash
   dscacheutil -q host -a name <name>.lab   # -> ip_address: 127.0.0.1
   kubectl --kubeconfig ~/.kube/local-cluster-<0|1>.kubeconfig get ingress -A
   curl -s http://<name>.lab                # or :8080 for platform svcs
   ```

## Gotchas

- `dig <name>.lab` does NOT use `/etc/resolver` — use `dscacheutil` or
  `curl` to verify DNS.
- Platform services (Vault, Argo CD, Grafana) need ingresses on the
  **platform** cluster and URLs carry `:8080`.
- Argo CD's own UI (`argocd-server`) is TLS :443 backend — may need a
  backend-protocol annotation or an HTTP port exposed.
- Services that aren't HTTP (e.g. Vault API on :8200) still work through an
  Ingress but the UI path may be `/ui`.
