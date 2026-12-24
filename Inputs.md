# Inputs

Every input variable on the root module, from `variables.tf`. Submodule
variables are on [[Submodules]] — the root module supplies all of them.

## General

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `region` | string | `ca-central-1` | no | AWS region. Also passed to the containers, maintenance, and demo-loop modules for `awslogs-region`. |
| `environment` | string | `prod` | no | Deployment environment. Second half of every resource name prefix and the `Environment` default tag. |
| `project_name` | string | `reportmate` | no | First half of every resource name prefix. |

## Ingress

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `ingress_mode` | string | `alb` | no | `alb`: the module's own ALB, ECS services and target groups. `express`: ECS Express Mode services, each with an AWS-managed HTTPS URL; tasks always run in the public subnets with public IPs. |
| `ssl_policy` | string | `ELBSecurityPolicy-TLS13-1-2-PQ-2025-09` | no | Security policy for the ALB HTTPS listener. Not used in express mode. |
| `cdn_origin_restriction` | object (sensitive) | `null` | no | `prefix_list_id`, `header_name`, `header_value`. The ALB then allows only HTTPS from the prefix list and returns 403 without the header. `alb` mode only. |

Express Mode limits: each API and frontend URL is public and separate (no path
routing), no origin restriction or container health check, and the container
ports are open to the public subnets' CIDRs. The frontend cannot reference its
own URL, so after the first apply set `public_url` to the `frontend_service_url`
output and apply again.

`cdn_origin_restriction` also blocks everything else that calls the ALB
directly, including the demo loop's default target and the WebSocket API's
negotiate call.

## Networking

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `vpc_cidr` | string | `10.0.0.0/16` | no | CIDR for the VPC. Subnets are carved with `cidrsubnet(cidr, 8, n)`. |
| `domain_name` | string | `reportmate.app` | no | Declared but **not referenced by any resource** in the module. |
| `enable_custom_domain` | bool | `false` | no | Declared but **not referenced by any resource**. There is no CloudFront, ACM, or Route 53 resource in this repo. |
| `enable_vpc_flow_logs` | bool | `true` | no | Send VPC Flow Logs to a private S3 bucket with a 30-day expiry. |
| `enable_vpc_endpoints` | bool | `false` | no | Create interface endpoints for `ecr.api`, `ecr.dkr`, `logs`, and `secretsmanager`. Billed per endpoint per AZ. The S3 gateway endpoint is controlled by `enable_s3_gateway_endpoint`. |
| `enable_multi_az_nat` | bool | `false` | no | One NAT gateway per AZ instead of one shared. Doubles NAT hourly cost; removes the single-AZ egress dependency and cross-AZ NAT transfer. |
| `enable_nat_gateway` | bool | `true` | no | Create NAT gateway(s) in the module's own VPC. `false` requires `tasks_in_public_subnets = true`. |
| `tasks_in_public_subnets` | bool | `false` | no | Run the API, frontend, maintenance and demo-loop tasks in the public subnets with public IPs. RDS stays private. |
| `enable_s3_gateway_endpoint` | bool | `true` | no | Create the free S3 gateway endpoint on the private route tables the module owns. |
| `existing_vpc_id` | string | `null` | no | Deploy into an existing VPC. No VPC, internet gateway or NAT is created. |
| `existing_private_subnet_ids` | list(string) | `[]` | no | Existing private subnets (at least two AZs). Give these or `private_subnet_cidrs`, not both. |
| `existing_public_subnet_ids` | list(string) | `[]` | no | Existing public subnets (at least two AZs). Give these or `public_subnet_cidrs`, not both. |
| `private_subnet_cidrs` | map(string) | `{}` | no | AZ to CIDR for private subnets the module creates in an existing VPC. |
| `public_subnet_cidrs` | map(string) | `{}` | no | AZ to CIDR for public subnets the module creates in an existing VPC. |
| `existing_nat_gateway_id` | string | `null` | no | NAT gateway the created private route table uses. Required with `private_subnet_cidrs`. |

## Database

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `db_username` | string | `reportmate` | no | RDS master username. |
| `db_password` | string (sensitive) | — | **yes** | RDS master password. Also stored in Secrets Manager and embedded in the connection-string secret. |
| `db_instance_class` | string | `db.t3.micro` | no | RDS instance class. |
| `db_allocated_storage` | number | `32` | no | Allocated storage in GB. |
| `db_multi_az` | bool | `false` | no | Synchronous standby in a second AZ. Roughly doubles instance and storage cost. |
| `db_storage_type` | string | `gp3` | no | `gp3`, `gp2`, `io1` or `io2`. |
| `db_max_allocated_storage` | number | `null` | no | Upper limit in GB for storage autoscaling. Null leaves it off. |
| `db_backup_retention_days` | number | `7` | no | Days of automated backups, 0-35. |

The database name itself is not a root variable; the `database` submodule
defaults it to `reportmate`.

## Containers

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `api_image_tag` | string | `latest` | no | Tag appended to the API ECR repository URL in the task definition. |
| `frontend_image_tag` | string | `latest` | no | Tag appended to the frontend ECR repository URL. |
| `api_cpu` | number | `256` | no | Fargate CPU units for the API task. 1024 = 1 vCPU. |
| `api_memory` | number | `512` | no | Fargate memory in MiB for the API task. |
| `frontend_cpu` | number | `256` | no | Fargate CPU units for the frontend task. |
| `frontend_memory` | number | `512` | no | Fargate memory in MiB for the frontend task. |
| `api_min_count` | number | `1` | no | Minimum and initial API task count. |
| `api_max_count` | number | `5` | no | Maximum API task count for CPU autoscaling. |
| `frontend_min_count` | number | `1` | no | Minimum and initial frontend task count. |
| `frontend_max_count` | number | `5` | no | Maximum frontend task count for CPU autoscaling. |
| `cpu_architecture` | string | `X86_64` | no | `X86_64` or `ARM64` for the API and frontend tasks. `ARM64` needs arm64 images in ECR; the published GHCR API image is `linux/amd64` only. |
| `api_extra_environment` | map(string) | `{}` | no | Extra API environment variables. A name here replaces the module's value. |
| `frontend_extra_environment` | map(string) | `{}` | no | Same for the frontend. |
| `api_extra_secrets` | map(string) | `{}` | no | Variable name to Secrets Manager ARN for the API. The execution role is granted read. |
| `frontend_extra_secrets` | map(string) | `{}` | no | Same for the frontend. |
| `db_pool_min` | number | `null` | no | `DB_POOL_MIN` on the API. Null leaves the application default. |
| `db_pool_max` | number | `null` | no | `DB_POOL_MAX` on the API. |
| `storage_bucket_name` | string | `null` | no | Storage bucket name. Null uses `<project_name>-<environment>-storage`. |

Fargate only accepts specific CPU/memory pairs. The maintenance and demo-loop
tasks are fixed at 256/512 and are not configurable.

## Auth and secrets

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `api_internal_secret` | string (sensitive) | — | **yes** | Shared secret for frontend-to-API calls. Injected into both containers as `API_INTERNAL_SECRET`. |
| `kiosk_tokens` | string (sensitive) | `""` | no | Comma-separated `label:token` pairs that `/kiosk` exchanges for a read-only session. Empty disables kiosk sessions. |
| `client_passphrase` | string (sensitive) | — | **yes** | Passphrase endpoint agents authenticate with. Injected as `REPORTMATE_PASSPHRASE`. |
| `enable_cognito` | bool | `true` | no | Create a Cognito user pool. `false` wires Entra ID sign-in instead. |
| `public_url` | string | `""` | no | URL users open the dashboard at. Sets `NEXTAUTH_URL`, `NEXTAUTH_URL_INTERNAL`, `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_URL` and `HOST`. |
| `azure_ad_client_id` | string | `""` | no | Entra app registration client ID. Needed when `enable_cognito = false`. |
| `azure_ad_tenant_id` | string | `""` | no | Entra tenant ID. Needed when `enable_cognito = false`. |
| `azure_ad_client_secret` | string (sensitive) | `""` | no | Entra client secret, stored in Secrets Manager. Needed when `enable_cognito = false`. |
| `nextauth_secret` | string (sensitive) | `""` | no | NextAuth session secret when `enable_cognito = false`. Empty generates one. |
| `allowed_domains` | list(string) | `[]` | no | `ALLOWED_DOMAINS` on both containers. |
| `api_oidc_enabled` | bool | `false` | no | Let the API accept OIDC bearer tokens. |
| `api_oidc_issuers` | list(string) | `[]` | no | Trusted issuers. |
| `api_oidc_audiences` | list(string) | `[]` | no | Accepted audiences. |
| `applicationinsights_connection_string` | string (sensitive) | `""` | no | API telemetry, stored in Secrets Manager. |
| `auth_callback_urls` | list(string) | `["http://localhost:3000/api/auth/callback/cognito"]` | no | Cognito app client callback URLs. Change this for any real deployment. |
| `auth_logout_urls` | list(string) | `["http://localhost:3000"]` | no | Cognito app client logout redirect URLs. |

With Cognito the NextAuth secret is generated; with `enable_cognito = false` it
can be set with `nextauth_secret` (empty generates one).

## Monitoring

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `log_retention_days` | number | `30` | no | Retention on all four CloudWatch log groups. |
| `alert_email` | string | `""` | no | Subscribed to the SNS alerts topic. Empty also **skips creating the cost budget entirely**, not just the email. |
| `daily_budget_usd` | number | `30` | no | Daily AWS Budget limit. The variable description mentions FORECASTED notifications; the resource declares only an `ACTUAL` notification at 100%, because AWS Budgets does not support FORECASTED on a daily budget. |
| `nat_bytes_out_alarm_gb` | number | `20` | no | Alarm threshold on each NAT gateway's hourly `BytesOutToDestination`. Set to `0` to create no alarms. |

## Maintenance

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `event_retention_days` | number | `30` | no | Passed to the maintenance container as `EVENT_RETENTION_DAYS`. |

## Public URL and TLS

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `public_api_url` | string | `""` | in `alb` mode | The URL the browser uses to reach the API. Set on the frontend task as `API_BASE_URL`, and as `NEXTAUTH_URL` when `public_url` is empty. Empty in express mode uses the API's Express URL. |
| `acm_certificate_arn` | string | `""` | no | Certificate for the port 443 listener. Empty means the 443 listener speaks plain HTTP, which only makes sense on a first apply. |

## Demo loop

| Name | Type | Default | Required | Description |
|---|---|---|---|---|
| `enable_demo_loop` | bool | `false` | no | Provision the synthetic-data generator service. Also sets `NEXT_PUBLIC_DEMO_MODE` on the frontend. Intended only for a public demo deployment. |
| `demo_loop_api_url` | string | `""` | no | Where the demo loop posts. Empty falls back to the ALB base URL, `http://<alb-dns>` (the API's Express URL in express mode), bypassing any CDN in front. The ALB is internet-facing, so from private subnets the requests still leave through NAT. |

The demo-loop batch size, interval, and device count are submodule variables
(15, 120s, 1800s, 300 devices) and are not surfaced on the root module.
