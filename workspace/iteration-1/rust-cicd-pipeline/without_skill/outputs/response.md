# CI/CD Pipeline for Rust Axum REST API on AWS Lambda

## Overview

Here is a complete GitHub Actions CI/CD pipeline for a Rust project using Axum, with testing, Clippy linting, and deployment to AWS Lambda via `cargo-lambda`. The pipeline is split into two workflows:

1. **CI workflow** -- runs on every push and pull request (tests + linting)
2. **Deploy workflow** -- runs only on pushes to `main` after CI passes

Below are the files you need to create, along with explanations.

---

## Directory Structure

```
.github/
  workflows/
    ci.yml
    deploy.yml
```

---

## File 1: `.github/workflows/ci.yml`

This workflow runs on every push and pull request. It performs three jobs in parallel: formatting check, Clippy linting, and tests.

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  CARGO_TERM_COLOR: always
  RUSTFLAGS: "-Dwarnings"

jobs:
  fmt:
    name: Rustfmt
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust toolchain
        uses: dtolnay/rust-toolchain@stable
        with:
          components: rustfmt

      - name: Check formatting
        run: cargo fmt --all -- --check

  clippy:
    name: Clippy
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust toolchain
        uses: dtolnay/rust-toolchain@stable
        with:
          components: clippy

      - name: Cache cargo registry and build
        uses: actions/cache@v4
        with:
          path: |
            ~/.cargo/registry
            ~/.cargo/git
            target
          key: ${{ runner.os }}-cargo-clippy-${{ hashFiles('**/Cargo.lock') }}
          restore-keys: |
            ${{ runner.os }}-cargo-clippy-

      - name: Run Clippy
        run: cargo clippy --all-targets --all-features -- -D warnings

  test:
    name: Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust toolchain
        uses: dtolnay/rust-toolchain@stable

      - name: Cache cargo registry and build
        uses: actions/cache@v4
        with:
          path: |
            ~/.cargo/registry
            ~/.cargo/git
            target
          key: ${{ runner.os }}-cargo-test-${{ hashFiles('**/Cargo.lock') }}
          restore-keys: |
            ${{ runner.os }}-cargo-test-

      - name: Run tests
        run: cargo test --all-features --workspace

      - name: Run doc tests
        run: cargo test --doc
```

---

## File 2: `.github/workflows/deploy.yml`

This workflow runs only when code is pushed to `main` and the CI checks pass. It builds for AWS Lambda using `cargo-lambda` and deploys via the AWS CLI / cargo-lambda deploy.

```yaml
name: Deploy to AWS Lambda

on:
  push:
    branches: [main]

env:
  CARGO_TERM_COLOR: always
  LAMBDA_FUNCTION_NAME: my-axum-api
  AWS_REGION: us-east-1

# Ensure only one deployment runs at a time
concurrency:
  group: deploy-production
  cancel-in-progress: false

jobs:
  ci:
    name: CI Checks
    uses: ./.github/workflows/ci.yml

  build:
    name: Build Lambda Package
    needs: ci
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust toolchain
        uses: dtolnay/rust-toolchain@stable

      - name: Install cargo-lambda
        run: pip3 install cargo-lambda

      - name: Cache cargo registry and build
        uses: actions/cache@v4
        with:
          path: |
            ~/.cargo/registry
            ~/.cargo/git
            target
          key: ${{ runner.os }}-cargo-lambda-${{ hashFiles('**/Cargo.lock') }}
          restore-keys: |
            ${{ runner.os }}-cargo-lambda-

      - name: Build for Lambda
        run: cargo lambda build --release --output-format zip

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: lambda-package
          path: target/lambda/*/bootstrap.zip
          retention-days: 5

  deploy-staging:
    name: Deploy to Staging
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4

      - name: Install cargo-lambda
        run: pip3 install cargo-lambda

      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: lambda-package
          path: ./lambda-package

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Deploy to staging Lambda
        run: |
          cargo lambda deploy \
            --binary-name bootstrap \
            --binary-path ./lambda-package/bootstrap.zip \
            --region ${{ env.AWS_REGION }} \
            ${{ env.LAMBDA_FUNCTION_NAME }}-staging

      - name: Smoke test staging
        run: |
          FUNCTION_URL=$(aws lambda get-function-url-config \
            --function-name ${{ env.LAMBDA_FUNCTION_NAME }}-staging \
            --query 'FunctionUrl' --output text 2>/dev/null || echo "")
          if [ -n "$FUNCTION_URL" ]; then
            STATUS=$(curl -s -o /dev/null -w "%{http_code}" "${FUNCTION_URL}health")
            if [ "$STATUS" != "200" ]; then
              echo "Smoke test failed with status $STATUS"
              exit 1
            fi
            echo "Smoke test passed"
          else
            echo "No function URL configured, skipping smoke test"
          fi

  deploy-production:
    name: Deploy to Production
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4

      - name: Install cargo-lambda
        run: pip3 install cargo-lambda

      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: lambda-package
          path: ./lambda-package

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Deploy to production Lambda
        run: |
          cargo lambda deploy \
            --binary-name bootstrap \
            --binary-path ./lambda-package/bootstrap.zip \
            --region ${{ env.AWS_REGION }} \
            ${{ env.LAMBDA_FUNCTION_NAME }}

      - name: Verify production deployment
        run: |
          FUNCTION_URL=$(aws lambda get-function-url-config \
            --function-name ${{ env.LAMBDA_FUNCTION_NAME }} \
            --query 'FunctionUrl' --output text 2>/dev/null || echo "")
          if [ -n "$FUNCTION_URL" ]; then
            STATUS=$(curl -s -o /dev/null -w "%{http_code}" "${FUNCTION_URL}health")
            if [ "$STATUS" != "200" ]; then
              echo "Production verification failed with status $STATUS"
              exit 1
            fi
            echo "Production deployment verified"
          else
            echo "No function URL configured, skipping verification"
          fi
```

---

## Adapting Your Axum App for Lambda

Your Axum application needs a small wrapper to run on Lambda. Here is what the entrypoint should look like.

### `Cargo.toml` dependencies

Make sure you have these dependencies:

```toml
[dependencies]
axum = "0.8"
lambda_http = "0.13"
lambda_runtime = "0.13"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tokio = { version = "1", features = ["macros"] }
tower = "0.5"
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
```

### `src/main.rs` -- Lambda-compatible entrypoint

```rust
use axum::{routing::get, Router, Json};
use lambda_http::{run, Error};
use serde_json::{json, Value};
use tracing_subscriber::EnvFilter;

async fn health() -> Json<Value> {
    Json(json!({ "status": "ok" }))
}

fn app() -> Router {
    Router::new()
        .route("/health", get(health))
        // Add your other routes here
}

#[tokio::main]
async fn main() -> Result<(), Error> {
    tracing_subscriber::fmt()
        .with_env_filter(EnvFilter::from_default_env())
        .json()
        .init();

    let router = app();
    run(router).await
}

#[cfg(test)]
mod tests {
    use super::*;
    use axum::body::Body;
    use axum::http::{Request, StatusCode};
    use tower::ServiceExt;

    #[tokio::test]
    async fn test_health_endpoint() {
        let app = app();
        let response = app
            .oneshot(Request::builder().uri("/health").body(Body::empty()).unwrap())
            .await
            .unwrap();

        assert_eq!(response.status(), StatusCode::OK);
    }
}
```

The key insight is that `lambda_http::run()` accepts an Axum `Router` directly (since `lambda_http` v0.9+), so you can write your Axum app normally and it will work both locally and on Lambda.

---

## Required GitHub Configuration

### Secrets

Go to your repository Settings > Secrets and variables > Actions, and add:

| Secret Name | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | IAM user access key with Lambda deploy permissions |
| `AWS_SECRET_ACCESS_KEY` | IAM user secret key |

Alternatively, if you are using OIDC federation with AWS (recommended for production), replace the credentials step with:

```yaml
- name: Configure AWS credentials (OIDC)
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsDeployRole
    aws-region: us-east-1
```

This avoids storing long-lived credentials as secrets entirely.

### Environments

Create two environments in Settings > Environments:

1. **staging** -- no protection rules needed
2. **production** -- optionally add required reviewers so that a human must approve production deployments in the GitHub UI

### IAM Policy

The IAM user or role used for deployment needs at minimum:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "lambda:UpdateFunctionCode",
        "lambda:GetFunction",
        "lambda:GetFunctionConfiguration",
        "lambda:GetFunctionUrlConfig",
        "lambda:CreateFunction",
        "lambda:TagResource",
        "lambda:PublishVersion",
        "iam:PassRole"
      ],
      "Resource": [
        "arn:aws:lambda:us-east-1:123456789012:function:my-axum-api",
        "arn:aws:lambda:us-east-1:123456789012:function:my-axum-api-staging"
      ]
    }
  ]
}
```

---

## Pipeline Flow Summary

```
Push to PR branch:
  ci.yml triggers
    +-- fmt (check formatting)
    +-- clippy (lint with -D warnings)
    +-- test (run all tests + doc tests)

Merge to main:
  deploy.yml triggers
    +-- ci (re-runs all checks)
    +-- build (cargo lambda build --release, uploads artifact)
    +-- deploy-staging (deploys to staging Lambda, runs smoke test)
    +-- deploy-production (deploys to production Lambda, verifies health)
```

---

## Additional Recommendations

### 1. Local development with cargo-lambda

For local development, use `cargo lambda watch` to run your function locally with hot-reload:

```bash
cargo lambda watch
```

Then test with:

```bash
curl http://localhost:9000/health
```

### 2. Consider adding cargo-deny

Add a security audit step to CI to check for vulnerable or problematic dependencies:

```yaml
  audit:
    name: Security Audit
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install cargo-deny
        run: cargo install cargo-deny
      - name: Run cargo-deny
        run: cargo deny check advisories
```

### 3. Consider caching with sccache

For larger projects, compile times can be significant. Using `sccache` with an S3 or GHA cache backend can dramatically speed up builds:

```yaml
      - name: Install sccache
        uses: mozilla-actions/sccache-action@v0.0.6

      - name: Configure sccache
        run: |
          echo "SCCACHE_GHA_ENABLED=true" >> $GITHUB_ENV
          echo "RUSTC_WRAPPER=sccache" >> $GITHUB_ENV
```

### 4. Pin your Rust toolchain

For reproducibility, consider adding a `rust-toolchain.toml` file to your project root:

```toml
[toolchain]
channel = "1.83.0"
components = ["rustfmt", "clippy"]
```

This ensures everyone (and CI) uses the same Rust version.

### 5. API Gateway integration

If you are fronting the Lambda with API Gateway or using a Lambda Function URL, make sure the Lambda is configured appropriately. With `cargo-lambda deploy`, you can pass additional flags:

```bash
cargo lambda deploy \
  --enable-function-url \
  --env-var DATABASE_URL=your-db-url \
  my-axum-api
```

---

## Summary

The pipeline above gives you:

- **Fast CI feedback** -- formatting, linting, and tests run in parallel on every push
- **Strict quality gates** -- `RUSTFLAGS="-Dwarnings"` and `clippy -D warnings` ensure no warnings slip through
- **Efficient builds** -- caching of cargo registry and build artifacts across runs
- **Safe deployments** -- staging deploy with smoke test before production, concurrency controls to prevent overlapping deploys, and optional manual approval for production via GitHub Environments
- **Clean separation** -- CI and deploy are separate workflows; deploy reuses CI as a prerequisite
