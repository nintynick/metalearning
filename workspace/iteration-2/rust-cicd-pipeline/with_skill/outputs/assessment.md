# Metalearning Assessment: Rust CI/CD Pipeline with GitHub Actions

**Task**: Set up a GitHub Actions CI/CD pipeline for an Axum-based Rust REST API. Pipeline must run tests, clippy linting, and deploy to AWS Lambda via cargo-lambda.

**Task type**: Configuration / Infrastructure setup
**Stakes**: Medium-high. CI/CD pipelines are foundational -- a broken pipeline blocks the team. Misconfigurations in deployment can push bad builds to production. However, changes are versioned in git and reversible.

## Phase 2: Knowledge Inventory

| Domain | Level | Key Concern | Path |
|--------|-------|-------------|------|
| Rust (language) | Proficient | None | Fast |
| Cargo / Clippy | Proficient | None | Fast |
| GitHub Actions | Proficient | None | Fast |
| Axum framework | Competent | Verify compatibility with Lambda runtime | Deep |
| cargo-lambda | Adv. Beginner | CLI flags, build targets, deployment commands may be stale; tool evolves fast | Deep |
| AWS Lambda (Rust runtime) | Competent | Lambda Web Adapter vs custom runtime vs cargo-lambda native -- need to confirm current best practice | Deep |
| Axum + Lambda integration | Adv. Beginner | This is a composition of two things I know separately; integration details are where mistakes hide | Deep |

### Deep Assessment Notes

**cargo-lambda**: I can generate the basic `cargo lambda build` and `cargo lambda deploy` commands, but I am uncertain about: (1) exact flags for release builds targeting Lambda (`--arm64`, `--release`, output format), (2) whether `cargo lambda deploy` handles function creation vs update, (3) IAM/auth configuration for deploy from CI, (4) current version and any breaking changes in recent releases. I can explain the general purpose (compile Rust to Lambda-compatible binaries) but trade-off reasoning is thin. **Verdict: Advanced Beginner -- danger zone.**

**Axum on Lambda**: I know Axum is a Tower-based framework and that Lambda requires either the custom runtime or the Lambda Web Adapter. cargo-lambda provides a runtime adapter that makes Axum work on Lambda. But I am unsure about: (1) whether the Axum app needs code changes (e.g., wrapping with `lambda_http`), (2) the exact crate dependencies needed (`lambda_http`, `lambda_runtime`, or does cargo-lambda handle this?), (3) cold start implications of Axum on Lambda. **Verdict: Competent with gaps at the integration seam.**

## Phase 3: Defense Checks

**Version Check -- FLAGGED**: No `Cargo.toml` to inspect. I do not know: the Rust edition (2021 vs 2024), the Axum version (0.7.x vs 0.8.x -- significant API differences), or the cargo-lambda version. Axum 0.7 and 0.8 have different routing and state patterns. cargo-lambda has had multiple breaking changes. **Must verify before writing pipeline.**

**Similar-But-Different -- FLAGGED**: I could easily pattern-match from generic "Rust + GitHub Actions" templates that don't account for the Lambda deployment target. Standard Rust CI templates use `cargo build` / `cargo test` -- but here the build step must use `cargo lambda build`, which cross-compiles for the Lambda runtime. Also, a REST API deployed to Lambda is not the same as a standard server deployment -- no `cargo run` in production, no Dockerfile.

**Convention Check -- FLAGGED**: No codebase to inspect. Don't know project structure, whether there are workspaces, existing CI files, or deployment scripts. Don't know if they have a `template.yaml` (SAM), `serverless.yml`, or raw CloudFormation.

**Recency Check -- FLAGGED**: cargo-lambda is actively developed. Axum 0.8 was a recent release with breaking changes. The Rust Lambda ecosystem has shifted from `lambda_runtime` to cargo-lambda as the recommended approach. My training data may lag behind.

**Composition Check -- FLAGGED**: GitHub Actions + Rust + cargo-lambda + AWS Lambda + Axum is a five-technology composition. The individual pieces are well-known, but the integration points are where I am most likely to be confidently wrong: (1) cargo-lambda build output format feeding into deploy, (2) IAM credentials in GitHub Actions for AWS deployment, (3) Axum handler registration with Lambda runtime.

## Phase 4: Investigation Plan

### Must-know before acting
- `Cargo.toml` -- Axum version, dependency on `lambda_http` / `lambda_runtime`, Rust edition, workspace structure
- `src/main.rs` or equivalent entry point -- how the Axum app is structured, whether it already has Lambda adapter code
- Any existing `.github/workflows/` files -- don't overwrite existing CI
- Any existing deployment config (`template.yaml`, `serverless.yml`, `samconfig.toml`)
- cargo-lambda current CLI reference -- verify `build --release --arm64` flags and `deploy` subcommand syntax

### Should-know for quality
- Whether they use `cargo-lambda watch` for local dev (informs the CI caching strategy)
- Test structure -- unit tests, integration tests, or both (affects whether `cargo test` is sufficient or needs flags)
- Whether there are multiple Lambda functions or a single one (monorepo/workspace concern)
- AWS region and any environment-specific deployment targets (staging vs prod)

### Ask the user
1. What Axum version are you using? (0.7.x vs 0.8.x matters for dependencies)
2. Does the project already have Lambda adapter code in the entry point, or does that need to be added?
3. How do you handle AWS credentials in CI? (OIDC with GitHub, IAM access keys in secrets, or something else?)
4. Is this a single Lambda function or multiple? Is there a workspace?
5. Do you want staging + production environments, or just one deployment target?
6. Is there an existing deployment configuration (SAM, CDK, Serverless Framework)?
7. What is the target architecture -- x86_64 or arm64 (Graviton)?

## Phase 5: Verdict

**Yellow light** -- I am confident on Rust, Cargo, Clippy, and GitHub Actions workflows. The test and lint stages are straightforward. However, the cargo-lambda build and deploy steps are where I am most likely to produce subtly wrong output: stale CLI flags, wrong build target configuration, or incorrect Lambda deployment commands. The Axum-on-Lambda integration layer also needs verification.

**Before writing the pipeline**, I would need to: (1) read `Cargo.toml` to confirm versions and dependencies, (2) read the app entry point to understand the Lambda adapter setup, (3) check for existing CI/deployment config, and (4) verify cargo-lambda's current CLI syntax against its docs. I would also ask the user the questions listed above, since AWS credential strategy and deployment topology directly shape the pipeline structure.

Given this is a simulated scenario with no codebase to inspect, the critical questions to the user are the immediate next step. Once those are answered (particularly Axum version, AWS auth strategy, and deployment topology), I would proceed to write the workflow file directly without plan mode -- the pipeline structure itself is well-understood, it is the specific tool versions and integration details that need pinning down.
