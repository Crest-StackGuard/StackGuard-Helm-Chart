# Azure Marketplace (Helm + AKS Terraform only)

We maintain **Helm** + **AKS Terraform** knobs. Partner Center / CreateUIDefinition wiring is out of scope here — map the Marketplace UI to the values below.

## Both offers

| Offer                      | What runs                                            | UI asks                        |
| -------------------------- | ---------------------------------------------------- | ------------------------------ |
| **A** Helm on existing AKS | `helm install` + `values-aks.yaml`                   | App **CPU**, **RAM**, **disk** |
| **B** Create AKS + Helm    | AKS Terraform (Ubuntu, autoscale off) then same Helm | Same + **node VM size**        |

Default chart ships **server**, **dashboard**, **Postgres**, and official **Valkey** (`valkey/valkey`). Marketplace UI collects `app-stackguardSecret`, `app-postgresPassword`, and `app-valkeyPassword`.

To use **managed** Azure Database for PostgreSQL + **Azure Cache for Redis** (Redis-compatible) instead of in-cluster Postgres/Valkey, set `postgres.enabled: false`, `valkey.enabled: false`, and supply `secrets.databaseUrl` + `secrets.redisUrl` (see [`../../helm/README.md`](../../helm/README.md#managed-postgres-and-cache)).

## Map UI → code

| UI field     | Offer      | Where                                                     |
| ------------ | ---------- | --------------------------------------------------------- |
| App CPU      | A, B       | Helm `server.resources.requests.cpu` + `limits.cpu`       |
| App RAM      | A, B       | Helm `server.resources.requests.memory` + `limits.memory` |
| App disk     | A, B       | Helm `server.persistence.size`                            |
| Node VM size | **B only** | AKS Terraform `node_vm_size` / Marketplace `vmSize`       |

### Allowed node VM sizes (Offer B)

Pods request **3 vCPU / 12 GiB** total (can burst to 6 vCPU). Use **≥ 8 vCPU and ≥ 32 GiB**; one node is typical. Default: one `Standard_D8asd_v6`.

| VM size                        | vCPU | RAM (GiB) | Notes                   |
| ------------------------------ | ---- | --------- | ----------------------- |
| `Standard_D8asd_v6`            | 8    | 32        | D-series AMD (UI default) |
| `Standard_D8s_v5` / `D8s_v4`   | 8    | 32        | D-series (4 GiB / vCPU) |
| `Standard_F16s_v2`             | 16   | 32        | F-series                |
| `Standard_D16s_v5` / `D16s_v4` | 16   | 64        | D-series                |
| `Standard_F32s_v2`             | 32   | 64        | F-series                |

**F** = leaner RAM (2 GiB / vCPU). **D** = more headroom for kube-system. `Standard_F8s_v2` (16 GiB) is not offered: the pods request 12 GiB, which leaves too little memory for AKS system pods.

Example Helm overrides: [`../../helm/stackguard/values.marketplace.yaml.example`](../../helm/stackguard/values.marketplace.yaml.example)

```bash
helm install stackguard oci://public.ecr.aws/stackguard-io/stackguard \
  --version <chart-version> \
  -f values-aks.yaml \
  -f values.marketplace.yaml \
  -f values.local.yaml   # secrets
```

## Fixed (not in UI)

| Rule                    | Enforcement                                                                                                                                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Monolithic (1 pod each) | Server, dashboard, Postgres, Valkey hard-locked to **1** replica (no HPA/VPA)                                                                                                                                             |
| Autoscale off           | AKS node autoscaler default off; app pods never scale out                                                                                                                                                                 |
| Ubuntu only             | **Ubuntu nodes only — not Azure Linux compatible.** AKS `osSKU=Ubuntu` / `os_sku=Ubuntu2204`; Helm `*.nodeSelector` optional (off by default)                                                                             |
| Azure DNS by default    | Uses Azure-provided DNS (`<label>-dashboard.<region>.cloudapp.azure.com` & `<label>-api.<region>.cloudapp.azure.com`). Custom domains are not collected in the Marketplace UI — configure manually post-deploy if needed. |
| **Subscription ID**     | **IMDS only** (`169.254.169.254` + `Metadata: true`) — never Helm / Marketplace                                                                                                                                           |

Confirm after install:

```bash
kubectl logs -n stackguard -l app=stackguard-server --tail=50 | grep -E 'Azure detected|provider='
# expect: Azure detected - ID: <subscriptionId>
```

## Valkey / Redis permissions (Asynq)

StackGuard uses **Asynq** (Pub/Sub + Lua scripts).

- **In-cluster Valkey:** Configured automatically with `~* &* +@all` on both `default` and `$VALKEY_USER` (password required).
- **Managed / external Redis or Valkey:** Grant your ACL user **`~* &* +@all`** (all keys, all Pub/Sub channels, all commands including `EVAL`/`EVALSHA`), otherwise Asynq fails with `NOPERM`.

## Updating to a custom domain later

By default, Marketplace deploys using Azure DNS (`<label>-dashboard.<region>.cloudapp.azure.com` and `<label>-api.<region>.cloudapp.azure.com`). To switch to your own domain later:

1. Point your DNS records (A / CNAME) to the LoadBalancer IPs / Azure DNS names (`kubectl get svc -n stackguard`).
2. Update the AKS cluster extension (or Helm release) with your URLs:
   ```bash
   az k8s-extension update \
     --cluster-type managedClusters \
     --cluster-name <aks-name> \
     --resource-group <rg> \
     --name stackguard \
     --config urls.dashboard=https://app.yourdomain.com \
     --config urls.api=https://api.yourdomain.com
   ```
   _(Or via Helm: `helm upgrade stackguard ... --set urls.dashboard=https://app.yourdomain.com --set urls.api=https://api.yourdomain.com`)_
3. Restart `stackguard-server` and `stackguard-dashboard` if needed (`kubectl rollout restart deploy -n stackguard`).

## Build and publish the CNAB bundle

The bundle chart in `stackguard/` shares its templates with `helm/stackguard`; only `values.yaml` differs (images under `global.azure.images`, empty namespace).

1. Make template changes in `helm/stackguard`, then copy them across: `./sync-chart.sh`.
2. Lint: `helm lint ./stackguard`.
3. Bump `version` in `manifest.yaml` for every submission. CNAB tags are immutable once attached to an offer.
4. Build and push with the packaging tool (needs Docker on a linux/amd64 host): `./build-bundle.sh <acr-name>`. It runs `cpa verify` and `cpa buildbundle` in `mcr.microsoft.com/container-package-app`.
5. Reference the new bundle version from the Partner Center offer.

Every pod carries the `azure-extensions-usage-release-identifier` billing label when `global.azure` is set. All images, including Postgres and Valkey, are listed under `global.azure.images` so the packaging tool can copy them into the Microsoft registry; nothing is pulled from elsewhere at install time.
