# bhriguone-odoo

Odoo 18.0 deployment on Kubernetes (EKS, eu-north-1) backed by Aurora PostgreSQL.

---

## Directory structure

```
deploy/dev/
  secret.yaml       # DB credentials (base64-encoded)
  configmap.yaml    # odoo.conf mounted into the container
  pvc.yaml          # EBS gp3 PersistentVolumeClaim for filestore + sessions
  deployment.yaml   # Odoo Deployment
  service.yaml      # ClusterIP service
  ingress.yaml      # ALB ingress
  job-init.yaml     # One-time init Job: installs required modules on first deploy
```

---

## First-time setup (new environment)

Run these steps **in order**. Skipping the init Job is the most common source of issues.

### 1. Create the Secret

Edit `deploy/dev/secret.yaml` and fill in base64-encoded values for:
- `DB_HOST` — Aurora cluster endpoint
- `DB_PORT` — usually `5432`
- `DB_USER` — DB username
- `DB_PASSWORD` — DB password
- `DB_NAME` — database name (e.g. `odoo_dev_db`)

```bash
kubectl apply -f deploy/dev/secret.yaml
```

### 2. Create the ConfigMap

```bash
kubectl apply -f deploy/dev/configmap.yaml
```

### 3. Create the PersistentVolumeClaim

The PVC uses `ebs-gp3` (EBS CSI driver). It will remain `Pending` until a pod is scheduled — this is expected (`WaitForFirstConsumer` binding mode).

```bash
kubectl apply -f deploy/dev/pvc.yaml
```

### 4. Run the init Job (module installation)

This installs all required Odoo modules into the database before the main server starts. It is **idempotent** — safe to re-run.

```bash
kubectl apply -f deploy/dev/job-init.yaml
kubectl -n dev wait --for=condition=complete job/odoo-init --timeout=300s
kubectl -n dev logs -l job-name=odoo-init --tail=20
```

The job auto-deletes after 10 minutes (`ttlSecondsAfterFinished: 600`).

**Modules installed by this job:**
- `stock_sms` — adds `stock_move_sms_validation` field to Settings; without this the Settings tab crashes with an OWL error.

> To add more modules in future, extend the `-i` flag: `-i stock_sms,my_module`.

### 5. Deploy Odoo

```bash
kubectl apply -f deploy/dev/deployment.yaml
kubectl apply -f deploy/dev/service.yaml
kubectl apply -f deploy/dev/ingress.yaml
```

Verify the pod is running:

```bash
kubectl -n dev get pods -l app.kubernetes.io/name=odoo
kubectl -n dev logs -f <pod-name>
```

---

## Key design decisions

| What | Why |
|------|-----|
| PVC mounted at `/var/lib/odoo/.local/share/Odoo` | Covers both `filestore/` and `sessions/` subdirs. Mounting at `filestore/` only causes the parent dir to be root-owned, breaking session creation. |
| `securityContext.fsGroup: 101` | EBS volumes mount as root by default. `fsGroup: 101` makes Kubernetes chown the volume to the `odoo` group so the process can write files. Do not add `runAsUser` — this breaks HOME resolution in the official Odoo image. |
| DB credentials via env vars `HOST/PORT/USER/PASSWORD/DATABASE` | The official `odoo:18.0` Docker image reads these specific env var names in its entrypoint to configure the DB connection. |
| Init Job instead of init container | Module installs are slow and only needed once. A Job avoids repeating this work on every pod restart. |

---

## Troubleshooting

### Pod crash-loops with `PermissionError: /.local` or `/var/lib/odoo/.local/share/Odoo/sessions`

The PVC mount path or `securityContext` is wrong. Ensure:
- `mountPath` is `/var/lib/odoo/.local/share/Odoo` (not `.../filestore`)
- `securityContext.fsGroup: 101` is set on the pod spec
- `runAsUser` is **not** set (it breaks HOME)

### `FileNotFoundError` on web assets (500 on CSS/JS)

Stale `ir.attachment` records in the DB point to filestore files that no longer exist. Clear them:

```bash
kubectl -n dev exec -it <pod> -- bash -c \
  'PGPASSWORD=$PASSWORD psql -h $HOST -p $PORT -U $USER -d $DATABASE \
   -c "DELETE FROM ir_attachment WHERE store_fname IS NOT NULL AND \
       (url LIKE '"'"'/web/assets/%'"'"' OR url LIKE '"'"'/bus/%'"'"' \
        OR name LIKE '"'"'%.min.js'"'"' OR name LIKE '"'"'%.min.css'"'"');"'
```

Then hard-refresh the browser (`Ctrl+Shift+R`). Odoo regenerates assets on next request.

### Settings tab crashes: `"res.config.settings"."stock_move_sms_validation" field is undefined`

The `stock_sms` module is not installed. Re-run the init Job:

```bash
kubectl delete job odoo-init -n dev 2>/dev/null; kubectl apply -f deploy/dev/job-init.yaml
kubectl -n dev wait --for=condition=complete job/odoo-init --timeout=300s
```

### `odoo shell` or `odoo -u` fails with socket error

Running `odoo` commands via `kubectl exec` bypasses the Docker entrypoint, so DB env vars are not automatically used. Always wrap with `bash -c` and pass them explicitly:

```bash
kubectl -n dev exec -it <pod> -- bash -c \
  'odoo shell -d $DATABASE -c /etc/odoo/odoo.conf \
   --db_host=$HOST --db_port=$PORT --db_user=$USER --db_password=$PASSWORD'
```

### Module is `uninstalled` state

Use `-i` (install) not `-u` (update). `-u` only works on already-installed modules:

```bash
kubectl -n dev exec -it <pod> -- bash -c \
  'odoo -d $DATABASE -i <module_name> --stop-after-init \
   -c /etc/odoo/odoo.conf \
   --db_host=$HOST --db_port=$PORT --db_user=$USER --db_password=$PASSWORD'
```
