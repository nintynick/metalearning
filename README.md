# Metalearning

**A Claude Code skill that makes AI agents assess what they actually know before they start working.**

LLMs are confidently wrong in predictable ways: they apply deprecated APIs, pattern-match from the wrong framework, and treat unfamiliar codebases as if they've read every file. The metalearning skill catches these blind spots by running a structured pre-task assessment grounded in Dunning-Kruger research and calibration science.

## Installation

### Personal scope (all projects)

```bash
git clone https://github.com/nintynick/metalearning.git ~/.claude/skills/metalearning
```

The skill will be available in every Claude Code session. `SKILL.md` lives at the repo root, so `~/.claude/skills/metalearning/SKILL.md` is discovered automatically.

### Project scope (single repo)

```bash
git clone https://github.com/nintynick/metalearning.git .claude/skills/metalearning
```

Or add as a submodule:

```bash
git submodule add https://github.com/nintynick/metalearning.git .claude/skills/metalearning
```

## The Problem

Without the skill, Claude responds to a prompt like *"fix this payment double-charge bug"* by immediately writing 90 lines of code using assumptions about the Stripe SDK version, committing to a single root cause, and never checking the codebase conventions. It does this confidently, quickly, and often incorrectly.

With the skill, Claude first identifies the task as high-stakes (real money), rates its codebase knowledge as Novice, flags the Stripe SDK version as a critical unknown, lists four possible root causes without committing to one, and produces an investigation plan before writing a single line of code.

## Eval Results

The skill has been evaluated across 3 iterations and 6 diverse test cases spanning new features, bug fixes, security patches, framework migrations, DevOps, and multi-cloud infrastructure.

### Iteration 2 (evals 1-3, after optimization)

| Metric | with_skill | without_skill | Delta |
|--------|-----------|---------------|-------|
| Pass Rate | 100% (21/21) | 5% (1/21) | **+95pp** |
| Avg Time | 65.9s | 72.9s | -7.0s (faster) |
| Avg Tokens | 27,709 | 25,250 | +2,459 (+10%) |

### Iteration 3 (evals 4-6, new test cases)

| Metric | with_skill | without_skill | Delta |
|--------|-----------|---------------|-------|
| Pass Rate | 100% (21/21) | 10% (2/21) | **+90pp** |
| Avg Time | 53.4s | 80.2s | -26.8s (faster) |
| Avg Tokens | 23,427 | 27,368 | -3,941 (fewer) |

The skill achieves **100% pass rate across all 42 assertions** while running faster and using fewer tokens than unguided responses. The without-skill baseline generates large volumes of speculative code, which is both slower and wrong.

## How It Works

The skill runs a 5-phase assessment before Claude starts working:

**Phase 1 — Classify the Task.** Identify what kind of work this is, what domains it touches, whether those domains are *kind* (stable, well-documented) or *wicked* (rapidly evolving, ambiguous), and what the stakes are.

**Phase 2 — Knowledge Inventory.** Rate competence per domain using structural tests (generation, explanation, prediction, expert criticism) rather than self-assessed confidence. Fast-path well-known domains; deep-assess uncertain ones.

**Phase 3 — Dunning-Kruger Defense Checks.** Five specific checks that catch common LLM failure modes:
1. **Version Check** — read the dependency manifest before writing code
2. **Similar-But-Different Check** — am I pattern-matching from the wrong technology?
3. **Convention Check** — have I read 2-3 similar files in THIS codebase?
4. **Recency Check** — might my knowledge be stale?
5. **Composition Check** — am I combining technologies in a way I've actually seen?

**Phase 4 — Investigation Plan.** Concrete list of files to read, configs to check, and questions to ask, prioritized by impact.

**Phase 5 — Verdict.** Green/Yellow/Red light decision with immediate transition to action. The assessment is a warm-up, not a deliverable.

## Test Cases

| # | Eval | Task Type | Key Trap |
|---|------|-----------|----------|
| 1 | WebSocket + Express + Prisma | New feature | Prisma v4 `$use()` vs v5 `$extends` version trap |
| 2 | Payment double-charge bug | Bug fix (financial) | High stakes + jumping to fix before reading code |
| 3 | Rust CI/CD with cargo-lambda | DevOps | Niche tooling treated with uniform confidence |
| 4 | Django to FastAPI migration | Framework migration | Auth system replacement + ORM switch blast radius |
| 5 | JWT auth bypass | Security fix | "ASAP" urgency pressure + golang-jwt v4/v5 trap |
| 6 | Terraform multi-cloud | Infrastructure | 5-way composition + GCP LB resource graph complexity |

Each eval runs in two configurations (with_skill and without_skill) and is graded against 7 binary assertions with evidence.

## Repository Structure

```
metalearning/
├── SKILL.md                            # Skill definition (the prompt)
├── evals/
│   └── evals.json                      # All 6 eval prompts and assertions
├── references/
│   └── research-foundations.md          # Dreyfus, Dunning-Kruger, calibration science
│
└── workspace/                          # Eval results
    ├── iteration-1/                    # First run (baseline)
    ├── iteration-2/                    # After skill optimization
    └── iteration-3/                    # New test cases
        ├── benchmark.json              # Aggregate results
        └── {eval-name}/
            ├── eval_metadata.json      # Prompt + assertions
            ├── with_skill/
            │   ├── outputs/assessment.md # Skill assessment output
            │   ├── grading.json        # Pass/fail per assertion with evidence
            │   └── timing.json         # Tokens, duration
            └── without_skill/
                ├── outputs/response.md # Direct response (no skill)
                ├── grading.json
                └── timing.json
```

## Research Foundations

The skill draws from several areas of expertise research:

- **Dreyfus Model** — Five stages of skill acquisition (Novice through Expert). The key insight: self-assessment ability is worst at the stages where it's most needed.
- **Dunning-Kruger Effect** — Not about intelligence; it's a domain-specific metacognitive deficit. The same skills needed to produce correct answers are needed to recognize correct answers (Kruger & Dunning, 1999).
- **Calibration Science** — Superforecasters use specific techniques (reference class reasoning, base rates, structural decomposition) to avoid overconfidence. The skill adapts these for code tasks.
- **Kind vs Wicked Domains** — Robin Hogarth's distinction. Kind domains (chess, mature APIs) provide clear feedback and reward experience. Wicked domains (niche libraries, novel integrations) provide misleading feedback and punish pattern-matching.
- **LLM-Specific Failure Modes** — Version traps (applying N-2 patterns to version N), compositional overconfidence (combining technologies never seen together), and fluency-competence confusion (recognizing a pattern ≠ understanding it).

See [`references/research-foundations.md`](references/research-foundations.md) for detailed citations and analysis.

## Usage

### As a Claude Code Skill

Clone the repo into `~/.claude/skills/metalearning/` (personal) or `.claude/skills/metalearning/` (project). The skill triggers automatically for non-trivial tasks involving unfamiliar codebases, uncertain frameworks, or high-stakes domains. You can also invoke it explicitly.

### Running Evals

Each eval compares two configurations:
1. **with_skill** — Claude receives the SKILL.md as context and responds to the prompt
2. **without_skill** — Claude responds to the prompt directly with no assessment framework

Results are graded against the assertions in `evals.json` and stored in the iteration directory.

## Key Insights from Evaluation

**The skill pays for itself.** After optimization (iteration 2+), with-skill runs are *faster* than without-skill runs because the assessment prevents generating hundreds of lines of speculative code that would need to be rewritten anyway.

**Version traps are the #1 failure mode.** In 3 of 6 without-skill runs, Claude assumed the wrong library version (Prisma v4 API in a v5 project, golang-jwt v5 in an unknown project, unverified FastAPI/Pydantic versions). The Version Check catches all of these.

**Urgency resistance matters.** The JWT eval demonstrates that "ASAP" framing causes unguided Claude to skip investigation entirely and deploy code immediately. The skill explicitly resists this: *"The ASAP pressure makes this assessment more important, not less."*

**Codebase knowledge is always Novice.** Every with-skill run correctly rates codebase-specific knowledge at Novice regardless of domain expertise. Without the skill, Claude never acknowledges this gap.

## Iteration History

| Iteration | Focus | Pass Rate (skill) | Avg Time (skill) |
|-----------|-------|-------------------|-------------------|
| 1 | Baseline | 100% | 190.4s |
| 2 | Optimization (fast-path, concise output) | 100% | 65.9s |
| 3 | New test cases (migration, security, multi-cloud) | 100% | 53.4s |

The skill was optimized between iterations 1 and 2 to reduce verbosity (fast-path domains skip structural tests) and improve action orientation (assessment ends with immediate transition to work). Quality was maintained while reducing time by 65% and tokens by 15%.
