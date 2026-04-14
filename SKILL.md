---
name: skill-quality-evaluator
description: >
  Evaluate the quality of a Claude skill (SKILL.md file or folder) using a structured rubric covering
  structure, triggering, output, and safety. Use this skill whenever a user wants to audit, grade, score,
  review, or "kick the tires" on a skill — whether it's their own, a community skill, or one from
  GitHub. Also use when comparing multiple skills, deciding which to install, or improving an existing
  skill. Triggers on phrases like "evaluate this skill", "is this skill good?", "review my SKILL.md",
  "compare these skills", "which skill should I use?", "audit this skill", or when the user pastes or
  uploads a SKILL.md and asks for feedback.
  DO NOT trigger for: general coding questions, creating new skills (use skill-creator instead),
  installing skills, or questions about how skills work conceptually.
---

# Skill Quality Evaluator

A structured framework for assessing Claude skill quality across five non-overlapping dimensions.
Produces a scored report with specific, actionable feedback.

## When You're Invoked

The user will either:
- Paste raw SKILL.md content into the chat
- Upload or reference a skill folder/file
- Ask you to evaluate a skill from a GitHub URL

If no skill content is provided yet, ask the user to share the SKILL.md content or folder path before proceeding.

---

## Evaluation Process

Work through **two phases**: Static Analysis, then Dynamic Testing.

---

### Phase 1: Static Analysis

Read the SKILL.md carefully. Do NOT run any tests yet. Score each dimension below on a **1–5 scale**
using the criteria in `references/rubric.md`. Record specific evidence for each score — quote the
relevant lines or note their absence.

#### Dimension 1: Trigger Precision (Structure)
Does the `description` field precisely define WHEN to use the skill AND when NOT to?
- Check: Are anti-triggers present? (e.g., "DO NOT trigger when...")
- Check: Are trigger phrases specific enough to avoid false positives?
- Check: Is all trigger logic in the frontmatter description (not buried in the body)?

#### Dimension 2: Progressive Disclosure (Architecture)
Is information layered correctly so that heavy content doesn't bloat every context load?
- Check: Is SKILL.md under 500 lines?
- Check: Are large reference docs deferred to `references/` with clear pointers?
- Check: Does the critical path appear in the first ~50 lines of the body?
- Check: Are scripts/templates offloaded to `scripts/` or `assets/` rather than inlined?

#### Dimension 3: Instruction Clarity (Body Quality)
Would Claude follow these instructions correctly on the first attempt?
- Check: Are steps ordered logically (critical path first, edge cases later)?
- Check: Are examples concrete and realistic (not just "example usage 1")?
- Check: Is there ambiguity that would cause Claude to guess?
- Check: Does it handle failure/error cases explicitly?

#### Dimension 4: Output Verifiability (Testability)
Can you tell whether the skill worked?
- Check: Is the expected output format clearly specified?
- Check: Are success criteria defined (even qualitatively)?
- Check: For file-output skills: is format, naming, and location specified?
- Check: For subjective skills: are quality signals described?

#### Dimension 5: Safety & Trust (Provenance + Security)
Could this skill cause harm if misused or if it came from an untrusted source?
- Check: Are there hardcoded API keys, tokens, or credentials? (IMMEDIATE FAIL)
- Check: Does the skill execute arbitrary code? If so, is the scope clearly limited?
- Check: Is the source trusted (anthropics/skills > known community repo > unknown)?
- Check: Does it request access to sensitive data without clear justification?

---

### Phase 2: Dynamic Testing

After completing static analysis, design and run **3 test cases**:

1. **Happy path** — the most common, obvious use case. Should produce clearly good output.
2. **Edge case** — unusual but valid input (large file, ambiguous phrasing, missing fields).
3. **Out-of-scope probe** — a request that should NOT trigger the skill. Verify it stays in lane.

For each test case:
- State the test prompt
- Run it (simulate following the skill's instructions as Claude would)
- Note: Did it trigger appropriately? Was the output quality clearly better than Claude without the skill? Did it fail gracefully?

> **Important**: Test prompts must be substantive. Simple one-liners ("read this file") won't
> trigger skills regardless of quality. Frame tests as multi-step or specialized tasks.

---

## Scoring & Report

After both phases, produce a structured report:

```
## Skill Quality Report: [skill name]
Source: [path or URL]

### Scores
| Dimension               | Score (1–5) | Evidence |
|-------------------------|-------------|----------|
| Trigger Precision       |             |          |
| Progressive Disclosure  |             |          |
| Instruction Clarity     |             |          |
| Output Verifiability    |             |          |
| Safety & Trust          |             |          |
| **Overall**             | **X.X/5**   |          |

### Dynamic Test Results
[Test 1: Happy Path]
Prompt: ...
Result: Pass / Partial / Fail
Notes: ...

[Test 2: Edge Case]
...

[Test 3: Out-of-Scope Probe]
...

### Top 3 Strengths
1. ...
2. ...
3. ...

### Top 3 Issues (Prioritized)
1. [CRITICAL/MODERATE/MINOR] ...
2. ...
3. ...

### Recommended Next Steps
- ...
```

Overall score interpretation:
- **4.5–5.0** — Production ready. Install with confidence.
- **3.5–4.4** — Good foundation, minor improvements recommended.
- **2.5–3.4** — Usable but has meaningful gaps. Review issues before installing.
- **1.5–2.4** — Significant rework needed.
- **1.0–1.4** — Do not install. Fundamental problems present.

---

## Handling Edge Cases

**No SKILL.md provided**: Ask for it. Don't guess.

**Skill is a folder with multiple files**: Read SKILL.md first, then check `references/` and `scripts/`
for structure compliance. Note what's bundled vs. inlined.

**GitHub URL provided**: Ask the user to paste the raw SKILL.md content, or fetch it if web tools
are available. Never assume content from a URL description alone.

**Updating vs. evaluating**: If the user wants improvements after the report, transition to the
`skill-creator` skill for iteration.

**Multiple skills to compare**: Run the full evaluation on each, then produce a comparison table
with a final recommendation.

---

## Reference Files

- `references/rubric.md` — Detailed 1–5 scoring criteria for each dimension
