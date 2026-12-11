# Verification evidence

Capture these files on the Ubuntu VM after the corresponding checks pass.

| File | Screen to capture |
| --- | --- |
| `01-argocd-synced-healthy.png` | Argo CD Application details for `webapp`, with both `Synced` and `Healthy` visible. Run `kubectl -n argocd port-forward svc/argocd-server 8443:443` and open [localhost:8443](https://localhost:8443). Keep the login screen and credentials outside the capture. |
| `02-zero-downtime-release.png` | The request log with the last `task3` and first `task5` responses, plus response and failure counts. |
| `03-self-healing.png` | The Deployment watch started before scaling, showing five desired replicas and the return to two ready replicas. |
| `04-node-drain.png` | The PDB before drain, drain and uncordon output, and the HTTP failure count from a monitor active throughout the drain. |

With the Ingress port-forward active, run this loop in Bash before the release. Stop it with Ctrl+C after the rollout stabilizes. For the drain, repeat the loop with `node-drain.log` in place of `zero-downtime-release.log`.

```bash
set -o pipefail
while true; do
  ts="$(date -Is)"
  if version="$(curl -fsS --max-time 2 http://127.0.0.1:8080/api/info |
    jq -er '.version | select(. == "task3" or . == "task5")')"; then
    printf '%s version=%s\n' "$ts" "$version"
  else
    printf '%s FAILED\n' "$ts"
  fi
  sleep 0.5
done 2>&1 | tee zero-downtime-release.log
```

For the release screenshot, display the transition and totals with:

```bash
grep 'version=task3$' zero-downtime-release.log | tail -5
grep 'version=task5$' zero-downtime-release.log | head -5
grep -c 'version=' zero-downtime-release.log
grep -c 'FAILED' zero-downtime-release.log
```

If screen capture is unavailable, save the real outputs, including the request logs and the Deployment watch output, here as timestamped text logs. Review any capture for credentials and guestbook data before publishing it.
