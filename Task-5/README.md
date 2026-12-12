# Session 5 — Health checks, rolling releases, and GitOps

The initial dev release on `main` uses `task3` on `/health`. The chart defaults to `task5` on `/ready`. Argo CD synchronized `webapp` and reported `Healthy`. The installed Task 3 image reads `MYSQL_HOST`, which the chart maps to the writer. Task 5 uses the dedicated read and write addresses. [Initial GitOps commit](https://github.com/Mohammed-Rashed/webapp-gitops/commit/6f5f6a72c33d0849b13d3029a27eed8f40e3c1e1) · [Task 3 host compatibility](https://github.com/Mohammed-Rashed/webapp-gitops/commit/6218d9fcee43ccaf1781e448e3d1ec05e7fd42fa)

The [local validation log](verification/local-validation.txt) records Python syntax, isolated probe tests, and YAML parsing after offline value substitution. The [Helm validation log](verification/helm-validation.txt) records subsequent successful `helm lint` and `helm template` runs on Ubuntu for both release configurations.

The [MySQL backup verification log](verification/mysql-backup-verification.txt) records checksum validation and successful isolated restores for the writer and both replicas. The `webapp` schema was absent on all three before backup, so Task 3 guestbook preservation is still unverified.

The missing schema was initialized from the course seed file before the Helm handoff. The writer's data file remained in place during uninstall, and both new reader Pods were seeded from a consistent writer dump and configured as read-only replicas. Both replication threads reported `ON` and both readers contained the two seed rows.

The [cluster preflight log](verification/cluster-preflight.txt) records the images on all three nodes, the deployed Argo CD release, and its passing HTTPS health check. Argo CD was scheduled away from `minikube-m02` after that node hit its memory limit. The MySQL worker and control-plane container limits were each raised from 2200 to 2584 MiB after memory pressure delayed Pod startup.

| Item | Location |
| --- | --- |
| Course instructions | [Official Session 5 README](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/blob/master/task-session-5/README.md) |
| GitOps repository | [Mohammed-Rashed/webapp-gitops](https://github.com/Mohammed-Rashed/webapp-gitops) |
| Helm chart | [charts/webapp-stack](charts/webapp-stack) |
| Initial dev values | [environments/dev/values.yaml](environments/dev/values.yaml) |
| Argo CD Application | [argocd/application.yaml](argocd/application.yaml) |
| Task 5 image source | [webapp](webapp) |
| Capture commands and PNGs | [screenshots](screenshots) |

The API checks process health on `/health` and queries both MySQL services on `/ready`. Its two replicas use a rolling update with one surge Pod, zero unavailable Pods, a 30-second termination grace period, and a five-second preStop hook. The PDB allows a voluntary eviction while at least one API Pod is healthy. Both MySQL deployments use startup and liveness pings and an authenticated readiness query.

## 1. Preflight on the Ubuntu VM

Run these commands with the Task 5 files available on Ubuntu. Inspect the live Helm release, check the Ingress controller and Calico, and verify the images on each Minikube node. If required, build `docker build -t webapp-api:task5 ./webapp` and run `minikube image load webapp-api:task5`. Rebuild the image if the existing image was built from the earlier Task 2 source.

```bash
minikube status
kubectl config use-context minikube
kubectl get nodes -o wide
kubectl -n kube-system get pods
kubectl -n ingress-nginx get deploy,pods,svc -o wide
helm list -n webapp-stack
kubectl -n webapp-stack get pods,pvc -o wide
kubectl get pv mysql-pv -o yaml
for node in minikube minikube-m02 minikube-m03; do
  minikube ssh -n "$node" -- "sudo crictl images | grep webapp"
done
helm lint charts/webapp-stack -n webapp-stack -f environments/dev/values.yaml
helm template webapp charts/webapp-stack -n webapp-stack -f environments/dev/values.yaml
helm lint charts/webapp-stack -n webapp-stack
helm template webapp charts/webapp-stack -n webapp-stack
```

Confirm the image list includes `webapp-api:task3`, `webapp-api:task5`, and `webapp-mysql:task3`. If Minikube cannot connect, check the actual Docker network using `docker network inspect minikube`, inspect the bridge with `ip -4 addr` and `ip -4 route`, and test `minikube ssh -n minikube-m02 -- true` before attempting recovery.

## 2. Preserve MySQL and hand off from Helm

The public GitOps repo contains `charts/`, `environments/`, and `argocd/` on `main`, with the initial dev values on `task3`. The chart references an external Secret so the existing database can keep its credentials. Confirm the live PV matches the chart's path, worker, reclaim policy, and PVC binding. Inspect `helm get manifest webapp -n webapp-stack` privately for resource ownership and uninstall hooks. Confirm the Helm release does not own the namespace, and that no hook deletes storage.

Run the following in Bash while the old release is healthy. Keep the backup directory outside both repositories. Quiesce guestbook writes for the migration window and verify the dump in an isolated MySQL instance before uninstalling. Keep the credentials out of terminal logs and disable shell tracing.

```bash
set -euo pipefail
umask 077
backup_dir="$(mktemp -d "$HOME/webapp-task5-backup.XXXXXXXX")"
kubectl -n webapp-stack get secret mysql-secret -o json > "$backup_dir/mysql-secret.json"
kubectl -n webapp-stack exec deploy/mysql-write -- sh -ec \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" exec mysqldump -uroot --single-transaction --no-tablespaces --set-gtid-purged=OFF --databases "$APP_DB_NAME"' \
  > "$backup_dir/webapp.sql"
test -s "$backup_dir/webapp.sql"
grep -q '^-- Dump completed' "$backup_dir/webapp.sql"
sha256sum "$backup_dir/webapp.sql" > "$backup_dir/webapp.sql.sha256"
sha256sum -c "$backup_dir/webapp.sql.sha256"
minikube ssh -n minikube-m02 -- 'sudo test -d /data/webapp-mysql/write && sudo du -sh /data/webapp-mysql/write'

jq '{apiVersion, kind, type, data, metadata: {name: "webapp-mysql-credentials", namespace: "webapp-stack"}}' \
  "$backup_dir/mysql-secret.json" | kubectl create -f -
kubectl -n webapp-stack get secret webapp-mysql-credentials -o json |
  jq -e --slurpfile original "$backup_dir/mysql-secret.json" '.data == $original[0].data'
```

Capture the old guestbook from the Ingress endpoint and compare it with the response after Argo CD takes over. Save any customer data privately. Before uninstall, confirm the live release's database name, replication user, replica counts, and volume settings match the new configuration. Coordinate the handoff window because uninstall temporarily stops the application.

```bash
helm uninstall webapp -n webapp-stack --wait --timeout 5m
kubectl get namespace webapp-stack
kubectl get all -n webapp-stack
minikube ssh -n minikube-m02 -- 'sudo test -d /data/webapp-mysql/write && sudo du -sh /data/webapp-mysql/write'
```

Confirm the old PV and PVC objects are gone before Argo CD creates them again against the same host path. If the directory is missing or the PV/PVC state differs, stop the handoff and investigate.

## 3. Bootstrap Argo CD

Pin the Helm chart to `10.20.9`, which installs Argo CD `3.6.6`. Argo CD 3.6 is tested with Kubernetes 1.37, the version reported by this Minikube cluster. Use the GitOps checkout for the Application manifest. [Tested Kubernetes versions](https://argo-cd.readthedocs.io/en/stable/operator-manual/tested-kubernetes-versions/) · [Chart release](https://github.com/argoproj/argo-helm/releases/tag/argo-cd-10.20.9)

```bash
kubectl version
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm show chart argo/argo-cd --version 10.20.9
helm upgrade --install argocd argo/argo-cd -n argocd --create-namespace \
  --version 10.20.9 \
  --set-json 'global.affinity.nodeAffinity.matchExpressions=[{"key":"kubernetes.io/hostname","operator":"NotIn","values":["minikube-m02"]}]' \
  --wait --timeout 10m
kubectl apply -f argocd/application.yaml
kubectl -n argocd get application webapp -w
```

Wait for `Synced` and `Healthy`. In a separate terminal run `kubectl -n ingress-nginx port-forward svc/ingress-nginx-controller 8080:80`. Verify Task 3 at `http://localhost:8080/api/info` and compare `/api/messages` with the pre-uninstall response.

## 4. Release, self-heal, and roll back

Start the request loop in [the evidence instructions](screenshots/README.md) before editing Git. Keep the monitor running through the rollout and check it records both versions and zero failures.

```bash
# In the webapp-gitops checkout on main
sed -i -e 's/tag: task3/tag: task5/' -e 's|readinessPath: /health|readinessPath: /ready|' environments/dev/values.yaml
helm lint charts/webapp-stack -f environments/dev/values.yaml
git add environments/dev/values.yaml
git commit -m "Release task5 in dev"
release_commit="$(git rev-parse HEAD)"
git push
kubectl -n argocd annotate application webapp argocd.argoproj.io/refresh=normal --overwrite
```

Wait for `Synced` and `Healthy` at the new Git SHA and verify `/api/info` returns `task5`. Start watching the Deployment before the scaling command so the output records both desired counts.

```bash
kubectl -n webapp-stack get deploy webapp-api -w
# In another terminal
kubectl -n webapp-stack scale deploy webapp-api --replicas=5
```

After Argo restores two replicas without intervention, run `git revert --no-edit "$release_commit"`, push, refresh the Application, and verify the rollback SHA and `task3` over HTTP. Record the rollback SHA with `rollback_commit="$(git rev-parse HEAD)"`. Run `git revert --no-edit "$rollback_commit"`, push, and refresh again. Verify the final SHA and `task5` over HTTP before the drain.

## 5. Drain and verify

Confirm `minikube-m03` is a Ready worker running a webapp Pod. Use an Ingress controller endpoint on a different node so the HTTP monitor stays connected. If the worker is ineligible, pause until the placement supports the test.

```bash
kubectl -n webapp-stack get pods -o wide
kubectl -n ingress-nginx get pods -o wide
kubectl -n webapp-stack get pdb webapp-api
# While the request loop is active in another terminal
(
  set -e
  trap 'kubectl uncordon minikube-m03' EXIT
  kubectl drain minikube-m03 --ignore-daemonsets --delete-emptydir-data --timeout=5m
  kubectl -n webapp-stack rollout status deploy/webapp-api --timeout=5m
  kubectl -n webapp-stack get pods -l app=webapp-api -o wide
)
kubectl get nodes
```

### Official verification checklist

Checks 1–3 passed on the initial GitOps release. The deployment watch below records the replica changes for check 11. The release and drain evidence is incomplete. Check 15 cannot establish preservation of the original Task 3 messages because the live databases lacked the `webapp` schema before backup.

| # | Run on the Ubuntu VM | Pass criterion |
|---|---|---|
| 1 | `kubectl get pods -n argocd` | Argo CD service Pods Running and Ready |
| 2 | `kubectl get application webapp -n argocd` | Synced and Healthy at final revision |
| 3 | `helm list -n webapp-stack` | No Helm release |
| 4 | `kubectl -n webapp-stack get deploy webapp-api -o jsonpath='{.spec.template.spec.containers[0].readinessProbe.httpGet.path} {.spec.template.spec.containers[0].livenessProbe.httpGet.path}'` | `/ready /health` |
| 5 | `kubectl describe deploy mysql-read -n webapp-stack` | Three exec probes |
| 6 | `kubectl -n webapp-stack get deploy webapp-api -o jsonpath='{.spec.strategy.rollingUpdate}'` | Surge 1, unavailable 0 |
| 7 | `kubectl -n webapp-stack get deploy webapp-api -o jsonpath='{.spec.template.spec.containers[0].lifecycle.preStop.exec.command}'` | `["sleep","5"]` |
| 8 | `kubectl exec -n webapp-stack deploy/webapp-api -- python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8000/ready').read())"` | `{"status":"ready"}` |
| 9 | `curl -fsS http://localhost:8080/api/info` | Version `task5` |
| 10 | Continuous request log during the release | `task3` and `task5` observed, zero failures |
| 11 | Deployment watch while scaling to five | Desired replicas reach 5, then Argo restores 2/2 |
| 12 | `git log --oneline` and HTTP during rollback | Release and revert commits, endpoint serves `task3` after revert |
| 13 | `kubectl get pdb webapp-api -n webapp-stack` | Min available 1, allowed disruptions 1 when both Pods are ready |
| 14 | Drain request log and `kubectl get nodes` after uncordon | Zero monitor failures, all nodes Ready and schedulable |
| 15 | `curl -fsS http://localhost:8080/api/messages` | Task 3 guestbook entries preserved |

## Screenshots

### 01. Argo CD port-forward

The terminal shows the Argo CD port-forward listening on port 8443. The Application details page showing `Synced` and `Healthy` is pending.

![Argo CD port-forward listening on port 8443](screenshots/01-argocd-synced-healthy.png)

### 02. Zero-downtime release

Screenshot pending. The required capture shows HTTP responses changing from `task3` to `task5` with zero failed requests.

### 03. Self-healing

The deployment watch shows the desired replica count changing from two to five and back to two, with two replicas ready.

![Deployment watch showing desired replicas change from 2 to 5 and return to 2](screenshots/03-self-healing.png)

### 04. Node drain

The terminal shows `minikube-m03` cordoned and evictions in progress. The captured evictions do not show a `webapp-stack/webapp-api` Pod. Drain completion, uncordon, and the HTTP failure count are pending.

![Terminal showing minikube-m03 cordoned and Pod evictions underway](screenshots/04-node-drain.png)
