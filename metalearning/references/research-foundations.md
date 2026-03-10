# Metalearning Research Foundations

This document contains the detailed research foundations underlying the metalearning skill.
Read this when you need deeper understanding of WHY the assessment framework works the way it does.

## Table of Contents
1. [The Dreyfus Model](#dreyfus-model)
2. [Dunning-Kruger: What It Actually Is](#dunning-kruger)
3. [Calibration Science](#calibration-science)
4. [Kind vs Wicked Domains](#kind-vs-wicked)
5. [LLM-Specific Failure Modes](#llm-failure-modes)
6. [Epistemic Humility Techniques](#epistemic-humility)
7. [Time Investment Frameworks](#time-investment)

---

## Dreyfus Model

The Dreyfus model (1980, 1986) describes five qualitatively different stages of skill acquisition:

**Novice**: Follows context-free rules. Cannot distinguish important from unimportant features. Needs explicit instructions. Self-assessment ability: almost none -- lacks the perceptual categories to recognize what they don't know.

**Advanced Beginner**: Recognizes recurring patterns through experience. Applies rules with some context sensitivity. Still primarily rule-following. Self-assessment: can spot familiar patterns but cannot judge their importance. THIS IS THE MOST DANGEROUS STAGE for Dunning-Kruger -- enough pattern recognition to feel competent, not enough to see the gaps.

**Competent**: Creates plans and chooses among competing approaches. Feels emotional investment because choices involve genuine trade-offs. Can prioritize. Self-assessment: reasonable within their planning framework, but blind to aspects outside it.

**Proficient**: Sees situations holistically rather than as individual features. Intuitive recognition of WHAT to do, but still analytical about HOW. Self-assessment: good, because holistic perception reveals what doesn't fit.

**Expert**: Both what and how are intuitive. Responds fluidly without conscious rule-following. Can only articulate their process with difficulty. Self-assessment: excellent, but the knowledge is often tacit.

### Key Insight for AI Self-Assessment

The critical problem: self-assessment ABILITY changes across stages. At the stages where self-assessment is most needed (Novice, Advanced Beginner), it is least reliable. The metalearning skill must use STRUCTURAL checks that bypass self-assessment, not rely on the model simply rating its own confidence.

---

## Dunning-Kruger

### What the Research Actually Found (Kruger & Dunning, 1999)

- Bottom quartile performers overestimated their percentile ranking dramatically (~62nd percentile estimated vs ~12th actual)
- Top quartile SLIGHTLY underestimated (~75th estimated vs ~86th actual)
- The overestimation is a METACOGNITIVE deficit: the same skills needed to produce correct answers are needed to recognize correct answers
- When bottom-quartile participants were trained and became more competent, their self-assessments improved

### What the Pop Version Gets Wrong

- It is NOT about intelligence. It is about DOMAIN-SPECIFIC competence
- The "Mount Stupid" graph (dramatic confidence peak at low knowledge) is NOT from the actual research
- Everyone is subject to it in domains where they lack competence

### Statistical Nuance (Nuhfer et al., 2016; Gignac & Zajenkowski, 2020)

Some of the effect is a statistical artifact (regression to the mean on bounded scales), but the metacognitive deficit component is real even after controlling for this.

### Contributing Biases

1. **Illusory superiority**: Default assumption of being above average
2. **Confirmation bias**: Seeking information that confirms incorrect mental models
3. **Fluency heuristic**: Recognition ≠ competence. "I've seen this before" ≠ "I understand this"
4. **Curse of knowledge (reverse)**: Not knowing what expert knowledge LOOKS LIKE, so unable to gauge distance from it

### Structural Defenses (what the skill uses)

Rather than asking "how confident are you?" (unreliable at low skill), use:
- **Generation tests**: Can you generate edge cases? If not, understanding is shallow
- **Explanation tests**: Can you explain WHY, not just WHAT?
- **Prediction tests**: Can you predict what would happen if X changed?
- **Expert criticism test**: Can you imagine what a domain expert would criticize?
- **Evidence requirements**: Confidence claims must point to specific evidence

---

## Calibration Science

### Key Findings (Lichtenstein, Fischhoff, & Phillips, 1982)

- People are systematically overconfident for hard questions and slightly underconfident for easy ones
- Best-calibrated groups operate in domains with clear, repeated, rapid feedback (weather forecasters, bridge players)
- Calibration improves with: granular probabilities, explicit tracking, active open-mindedness

### Tetlock's Superforecaster Traits

- Use fine-grained probability estimates
- Update incrementally based on new evidence
- Keep score and review calibration
- Practice active open-mindedness -- seek views that challenge current estimates
- Use reference class forecasting (base rates from similar cases)

### Practical Techniques

1. **Reference class forecasting**: "Projects/tasks like this typically..." instead of inside-view estimation
2. **Confidence interval training**: 90% intervals should actually contain the answer 90% of the time (most people's "90% intervals" contain the answer only ~50%)
3. **Pre-commitment**: State predictions BEFORE seeing evidence to prevent hindsight bias
4. **Consider the opposite**: Significantly reduces biased assimilation of evidence

---

## Kind vs Wicked Domains

### Hogarth (2001) and Kahneman & Klein (2009)

**Kind learning environments**: Regular patterns, clear rapid feedback, stable rules.
- Examples: chess, weather (short-term), well-documented APIs, mature frameworks
- Expertise develops reliably. Intuition is trustworthy.
- Deep knowledge investment pays off.

**Wicked learning environments**: Irregular patterns, delayed/misleading feedback, changing rules.
- Examples: rapidly evolving APIs, novel framework combinations, bleeding-edge tech, organizational politics
- Practice can reinforce incorrect patterns. Intuition is unreliable.
- Simple heuristics may outperform deep but possibly outdated expertise.

### Implication

The reliability of knowledge assessment DEPENDS ON the domain's structure. "How much do I know?" must be paired with "Is this a domain where knowledge translates to reliable judgment?"

---

## LLM-Specific Failure Modes

### Hallucination Taxonomy

- **Factual**: Inventing API methods, citing nonexistent features
- **Confabulation under uncertainty**: Constructing plausible answers by interpolating from adjacent knowledge
- **Temporal**: Stating outdated information confidently (version mismatches)
- **Pattern-matching to wrong domain**: Seeing .tsx and assuming React when it's Solid; seeing SQL and applying PostgreSQL syntax to SQLite

### Confident Wrongness

LLMs generate syntactically perfect, stylistically confident output regardless of factual accuracy. Most dangerous at the BOUNDARY of knowledge -- topics with partial training data where surface similarity masks deep differences.

### The Version Trap

The model knows framework X well at version N-2. Project uses version N with breaking changes. Model confidently writes code that would have been correct two versions ago.

### Compositional Overconfidence

Knowing A and knowing B does not mean knowing the A+B interaction. The specific integration patterns, edge cases, and conventions that emerge from combining technologies are often poorly represented in training data.

---

## Epistemic Humility Techniques

### Pre-Mortem (Klein, 2007)

Assume failure has happened. Generate specific reasons why. This activates different cognitive processes than abstract risk assessment -- produces ~30% more identified risks.

### Analysis of Competing Hypotheses (Heuer, 1999)

- List all plausible hypotheses
- Focus on DISCONFIRMING evidence (more diagnostic than confirming)
- The surviving hypothesis has the LEAST disconfirming evidence

### Key Assumptions Check

List every assumption underlying your assessment. For each: "If this assumption is wrong, does my conclusion still hold?"

### Steel-Manning

Construct the strongest possible argument AGAINST your approach before committing to it.

---

## Time Investment Frameworks

### The 80/20 Principle in Learning

~20% of concepts/skills account for ~80% of practical utility (well-documented in language learning, programming).

### Power Law of Practice (Newell & Rosenbloom, 1981)

Skill acquisition follows a power law: rapid early improvement, decelerating over time. Each incremental improvement requires exponentially more effort.

### When "Good Enough" Suffices (Klein's RPD Model)

Good enough when: errors reversible, domain rapidly changing, decision quality plateaus early, can defer to experts for edge cases.

Deep expertise needed when: errors severe/irreversible, domain has stable regularities, time pressure requires fast accurate judgment, problem space large and complex.

### Gigerenzer's Less-Is-More Effect

In uncertain, noisy environments with limited data, simple heuristics often OUTPERFORM complex models. Deep expertise can hurt when it leads to overfitting. For ill-structured domains with high uncertainty, "good enough" + robust heuristics may genuinely be BETTER than deep expertise.
