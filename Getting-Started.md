# Getting Started

The shortest path from an empty AWS account to a running ReportMate. Read
[[Prerequisites]] first.

## 1. Create the state backend

The root module's S3 backend needs a bucket and a lock table that Terraform
cannot create for itself. The `bootstrap/` module creates both, using local
state, and is meant to be run once.

```
cd bootstrap
terraform init
terraform apply
```

Note the `state_bucket` and `lock_table` outputs.

## 2. Write the backend config

Copy the example and fill in the values from the bootstrap outputs.

```
cd ..
cp backend.hcl.example backend.hcl
```

`backend.hcl` is gitignored. The keys the backend needs are `bucket`, `key`,
`region`, `dynamodb_table`, and `encrypt`.

## 3. Write your variables

```
cp terraform.tfvars.example terraform.tfvars
```

Fill in `db_password`, `api_internal_secret`, and `client_passphrase` — the
example file ships them as `CHANGE_ME`. The example sets `public_api_url` to a
placeholder; change it (in step 6 if you do not know the ALB name yet). It may
be empty with `ingress_mode = "express"`.

The steps below follow the default `ingress_mode = "alb"` in the module's own
VPC. The example file also has commented settings for an existing VPC, running
without NAT, ECS Express Mode, Entra ID sign-in and a CDN-only origin; see
[[Inputs]].

For anything beyond a throwaway environment also set `acm_certificate_arn`,
`alert_email`, and `db_multi_az`. Every variable is listed in [[Inputs]].

## 4. Initialize and apply

```
terraform init -backend-config=backend.hcl
terraform plan
terraform apply
```

The apply takes a while; RDS is the long pole. Expect the ECS services to
report zero healthy targets at this point — the ECR repositories are empty.

## 5. Push images

Log in to ECR for your account and region.

```
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com
```

The API image is built by the `reportmate-api` repo's CI and published to GHCR,
so deploying it is a mirror rather than a build. That image is `linux/amd64`
only, so `cpu_architecture = "ARM64"` needs arm64 images that you build
yourself.

```
docker pull --platform linux/amd64 ghcr.io/reportmate/reportmate-api:latest
docker tag ghcr.io/reportmate/reportmate-api:latest $(terraform output -raw ecr_api_repository_url):latest
docker push $(terraform output -raw ecr_api_repository_url):latest
```

For the frontend, build an image from
[reportmate-app-web](https://github.com/reportmate/reportmate-app-web), tag it
against `terraform output -raw ecr_frontend_repository_url`, and push. The
dashboard is also published as `ghcr.io/reportmate/web` (tagged `latest` and
with each release tag) and can be mirrored the same way as the API. In that image
`NEXT_PUBLIC_API_BASE_URL` is compiled in as empty; demo mode can be switched
on at runtime.

Then force a rollout on each service. The cluster is
`<project_name>-<environment>-cluster` and the services are
`<project_name>-<environment>-api` and `<project_name>-<environment>-frontend`.

```
aws ecs update-service --cluster <project>-<env>-cluster --service <project>-<env>-api --force-new-deployment --region <region>
```

```
aws ecs update-service --cluster <project>-<env>-cluster --service <project>-<env>-frontend --force-new-deployment --region <region>
```

## 6. Point the frontend at its real hostname

Read the ALB hostname out of the outputs. (In express mode, set `public_url` to
the `frontend_service_url` output or your own hostname and apply again
instead.)

```
terraform output frontend_url
```

Set `public_api_url` in `terraform.tfvars` to the hostname users will actually
type — the ALB DNS name if you have no custom domain, or your own hostname if
you put a CDN or a Route 53 record in front. Re-apply. This rewrites the
frontend task definition and triggers a new deployment.

Getting this wrong is the most common first-deploy failure: the server-rendered
HTML will contain API URLs pointing somewhere the browser cannot reach, and
NextAuth will reject callbacks. See [[Troubleshooting]].

## 7. Turn on TLS

This applies to `alb` mode; Express Mode URLs are already HTTPS.

Request an ACM certificate in the same region, set `acm_certificate_arn`, and
apply. Until you do, the port 443 listener speaks plain HTTP while the port 80
listener unconditionally redirects to `https://` — so a browser hitting port 80
ends up talking TLS to a non-TLS listener.

## 8. Configure sign-in

To sign in with Microsoft Entra ID, set `enable_cognito = false`,
`azure_ad_client_id`, `azure_ad_tenant_id`, `azure_ad_client_secret` and
`public_url`, and register `<public_url>/api/auth/callback/azure-ad` as the
redirect URI on the app registration. `allowed_domains` and `nextauth_secret`
are optional. Apply again after changing these.

The default (`enable_cognito = true`) creates a Cognito user pool with two empty
groups, `admin` and `user`, and stores the app client id and secret in Secrets
Manager, but the pool is not connected to the dashboard, which has no Cognito
provider. Its NextAuth configuration (`lib/auth.ts` in reportmate-app-web)
offers Entra ID (`azure-ad`, the default when `AUTH_PROVIDERS` is unset),
Google, and a credentials provider that rejects every login, so sign-in does not
work with the default settings.

## Convenience scripts

`scripts/` contains `deploy-api.sh`, `deploy-containers.sh`,
`deploy-demo-loop.sh`, and `status.sh`. They automate the steps above but were
extracted from a monorepo and still carry hardcoded names and paths that will
not match a fresh deployment. Read them before running them; see
[[Troubleshooting]].

What each one does:

- `deploy-api.sh [tag]` pulls `ghcr.io/reportmate/reportmate-api:<tag>`
  (default `latest`), pushes it to the API ECR repository as both `<tag>` and
  `latest`, and forces a new deployment of the API service.
- `deploy-containers.sh [api|frontend|both]` (default `both`) mirrors the API
  image the same way, reading the GHCR tag from `API_GHCR_TAG` (default
  `latest`) and pushing it under a timestamp tag plus `latest`. For the
  frontend it builds the dashboard with `NEXT_PUBLIC_DEMO_MODE=true` and
  pushes it the same way.
- `deploy-containers.sh` builds the frontend from `apps/www` two directories
  above this repo (a monorepo path).
- `deploy-demo-loop.sh` builds the demo-loop image from
  `scripts/Dockerfile.demo-loop` two directories above this repo (a monorepo
  path), pushes it, and rolls the demo-loop service.
- `status.sh` prints the Terraform outputs, the ECS services with running and
  desired counts, and the RDS instances and ECR repositories whose names start
  with `reportmate`.

Each script pushes `latest`, which is what the task definitions run while
`api_image_tag` and `frontend_image_tag` are left at their defaults.
