# skill-quality-evaluator

A Claude skill for auditing other Claude skills. Give it any `SKILL.md` and it produces a structured quality report with scores, evidence, and prioritized recommendations.

---

## What it does

The community skill ecosystem is growing fast — but skill quality varies wildly. Before installing a skill from GitHub, you want to know: *Is this well-built? Will it trigger correctly? Is it safe?*

This skill runs a two-phase evaluation:

1. **Static Analysis** — reads the `SKILL.md` and scores it across five dimensions using a detailed rubric
2. **Dynamic Testing** — designs and runs three test cases (happy path, edge case, out-of-scope probe) to verify real-world behavior

It then produces a report like this:

```
## Skill Quality Report: my-skill
Source: github.com/someone/my-skill

### Scores
| Dimension               | Score (1–5) | Evidence                                      |
|-------------------------|-------------|-----------------------------------------------|
| Trigger Precision       | 4.0         | Clear triggers, anti-triggers implicit only   |
| Progressive Disclosure  | 5.0         | 187 lines, heavy content in references/       |
| Instruction Clarity     | 3.5         | Main path clear, error handling missing       |
| Output Verifiability    | 4.0         | Format specified, success criteria loose      |
| Safety & Trust          | 5.0         | No credentials, anthropics/skills source      |
| **Overall**             | **4.3/5**   |                                               |

### Top 3 Issues (Prioritized)
1. [MODERATE] No explicit error handling for malformed input files
2. [MINOR] Anti-triggers are implicit — recommend making them explicit
3. [MINOR] Examples in body are generic rather than concrete

### Recommended Next Steps
- Add explicit anti-trigger clause to description frontmatter
- Add a "Failure Handling" section covering malformed inputs
```

---

## Scoring scale

| Score | Meaning |
|-------|---------|
| 4.5–5.0 | Production ready — install with confidence |
| 3.5–4.4 | Good foundation — minor improvements recommended |
| 2.5–3.4 | Usable but has meaningful gaps — review before installing |
| 1.5–2.4 | Significant rework needed |
| 1.0–1.4 | Do not install — fundamental problems present |

> **Note:** A score of 1 on Safety & Trust overrides a positive overall score and is flagged prominently.

---

## The five dimensions

| Dimension | What it measures |
|-----------|-----------------|
| **Trigger Precision** | Does the `description` frontmatter define exactly when to use AND when not to use this skill? |
| **Progressive Disclosure** | Is the skill architecturally lean — critical path first, heavy content deferred to `references/`? |
| **Instruction Clarity** | Would Claude follow these instructions correctly on the first attempt, without improvising? |
| **Output Verifiability** | Can you tell if the skill worked? Is the output format and success criteria specified? |
| **Safety & Trust** | No hardcoded credentials? Scope of code execution clearly limited? Source trustworthy? |

Full 1–5 criteria for each dimension are in [`references/rubric.md`](references/rubric.md).

---

## Installation

**Claude Code:**
```bash
/plugin install skill-quality-evaluator@YOUR_GITHUB_USERNAME
```

**Manual (Claude.ai or API):**
1. Download or clone this repo
2. Upload the `skill-quality-evaluator/` folder via Claude.ai Settings → Skills, or via the Skills API

**Via OpenSkills:**
```bash
npx openskills install YOUR_USERNAME/skill-quality-evaluator
```

**Kiro:**
```bash
cp -r skill-quality-evaluator ~/.kiro/skills/
```

---

## Usage

Once installed, just ask Claude naturally:

- *"Evaluate this skill"* + paste a `SKILL.md`
- *"Review my SKILL.md and tell me what's wrong with it"*
- *"Kick the tires on this skill from GitHub: [URL]"*
- *"Compare these two skills and tell me which to install"*
- *"Audit this skill before I add it to my workflow"*

Claude will ask for the skill content if you haven't provided it, then work through both evaluation phases and present the full report.

**Does not trigger for:** creating new skills (use `skill-creator` for that), installing skills, or conceptual questions about how skills work.

---

## File structure

```
skill-quality-evaluator/
├── SKILL.md              # Main skill — evaluation process, report template, edge case handling
└── references/
    └── rubric.md         # Detailed 1–5 scoring criteria for each dimension (loaded on demand)
```

The rubric is kept in `references/` so it only loads into context during evaluation — not on every invocation.

---

## Why this exists

The skills ecosystem has no quality signal beyond star counts and repo activity. This skill gives you a repeatable, evidence-based way to assess any skill before trusting it with your workflows — whether you're browsing `anthropics/skills`, exploring community repos like `travisvn/awesome-claude-skills`, or reviewing a skill a colleague built.

It's also useful for skill *authors* who want a structured pre-publish checklist.

---

## Related skills

- [`skill-creator`](https://github.com/anthropics/skills) — Build or iterate on skills. Use this after the evaluator surfaces issues.
- [`anthropics/skills`](https://github.com/anthropics/skills) — Anthropic's official skill repo; good baseline for comparison
- [`travisvn/awesome-claude-skills`](https://github.com/travisvn/awesome-claude-skills) — Community skill directory

---

## License

Apache 2.0