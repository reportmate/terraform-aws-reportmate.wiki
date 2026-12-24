# Outputs

Every output on the root module, from `outputs.tf`.

| Name | Value | Notes |
|---|---|---|
| `api_url` | `http://<alb-dns>/api` | In `alb` mode, a literal `http://` prefix regardless of whether TLS is configured; port 80 only redirects to 443, so a client must follow that redirect. In express mode it is the API's AWS-managed HTTPS URL plus `/api`. The root module appends `/v1/negotiate` to this for the messaging module. |
| `frontend_url` | `http://<alb-dns>` | Same caveat about the scheme. The frontend's AWS-managed HTTPS URL in express mode. |
| `ecr_api_repository_url` | ECR repository URI for API images | Repository name is `<project_name>-api`. |
| `ecr_frontend_repository_url` | ECR repository URI for frontend images | Repository name is `<project_name>-frontend`. |
| `database_endpoint` | RDS `endpoint`, i.e. `host:port` | Private; not reachable from outside the VPC. |
| `database_name` | RDS database name | Defaults to `reportmate`. |
| `ingest_queue_url` | SQS ingest queue URL | Queue is created but not wired into any container by this module. |
| `storage_bucket_name` | S3 bucket name | `<project_name>-<environment>-storage`, or `storage_bucket_name` when set. |
| `cognito_user_pool_endpoint` | Cognito user pool OIDC endpoint | Use as the OIDC issuer. `null` when `enable_cognito = false`. |
| `cognito_client_id` | Cognito app client id | The client **secret** is not a root output; read it from Secrets Manager at `<project>-<env>/cognito-client-secret`. `null` when `enable_cognito = false`. |
| `websocket_url` | API Gateway WebSocket stage invoke URL | The `production` stage. |
| `ecr_maintenance_repository_url` | ECR repository URI for the maintenance image | Repository name is `<project_name>-maintenance`. |
| `demo_loop_ecr_repository_url` | ECR repository URI for demo-loop images, else `null` | Wrapped in `try()`; `null` when `enable_demo_loop = false`. |
| `demo_loop_service_name` | Demo-loop ECS service name, else `null` | Same. |
| `region` | The value of `var.region` | Echoed so the shell scripts can read it back with `terraform output -raw region`. |
| `vpc_id` | VPC ID | Created, or the existing VPC. |
| `private_subnet_ids` | Private subnet IDs | |
| `public_subnet_ids` | Public subnet IDs | |
| `alb_dns_name` | ALB DNS name | The origin host for an external CDN. `null` in express mode. |
| `api_service_url` | HTTPS URL of the API | The Express URL, or `https://<alb-dns>` in `alb` mode. |
| `frontend_service_url` | HTTPS URL of the frontend | Same. |

## Not exported

Several values you may expect are only available inside submodules or from
Secrets Manager (every submodule output is listed on [[Submodules]]):

- The ECS cluster name and the API/frontend service names. Reconstruct them as
  `<project_name>-<environment>-cluster`, `-api`, `-frontend` (`-api-express`
  and `-frontend-express` in express mode).
- The ALB zone id (needed for a Route 53 alias record). It is a
  `containers` module output but is not re-exported at the root.
- Every secret ARN.
- The NextAuth secret. It is not surfaced at the root; the frontend reads it
  from Secrets Manager.

## Bootstrap module outputs

`bootstrap/` is a separate root module with its own three outputs, used to fill
in `backend.hcl`:

| Name | Value |
|---|---|
| `state_bucket` | `<project_name>-terraform-state` |
| `lock_table` | `<project_name>-terraform-lock` |
| `region` | The bootstrap module's `var.region` |
