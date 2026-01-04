
# Detailed Documentation & References

This section provides **deeper explanations** of how each component works internally and links to **official documentation** for reference and validation.

---

## 1. Local Development & Testing (Detailed)

### Clone Repository

```bash
git clone git@github.com:YOUR_GITHUB_USERNAME/prediction-api.git
cd prediction-api
```

### Run Locally Using Docker

```bash
docker-compose up --build
```

Verify:

```bash
curl http://localhost:5000/health
curl http://localhost:5000/predict
```

Why Docker locally?

* Same runtime as production
* Eliminates “works on my machine” issues

**Reference**

* Docker Compose: [https://docs.docker.com/compose/](https://docs.docker.com/compose/)

---

## 2. CI Pipeline – GitHub Actions (Deep Dive)

### What Happens on Every Push

1. GitHub Actions workflow triggers
2. Docker image is built
3. Image is tagged as `v<run_number>`
4. Image pushed to Amazon ECR
5. `eks-deployment/deployment.yaml` updated with new tag
6. Git commit pushed back to repo

### Why No `latest` Tag?

* Prevents accidental rollouts
* Enables deterministic rollbacks
* Git history = deployment history

**Reference**

* GitHub Actions: [https://docs.github.com/en/actions](https://docs.github.com/en/actions)
* Docker tagging best practices: [https://docs.docker.com/build/building/tagging/](https://docs.docker.com/build/building/tagging/)

---

## 3. Terraform – Infrastructure Details

### Folder Mapping

```
terraform/
├── main.tf            → VPC, EKS, Node Groups
├── variables.tf       → Input variables
├── terraform.tfvars   → Environment-specific values
└── alb-controller-policy.json → IAM permissions
```

### Key Design Decisions

* **Private subnets** for worker nodes
* **IRSA (OIDC)** for Kubernetes → AWS access
* **Managed node groups** for easier upgrades

**Reference**

* Terraform AWS Provider: [https://registry.terraform.io/providers/hashicorp/aws/latest/docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
* EKS Best Practices: [https://docs.aws.amazon.com/eks/latest/best-practices/](https://docs.aws.amazon.com/eks/latest/best-practices/)

---

## 4. Kubernetes Manifests (eks-deployment)

### Deployment Lifecycle

```
deployment.yaml
 ├── Image: ECR:vX
 ├── Readiness & Liveness probes
 ├── Resource limits
 └── RollingUpdate strategy
```

### Why Separate YAMLs?

* Clear separation of concerns
* Easier GitOps diffs
* Safer rollbacks

**Reference**

* Kubernetes Deployments: [https://kubernetes.io/docs/concepts/workloads/controllers/deployment/](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* HPA: [https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)

---

## 5. Argo CD – GitOps Internals

### Files Explained

```
ArgoCD/
├── argocd-repo-prediction-api.yaml
│   └── SSH access to GitHub repo
│
└── prediction-api-application.yaml
    └── Defines WHAT to deploy and WHERE
```

### Why SSH Repo Access?

* More secure than HTTPS tokens
* Works well for private repositories
* No token rotation issues

### Sync Behavior

* Auto-sync enabled
* Prune unused resources
* Self-healing enabled

**Reference**

* Argo CD Docs: [https://argo-cd.readthedocs.io/](https://argo-cd.readthedocs.io/)
* GitOps principles: [https://opengitops.dev/](https://opengitops.dev/)

---

## 6. Istio – Minimal Metrics Setup

### Why Istio Minimal Profile?

* Metrics only (no heavy logging)
* Low CPU & memory overhead
* Zero app code changes

### Namespace Labeling

```yaml
istio-injection: enabled
```

Only `prediction-api` namespace has sidecars.

### Metrics Collected

* Request count
* Error rate (4xx / 5xx)
* Latency (P95)

**Reference**

* Istio Metrics: [https://istio.io/latest/docs/tasks/observability/metrics/](https://istio.io/latest/docs/tasks/observability/metrics/)
* Istio Installation: [https://istio.io/latest/docs/setup/](https://istio.io/latest/docs/setup/)

---

## 7. Monitoring & Alerts (How It Actually Works)

### Metrics Flow

```
Istio sidecar
   ↓
Prometheus
   ↓
Grafana dashboard
```

### Alerts Logic

1. **High CPU / Memory**

   * Based on node & pod metrics
2. **Health Failures**

   * Triggered by 5xx error rates

Only **two alerts**, intentionally minimal.

**Reference**

* Prometheus: [https://prometheus.io/docs/](https://prometheus.io/docs/)
* Grafana: [https://grafana.com/docs/](https://grafana.com/docs/)
* AWS CloudWatch: [https://docs.aws.amazon.com/cloudwatch/](https://docs.aws.amazon.com/cloudwatch/)

---

## 8. Rollback Strategy

### How Rollback Happens

1. Revert Git commit
2. Argo CD detects change
3. Kubernetes rolls back automatically

No manual intervention required.

---

## 9. Why This README Is Interview-Ready

* Clear folder-to-runtime mapping
* Explains **why**, not just **what**
* Uses industry best practices
* Backed by official documentation
* Demonstrates real-world GitOps flow

---

## 10. Official References (Quick List)

* Kubernetes: [https://kubernetes.io/docs/](https://kubernetes.io/docs/)
* AWS EKS: [https://docs.aws.amazon.com/eks/](https://docs.aws.amazon.com/eks/)
* Terraform: [https://developer.hashicorp.com/terraform/docs](https://developer.hashicorp.com/terraform/docs)
* Argo CD: [https://argo-cd.readthedocs.io/](https://argo-cd.readthedocs.io/)
* Istio: [https://istio.io/latest/docs/](https://istio.io/latest/docs/)
* GitHub Actions: [https://docs.github.com/en/actions](https://docs.github.com/en/actions)

---


## 11. Detailed Documentation & Resources for This Setup


https://docs.google.com/document/d/1hAF53l6Xp96cHe9MDVYmrr-uk70DHghNbY_7t5E30HY/edit?usp=sharing