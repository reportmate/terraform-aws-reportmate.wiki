# terraform-aws-reportmate

Terraform for running ReportMate on AWS. The root module wires eleven
submodules together into a single deployment: a VPC, an RDS PostgreSQL
instance, two ECS Fargate services behind an Application Load Balancer, ECR
repositories for the images, Secrets Manager entries, a Cognito user pool, an
API Gateway WebSocket API, a scheduled maintenance task, and CloudWatch
logging with SNS alerting.

This repo provisions infrastructure only. It does not build container images —
the API and frontend images come from the application repos and are pushed to
the ECR repositories this module creates.

## Contents

- [[Prerequisites]] — what you need before `terraform init`
- [[Getting-Started]] — bootstrap the state backend, apply, push images
- [[Architecture]] — how the pieces fit and how a request flows
- [[Inputs]] — every root input variable
- [[Outputs]] — every root output
- [[Submodules]] — every submodule variable and output
- [[Resources]] — every AWS resource the module creates
- [[State-and-Backends]] — the S3 + DynamoDB backend and the bootstrap module
- [[Azure-vs-AWS]] — honest comparison of the two deployment modules
- [[Troubleshooting]] — failure modes visible in the code

## Where this sits in ReportMate

| Repo | What it is |
|---|---|
| [reportmate-api](https://github.com/reportmate/reportmate-api) | FastAPI ingest + query backend |
| [reportmate-app-web](https://github.com/reportmate/reportmate-app-web) | Next.js dashboard |
| [reportmate-client-win](https://github.com/reportmate/reportmate-client-win) | Windows agent (C# / .NET) |
| [reportmate-client-mac](https://github.com/reportmate/reportmate-client-mac) | macOS agent |
| [reportmate-cli](https://github.com/reportmate/reportmate-cli) | Cross-platform admin CLI |
| [reportmate-mcp](https://github.com/reportmate/reportmate-mcp) | MCP server exposing the fleet to AI agents |
| [terraform-azurerm-reportmate](https://github.com/reportmate/terraform-azurerm-reportmate) | Azure deployment module |
| [terraform-aws-reportmate](https://github.com/reportmate/terraform-aws-reportmate) | AWS deployment module |
| [selfhosted-docker-reportmate](https://github.com/reportmate/selfhosted-docker-reportmate) | Docker Compose stack + Packer appliance |
| [reportmate-website](https://github.com/reportmate/reportmate-website) | Marketing site, reportmate.app |

The API container this module runs is `reportmate-api`; the frontend container
is `reportmate-app-web`. Agents on your endpoints post to the API URL this
module outputs.

## Status

The AWS module is newer and less exercised than the Azure one. If you want the
most complete ReportMate deployment today, read [[Azure-vs-AWS]] before
choosing.
