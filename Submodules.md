# Submodules

Every variable and output of the eleven submodules under `modules/`, read from
each module's `variables.tf` and `outputs.tf`. The root module calls all of
them and supplies their inputs, so this page matters when you read `main.tf`,
change the wiring, or call a submodule directly from your own configuration.
For the inputs you set on a normal deployment, see [[Inputs]]; for the root
outputs, see [[Outputs]].

The "Root module sets it to" column shows the expression `main.tf` passes.
"not set (default)" means the root module leaves the submodule default in
place. Descriptions are the ones written in `variables.tf` and `outputs.tf`;
where a description and the code disagree, the code is described under
[Where descriptions and code differ](#where-descriptions-and-code-differ).

## auth

Called from the root module as `module.auth[0]`, with `count` on
`enable_cognito`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `callback_urls` | `list(string)` | `["http://localhost:3000/api/auth/callback/cognito"]` | `var.auth_callback_urls` | OAuth2 callback URLs for the web application |
| `logout_urls` | `list(string)` | `["http://localhost:3000"]` | `var.auth_logout_urls` | Logout redirect URLs |

### Outputs

| Name | Value | Description |
|---|---|---|
| `user_pool_id` | `aws_cognito_user_pool.main.id` | Cognito User Pool ID |
| `user_pool_arn` | `aws_cognito_user_pool.main.arn` | Cognito User Pool ARN |
| `user_pool_endpoint` | `aws_cognito_user_pool.main.endpoint` | Cognito User Pool OIDC endpoint |
| `user_pool_domain` | `https://${aws_cognito_user_pool_domain.main.domain}.auth.${data.aws_region.current.region}.amazoncognito.com` | Cognito User Pool hosted UI domain |
| `client_id` | `aws_cognito_user_pool_client.web.id` | Cognito App Client ID |
| `client_secret` | `aws_cognito_user_pool_client.web.client_secret` | Cognito App Client Secret (sensitive) |
| `nextauth_secret` | `random_password.nextauth_secret.result` | Generated NextAuth session secret (sensitive) |
| `nextauth_secret_arn` | `aws_secretsmanager_secret.nextauth_secret.arn` | ARN of the NextAuth session secret (for injection into the frontend task) |
| `secret_arns` | `[aws_secretsmanager_secret.cognito_client_id.arn, aws_secretsmanager_secret.cognito_client_secret.arn, aws_secretsmanager_secret.nextauth_secret.arn]` | All auth-related secret ARNs for IAM policy |

## containers

Called from the root module as `module.containers`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `region` | `string` | required | `var.region` | AWS region |
| `vpc_id` | `string` | required | `module.networking.vpc_id` | VPC ID |
| `public_subnet_ids` | `list(string)` | required | `module.networking.public_subnet_ids` | Public subnet IDs for ALB |
| `private_subnet_ids` | `list(string)` | required | `module.networking.private_subnet_ids` | Private subnet IDs for ECS tasks |
| `ecs_execution_role_arn` | `string` | required | `module.identity.ecs_execution_role_arn` | ECS execution role ARN |
| `ecs_task_role_arn` | `string` | required | `module.identity.ecs_task_role_arn` | ECS task role ARN |
| `api_image_tag` | `string` | `latest` | `var.api_image_tag` | API container image tag |
| `frontend_image_tag` | `string` | `latest` | `var.frontend_image_tag` | Frontend container image tag |
| `api_cpu` | `number` | `256` | `var.api_cpu` | API task CPU units |
| `api_memory` | `number` | `512` | `var.api_memory` | API task memory in MiB |
| `frontend_cpu` | `number` | `256` | `var.frontend_cpu` | Frontend task CPU units |
| `frontend_memory` | `number` | `512` | `var.frontend_memory` | Frontend task memory in MiB |
| `db_connection_string_secret_arn` | `string` | required | `module.secrets.db_connection_string_secret_arn` | ARN of the database connection string secret |
| `api_internal_secret_arn` | `string` | required | `module.secrets.api_internal_secret_arn` | ARN of the API internal secret |
| `kiosk_tokens_secret_arn` | `string` | required | `module.secrets.kiosk_tokens_secret_arn` | ARN of the kiosk viewer tokens secret |
| `nextauth_secret_arn` | `string` | required | `local.nextauth_secret_arn` | ARN of the NextAuth session secret (injected into the frontend container) |
| `client_passphrase_secret_arn` | `string` | required | `module.secrets.client_passphrase_secret_arn` | ARN of the client passphrase secret |
| `api_log_group_name` | `string` | required | `module.monitoring.api_log_group_name` | CloudWatch log group name for API |
| `frontend_log_group_name` | `string` | required | `module.monitoring.frontend_log_group_name` | CloudWatch log group name for frontend |
| `database_security_group_id` | `string` | required | `module.database.security_group_id` | Database security group ID to allow ECS access **Declared but not referenced by any resource in this module.** |
| `public_api_url` | `string` | `""` | `var.public_api_url` | Public URL the browser uses to reach the API. Wired into the frontend as API_BASE_URL. Empty in express mode uses the API's Express URL. |
| `demo_mode` | `bool` | `false` | `var.enable_demo_loop` | Set NEXT_PUBLIC_DEMO_MODE on the frontend. Only true for the public demo site. |
| `acm_certificate_arn` | `string` | `""` | `var.acm_certificate_arn` | ACM certificate ARN for the 443 listener. Empty = HTTP on 443 (fresh-deploy only; set this for any real environment). |
| `ssl_policy` | `string` | `ELBSecurityPolicy-TLS13-1-2-PQ-2025-09` | `var.ssl_policy` | ALB security policy for the HTTPS listener. |
| `api_min_count` | `number` | `1` | `var.api_min_count` | Minimum (and initial desired) API task count |
| `api_max_count` | `number` | `5` | `var.api_max_count` | Maximum API task count for CPU autoscaling |
| `frontend_min_count` | `number` | `1` | `var.frontend_min_count` | Minimum (and initial desired) frontend task count |
| `frontend_max_count` | `number` | `5` | `var.frontend_max_count` | Maximum frontend task count for CPU autoscaling |
| `cpu_architecture` | `string` | `X86_64` | `var.cpu_architecture` | Fargate CPU architecture for the API and frontend tasks: X86_64 or ARM64 |
| `auth_provider` | `string` | `cognito` | `var.enable_cognito ? "cognito" : "azure-ad"` | Dashboard sign-in provider: cognito or azure-ad |
| `public_url` | `string` | `""` | `var.public_url` | Public URL users open the dashboard at. Empty keeps NEXTAUTH_URL = public_api_url and sets no site-URL variables. |
| `azure_ad_client_id` | `string` | `""` | `var.azure_ad_client_id` | Entra ID app registration client ID (auth_provider = azure-ad) |
| `azure_ad_tenant_id` | `string` | `""` | `var.azure_ad_tenant_id` | Entra ID tenant ID (auth_provider = azure-ad) |
| `azure_ad_client_secret_arn` | `string` | `null` | `module.secrets.azure_ad_client_secret_arn` | Secrets Manager ARN of the Entra ID client secret (auth_provider = azure-ad) |
| `allowed_domains` | `list(string)` | `[]` | `var.allowed_domains` | Email domains allowed to sign in; passed to both containers as ALLOWED_DOMAINS. Empty sets nothing. |
| `api_oidc_enabled` | `bool` | `false` | `var.api_oidc_enabled` | Set ENABLE_OIDC_AUTH on the API so it accepts OIDC bearer tokens |
| `api_oidc_issuers` | `list(string)` | `[]` | `var.api_oidc_issuers` | Trusted OIDC issuers (OIDC_ISSUERS) |
| `api_oidc_audiences` | `list(string)` | `[]` | `var.api_oidc_audiences` | Accepted OIDC audiences (OIDC_AUDIENCE) |
| `db_pool_min` | `number` | `null` | `var.db_pool_min` | API DB_POOL_MIN. Null leaves the application default. |
| `db_pool_max` | `number` | `null` | `var.db_pool_max` | API DB_POOL_MAX. Null leaves the application default. |
| `applicationinsights_connection_string_secret_arn` | `string` | `null` | `module.secrets.applicationinsights_connection_string_secret_arn` | Secrets Manager ARN injected into the API as APPLICATIONINSIGHTS_CONNECTION_STRING. Null skips it. |
| `api_extra_environment` | `map(string)` | `{}` | `var.api_extra_environment` | Extra API environment variables (name => value). A name here replaces the module's own value. |
| `frontend_extra_environment` | `map(string)` | `{}` | `var.frontend_extra_environment` | Extra frontend environment variables (name => value). A name here replaces the module's own value. |
| `api_extra_secrets` | `map(string)` | `{}` | `var.api_extra_secrets` | Extra API secrets (environment variable name => Secrets Manager ARN) |
| `frontend_extra_secrets` | `map(string)` | `{}` | `var.frontend_extra_secrets` | Extra frontend secrets (environment variable name => Secrets Manager ARN) |
| `cdn_origin_restriction` | `object (sensitive)` | `null` | `var.cdn_origin_restriction` | Restrict the ALB to an external CDN: HTTPS only from prefix_list_id, and requests forwarded only when header_name carries header_value. Null leaves the ALB open. |
| `ingress_mode` | `string` | `alb` | `var.ingress_mode` | alb (module-owned ALB and ECS services) or express (ECS Express Mode services) |
| `infrastructure_role_arn` | `string` | `null` | `module.identity.ecs_infrastructure_role_arn` | ECS infrastructure role ARN, required for ingress_mode = express |
| `tasks_in_public_subnets` | `bool` | `false` | `var.tasks_in_public_subnets` | Run alb-mode ECS tasks in the public subnets with a public IP (no NAT needed). Express tasks always use the public subnets. |

### Outputs

| Name | Value | Description |
|---|---|---|
| `cluster_id` | `aws_ecs_cluster.main.id` | ECS cluster ID |
| `cluster_name` | `aws_ecs_cluster.main.name` | ECS cluster name |
| `ecr_api_repository_url` | `aws_ecr_repository.api.repository_url` | ECR repository URL for API images |
| `ecr_frontend_repository_url` | `aws_ecr_repository.frontend.repository_url` | ECR repository URL for frontend images |
| `alb_dns_name` | `aws_lb.main[0].dns_name`, null in express mode | ALB DNS name |
| `alb_zone_id` | `aws_lb.main[0].zone_id`, null in express mode | ALB hosted zone ID (for Route53 alias) |
| `api_url` | `http://<alb-dns>/api`; in express mode the API Express URL plus `/api` | API base URL, ending in /api |
| `alb_base_url` | `http://<alb-dns>`; in express mode the API Express URL | Base URL of the API for in-VPC callers (demo-loop, maintenance) |
| `frontend_url` | `http://<alb-dns>`; in express mode the frontend Express URL | Frontend URL |
| `api_service_url` | `https://<alb-dns>`; in express mode the API Express URL | HTTPS URL of the API service |
| `frontend_service_url` | `https://<alb-dns>`; in express mode the frontend Express URL | HTTPS URL of the frontend service |
| `ecs_tasks_security_group_id` | `aws_security_group.ecs_tasks.id` | ECS tasks security group ID |
| `api_service_name` | `aws_ecs_service.api[0].name`, or the Express service name | API ECS service name |
| `frontend_service_name` | `aws_ecs_service.frontend[0].name`, or the Express service name | Frontend ECS service name |

## database

Called from the root module as `module.database`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `vpc_id` | `string` | required | `module.networking.vpc_id` | VPC ID for security group |
| `private_subnet_ids` | `list(string)` | required | `module.networking.private_subnet_ids` | Private subnet IDs for DB subnet group |
| `db_username` | `string` | required | `var.db_username` | PostgreSQL admin username |
| `db_password` | `string (sensitive)` | required | `var.db_password` | PostgreSQL admin password |
| `db_name` | `string` | `reportmate` | not set (default) | Database name |
| `instance_class` | `string` | `db.t3.micro` | `var.db_instance_class` | RDS instance class |
| `allocated_storage` | `number` | `32` | `var.db_allocated_storage` | Storage in GB |
| `allowed_security_group_ids` | `list(string)` | `[]` | `[module.containers.ecs_tasks_security_group_id]` | Security group IDs allowed to connect to the database |
| `multi_az` | `bool` | `false` | `var.db_multi_az` | Provision RDS with a synchronous standby in another AZ. |
| `storage_type` | `string` | `gp3` | `var.db_storage_type` | RDS storage type (gp3, gp2, io1, io2). |
| `max_allocated_storage` | `number` | `null` | `var.db_max_allocated_storage` | Upper limit in GB for RDS storage autoscaling. Null leaves autoscaling off. |
| `backup_retention_days` | `number` | `7` | `var.db_backup_retention_days` | Days of automated RDS backups to keep. |

### Outputs

| Name | Value | Description |
|---|---|---|
| `endpoint` | `aws_db_instance.main.endpoint` | RDS instance endpoint (host:port) |
| `address` | `aws_db_instance.main.address` | RDS instance hostname |
| `port` | `aws_db_instance.main.port` | RDS instance port |
| `database_name` | `aws_db_instance.main.db_name` | Database name |
| `security_group_id` | `aws_security_group.database.id` | Database security group ID |
| `connection_string` | `postgresql://${var.db_username}:${urlencode(var.db_password)}@${aws_db_instance.main.address}:${aws_db_instance.main.port}/${aws_db_instance.main.db_name}` | PostgreSQL connection string (sensitive) |

## demo-loop

Called from the root module as `module.demo_loop`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `region` | `string` | required | `var.region` | AWS region |
| `ecs_cluster_arn` | `string` | required | `module.containers.cluster_id` | ARN of the ECS cluster |
| `ecs_execution_role_arn` | `string` | required | `module.identity.ecs_execution_role_arn` | ARN of the ECS execution role |
| `ecs_task_role_arn` | `string` | required | `module.identity.ecs_task_role_arn` | ARN of the ECS task role |
| `client_passphrase_secret_arn` | `string` | required | `module.secrets.client_passphrase_secret_arn` | ARN of the client passphrase secret in Secrets Manager |
| `api_url` | `string` | required | `coalesce(var.demo_loop_api_url, module.containers.alb_base_url)` | Public API URL for submitting demo payloads (e.g. https://demo.reportmate.app) |
| `private_subnet_ids` | `list(string)` | required | `local.task_subnet_ids` | Private subnet IDs for task networking |
| `assign_public_ip` | `bool` | `false` | `var.tasks_in_public_subnets` | Give the task a public IP. Needed when it runs in a public subnet without NAT. |
| `security_group_ids` | `list(string)` | required | `[module.containers.ecs_tasks_security_group_id]` | Security group IDs for task networking |
| `log_group_name` | `string` | required | `module.monitoring.demo_loop_log_group_name` | CloudWatch log group name |
| `batch_size` | `number` | `15` | not set (default) | Number of devices per batch refresh |
| `batch_interval` | `number` | `120` | not set (default) | Seconds between batch refreshes |
| `full_interval` | `number` | `1800` | not set (default) | Seconds between full fleet refreshes |
| `device_count` | `number` | `300` | not set (default) | Total number of demo devices |

### Outputs

| Name | Value | Description |
|---|---|---|
| `ecr_repository_url` | `aws_ecr_repository.demo_loop.repository_url` | ECR repository URL for demo-loop images |
| `service_name` | `aws_ecs_service.demo_loop.name` | Name of the demo-loop ECS service |
| `task_definition_arn` | `aws_ecs_task_definition.demo_loop.arn` | ARN of the demo-loop task definition |

## identity

Called from the root module as `module.identity`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `secret_arns` | `list(string)` | `[]` | `concat(module.secrets.all_secret_arns, local.auth_secret_arns, local.extra_secret_arns)` | ARNs of Secrets Manager secrets the ECS tasks need access to |
| `log_group_arns` | `list(string)` | `[]` | `[arn:aws:logs:${var.region}:${data.aws_caller_identity.current.account_id}:log-group:/ecs/${var.project_name}-${var.environment}/*]` | ARNs of CloudWatch log groups |
| `ingress_mode` | `string` | `alb` | `var.ingress_mode` | alb or express. Express creates the ECS infrastructure role. |

### Outputs

| Name | Value | Description |
|---|---|---|
| `ecs_execution_role_arn` | `aws_iam_role.ecs_execution.arn` | ECS task execution role ARN |
| `ecs_task_role_arn` | `aws_iam_role.ecs_task.arn` | ECS task role ARN |
| `ecs_execution_role_name` | `aws_iam_role.ecs_execution.name` | ECS task execution role name |
| `ecs_task_role_name` | `aws_iam_role.ecs_task.name` | ECS task role name |
| `ecs_infrastructure_role_arn` | `aws_iam_role.ecs_infrastructure[0].arn`, null in `alb` mode | ECS infrastructure role ARN for Express Mode |

## maintenance

Called from the root module as `module.maintenance`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `region` | `string` | required | `var.region` | AWS region |
| `ecs_cluster_arn` | `string` | required | `module.containers.cluster_id` | ARN of the ECS cluster to run maintenance tasks |
| `ecs_execution_role_arn` | `string` | required | `module.identity.ecs_execution_role_arn` | ARN of the ECS execution role |
| `ecs_task_role_arn` | `string` | required | `module.identity.ecs_task_role_arn` | ARN of the ECS task role |
| `db_connection_string_secret_arn` | `string` | required | `module.secrets.db_connection_string_secret_arn` | ARN of the database connection string secret |
| `db_host` | `string` | required | `module.database.address` | Database host name, passed to the maintenance image as DB_HOST. |
| `db_name` | `string` | required | `module.database.database_name` | Database name, passed as DB_NAME. |
| `db_username` | `string` | required | `var.db_username` | Database user, passed as DB_USER. |
| `db_password_secret_arn` | `string` | required | `module.secrets.db_password_secret_arn` | Secrets Manager ARN of the database password, passed as DB_PASS. |
| `private_subnet_ids` | `list(string)` | required | `local.task_subnet_ids` | Private subnet IDs for task networking |
| `assign_public_ip` | `bool` | `false` | `var.tasks_in_public_subnets` | Give the task a public IP. Needed when it runs in a public subnet without NAT. |
| `security_group_ids` | `list(string)` | required | `[module.containers.ecs_tasks_security_group_id]` | Security group IDs for task networking |
| `log_group_name` | `string` | required | `module.monitoring.maintenance_log_group_name` | CloudWatch log group name |
| `event_retention_days` | `number` | `30` | `var.event_retention_days` | Number of days to retain events before cleanup |

### Outputs

| Name | Value | Description |
|---|---|---|
| `task_definition_arn` | `aws_ecs_task_definition.maintenance.arn` | ARN of the maintenance task definition |
| `schedule_arn` | `aws_scheduler_schedule.maintenance.arn` | ARN of the EventBridge schedule |
| `ecr_repository_url` | `aws_ecr_repository.maintenance.repository_url` | ECR repository URL for maintenance images |

## messaging

Called from the root module as `module.messaging`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `api_negotiate_url` | `string` | required | `${module.containers.api_url}/v1/negotiate` | URL of the API negotiate endpoint for WebSocket integration |

### Outputs

| Name | Value | Description |
|---|---|---|
| `websocket_api_id` | `aws_apigatewayv2_api.websocket.id` | API Gateway WebSocket API ID |
| `websocket_url` | `aws_apigatewayv2_stage.production.invoke_url` | WebSocket connection URL |
| `websocket_api_endpoint` | `aws_apigatewayv2_api.websocket.api_endpoint` | WebSocket API endpoint (wss://) |

## monitoring

Called from the root module as `module.monitoring`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `log_retention_days` | `number` | `30` | `var.log_retention_days` | CloudWatch log retention in days |
| `alert_email` | `string` | `""` | `var.alert_email` | Email subscribed to the alerts SNS topic. Empty disables both the email subscription and the cost budget. |
| `daily_budget_usd` | `number` | `30` | `var.daily_budget_usd` | Daily cost budget in USD. ACTUAL and FORECASTED notifications fire at 100%. |
| `nat_bytes_out_alarm_gb` | `number` | `20` | `var.nat_bytes_out_alarm_gb` | Trigger the NAT BytesOutToDestination alarm if hourly egress exceeds this many GB. Set to 0 to disable. |
| `nat_gateway_ids` | `list(string)` | `[]` | `module.networking.nat_gateway_ids` | NAT gateway IDs to alarm on. Pass module.networking.nat_gateway_ids. |

### Outputs

| Name | Value | Description |
|---|---|---|
| `api_log_group_name` | `aws_cloudwatch_log_group.api.name` | API CloudWatch log group name |
| `frontend_log_group_name` | `aws_cloudwatch_log_group.frontend.name` | Frontend CloudWatch log group name |
| `maintenance_log_group_name` | `aws_cloudwatch_log_group.maintenance.name` | Maintenance CloudWatch log group name |
| `demo_loop_log_group_name` | `aws_cloudwatch_log_group.demo_loop.name` | Demo loop CloudWatch log group name |
| `alerts_topic_arn` | `aws_sns_topic.alerts.arn` | SNS alerts topic ARN |

## networking

Called from the root module as `module.networking`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `vpc_cidr` | `string` | `10.0.0.0/16` | `var.vpc_cidr` | CIDR block for the VPC |
| `availability_zones` | `list(string)` | `[]` | not set (default) | List of AZs to use (minimum 2 for ALB) |
| `enable_multi_az_nat` | `bool` | `false` | `var.enable_multi_az_nat` | Provision one NAT gateway per AZ instead of a single shared NAT. |
| `enable_vpc_flow_logs` | `bool` | `true` | `var.enable_vpc_flow_logs` | Send VPC Flow Logs to a private S3 bucket with a 30-day lifecycle. |
| `enable_vpc_endpoints` | `bool` | `false` | `var.enable_vpc_endpoints` | Create interface endpoints for ECR / Logs / Secrets Manager. The S3 gateway endpoint is created unconditionally (free). |
| `vpc_endpoint_security_group_id` | `string` | `""` | not set (default) | Security group whose members are allowed to reach the interface endpoints (typically the ECS tasks SG). Required when enable_vpc_endpoints is true. **Declared but not referenced by any resource in this module.** |
| `enable_s3_gateway_endpoint` | `bool` | `true` | `var.enable_s3_gateway_endpoint` | Create the free S3 gateway endpoint on the module's private route tables. |
| `existing_vpc_id` | `string` | `null` | `var.existing_vpc_id` | Deploy into this existing VPC instead of creating one. Null (default) creates a new VPC. |
| `existing_nat_gateway_id` | `string` | `null` | `var.existing_nat_gateway_id` | NAT gateway in the existing VPC that the module's private route table sends 0.0.0.0/0 to. Required with existing_vpc_id. |
| `private_subnet_cidrs` | `map(string)` | `{}` | `var.private_subnet_cidrs` | Existing-VPC mode: map of availability zone to CIDR for the module's private subnets (ECS tasks, RDS). |
| `public_subnet_cidrs` | `map(string)` | `{}` | `var.public_subnet_cidrs` | Existing-VPC mode: map of availability zone to CIDR for the module's public subnets (ALB). |
| `existing_private_subnet_ids` | `list(string)` | `[]` | `var.existing_private_subnet_ids` | Existing-VPC mode: use these existing private subnets (at least two, in different AZs) instead of creating them from private_subnet_cidrs. |
| `existing_public_subnet_ids` | `list(string)` | `[]` | `var.existing_public_subnet_ids` | Existing-VPC mode: use these existing public subnets (at least two, in different AZs) instead of creating them from public_subnet_cidrs. |
| `enable_nat_gateway` | `bool` | `true` | `var.enable_nat_gateway` | Create NAT gateway(s) when the module creates the VPC. False removes NAT cost; tasks then need public subnets and public IPs. |

### Outputs

| Name | Value | Description |
|---|---|---|
| `vpc_id` | `local.vpc_id` | VPC ID (created, or the existing VPC when existing_vpc_id is set) |
| `public_subnet_ids` | `local.public_subnet_ids` | Public subnet IDs owned by this module |
| `private_subnet_ids` | `local.private_subnet_ids` | Private subnet IDs owned by this module |
| `vpc_cidr_block` | `local.vpc_cidr_block` | VPC CIDR block |
| `nat_gateway_ids` | `local.nat_gateway_ids` | NAT gateway IDs: the module's own (one or N depending on enable_multi_az_nat), or the existing NAT gateway in existing-VPC mode. |

## secrets

Called from the root module as `module.secrets`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `db_password` | `string (sensitive)` | required | `var.db_password` | Database password to store |
| `db_connection_string` | `string (sensitive)` | required | `module.database.connection_string` | Full database connection string |
| `api_internal_secret` | `string (sensitive)` | required | `var.api_internal_secret` | Container-to-container auth secret |
| `kiosk_tokens` | `string (sensitive)` | `""` | `var.kiosk_tokens` | Comma-separated kiosk viewer tokens for read-only display sessions |
| `client_passphrase` | `string (sensitive)` | required | `var.client_passphrase` | Client device authentication passphrase |
| `create_entra_secrets` | `bool` | `false` | `!var.enable_cognito` | Create the NextAuth and Entra ID client secrets (set when Cognito is disabled). |
| `nextauth_secret` | `string (sensitive)` | `""` | `var.nextauth_secret` | NextAuth session secret. Empty generates a random one. |
| `azure_ad_client_secret` | `string (sensitive)` | `""` | `var.azure_ad_client_secret` | Microsoft Entra ID app registration client secret. |
| `applicationinsights_connection_string` | `string (sensitive)` | `""` | `var.applicationinsights_connection_string` | Application Insights connection string for the API. Empty skips the secret. |

### Outputs

| Name | Value | Description |
|---|---|---|
| `db_password_secret_arn` | `aws_secretsmanager_secret.db_password.arn` | ARN of the database password secret |
| `db_connection_string_secret_arn` | `aws_secretsmanager_secret.db_connection_string.arn` | ARN of the database connection string secret |
| `api_internal_secret_arn` | `aws_secretsmanager_secret.api_internal_secret.arn` | ARN of the API internal secret |
| `kiosk_tokens_secret_arn` | `aws_secretsmanager_secret.kiosk_tokens.arn` | ARN of the kiosk viewer tokens secret |
| `client_passphrase_secret_arn` | `aws_secretsmanager_secret.client_passphrase.arn` | ARN of the client passphrase secret |
| `nextauth_secret_arn` | `aws_secretsmanager_secret.nextauth_secret[0].arn` or null | ARN of the NextAuth session secret (null unless create_entra_secrets) |
| `azure_ad_client_secret_arn` | `aws_secretsmanager_secret.azure_ad_client_secret[0].arn` or null | ARN of the Entra ID client secret (null unless create_entra_secrets) |
| `applicationinsights_connection_string_secret_arn` | `aws_secretsmanager_secret.applicationinsights_connection_string[0].arn` or null | ARN of the Application Insights connection string secret (null when not supplied) |
| `all_secret_arns` | the five secrets above, plus the NextAuth, Entra and Application Insights secrets when created | List of all secret ARNs for IAM policy |

## storage

Called from the root module as `module.storage`.

### Variables

| Name | Type | Default | Root module sets it to | Description |
|---|---|---|---|---|
| `project_name` | `string` | required | `var.project_name` | Project name for resource naming |
| `environment` | `string` | required | `var.environment` | Deployment environment |
| `bucket_name` | `string` | `null` | `var.storage_bucket_name` | Storage bucket name. Null uses <project>-<environment>-storage. |

### Outputs

| Name | Value | Description |
|---|---|---|
| `ingest_queue_url` | `aws_sqs_queue.ingest.url` | URL of the osquery ingest SQS queue |
| `ingest_queue_arn` | `aws_sqs_queue.ingest.arn` | ARN of the osquery ingest SQS queue |
| `ingest_dlq_arn` | `aws_sqs_queue.ingest_dlq.arn` | ARN of the dead-letter queue |
| `bucket_name` | `aws_s3_bucket.main.id` | S3 bucket name |
| `bucket_arn` | `aws_s3_bucket.main.arn` | S3 bucket ARN |

## Where descriptions and code differ

- `containers.public_api_url` is set on the frontend task as both
  `API_BASE_URL` and, when `public_url` is empty, `NEXTAUTH_URL`.
- `containers.database_security_group_id` is accepted but unused. The
  database-side ingress rule in `database` (from `allowed_security_group_ids`)
  is what opens port 5432 to the ECS tasks.
- `networking.vpc_endpoint_security_group_id` is unused and the root module
  does not set it. The interface endpoints' security group allows port 443
  from the VPC CIDR.
- `networking.enable_vpc_endpoints` says the S3 gateway endpoint is created
  unconditionally. It follows `enable_s3_gateway_endpoint` and needs a private
  route table the module owns.
- `networking.existing_nat_gateway_id` says it is required with
  `existing_vpc_id`. It is required only when the module creates the private
  subnets (`private_subnet_cidrs`).
- `networking.availability_zones` defaults to `[]`, which makes the module use
  the first two available zones in the region.
- `monitoring.daily_budget_usd` mentions FORECASTED notifications. The budget
  resource declares only an `ACTUAL` notification at 100%, and is created only
  when `alert_email` is non-empty.
- `demo-loop.api_url` is described as a public URL. The root module sets it to
  `demo_loop_api_url` when that is non-empty and otherwise to the ALB base URL
  (the API Express URL in express mode). The ALB is internet-facing, so from
  private subnets those requests still leave through NAT.
- `auth.nextauth_secret` and `auth.client_secret` are sensitive outputs that the
  root module does not re-export (both exist only with `enable_cognito`). Read them from Secrets Manager at
  `<project_name>-<environment>/nextauth-secret` and
  `<project_name>-<environment>/cognito-client-secret`.
