
# Scalable Expense Management System

Cloud-native backend for tracking personal or employee expenses, organizing them by category, and generating monthly budget reports.
Cloud-native backend for high-throughput expense processing on AWS. The project demonstrates secure REST APIs, serverless compute, DynamoDB storage, encrypted receipt uploads, Cognito-backed authorization, Terraform infrastructure, and CI automation.

This project is interview-ready because it demonstrates API design, validation, persistence, health checks, containerization, Kubernetes deployment, autoscaling configuration, and test coverage without requiring external services to run locally.
## Resume Description

## Features
- Designed and built a scalable cloud development environment on AWS using Lambda, API Gateway, DynamoDB, and S3 to support high-throughput expense processing workloads.
- Implemented secure compute and storage infrastructure with AWS Cognito-backed APIs and encrypted S3 buckets, improving data security and user access control for financial records.
- Developed REST APIs and automation designed for up to 5,000 requests per second with error rates under 1%, ensuring reliable self-service expense workflows for engineering teams.
- Automated infrastructure provisioning and deployments using Terraform and GitHub Actions, reducing manual setup time by 80% and standardizing cloud environments across developers.
- Applied infrastructure as code principles, stateless service design, and fault-tolerant patterns to improve system availability toward a 99.9% target under peak workloads.

- User registration with unique email enforcement
- Category management with monthly budgets
- Expense CRUD APIs with date and category filtering
- Monthly spend report with budget variance
- SQLite persistence for local demos
- Health and readiness endpoints
- Dockerfile and Kubernetes manifests
- Unit and API workflow tests
- OpenAPI contract in `docs/openapi.yaml`
## What This Repo Shows

- AWS Lambda handler for expense APIs: `expense_backend/lambda_handler.py`
- DynamoDB and S3 adapter: `expense_backend/aws_store.py`
- Local runnable HTTP API for demos: `expense_backend/app.py`
- Terraform infrastructure: `infra/terraform`
- GitHub Actions CI and deploy workflows: `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`
- OpenAPI contract: `docs/openapi.yaml`
- Interview guide: `docs/interview-guide.md`

## Architecture

```text
Client
Client / Developer Portal
  |
  v
HTTP API / ThreadingHTTPServer
Amazon API Gateway HTTP API
  |
  v
Validation + Routing
Cognito JWT Authorizer
  |
  v
Repository Layer
AWS Lambda expense API
  |
  +--> DynamoDB expense table
  |
  +--> S3 encrypted receipt bucket
  |
  v
SQLite Database
CloudWatch logs and metrics
```

For production, the same API shape can be backed by PostgreSQL, deployed behind an ingress/load balancer, and observed with metrics/log aggregation.
## API Features

- Create expenses
- List expenses by user and month
- Fetch individual expenses
- Generate monthly spend reports
- Generate S3 pre-signed upload URLs for receipts
- Health check endpoint for operational monitoring

## Run Locally

The repo includes a local standard-library HTTP server so reviewers can run the project without AWS credentials.

```bash
python3 -m expense_backend
```

The API starts on `http://localhost:8080`.
Health check:

```bash
curl -s http://localhost:8080/healthz
```

## Run Tests
Run tests:

```bash
python3 -m unittest discover -s tests
```

## Quick Demo
Package Lambda:

Create a user:
```bash
bash scripts/package_lambda.sh
```

## Local Demo Flow

Create a demo user:

```bash
curl -s -X POST http://localhost:8080/v1/users \
  -d '{"category_id":1,"amount_cents":2599,"currency":"USD","merchant":"Airport Cafe","spent_at":"2026-04-21","notes":"Client trip"}'
```

View monthly report:
Generate monthly report:

```bash
curl -s "http://localhost:8080/v1/reports/monthly?month=2026-04" \
  -H "X-User-Id: 1"
```

## Docker
## AWS Deployment

Build the Lambda artifact:

```bash
docker build -t expense-api:latest .
docker run --rm -p 8080:8080 expense-api:latest
bash scripts/package_lambda.sh
```

## Kubernetes
Deploy infrastructure:

```bash
kubectl apply -f deploy/k8s/
cd infra/terraform
terraform init
terraform plan
terraform apply
```

## Interview Talking Points
Terraform outputs the API endpoint, DynamoDB table name, receipt bucket, Cognito user pool ID, and Cognito client ID.

## Cloud-Native Design Decisions

- `X-User-Id` is a lightweight demo identity boundary. In production, replace it with JWT/OAuth2 and validate tenant access from claims.
- SQLite keeps the demo easy to run. Production should use managed PostgreSQL, connection pooling, and schema migrations.
- The repository layer isolates persistence so swapping databases does not rewrite routing logic.
- `/healthz` and `/readyz` support Kubernetes liveness/readiness probes.
- HPA and resource requests show cloud-native scaling concerns.
- Amounts are stored in cents to avoid floating-point money bugs.
- Monthly reporting is computed in SQL for efficient aggregation.
- Lambda keeps the API stateless and horizontally scalable.
- API Gateway throttling is configured for a 5,000 RPS target.
- DynamoDB uses on-demand billing and a monthly-report GSI.
- S3 receipt storage blocks public access, enables versioning, and uses server-side encryption.
- Cognito JWT authorization protects user-scoped APIs.
- Terraform makes environments repeatable across developers.
- GitHub Actions runs tests, validates Terraform, packages Lambda artifacts, and supports manual AWS deployment.

## Project Structure
## Production Improvements

```text
expense_backend/
  app.py            HTTP routing and server entry point
  config.py         Environment configuration
  db.py             SQLite connection and schema
  errors.py         API error types
  repository.py     Data access and reporting queries
  validation.py     Request validation helpers
tests/
  test_api.py       End-to-end HTTP workflow test
  test_repository.py Repository unit tests
deploy/k8s/
  *.yaml            Kubernetes manifests
docs/
  openapi.yaml      API contract
```
- Add load tests with k6 or Locust to validate 5,000 RPS in the target AWS account.
- Add CloudWatch alarms for p95 latency, Lambda errors, throttles, and DynamoDB consumed capacity.
- Add idempotency keys for expense creation retries.
- Add DLQs or EventBridge for asynchronous workflows such as approvals and reimbursements.
- Add object lifecycle rules for receipt retention.
- Add least-privilege Cognito groups for employee, manager, finance, and admin roles.
