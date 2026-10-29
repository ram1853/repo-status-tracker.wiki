# Solution 1: Container Image Deployment (GraalVM Native + Lambda Web Adapter)

  ## Overview

  The application is compiled to a native executable using GraalVM, packaged as a container image, and deployed to AWS Lambda via the Lambda Web Adapter (LWA).

  ## Architecture
  ~~~
  GitHub Actions Runner
         │
         ├─ Docker build (GraalVM native compile inside container)
         │
         └─ Push image to ECR
                │
                └─ AWS Lambda (container image)
                       │
                       ├─ Lambda Web Adapter (bundled in image)
                       │    └─ Polls /api/v1/ping for readiness
                       │    └─ Converts Lambda invocations → HTTP requests
                       │
                       └─ Spring Boot Native App (port 8080)
                              │
                              ├─ GitHub Webhook API (registration)
                              └─ DynamoDB (state persistence)

  ~~~
  ## Key Design Decisions

  ### GraalVM Native Image
  The application is compiled ahead-of-time (AOT) to a native executable using GraalVM. This eliminates JVM startup overhead and reduces memory footprint compared to a standard JVM
  deployment.

  - Build happens inside a `ghcr.io/graalvm/graalvm-community:25` Docker container
  - `StaticTableSchema` is used for DynamoDB entity mapping instead of `BeanTableSchema` — the reflection-based `BeanTableSchema` does not work in native images
  - Region and credentials are configured explicitly in `DynamoConfig` to avoid the AWS SDK's default provider chain making network calls during startup

  ### Lambda Web Adapter
  LWA acts as a bridge between the Lambda runtime and the Spring Boot HTTP server. It:
  - Starts alongside the app and polls the readiness endpoint (`/api/v1/ping`)
  - Converts incoming Lambda invocation payloads into HTTP requests forwarded to `localhost:8080`
  - Converts the HTTP response back into a Lambda response

  LWA is bundled directly in the container image via a multi-stage Dockerfile `COPY` from `public.ecr.aws/awsguru/aws-lambda-adapter`.

  ### Infrastructure
  - API Gateway (HTTP API) → Lambda integration
  - DynamoDB table (`RegistrationDetail`) with `owner` (PK) and `repo` (SK)
  - IAM role with least-privilege policies (CloudWatch logs + DynamoDB `PutItem` only)
  - Terraform state stored in S3 with native S3 locking (`use_lockfile = true`, requires Terraform ≥ 1.10)

  ## Cold Start Behaviour

  | Scenario | Observed Startup Time |
  |---|---|
  | First request after deployment (ECR image pull) | ~10s (LWA init timeout) |
  | Subsequent cold starts (image cached by Lambda) | ~1.5–3s |
  | Warm invocations | <100ms |

  Cold start phases:
  1. **ECR image pull** — Lambda pulls the container image from ECR on first invocation after a new deployment. This is the dominant cost and is unavoidable with container image
  deployments.
  2. **App startup** — Spring Boot native starts in ~90–165ms
  3. **LWA readiness polling** — LWA polls every 2000ms by default. If the app starts between poll intervals, up to 2000ms of additional latency is added before Lambda marks the function
  ready.

  ## Drawbacks

  ### Cold Start Latency
  - **ECR image pull on first post-deployment invocation** causes a consistent ~10s cold start that exceeds Lambda's default init timeout, causing the first request after every deployment
  to fail with a timeout. Lambda retries on the next invocation once the image is cached.
  - Even after the image is cached, cold starts are ~1.5–3s due to LWA poll interval and AWS SDK initialisation overhead — higher than expected for a native binary.

  ### LWA Poll Interval
  The default 2000ms poll interval means up to 2 seconds of cold start time is wasted waiting for LWA to detect the app is ready, even when the app itself started in under 200ms. Tunable
  via `AWS_LWA_READINESS_CHECK_INTERVAL` but not yet configured.