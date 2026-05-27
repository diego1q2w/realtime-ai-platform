# ADR-0002: AWS as the target cloud

**Status:** Accepted
**Date:** 2026-05-27

## Context

The project will eventually deploy to a managed cloud. Phase 4 introduces Kubernetes (EKS or GKE), Helm, ArgoCD, and load testing. The choice of cloud is largely orthogonal to the application code but locks in the IaC stack and the deployment story.

Three viable choices:

1. **AWS** — deepest existing operational depth (Lambda, SQS, EKS, DynamoDB, ElastiCache, RDS across prior production work).
2. **GCP** — competitive for AI/ML workloads (Vertex AI, TPUs); lower personal operational familiarity.
3. **Multi-cloud** — defer the choice, use Kubernetes primitives and avoid managed services until forced.

## Decision

AWS. EKS for Kubernetes, ECR for container registry, ALB for ingress. Managed services used sparingly to keep the Kubernetes story portable.

## Rationale

- **Existing depth.** Years of production work across AWS Lambda, SQS, DynamoDB, EKS, ElastiCache, and RDS. No learning tax slowing Phase 4.
- **IaC familiarity.** Terraform + ArgoCD patterns match prior production deployments; the same recipes apply.
- **Cost predictability.** AWS pricing surfaces are well-understood; surprise bills are less likely than on a cloud with less operational practice.
- **Generic K8s primitives.** Anything that runs on EKS runs on GKE or self-hosted with minor IaC changes. The lock-in surface is small if a future need argues for moving.

## Consequences

**Positive:**
- Phase 4 deployment moves quickly because the operator (me) is already fluent in the platform.
- Terraform modules can be lifted from prior projects.
- The deployment story is the least-risky part of the plan.

**Negative:**
- Loses the GCP Vertex AI angle if a future iteration needs first-party GPU inference.
- Doesn't broaden cloud breadth on the resume — GCP/Bedrock exposure remains a separate study item.

**Mitigations:**
- Keep Kubernetes primitives generic. Don't bake AWS-only assumptions into application code.
- Postgres and Redis as self-hosted in EKS first; switch to RDS / ElastiCache only if operationally necessary.
- Treat cloud-platform breadth as a separate learning track, not a re-architecture.

## When to revisit

- If a future iteration requires first-party fine-tuning on TPUs → reconsider GCP.
- If self-hosting becomes a customer requirement → re-evaluate per-customer-region (some EU customers prefer Hetzner/Scaleway, not US clouds).
- If AWS pricing surprises the project budget → re-evaluate.
