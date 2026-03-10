# Metalearning Assessment: Payment Double-Charge Bug

**Task type**: Bug fix -- diagnosing and resolving intermittent double-charges in a payment processing module.

**Domains touched**: Python, Stripe Python SDK, payment idempotency patterns, this codebase's architecture.

**Domain structure**: Mixed. Python and Stripe's SDK are **kind domains** (stable, well-documented). But double-charge bugs are a **wicked sub-domain** -- the root causes are varied (retries, race conditions, webhook replay, missing idempotency keys, network timeouts misinterpreted as failures), and pattern-matching from generic examples can lead to confidently wrong fixes.

**Stakes**: **High**. A bad fix means real customers get charged twice with real money. An incomplete fix means the bug persists silently. Irreversible financial impact.

## Knowledge Inventory

| Domain | Level | Key Concern | Path |
|--------|-------|-------------|------|
| Python 3.x | Proficient | None | Fast |
| Stripe Python SDK | Competent | API surface is version-sensitive; idempotency key handling has changed across versions | Deep |
| Payment idempotency patterns | Competent | Know the concepts but edge cases (retry storms, partial failures, webhook dedup) need verification against Stripe's current behavior | Deep |
| Race conditions / concurrency | Competent | Can reason about them, but need to see how this code handles concurrent requests (async? celery? threading?) | Deep |
| This codebase | Novice | Never seen it | Deep |

### Deep Assessment: Stripe SDK

- **Generation test**: Can generate specific edge cases -- e.g., idempotency key reuse with different parameters returning cached result, `stripe.error.IdempotencyError`, network timeout where charge succeeds server-side but client sees failure and retries, webhook `charge.succeeded` arriving before API response. Passes.
- **Explanation test**: Can explain why idempotency keys must be scoped per-intent (not per-request) and why retry-without-idempotency is the classic double-charge vector. Passes.
- **Prediction test**: If they upgrade from stripe-python 5.x to 7.x, automatic retries behavior changed. If they're relying on the SDK's built-in retry and also doing application-level retry, that's a double-charge vector. Specific enough.
- **Expert criticism**: A payments engineer would ask: Are you checking for all the ways a charge can be initiated (API call, webhook handler re-processing, queued job retry)? Are you considering the database transaction boundary relative to the Stripe API call? Am I sure I'm not just cargo-culting an idempotency key fix when the real issue is a missing database lock or a webhook handler that's not idempotent?

**Verdict on Stripe SDK**: Competent. I know enough to investigate but need to verify the SDK version and see the actual code patterns before prescribing a fix.

## Defense Checks

- **Version Check** -- FLAGGED. Must read `requirements.txt` / `pyproject.toml` / `Pipfile` to determine stripe-python version. Stripe SDK v5+ introduced automatic retries with configurable `max_network_retries`. If this project uses an older version, the retry behavior is entirely application-controlled. If newer, both layers might be retrying. This is the single most likely root cause vector.
- **Similar-But-Different Check** -- FLAGGED. "Double charge" could mean multiple things: duplicate `Charge.create()` calls, duplicate `PaymentIntent.confirm()` calls, or webhook-triggered fulfillment running twice. The fix differs completely depending on which Stripe API pattern is in use (Charges API vs PaymentIntents API). Must verify which one `charge.py` uses before assuming.
- **Convention Check** -- FLAGGED. Need to read 2-3 files in the payments module to understand error handling patterns, whether there's a retry decorator, whether there's a transaction/lock layer, and how idempotency keys (if any) are generated.
- **Recency Check** -- Stripe SDK is actively developed. My knowledge of the exact API surface could be stale by a minor version. The concepts are stable but the defaults (e.g., `max_network_retries` default changed from 0 to 2) matter here.
- **Composition Check** -- The interaction between Stripe SDK retries, application-level retries (Celery? tenacity? custom?), and database state is the most dangerous composition point. This is exactly where double-charges hide.

## Investigation Plan

### Must-know before acting
1. **`requirements.txt` / `pyproject.toml`** -- Stripe SDK version. This determines retry defaults and available API surface.
2. **`src/payments/charge.py`** -- The actual charge flow. What Stripe API is called (Charges vs PaymentIntents)? Is there an idempotency key? Is there retry logic? What happens on exception?
3. **`src/payments/`** -- List all files. Look for retry decorators, webhook handlers, Celery tasks, or anything that could trigger a charge from multiple paths.
4. **Database models for payments** -- Is there a "charge attempted" / "charge completed" state machine? Is it checked before calling Stripe?

### Should-know for quality
5. **Test files for payments** -- What scenarios are already tested? Are there tests for retry/idempotency?
6. **Logging/monitoring** -- How are double-charges being detected? Logs, Stripe dashboard, customer reports? This tells us the symptom pattern.
7. **Stripe client initialization** -- Is `max_network_retries` configured? Is there a global Stripe config?

### Ask the user
8. How are the double-charges being detected -- customer reports, monitoring, Stripe dashboard?
9. Is there a pattern to when they occur -- high traffic, specific endpoints, specific payment methods?
10. Is there a queue/worker system (Celery, RQ, etc.) involved in payment processing?

## Verdict

**Yellow light** -- I'm confident in Python and the conceptual patterns around payment idempotency, but I need to verify the Stripe SDK version (retry defaults are version-dependent), determine which Stripe API pattern is in use (Charges vs PaymentIntents), and understand this codebase's retry/concurrency architecture before I can diagnose the root cause. The most common double-charge vectors are: (1) application-level retry on top of SDK auto-retry, (2) missing or improperly scoped idempotency keys, (3) non-idempotent webhook handlers, and (4) missing database-level guards. But I cannot prescribe a fix without seeing the code.

Let me start by reading the dependency manifest to check the Stripe version, then `src/payments/charge.py`, then listing the rest of the payments module.
