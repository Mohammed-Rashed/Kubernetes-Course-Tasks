# Session 5 screenshots

Run the Bash commands from the shared `Task-5` directory on Ubuntu:

```bash
cd /mnt/hgfs/kubernates/Kubernetes-Course-Tasks/Task-5
```

Save the four PNGs in this directory. Command logs are kept in [verification](../verification).

## 01-argocd-synced-healthy.png

```bash
bash capture.sh ui
```

Open [Argo CD on localhost](https://localhost:8443) in the Ubuntu browser, log in as `admin`, and open `webapp`. Capture the page with `Synced` and `Healthy`. To display the initial password, use a separate terminal and close it before taking the screenshot:

```bash
kubectl --context=minikube -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
echo
```

## 02-zero-downtime-release.png

Start the HTTP monitor on Ubuntu:

```bash
bash capture.sh release
```

When it prints `Monitoring started`, run this in Windows PowerShell from the `Task-5` directory using the GitHub credentials already configured there:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\publish-release.ps1 release
```

The release also gives the API a scheduling preference for `minikube-m03`, so the later drain can exercise a worker. The preference permits replacement Pods on the other nodes during the drain.

Capture the Ubuntu terminal when it shows both versions and `Failed requests: 0`.

## 03-self-healing.png

After the task5 release, run on Ubuntu:

```bash
bash capture.sh self-heal
```

Capture the manual scale to five and the automatic return to two ready replicas.

## Rollback and re-release

Run from Windows PowerShell:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\publish-release.ps1 rollback
```

Wait for `Synced` and `Healthy` and check that `/api/info` reports `task3` via the ingress port-forward. Re-release only after checking the rollback:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\publish-release.ps1 re-release
```

Once `/api/info` reports `task5` and Argo CD is healthy again, run the drain check.

## 04-node-drain.png

```bash
bash capture.sh drain
```

The command requires a Ready API Pod on `minikube-m03` and an Ingress controller on another node. It checks the PDB, drains `minikube-m03` while monitoring HTTP, and uncordons it. Capture the PDB, drain results, Ready nodes, and `Failed requests: 0`.
