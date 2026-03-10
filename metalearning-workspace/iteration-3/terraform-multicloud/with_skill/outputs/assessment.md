# Metalearning Assessment: Multi-Cloud Terraform Deployment (AWS + GCP)

## Phase 1: Task Classification

| Dimension | Value |
|-----------|-------|
| **Task type** | Infrastructure-as-code authoring (multi-cloud) |
| **Domains** | Terraform HCL, AWS (ECS/ALB/Route53), GCP (Cloud Run/Cloud Load Balancing), DNS failover patterns |
| **Domain structure** | Wicked -- cloud APIs change frequently, provider versions matter, subtle config interactions across clouds |
| **Stakes** | High -- misconfigured failover = false sense of redundancy; cost exposure from orphaned resources |

## Phase 2: Knowledge Inventory

| Domain | Rating | Basis |
|--------|--------|-------|
| Terraform core (providers, modules, state) | Proficient+ | Can generate, explain, and predict plan output reliably |
| AWS ECS (Fargate) + ALB | Proficient | Solid on task definitions, target groups, listener rules, health checks |
| AWS Route 53 (health checks, failover routing) | Competent | Know the failover record set pattern; fuzzy on health check → endpoint wiring details |
| GCP Cloud Run | Competent | Know service/IAM/domain mapping basics; less certain on NEG-based load balancing path |
| GCP External HTTP(S) Load Balancer | **Advanced Beginner** | Know it exists, know it uses backend services + URL maps, but have not memorized the full resource graph (forwarding rule -> target proxy -> url map -> backend service -> serverless NEG) |
| Cross-cloud DNS failover architecture | Competent | Understand the pattern conceptually; less practiced on the exact Route 53 health-check-to-GCP-IP wiring |

## Phase 3: Dunning-Kruger Defense Checks

| # | Check | Flag? | Notes |
|---|-------|-------|-------|
| 1 | **Version Check** | YES | Must verify `hashicorp/google` provider version -- GCP LB resources changed significantly (~v4.x+). Also check `hashicorp/aws` provider for any ECS service connect changes. |
| 2 | **Similar-But-Different** | YES | GCP load balancing is NOT like AWS ALB. The resource graph is deeper (5+ resources vs 2-3). Risk of under-specifying GCP side by pattern-matching from AWS. |
| 3 | **Convention Check** | YES | No codebase provided -- need to ask about existing Terraform module structure, backend config, naming conventions, and variable patterns. |
| 4 | **Recency Check** | YES | Cloud Run v2 API (`google_cloud_run_v2_service`) is now GA and differs from v1. GCP also introduced `google_compute_region_network_endpoint_group` for serverless NEGs -- need to confirm current resource names. |
| 5 | **Composition Check** | YES | Route 53 failover pointing to a GCP IP is an uncommon composition. GCP external LB gives you a global anycast IP, but confirming Route 53 can health-check a GCP endpoint requires verification. |

**5/5 flags raised.** This is expected for a multi-cloud task touching actively-evolving services.

## Phase 4: Investigation Plan

**Must-know (before writing any HCL):**
1. Exact Terraform resource graph for GCP external HTTPS LB -> Cloud Run (serverless NEG path) -- this is my weakest area and the most error-prone
2. Current `google` provider resource names for Cloud Run v2 vs v1
3. Route 53 health check configuration for an external (non-AWS) HTTPS endpoint

**Should-know:**
4. Whether the user wants Fargate vs EC2 launch type for ECS
5. SSL/TLS certificate strategy (ACM for AWS, Google-managed cert for GCP, or bring-your-own)
6. State backend and workspace structure preferences

**Ask the user:**
- Existing Terraform codebase / module conventions to follow?
- Domain name and DNS zone already in Route 53?
- Container image registry location (ECR, Artifact Registry, or shared)?
- Desired failover strategy: active-passive or active-active with weighted routing?
- Environment (dev/staging/prod) -- affects whether we need workspaces or separate state files?

## Phase 5: Verdict

### YELLOW LIGHT

I can produce a correct, functional scaffold for the AWS side (ECS + ALB + Route 53 failover records) with high confidence. The GCP load balancer resource chain is my primary risk area -- I know the architecture but may mis-specify the exact resource arguments or omit a required resource in the chain. Route 53 health-checking a GCP IP is a valid but less-common pattern I should verify.

**Action plan:** I will proceed now, structuring the Terraform into clear modules (`aws/`, `gcp/`, `dns/`). I will flag the GCP LB section with inline comments noting which resource linkages need verification against current provider docs. I will ask the clarifying questions above in parallel so we can refine as we go.

Transitioning to implementation.
