## Plan: Odoo K8s Baseline Manifests

Create a minimal Kubernetes deployment baseline for Odoo in the dev environment by adding four manifests only: Deployment, Service, Ingress, and DB Secret. Reuse workspace conventions from existing backend services (labels, ALB ingress annotations, namespace, naming) while keeping Odoo-specific values explicit and DB secret scope intentionally limited to DB credentials only.

**Steps**
1. Phase 1 - Scaffold manifest structure (foundation)
2. Create deploy/dev as the environment folder in bhriguone-odoo. This is the canonical pattern used in sibling services and will hold all Kubernetes assets for dev.
3. Define manifest naming and metadata conventions for all resources: resource base name `odoo`, namespace `dev`, labels `app.kubernetes.io/name=odoo`, `app.kubernetes.io/part-of=odoo`, `app.kubernetes.io/component=backend`. This blocks all later steps because selectors/refs must match.
4. Phase 2 - Author runtime resources (depends on Phase 1)
5. Add Deployment manifest for `odoo` with one container, envFrom secretRef pointing to `odoo-env`, port mapping for app HTTP traffic, and image pattern aligned to ECR dev naming (`.../bhriguone-odoo-dev:<tag>`). Include conservative CPU/memory requests/limits patterned after existing services, but tuned for Odoo startup overhead.
6. Add Service manifest for `odoo` as ClusterIP exposing port 80 and targeting container HTTP named port; selector must match deployment label `app.kubernetes.io/name=odoo`.
7. Add Secret manifest `odoo-env` as Opaque with DB-only keys (no non-DB settings): DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD. Keep values as explicit placeholders or environment-ready literals per repo secret practice.
8. Add Ingress manifest for `odoo` with ingressClassName `alb`, shared ALB annotations used across dev services, and host rule `odoo-dev.bhriguone.com` routing `/` to service `odoo:80`.
9. Phase 3 - Consistency and docs touch-up (parallel with manifest authoring where possible)
10. Update bhriguone-odoo README with a short deploy section describing manifest purpose, apply order (`secret -> deployment -> service -> ingress`), and where to replace image/tag and DB secret values.
11. Run manifest sanity checks (YAML validity and Kubernetes schema-level lint if available in workspace tooling). Ensure all inter-resource references are internally consistent.

**Relevant files**
- /home/deepak/github-projects/bhriguone-odoo/README.md - add usage notes for deploy/dev manifests and required value substitutions.
- /home/deepak/github-projects/bhriguone-material-master-backend/deploy/dev/deployment.yaml - reuse deployment metadata, selector, envFrom, and resource-limit pattern as template.
- /home/deepak/github-projects/bhriguone-lot-master-backend/deploy/dev/service.yaml - reuse service type/selector/port pattern.
- /home/deepak/github-projects/bhriguone-material-master-backend/deploy/dev/ingress.yaml - reuse ALB annotations and host/path/backend structure.
- /home/deepak/github-projects/bhriguone-material-master-backend/deploy/dev/secret.yaml - reuse secret metadata + stringData format, constrained to DB-only keys for Odoo.
- New files to create under /home/deepak/github-projects/bhriguone-odoo/deploy/dev: deployment.yaml, service.yaml, ingress.yaml, secret.yaml.

**Verification**
1. Validate YAML syntax for all 4 new manifests (yamllint or equivalent available command).
2. Validate Kubernetes schema compatibility (kubeconform/kubeval if available) for Deployment, Service, Ingress, and Secret.
3. Static consistency check: Deployment secretRef equals `odoo-env`; Service selector equals Deployment pod labels; Ingress backend service name/port equals Service metadata/port.
4. Dry-run apply against target context if accessible: `kubectl apply --dry-run=client -f deploy/dev`.
5. Optional environment check: render `kubectl diff -f deploy/dev` in dev cluster before real apply.

**Decisions**
- Included scope: dev environment only, exactly four manifests (Deployment, Service, Ingress, Secret).
- Included naming: app/resource base name `odoo`.
- Included ingress host: `odoo-dev.bhriguone.com`.
- Included image convention: ECR repo name with dev suffix and explicit tag placeholder.
- Included secret scope: DB credentials only.
- Excluded intentionally: HPA, ConfigMap, PVC/storage definitions, NetworkPolicy, cert-manager resources, non-dev environments.

**Further Considerations**
1. Odoo persistence strategy is out of current scope; if stateful storage is needed, add PVC/volume mounts in a follow-up plan.
2. If ALB group/certificate/subnet annotations differ for this service, centralize them in environment docs to avoid per-service drift.
3. If DB key names must match existing Odoo container expectations (for example HOST vs URL style), confirm final env var contract before implementation.