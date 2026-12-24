# Azure vs AWS

ReportMate has two published Terraform modules. This page compares what each
actually deploys, based on the code in both repositories, so you can pick one
knowingly.

**Short answer: the Azure module is the more complete and more actively
maintained path.** The AWS module is a clean, readable, feature-comparable
re-implementation, but it is newer, has far less history behind it, and leaves
several things to you that the Azure module automates.

## Service mapping

| Concern | Azure module | AWS module |
|---|---|---|
| Compute | Container Apps (2 apps) in a Container Apps Environment, plus an optional Function App (`enable_functions`) for scheduled alert functions | ECS Fargate (2 services) in an ECS cluster |
| Database | PostgreSQL Flexible Server, plus a database, a server configuration, and firewall rules | RDS PostgreSQL 16 in private subnets |
| Registry | Azure Container Registry | ECR (2 repos, plus maintenance and demo-loop) |
| Ingress / edge | Front Door profile, endpoint, origin group, origin, route, rule set, custom domain | Application Load Balancer (optionally restricted to an external CDN), or ECS Express Mode |
| Secrets | Key Vault with ~30 secrets and RBAC role assignments | Secrets Manager with 8 secrets by default |
| Identity | User-assigned managed identity; 14 role assignment blocks | Three IAM roles (four in express mode) |
| Auth | Entra ID app registrations, service principals, app role assignments, delegated permission grants, pre-authorized apps | Cognito user pool, hosted UI, app client, two groups; or Entra ID through an app registration you create |
| Real-time | none | API Gateway v2 WebSocket API |
| Queue / storage | Storage accounts, blob containers, a queue, a table | S3 bucket, SQS queue + DLQ |
| Monitoring | Log Analytics workspace + Application Insights | CloudWatch log groups + SNS |
| Scheduled maintenance | Container App Job, with the cleanup script and Dockerfile in-repo | Fargate task on EventBridge Scheduler, image not in-repo |
| Cost guardrails | none in the module | AWS Budget, NAT egress alarm, VPC Flow Logs |

## What the Azure module has that the AWS one does not

- **Schema files.** Schema migrations: the Azure repo carries SQL files under
  `schemas/`; on AWS the API container applies its own Alembic migrations at
  startup.
- **Edge and custom domain.** Front Door with a custom domain is fully
  declared. On AWS, `enable_custom_domain` and `domain_name` are declared but
  wired to nothing — there is no CloudFront, ACM, or Route 53 resource in the
  repo. You bring your own certificate ARN and DNS.
- **Full identity automation.** The Azure module creates the app
  registrations, service principals, credentials, and role assignments that
  make SSO work end to end. On AWS you create the Entra ID app registration
  yourself and pass it in; the default Cognito pool is not connected to the
  dashboard (see [[Getting-Started]]).
- **The maintenance container itself.** Azure ships `db-cleanup.py`,
  a `Dockerfile`, and `requirements.txt` next to the Terraform. AWS creates an
  ECR repository and a task definition pointing at `:latest` in it, and leaves
  the image to you.
- **Bundled documentation and operational scripts** — a `wiki/` directory,
  deployment guides, database management scripts, and pipeline definitions.
- **Maturity.** The Azure repo has a much longer history of merged pull
  requests than the AWS one.

By raw size: Azure is roughly 5,450 lines of Terraform with about 300 variable
declarations across root and submodules; AWS is roughly 4,450 lines with about
220.

## What the AWS module does better

- **It is far easier to read.** Eleven small submodules, one clear wiring file,
  no `null_resource` shell-outs, no `time_sleep` workarounds. The Azure module
  uses three `null_resource` blocks and a `time_sleep`; the AWS module uses
  neither.
- **Cost visibility is built in.** Flow logs, a per-NAT egress alarm, and a
  daily budget are declared in the module. The Azure module has no equivalent.
- **Explicit HA and egress trade-offs.** `db_multi_az`, `enable_multi_az_nat`,
  and `enable_vpc_endpoints` are first-class switches with the cost consequence
  stated in the variable description.
- **Tighter least privilege in places.** The ECS execution role's secret access
  is scoped to exactly the secret ARNs the deployment creates or is given (eight
  by default).

## Rough parity

Both deploy the same application: a FastAPI backend and a Next.js frontend
against PostgreSQL, with a secret store, a container registry, an ingest
queue, and daily database maintenance. Only the AWS module adds a WebSocket
API. Both require you to
build and push the container images separately. Both default their database to
a small instance and expect you to size up.

## Picking one

Choose Azure if you want the shortest path to a working, SSO-integrated
deployment with the Entra ID app registrations created for you.

Choose AWS if you are already an AWS shop, want infrastructure you can read in
an afternoon, or care about the cost instrumentation. Budget time for the gaps:
TLS and DNS in front of the ALB (or use Express Mode), the Entra ID app
registration for dashboard sign-in, and the maintenance container image.
