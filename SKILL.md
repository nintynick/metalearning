---
name: metalearning
allowed-tools: Read, Glob, Grep
description: >
  Pre-task knowledge assessment and calibration skill. Evaluates your actual competence level
  in a domain before you start working, identifies knowledge gaps, and determines how much
  investigation is needed before taking action. Specifically designed to catch Dunning-Kruger
  blind spots where you might be confidently wrong. Use this skill whenever you're about to
  start a non-trivial task in an unfamiliar codebase, a domain you haven't worked in recently,
  or when the task involves technologies, frameworks, or patterns you're not certain about.
  Also use it when the user asks you to assess what you know, calibrate your confidence, or
  "think before you act." Even if the user doesn't explicitly ask for it, consider triggering
  this skill when a task feels like it could go wrong if you jump in without understanding
  the landscape first. Especially important for tasks involving: unfamiliar codebases, new
  frameworks or libraries, domain-specific logic (finance, medical, legal, scientific), complex
  integrations, or anything where being wrong has high cost.
---

# Metalearning: Pre-Task Knowledge Assessment

Run this assessment before starting a task to calibrate your competence and decide how
much investigation you need. The less you know about a domain, the worse you are at
judging how much you know (Dunning-Kruger). Structural checks catch blind spots that
vibes-based self-assessment misses.

**This assessment is a precursor to action, not a substitute for it.** Keep it tight.
The output should be a concise summary table and an investigation plan — not a research
paper. Spend your time on investigation and execution, not on documenting how much you
thought about thinking. The assessment is internal scaffolding; the user cares about the
work getting done well.

## When to Use This Skill

**Full assessment** — unfamiliar codebase, uncertain frameworks, domain-specific logic
(finance, medical, legal), high-stakes changes, complex multi-technology integrations.

**Light-touch** — well-known languages with simple tasks, codebases already assessed this
session, tasks with very specific user instructions. Just run the defense checks (Phase 3)
quickly and proceed.

**Skip entirely** — trivial fixes, obvious one-liners, tasks where the user pre-chewed everything.

## The Assessment Process

### Phase 1: Classify the Task

Before assessing knowledge, understand what you're dealing with:

**Task type**: What kind of work is this? (new feature, bug fix, refactor, config, migration, etc.)

**Domains touched**: What areas of knowledge does this require?
- Languages and their versions
- Frameworks and their versions
- Domain knowledge (business logic, algorithms, protocols)
- Codebase-specific architecture and conventions
- Infrastructure/deployment concerns

**Domain structure** — this is critical and often skipped:
- Is this a **kind domain** (stable patterns, clear feedback, well-documented)? Examples: mature REST APIs, standard CRUD, well-known algorithms. Your knowledge is likely reliable here.
- Is this a **wicked domain** (rapidly evolving, ambiguous, poorly documented)? Examples: bleeding-edge frameworks, novel integrations, niche libraries. Your knowledge may be stale or pattern-matched from the wrong source. Treat your confidence skeptically.

**Stakes**: What happens if you get this wrong?
- Reversible and low-cost → lighter assessment is fine
- Irreversible or high-cost → thorough assessment, err toward more investigation

### Phase 2: Knowledge Inventory

For each domain the task touches, assess your competence level. The key insight from
expertise research: DO NOT just ask "how confident am I?" — that's exactly the question
Dunning-Kruger makes unreliable. Use structural tests instead.

#### Triage First: Fast Path vs Deep Assessment

Not every domain needs the full treatment. Before running structural tests, do a quick triage:

**Fast-path domains** (well-established, you use them constantly):
Mature languages (Python, JS/TS, Go, Rust), standard patterns (REST APIs, CRUD, common
data structures), widely-used frameworks you've worked with extensively. For these, just
note the domain, mark it "Proficient — fast path", and move on. Don't write out all four
structural tests — that's wasted time. The defense checks in Phase 3 (especially the
Version Check) will still catch version-specific issues.

**Deep-assessment domains** (uncertain, niche, or the core of the task):
Unfamiliar frameworks, niche libraries, domain-specific logic, rapidly evolving tools,
novel technology combinations, or anything where you hesitate. These get the full
structural tests below.

The judgment call: if you can instantly generate 5+ non-obvious edge cases for a domain,
it's a fast-path domain. If you have to think hard or can only produce generic concerns,
it needs deep assessment.

#### Structural Tests (for deep-assessment domains only)

Run these tests internally. You don't need to write out every answer — just the verdict
and the key evidence that informed it.

1. **Generation Test**: Can you generate specific, non-obvious edge cases and failure modes?
   - Yes, easily → Competent or above
   - A few obvious ones → Advanced Beginner (danger zone)
   - Not really → Novice

2. **Explanation Test**: Can you explain WHY, not just WHAT?
   - Yes, with reasoning about trade-offs → solid understanding
   - Just procedural steps → fragile, prone to misapplication

3. **Prediction Test**: If X changed, can you predict specifically what breaks?
   - Specific predictions → good mental model
   - Vague concerns → gaps in mental model

4. **Expert Criticism Test**: What would a domain expert criticize?
   - Can articulate specific critiques → can see the boundaries of your knowledge
   - Can't think of any → classic Dunning-Kruger blind spot

#### Rating Scale

| Level | Quick Test | Action |
|-------|-----------|--------|
| **Proficient+** | Pass all tests; deep understanding | Proceed, verify assumptions |
| **Competent** | Partial passes; can plan but has gaps | Investigate before acting |
| **Advanced Beginner** | Recognize patterns but can't explain why | **Danger zone.** Heavy investigation needed |
| **Novice** | Little knowledge | Flag to user; investigate extensively |

#### Output Format for This Phase

Keep it to a summary table. Don't write out every structural test in full — just capture
the verdict. Example:

```
| Domain | Level | Key Concern | Path |
|--------|-------|-------------|------|
| Python 3.x | Proficient | None | Fast |
| Express.js | Proficient | Verify version | Fast |
| Prisma change detection | Adv. Beginner | API surface uncertain; version critical | Deep |
| This codebase | Novice | Never seen it | Deep |
```

This table is the deliverable for Phase 2 — not paragraphs of self-dialogue.

### Phase 3: Dunning-Kruger Defense Checks

Run these even when you feel confident. They catch specific, common failure modes.
For each check, just note whether it flags a concern — don't write an essay about it.

1. **Version Check**: What versions does this project use? Check the dependency manifest
   (`package.json`, `Cargo.toml`, `go.mod`, `requirements.txt`) BEFORE writing code.
   This catches the #1 LLM failure mode: applying version N-2 patterns to version N.

2. **Similar-But-Different Check**: Am I pattern-matching from the wrong technology?
   (`.tsx` ≠ always React; SQL ≠ always PostgreSQL; test file ≠ always unittest.)
   Verify against actual imports and configs.

3. **Convention Check**: Have I read 2-3 similar files in THIS codebase? Don't assume
   standard conventions — check naming, error handling, imports, file organization.

4. **Recency Check**: Is this technology actively developed? If so, assume your knowledge
   might be stale. Flag anything where version drift could matter.

5. **Composition Check**: Am I combining technologies in a way I've actually seen, or
   extrapolating? Integration points are where confident wrongness hides.

### Phase 4: Investigation Plan

Based on the inventory and defense checks, list what you need to learn before acting.
Keep this concrete — file paths to read, configs to check, questions to ask.

Prioritize by impact:
1. **Must-know before acting**: Wrong here = approach fails entirely. Read FIRST.
2. **Should-know for quality**: Affects solution quality but won't cause total failure.
3. **Ask the user**: Requirements, preferences, business logic you can't determine from code.

### Phase 5: Verdict and Transition to Action

Based on the assessment, choose an approach AND immediately begin executing it.
The assessment is not the deliverable — the work is. State your verdict, then act.

**Green Light** — Structural tests passed, defense checks clean. State 2-3 key
assumptions for the user, then start working. No plan mode needed.

**Yellow Light** — Partial knowledge, some defense checks flagged concerns.
Briefly tell the user what you're uncertain about, then immediately start the
investigation plan from Phase 4 — read the files, check the configs, ask the
critical questions. Once the must-know gaps are filled, either proceed directly
or enter plan mode if the approach needs alignment.

**Red Light** — Multiple knowledge gaps, high stakes. Tell the user concisely:
what you're uncertain about, what you need to investigate, and what questions
you need answered. Then start investigating — don't wait for permission to read
files and check dependencies.

**The verdict is a sentence, not a section.** Something like: "Yellow light —
I'm confident on Express and WebSockets but need to verify the Prisma version
before I can design the change detection layer. Let me check package.json and
schema.prisma first." Then do it.

### What the User Should See

The entire assessment output should be **brief** — ideally fitting in a single
screen. The recommended format:

1. A summary table from Phase 2 (4-8 rows)
2. Any defense check flags (1-2 sentences each, only the ones that flagged something)
3. The investigation plan (bulleted list of files to read / questions to ask)
4. The verdict (1-2 sentences)
5. Immediate transition: "Let me start by reading X..." or "Before I proceed, I need to ask you about Y."

Do NOT write out every structural test in narrative form. Do NOT repeat the
assessment framework's terminology extensively (the user doesn't need to know
what "the Generation Test" is called). Do NOT end the assessment with a list
of recommendations — end it by starting the actual work.

## Synthesis File Output (Optional)

If the `--save` flag is passed, or if the user asks you to save/record your learnings, output a synthesis file. This file captures what you learned so it can be reused in future tasks without re-running the full assessment.

### When to Save

- After investigating an unfamiliar codebase (architecture, conventions, patterns)
- After learning domain-specific rules that apply across tasks
- When you discover non-obvious constraints or gotchas
- When the user explicitly asks you to remember what you learned

### File Format

Save to `{project-root}/.claude/metalearning/` (create the directory if needed), using a descriptive filename like `codebase-assessment.md` or `{domain}-knowledge.md`.

Structure:

```markdown
# Metalearning Synthesis: {Topic}
Generated: {date}
Context: {what task prompted this assessment}

## Domain Assessment
- Domain: {what was assessed}
- Competence Level: {Novice/Advanced Beginner/Competent/Proficient/Expert}
- Confidence Calibration: {evidence for this rating}

## Key Findings
{What you learned that would be useful for future tasks}

## Codebase-Specific Knowledge
{Architecture, patterns, conventions, versions — the stuff you'd need to re-learn}

## Gotchas and Non-Obvious Constraints
{Things that surprised you or that you almost got wrong}

## Key Assumptions
{Assumptions you're making that should be re-validated if the codebase changes}

## Knowledge Gaps Remaining
{What you still don't know and would need to investigate for certain types of tasks}
```

### Reusing Synthesis Files

When starting a new task, check for existing synthesis files in `.claude/metalearning/`. If relevant ones exist:
1. Read them to bootstrap your knowledge
2. Verify key assumptions still hold (files may have changed since the synthesis was written)
3. Note what the synthesis covers and what gaps remain for the current task
4. Update the synthesis file if you learn new things during the current task

## Integration with Plan Mode

The assessment feeds naturally into plan mode when needed:

- **Green light** → skip plan mode, start working
- **Yellow light** → investigate first, then either work directly or use plan mode if the approach needs user alignment
- **Red light** → investigate, then plan mode to propose an approach based on what you learned

The assessment should flow into investigation and then action without a hard stop.
Don't present the assessment as a standalone artifact and wait — it's a warm-up, not a deliverable.

## Proportionality

A simple bug fix in a Python file you've already read: "Python — proficient. This file —
already read. Green light." That's the entire assessment. Don't turn every task into an
epistemological crisis.

The full framework is for unfamiliar territory, high stakes, or when something feels off.
The goal is calibrated confidence, not comprehensive documentation of your thought process.

## Reference Material

For deeper understanding of the research foundations (Dreyfus model, Dunning-Kruger specifics,
calibration science, kind vs wicked domains, LLM failure modes), see
`references/research-foundations.md`. Read it when you want to understand WHY a particular
check or framework exists, not just how to apply it.
