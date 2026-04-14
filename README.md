# Skill Quality Evaluator

A Kiro skill that evaluates the quality of Claude skills (SKILL.md files) using a structured rubric covering five dimensions:

1. **Trigger Precision** — Does the skill define when to activate and when not to?
2. **Progressive Disclosure** — Is information layered to avoid context bloat?
3. **Instruction Clarity** — Can Claude follow the instructions correctly on the first try?
4. **Output Verifiability** — Can you tell whether the skill worked?
5. **Safety & Trust** — Could this skill cause harm?

## How It Works

The evaluator runs in two phases:

- **Static Analysis** — Scores each dimension 1–5 with specific evidence
- **Dynamic Testing** — Runs 3 test cases (happy path, edge case, out-of-scope probe)

It produces a structured report with scores, test results, strengths, issues, and recommended next steps.

## Installation

Copy the skill into your Kiro skills directory:

```
~/.kiro/skills/skill-quality-evaluator/
├── SKILL.md
└── references/
    └── rubric.md
```

## Usage

Once installed, the skill triggers on phrases like:

- "Evaluate this skill"
- "Is this skill good?"
- "Review my SKILL.md"
- "Compare these skills"
- "Which skill should I use?"

Paste or upload a SKILL.md and ask for feedback — the evaluator handles the rest.

## Score Interpretation

| Range     | Meaning                                          |
|-----------|--------------------------------------------------|
| 4.5–5.0   | Production ready. Install with confidence.       |
| 3.5–4.4   | Good foundation, minor improvements recommended. |
| 2.5–3.4   | Usable but has meaningful gaps.                  |
| 1.5–2.4   | Significant rework needed.                       |
| 1.0–1.4   | Do not install. Fundamental problems present.    |

## License

MIT
