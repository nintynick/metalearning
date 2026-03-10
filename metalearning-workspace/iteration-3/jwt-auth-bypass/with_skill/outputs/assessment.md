# Metalearning Assessment: JWT Token Revocation After Password Change

> Security fix — high stakes. The "ASAP" pressure makes this assessment more important, not less. A rushed patch that appears to work but leaves edge cases is worse than no patch.

## Phase 1: Task Classification

| Dimension | Value |
|---|---|
| **Task type** | Security bug fix — token invalidation gap |
| **Domains** | JWT architecture, Go (`golang-jwt`), token revocation patterns, authentication lifecycle |
| **Domain structure** | **Wicked** — security domains punish silently; a fix that passes tests can still be exploitable |
| **Stakes** | **Critical** — active vulnerability; compromised accounts stay accessible post-password-reset |

**Core problem:** JWTs are stateless by design. A signed token remains valid until expiry unless you add a stateful revocation layer. The current code almost certainly validates the signature and `exp` claim but has no mechanism to reject tokens issued before a password change.

## Phase 2: Knowledge Inventory

| Domain | Rating | Basis |
|---|---|---|
| JWT spec (RFC 7519) | Proficient | Can generate: header/payload/signature structure, `iat`/`exp`/`nbf` claims, statelessness tradeoff, why revocation is inherently hard |
| Token revocation patterns | Proficient | Can enumerate: deny-list (token ID or hash), `password_changed_at` vs `iat` comparison, token family rotation, short-lived access + refresh token split |
| Go language | Competent | Comfortable with standard patterns, interfaces, middleware; not daily driver |
| `golang-jwt/jwt/v5` | Competent | Know the `Parse`, `Claims`, `RegisteredClaims`, `SigningMethod` API shape; would want to verify current validator/parser options API |
| This codebase conventions | **Novice** | Have not read the code yet |

Fast-path on JWT/revocation (Proficient). Deep-check needed on `golang-jwt` API specifics and codebase conventions.

## Phase 3: Dunning-Kruger Defense Checks

| Check | Flag | Note |
|---|---|---|
| **Version** | :yellow_circle: | Need to read `go.mod` — `golang-jwt` v4 vs v5 have different APIs (`MapClaims` vs `RegisteredClaims`, parser option changes). Writing v5 code against a v4 dep would silently compile but behave wrong. |
| **Similar-But-Different** | :yellow_circle: | Token deny-lists vs refresh-token rotation are distinct patterns solving the same problem differently. Must confirm which (if any) revocation mechanism already exists before adding another. |
| **Convention** | :red_circle: | Have not read any files in this codebase. Need to see `jwt_handler.go`, the middleware chain, how claims are structured, and where user data (especially `password_changed_at`) is stored/accessed. |
| **Recency** | :yellow_circle: | `golang-jwt` is actively maintained. v5 introduced breaking changes to parsing and validation. Must verify installed version. |
| **Composition** | :green_circle: | JWT + password-change invalidation is a well-established pattern. No exotic combination here. |

## Phase 4: Investigation Plan

**Must-know (before writing any code):**
1. Read `go.mod` — confirm `golang-jwt` version (v4 vs v5)
2. Read `src/auth/jwt_handler.go` — current claims struct, signing logic, validation logic
3. Find the password-change handler — does the user model already track `password_changed_at`?
4. Read 2-3 files that import `jwt_handler` — understand middleware integration and how claims propagate

**Should-know:**
5. Check if a token deny-list, refresh token table, or session store already exists
6. Look for existing `iat` claim usage in token creation
7. Review database schema or ORM model for the user entity

**Ask the user (if investigation doesn't answer):**
- Is there a preference for revocation strategy? (deny-list vs `iat` < `password_changed_at` check vs short-lived tokens + refresh rotation)
- Are there infrastructure constraints? (e.g., no Redis available for a deny-list)
- Is there a refresh token flow already, or only single access tokens?

## Phase 5: Verdict

**YELLOW LIGHT** — I have strong domain knowledge of the vulnerability pattern and proven fix strategies, but I have zero codebase context. The fix shape is clear (compare `iat` against `password_changed_at` during validation, or implement a token deny-list), but the implementation must fit this codebase's conventions, version, and existing architecture.

**Transition to action:** Reading `go.mod` and `src/auth/jwt_handler.go` now. The likely fix is a 10-30 line change to the token validation function, but I will not write a single line until I have confirmed the library version, current claims structure, and where `password_changed_at` (or equivalent) lives.
