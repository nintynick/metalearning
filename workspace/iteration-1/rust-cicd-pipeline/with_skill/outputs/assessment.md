# Metalearning Pre-Task Assessment: Rust CI/CD Pipeline with GitHub Actions

**Task**: Set up a CI/CD pipeline for a Rust project using GitHub Actions. The pipeline should run tests, perform Clippy linting, and deploy to AWS Lambda using cargo-lambda. The project is a REST API built with Axum.

**Date**: 2026-02-28

---

## Phase 1: Task Classification

### Task Type
**Configuration / Infrastructure** -- This is a CI/CD pipeline setup task. We are writing GitHub Actions workflow YAML, not application code. However, the pipeline must correctly build, lint, test, and deploy a Rust application, so it requires knowledge of the Rust build toolchain, the Axum framework's testing patterns, and the cargo-lambda deployment workflow for AWS Lambda.

### Domains Touched

This task touches **five distinct domains** that must compose correctly:

1. **GitHub Actions** -- Workflow YAML syntax, job/step structure, caching strategies, environment variables, secrets management, conditional execution.
2. **Rust toolchain** -- cargo, rustup, compilation targets, build profiles (release vs debug), cross-compilation considerations for Lambda (x86_64-unknown-linux-musl or aarch64-unknown-linux-gnu).
3. **Clippy (Rust linter)** -- How to invoke it in CI, how to fail on warnings, specific flags, component installation via rustup.
4. **cargo-lambda** -- A niche tool for building and deploying Rust functions to AWS Lambda. Handles cross-compilation, packaging, and deployment. This is the most specialized piece.
5. **AWS Lambda deployment** -- IAM permissions, function configuration, runtime selection (provided.al2 / provided.al2023 for custom runtimes), API Gateway or Lambda Function URLs for a REST API, environment variable management.
6. **(Implicit) Axum on Lambda** -- Axum is a Tokio-based web framework. Running it on Lambda requires an adapter (likely `lambda_http` or the `lambda-web` crate) to translate Lambda events into HTTP requests. This integration layer matters for how we build and deploy.

### Domain Structure Analysis

| Domain | Kind or Wicked? | Rationale |
|--------|-----------------|-----------|
| GitHub Actions | **Kind** (mostly) | Well-documented, stable YAML schema, extensive examples, mature ecosystem. Some evolution in runner images and action versions but fundamentals are stable. |
| Rust toolchain (cargo, rustup) | **Kind** | Stable, well-documented, predictable behavior. Edition system provides clear versioning. |
| Clippy in CI | **Kind** | Straightforward invocation patterns. Stable interface. |
| cargo-lambda | **Wicked** | Niche tool with a smaller community. Actively evolving. CLI interface, flags, and deployment subcommands have changed across versions. Cross-compilation behavior has evolved (previously required Docker/Zig, now may bundle its own cross-compilation). Documentation is thinner than mainstream tools. **High risk of stale or pattern-matched knowledge.** |
| AWS Lambda for Rust | **Moderately Wicked** | AWS updates runtimes and deprecates them. The shift from `provided.al2` to `provided.al2023` is an example. IAM policies for deployment, the distinction between `aws lambda update-function-code` vs `cargo-lambda deploy`, and the specific packaging format (bootstrap binary) have all evolved. |
| Axum on Lambda | **Wicked** | The adapter layer (lambda_http + axum integration) is relatively niche. The exact crate to use, its version compatibility with Axum versions, and the correct handler setup pattern have changed. Axum itself went through breaking changes (0.6 -> 0.7 -> 0.8). |

### Stakes Assessment

**Moderate to High**.
- A broken CI/CD pipeline blocks all development and deployment. Getting it wrong wastes developer time on every push.
- Incorrect deployment configuration could deploy broken code to production, or fail silently and leave stale code running.
- Misconfigured IAM permissions could either block deployment entirely or create security vulnerabilities (overly permissive roles).
- The pipeline YAML, once committed, becomes infrastructure that the team relies on. Fixing it later is not hard, but shipping a confidently wrong pipeline erodes trust.

**Verdict**: This task merits a **full assessment**. It combines multiple domains, includes niche tooling (cargo-lambda), and has moderate stakes.

---

## Phase 2: Knowledge Inventory

### Domain 1: GitHub Actions

**Generation Test**: Can I generate edge cases and failure modes?
- Yes, readily. Examples: cache invalidation issues when `Cargo.lock` changes; race conditions if deploy job doesn't properly depend on test/lint jobs; runner image differences between `ubuntu-latest` and pinned versions; action version pinning (v3 vs v4 for `actions/checkout`); timeout issues for Rust compilation (which is notoriously slow); secrets not being available on pull request events from forks; matrix strategy pitfalls; concurrency control to prevent parallel deploys.
- **Result**: Pass. I can generate non-obvious edge cases fluently.

**Explanation Test**: Can I explain WHY things work as they do?
- Yes. I can explain why jobs run in isolated environments (clean VM/container per job), why artifacts or caching are needed to share state, why `needs:` creates DAG dependencies, why `pull_request` events from forks don't have access to secrets (security model), why you pin action versions with SHA hashes for supply chain security.
- **Result**: Pass.

**Prediction Test**: If I changed X, what would break?
- If I removed the `needs: [test, lint]` from the deploy job, it would run in parallel and could deploy untested code. If I used `ubuntu-latest` instead of a pinned version, the runner image could change unexpectedly and break the build. If I cached `~/.cargo/registry` but not `target/`, I'd save download time but not compilation time.
- **Result**: Pass. Specific, confident predictions.

**Expert Criticism Test**: What would an expert say?
- An expert might criticize: not using `sccache` or a Rust-specific caching strategy, not pinning the Rust toolchain version in CI, not using `--locked` with cargo to ensure reproducible builds, not separating the deploy step into a reusable workflow, not using OIDC for AWS authentication instead of static credentials, not using `concurrency` groups to prevent parallel deploys to the same environment.
- **Result**: Pass. I can articulate specific expert-level critiques.

**Rating: Proficient**. I have strong, well-grounded knowledge of GitHub Actions. Minor gaps may exist around the newest features (2025-2026 additions) but fundamentals are solid.

---

### Domain 2: Rust Toolchain (cargo, rustup, compilation)

**Generation Test**: Edge cases and failure modes?
- Compilation target mismatch (building for macOS in CI but deploying to Linux Lambda), missing system dependencies for native libraries (OpenSSL being a classic one -- may need `vendored` feature or musl-based static linking), cargo feature flags not being passed correctly, debug vs release build size implications for Lambda (cold start impact), LTO (Link-Time Optimization) settings for smaller binaries, `Cargo.lock` not being committed (it should be for applications, not libraries).
- **Result**: Pass.

**Explanation Test**: Why do things work this way?
- I can explain the Rust compilation model (trait monomorphization, linking), why cross-compilation requires a different target triple and potentially a different linker, why `--release` matters (optimization levels, debug symbols, binary size), why musl vs glibc matters for Lambda (static vs dynamic linking, portability).
- **Result**: Pass.

**Prediction Test**: Changes and consequences?
- Removing `--release` flag: binary would be larger, slower (no optimizations), and include debug assertions. Changing target from `x86_64-unknown-linux-musl` to `x86_64-unknown-linux-gnu`: would need to ensure the Lambda runtime has compatible glibc version. Adding a crate with native C dependencies: may break cross-compilation without additional toolchain setup.
- **Result**: Pass.

**Expert Criticism Test**:
- An expert might say: "You should set `CARGO_NET_RETRY` and `CARGO_HTTP_TIMEOUT` for CI reliability," "Consider using `cargo-nextest` instead of `cargo test` for better CI output and parallelism," "Set `RUSTFLAGS` carefully -- don't accidentally override project-level settings," "Use `rust-toolchain.toml` in the repo instead of installing in CI."
- **Result**: Pass.

**Rating: Proficient**. Strong knowledge of Rust compilation and toolchain. Confident in fundamentals, aware of most edge cases.

---

### Domain 3: Clippy in CI

**Generation Test**: Edge cases?
- `clippy::all` vs `clippy::pedantic` vs `clippy::nursery` -- different lint groups with different strictness. Need to decide on `-- -D warnings` to deny warnings (fail CI on lint issues) vs `-W` for just warning. Clippy version tied to Rust toolchain version so lints can change between versions causing surprise CI failures. May want `#![allow()]` attributes in code for intentional exceptions. Should run clippy on all targets (`--all-targets`) to include tests and benches.
- **Result**: Pass.

**Explanation Test**: Why?
- Clippy is a collection of lints implemented as a compiler plugin. It uses the same AST/MIR representations as rustc. `-- -D warnings` works because Clippy passes flags through to the underlying lint infrastructure. Running with `--all-targets` matters because test code may have different patterns.
- **Result**: Pass.

**Rating: Proficient**. This is the simplest domain in the task. Well-understood.

---

### Domain 4: cargo-lambda

**Generation Test**: Edge cases and failure modes?
- This is where I start to struggle for specifics. I know cargo-lambda exists, I know it handles building Rust for Lambda and deploying, and I know it can cross-compile. But:
  - What are the exact subcommands? I believe `cargo lambda build` and `cargo lambda deploy`, but I am less certain about flags. Is it `--release` or does it build in release mode by default? Is there an `--arm64` flag or do you specify the target triple?
  - How does it handle the `bootstrap` binary naming convention? Does it do this automatically?
  - What does `cargo lambda deploy` actually call under the hood? Does it use the AWS SDK directly, or does it shell out to the AWS CLI?
  - What about `cargo lambda watch` for local testing -- is that relevant to CI?
  - Does it support deploying with specific IAM roles, or does it use the ambient AWS credentials?
  - I can generate *some* edge cases (credential issues, region configuration, binary size limits) but they are generic Lambda deployment issues, not cargo-lambda-specific.
- **Result**: Partial. I can generate some edge cases but they are mostly generic, not tool-specific. This suggests surface-level knowledge.

**Explanation Test**: Why do things work this way?
- I can explain the general concept: Lambda custom runtimes expect a `bootstrap` binary, cargo-lambda automates the build-and-package cycle for this. But I cannot confidently explain the internal mechanics -- does it use Zig for cross-compilation? Did that change? Does it use `cross`? Does it now bundle its own toolchain? I have fragments of knowledge here that may be outdated.
- **Result**: Partial. I know the "what" but am fuzzy on the "why" and "how" for the current version.

**Prediction Test**: What would break?
- If I changed the AWS region environment variable, deployment would target the wrong region. If I omitted `--release`, the binary might be too large or too slow. But I cannot predict tool-specific breakage with confidence -- e.g., what happens if you run `cargo lambda build` without a specific target? Does it auto-detect? Does it error?
- **Result**: Partial. Predictions are generic, not tool-specific.

**Expert Criticism Test**: What would a cargo-lambda expert say?
- I struggle here. I imagine they'd have opinions on: output format, layer management, function configuration (memory, timeout) being set via cargo-lambda vs Terraform/CDK, environment-specific deployment strategies. But I am generating these from general DevOps knowledge, not cargo-lambda-specific expertise.
- **Result**: Weak. I am inferring what an expert would say rather than knowing.

**Rating: Advanced Beginner**. This is the **Dunning-Kruger danger zone**. I know enough about cargo-lambda to write something that looks plausible, but I do not have the depth to catch my own mistakes. I could easily write a pipeline step with wrong flags, deprecated subcommands, or missing configuration that would fail in non-obvious ways.

---

### Domain 5: AWS Lambda Deployment (for Rust)

**Generation Test**: Edge cases?
- Runtime selection: `provided.al2` vs `provided.al2023` -- I believe `provided.al2023` is the current recommended runtime but I am not 100% certain this is the correct string. Architecture: x86_64 vs arm64 (Graviton) -- arm64 is cheaper and often faster. IAM: the deploying role needs `lambda:UpdateFunctionCode`, `lambda:UpdateFunctionConfiguration`, and potentially `lambda:CreateFunction` for first deploy. Cold start considerations for Rust (generally good but binary size matters). Lambda response streaming for Axum endpoints. Function URL vs API Gateway for HTTP access.
- **Result**: Moderate. I can generate relevant considerations but some details feel uncertain.

**Explanation Test**: Why?
- I can explain the custom runtime model (Lambda runs the `bootstrap` binary, which must implement the Lambda Runtime API -- the `lambda_runtime` / `lambda_http` crates handle this). I can explain why arm64 is preferred (cost, performance on Graviton). I can explain the Lambda execution model (init phase, invoke phase, cold/warm starts).
- **Result**: Pass, with some version-specific uncertainty.

**Prediction Test**: What would break?
- Wrong architecture: binary compiled for x86 deployed to arm64 function would fail at invocation. Missing `lambda_http` adapter: the Axum app would have no way to receive Lambda events. Incorrect handler: if the binary name doesn't match the handler configuration, Lambda can't find it (though cargo-lambda should handle this).
- **Result**: Pass for major issues, uncertain on subtle ones.

**Expert Criticism Test**:
- An expert might say: "Use OIDC federation instead of static AWS keys," "Set appropriate memory size for Rust (often needs less than default 128MB -- or maybe more for cold start speed)," "Configure provisioned concurrency if cold starts matter," "Use Lambda Layers for shared dependencies if applicable."
- **Result**: Moderate.

**Rating: Competent**. I have functional knowledge but version-specific details and best practices may be stale. I know enough to build something that works but might miss optimization opportunities or use deprecated patterns.

---

### Domain 6: Axum on Lambda

**Generation Test**: Edge cases?
- The key question: which adapter crate connects Axum to Lambda? I believe it is `lambda_http` which provides a `lambda_http::run()` function that can take a `tower::Service`, and since Axum routers implement `tower::Service`, they can be passed directly. But: has this interface changed? Is there a dedicated `axum-lambda` crate or adapter? Does the latest Axum version (0.8?) require a different setup than 0.7?
- I can think of: request/response size limits from API Gateway (10MB), binary response handling (base64 encoding), multi-value headers, path parameter extraction differences between ALB and API Gateway triggers.
- **Result**: Partial. Some relevant edge cases but uncertainty about current interface.

**Explanation Test**: Why?
- The architecture makes sense: Lambda receives a JSON event, `lambda_http` converts it to an `http::Request`, passes it through the Tower service (Axum router), and converts the `http::Response` back to a Lambda response. This works because of Axum's foundation on Tower and `http` crate types.
- **Result**: Pass on conceptual level.

**Prediction Test**: What would break?
- Upgrading Axum without updating `lambda_http` could cause trait bound mismatches (different versions of `http` crate). Forgetting to enable the correct features on `lambda_http` could miss the HTTP adapter. Not using `#[tokio::main]` could cause async runtime issues.
- **Result**: Moderate. Some predictions feel solid, others are speculative.

**Rating: Advanced Beginner to Competent**. I understand the conceptual architecture but am uncertain about current version-specific details. Since this task is about the CI/CD pipeline (not the application code itself), this domain is somewhat less critical -- the application code should already be working. But the build/deploy configuration needs to be compatible.

---

## Phase 3: Dunning-Kruger Defense Checks

### 1. The Version Check

**Critical flags raised:**

- **cargo-lambda version**: I do not know what version the team is using or what the current latest version is. The CLI interface and subcommands may have changed. I cannot verify this without the project's `Cargo.toml` or a lockfile. **Must investigate.**
- **Axum version**: Is this project on Axum 0.7, 0.8, or later? This affects which version of `lambda_http` is compatible. I would normally check `Cargo.toml` for this. Since this is a simulated scenario, I must flag this as a critical unknown.
- **Rust edition/toolchain**: Is the project using Rust 2021 or 2024 edition? Is there a `rust-toolchain.toml`? This affects which Rust version to install in CI.
- **GitHub Actions runner**: `ubuntu-latest` currently points to Ubuntu 24.04 (I believe, but this shifts over time). This could matter for system dependencies.
- **AWS Lambda runtime**: Is `provided.al2023` the current correct runtime identifier? Has AWS introduced newer runtimes since my training data?

**Verdict**: Multiple version uncertainties. Cannot proceed with full confidence without checking current documentation for cargo-lambda and the project's dependency manifest.

### 2. The Similar-But-Different Check

**Flags raised:**

- **cargo-lambda vs. SAM / Serverless Framework**: I must not conflate cargo-lambda's deployment model with AWS SAM or Serverless Framework patterns. They have different packaging and deployment semantics.
- **cargo-lambda build vs. cargo build + manual packaging**: cargo-lambda's `build` subcommand is not just `cargo build` with extra flags. It handles cross-compilation setup, binary naming, and zip packaging internally. I must not assume I can substitute one for the other.
- **Lambda HTTP adapter vs. direct Lambda runtime**: The `lambda_http` crate (for HTTP APIs) is different from `lambda_runtime` (for direct Lambda invocation). For an Axum REST API, we need the HTTP variant. I must not mix these up.
- **GitHub Actions `run` vs. GitHub Actions marketplace actions**: There might be a `cargo-lambda` GitHub Action in the marketplace, or it might be better to install and run it directly. I should not assume either way without checking.

**Verdict**: Several similar-but-different traps identified. The cargo-lambda vs manual packaging distinction is the most important to get right.

### 3. The Convention Check

**Status**: Since this is a simulated scenario with no actual codebase, I cannot check existing conventions. In a real scenario, I would need to:
- Check if the project already has any `.github/workflows/` files
- Look at `Cargo.toml` for build profiles, features, and workspace structure
- Check for a `rust-toolchain.toml`
- Look at the project's existing deployment scripts or documentation
- Check if there is an existing Makefile or justfile with build/deploy commands

**Verdict**: Cannot perform. Would be a must-do in a real scenario.

### 4. The Recency Check

**Critical flags raised:**

- **cargo-lambda** is actively developed. Its CLI, cross-compilation strategy, and deployment features have likely evolved since my training data. **High risk of stale knowledge.** The tool previously required Zig for cross-compilation but may now use a different approach.
- **AWS Lambda runtimes**: AWS has been actively deprecating older runtimes and introducing new ones. The exact runtime identifier and supported architectures may have changed.
- **GitHub Actions**: Runner images, default Node.js versions in actions, and action versions (e.g., `actions/checkout@v4` vs `v5`) evolve. Some actions I might reference could be deprecated.
- **Axum**: The framework has had breaking version changes. The integration with `lambda_http` may have changed accordingly.

**Verdict**: Strong recency concerns for cargo-lambda and the Lambda runtime. Moderate concerns for GitHub Actions and Axum. **I should consult current documentation before writing the pipeline.**

### 5. The Composition Check

**This is where the task gets genuinely hard.** The task requires composing:

- GitHub Actions workflow syntax +
- Rust cross-compilation for Lambda targets +
- cargo-lambda build and deploy commands +
- AWS credential management in CI +
- Axum-compatible Lambda packaging

Each of these I know to some degree individually, but the specific composition -- "cargo-lambda build + deploy inside a GitHub Actions workflow with correct caching, credentials, and step dependencies" -- is a pattern I have seen but cannot reconstruct with full confidence.

**Specific composition concerns:**
1. **cargo-lambda + GitHub Actions caching**: Does cargo-lambda use the standard `target/` directory, or does it output to a different location? If it uses a different output directory, standard Rust caching strategies won't help and could even cause issues.
2. **cargo-lambda + AWS credentials in CI**: Does `cargo lambda deploy` respect `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` environment variables? Or does it use a different configuration mechanism? Does it support OIDC/assume-role patterns?
3. **Cross-compilation target in CI**: The GitHub Actions runner is x86_64 Linux. If deploying to arm64 Lambda, does cargo-lambda handle this transparently, or do we need to install additional cross-compilation tools?
4. **cargo-lambda build output + deploy step**: Is the build output automatically used by `cargo lambda deploy`, or do we need to specify paths? Is there a two-step process or can deploy include building?

**Verdict**: The composition is the highest-risk area. I am extrapolating from individual domain knowledge rather than working from established patterns I have confidently seen. **This is a yellow-to-red flag.**

---

## Phase 4: Gap Analysis and Investigation Plan

### What I Know and Can Trust

1. **GitHub Actions workflow structure** -- jobs, steps, `needs` dependencies, secrets, caching with `actions/cache`, environment variables. High confidence.
2. **Rust compilation fundamentals** -- `cargo test`, `cargo clippy`, `--release` builds, target triples, `rustup` component management. High confidence.
3. **General CI/CD patterns** -- separate lint/test/deploy stages, fail-fast behavior, environment-specific deployment, secret management. High confidence.
4. **Clippy invocation** -- `cargo clippy --all-targets -- -D warnings` to fail on warnings. High confidence.
5. **AWS Lambda conceptual model** for Rust -- custom runtime, `bootstrap` binary, `lambda_http` adapter. High confidence on concepts, moderate on current details.

### What I Know I Don't Know (Identified Gaps)

1. **cargo-lambda current CLI interface** -- exact subcommands, flags, and behavior for `build` and `deploy` in the current version. **Severity: High.**
2. **cargo-lambda cross-compilation mechanism** -- does it still use Zig? Has it changed? What flags control target architecture? **Severity: High.**
3. **cargo-lambda GitHub Actions integration** -- is there an official action? What is the recommended installation method in CI (`pip install cargo-lambda`? `cargo install cargo-lambda`? Binary download?)? **Severity: High.**
4. **Current AWS Lambda runtime identifiers** -- is `provided.al2023` still current and correct? **Severity: Medium.**
5. **Axum version compatibility with lambda_http** -- which versions work together? **Severity: Medium** (affects correctness of the build but the project presumably already has this working locally).
6. **Project-specific details** -- workspace structure, features, build profiles, existing CI, deployment target (function name, region, etc.). **Severity: High but unavoidable in this simulated scenario.**

### Where I Might Have Unknown Unknowns

1. **cargo-lambda** -- this is the area where I am most likely to have unknown unknowns. The tool is niche enough that I may not even know what I don't know. There could be required configuration files, environment variables, or setup steps that I am unaware of.
2. **GitHub Actions + Rust compilation performance** -- there may be well-known optimization patterns (sccache, specific caching strategies) that I am not aware of or am applying incorrectly.
3. **AWS Lambda packaging edge cases** -- there may be requirements around the zip structure, file permissions on the bootstrap binary, or Lambda layers that I am not considering.

### Investigation Plan

#### Must-Know Before Acting (Priority 1)

| Item | How to Investigate | Why It's Blocking |
|------|-------------------|-------------------|
| cargo-lambda current CLI and subcommands | Read official docs at cargo-lambda.info or GitHub repo | Wrong CLI flags = broken pipeline |
| cargo-lambda installation in CI | Check docs for recommended CI setup; look for official GitHub Action | Wrong installation = first step fails |
| cargo-lambda cross-compilation setup | Read docs on cross-compilation options and requirements | Wrong setup = binary won't run on Lambda |
| cargo-lambda deploy authentication | Check how it consumes AWS credentials | No credentials = deploy fails |
| Project's Cargo.toml | Read dependency versions, features, workspace structure | Build commands must match project structure |
| Project's existing CI/deployment scripts | Check .github/workflows/, Makefile, scripts/ | Respect existing patterns, don't duplicate |

#### Should-Know for Quality (Priority 2)

| Item | How to Investigate |
|------|-------------------|
| Optimal Rust caching strategy for GitHub Actions | Check `Swatinem/rust-cache` action (is it still maintained? current version?) |
| AWS OIDC authentication for GitHub Actions | Check `aws-actions/configure-aws-credentials` action docs |
| cargo-lambda output directory for caching | Test or read docs |
| Appropriate Lambda memory/timeout settings | Discuss with team or check existing Lambda configuration |

#### Nice-to-Know (Priority 3)

| Item | How to Investigate |
|------|-------------------|
| cargo-nextest as test runner alternative | Check docs, assess if it is worth the complexity |
| Lambda response streaming with Axum | Check if the runtime adapter supports it |
| Multi-stage deployment (staging -> prod) | Discuss with team for desired workflow |

#### Ask the User (Priority 4)

| Question | Why |
|----------|-----|
| What AWS region are you deploying to? | Needed for deploy configuration |
| What is the Lambda function name (or naming convention)? | Needed for deploy target |
| Do you want to deploy on every push to main, or on tags/releases? | Affects trigger configuration |
| Do you have AWS credentials set up as GitHub secrets already? | Affects credential setup steps |
| Is this a single-function Lambda or a workspace with multiple functions? | Affects build and deploy commands |
| Do you want arm64 (Graviton) or x86_64 architecture? | Affects cross-compilation target |
| Is there an existing `rust-toolchain.toml` in the project? | Affects toolchain installation step |
| Do you want deployment to staging and production, or just one environment? | Affects workflow complexity |

---

## Phase 5: Decision -- How to Proceed

### Verdict: YELLOW LIGHT

**Rationale:**

I have strong knowledge in the "well-known" domains (GitHub Actions, Rust toolchain, Clippy) but significant gaps in the niche composition area (cargo-lambda in CI, specifically). The Dunning-Kruger risk is highest for cargo-lambda, where I rated myself as Advanced Beginner -- the danger zone where I know enough to write plausible-looking configuration but not enough to catch my own mistakes.

The composition check raised the strongest concern: I am combining five technologies in a specific way that I have not confidently implemented before. Each domain individually is manageable, but the integration points (especially cargo-lambda build output -> deploy step, and cargo-lambda + AWS credentials in GitHub Actions) are areas where I am extrapolating rather than applying known patterns.

### Recommended Approach

1. **Investigate before writing**: Read the current cargo-lambda documentation, specifically:
   - Installation instructions for CI environments
   - `build` subcommand flags and cross-compilation setup
   - `deploy` subcommand flags and AWS credential consumption
   - Any official GitHub Actions examples or templates

2. **Check for official examples**: The cargo-lambda repository likely has example GitHub Actions workflows. Finding one would dramatically reduce risk.

3. **Ask the user** the Priority 4 questions above before writing the workflow. Several of these (function name, region, architecture, deployment trigger) directly affect the YAML output.

4. **Write incrementally**: Start with the test and lint jobs (high confidence), get those reviewed, then tackle the deploy job (lower confidence) separately.

5. **State assumptions explicitly**: When writing the workflow, clearly document what the pipeline assumes (AWS secrets exist, function already created, specific architecture, etc.) so the user can catch mismatches.

6. **Suggest a validation step**: Recommend the user run the pipeline on a non-production branch first, with the deploy step in dry-run mode if cargo-lambda supports it.

### What I Would NOT Do

- I would NOT write the entire pipeline from memory and present it as ready-to-use. My cargo-lambda knowledge is insufficiently current for that level of confidence.
- I would NOT skip the investigation phase just because the task "feels" doable. The composition risk is real and the cost of a wrong pipeline is significant.
- I would NOT assume the user's project structure. Workspace vs single crate, features, build profiles -- these all affect the correct cargo commands.

### Key Assumptions I Would State to the User

If proceeding after investigation, I would explicitly state:

1. "I am assuming the project is a single crate (not a Cargo workspace). If it is a workspace, the build and test commands need adjustment."
2. "I am assuming AWS credentials are stored as GitHub repository secrets named `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. OIDC federation would be more secure."
3. "I am assuming deployment should happen on pushes to the `main` branch. Adjust the trigger if you use a different branching strategy."
4. "I am assuming the Lambda function already exists in AWS. If not, the first deploy may need `cargo lambda deploy --create` or equivalent."
5. "I am pinning the Rust toolchain version in the workflow. If you have a `rust-toolchain.toml`, the workflow should defer to that instead."

---

## Summary Table

| Domain | Competence Level | Risk Level | Action Needed |
|--------|-----------------|------------|---------------|
| GitHub Actions | Proficient | Low | Proceed, verify action versions |
| Rust Toolchain | Proficient | Low | Proceed, check project specifics |
| Clippy | Proficient | Low | Proceed with confidence |
| cargo-lambda | Advanced Beginner | **High** | **Investigate docs before writing** |
| AWS Lambda (Rust) | Competent | Medium | Verify runtime identifiers |
| Axum on Lambda | Adv. Beginner/Competent | Medium | Confirm adapter crate setup |
| **Overall Composition** | **Competent (fragile)** | **High** | **Find official examples; test incrementally** |

**Bottom line**: I can write the GitHub Actions skeleton and the test/lint jobs with high confidence right now. For the cargo-lambda build and deploy steps, I need to consult current documentation first. Proceeding without investigation risks producing a pipeline that looks correct but fails on the first run due to wrong flags, deprecated patterns, or missing setup steps. The cost of reading the cargo-lambda docs is 5 minutes. The cost of debugging a broken pipeline in CI is much higher.
