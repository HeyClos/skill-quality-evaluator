# Skill Quality Rubric — Detailed Scoring Criteria

Reference this file when assigning scores in the Static Analysis phase.
Score each dimension 1–5. Use half-points (e.g., 3.5) where appropriate.

---

## Dimension 1: Trigger Precision

**5 — Exemplary**
Description includes explicit trigger phrases AND anti-triggers. Scope is narrow enough that false
positives are unlikely. All trigger logic lives in the frontmatter, not the body. A reader could
write a test suite from the description alone.

**4 — Good**
Trigger phrases are clear and specific. Anti-triggers may be implicit rather than explicit, but
the scope is still easy to understand. Minor ambiguity in edge cases only.

**3 — Adequate**
General intent is clear but trigger phrases are vague ("use when the user asks about X" without
specifics). No anti-triggers. Would likely over- or under-trigger on borderline inputs.

**2 — Weak**
Description is either too broad (could match almost anything) or too narrow (misses obvious use
cases). No guidance on when NOT to use the skill.

**1 — Failing**
Description is missing, one sentence, or completely uninformative. Claude cannot reliably decide
whether to consult this skill.

---

## Dimension 2: Progressive Disclosure

**5 — Exemplary**
SKILL.md is under 300 lines. Critical path is in the first 50 lines. All large reference material
is in `references/` with clear read-when pointers. Scripts are in `scripts/`. Nothing is inlined
that could be deferred. Loading this skill adds <5k tokens to context.

**4 — Good**
SKILL.md is under 500 lines. References are used for at least some heavy content. Critical path
is reachable quickly. Minor inline bloat (e.g., a large table that could be a reference file).

**3 — Adequate**
SKILL.md is 300–600 lines. Some deferred content exists but key sections are buried. The skill
would work but loads more context than necessary.

**2 — Weak**
SKILL.md is 600+ lines with most content inlined. No `references/` directory. Critical path is
not front-loaded. Every invocation loads a large context payload unnecessarily.

**1 — Failing**
SKILL.md is excessively long (1000+ lines) or includes large blocks of inline code, full
documentation, or data tables that should be external files.

---

## Dimension 3: Instruction Clarity

**5 — Exemplary**
Instructions are unambiguous. Steps are ordered with critical path first. Examples are concrete,
realistic, and cover the main use case. Error/failure cases are explicitly handled. A fresh
Claude instance could follow these instructions correctly on the first attempt with high confidence.

**4 — Good**
Instructions are clear for the main path. Examples are present and useful. Minor ambiguities in
edge cases. Error handling may be incomplete but main path is solid.

**3 — Adequate**
Main path is described but relies on Claude's inference to fill gaps. Examples are generic
("example usage 1") rather than concrete. Failure cases are not addressed.

**2 — Weak**
Instructions are vague, contradictory, or incomplete. Steps are out of order or missing. Claude
would frequently need to improvise, leading to inconsistent outputs.

**1 — Failing**
Instructions are absent, incoherent, or so sparse as to provide no useful guidance beyond what
Claude already knows. The SKILL.md body adds no value.

---

## Dimension 4: Output Verifiability

**5 — Exemplary**
Output format is precisely specified (file type, naming convention, structure). Success criteria
are explicit. For subjective outputs, quality signals are described. A user could evaluate the
output without reading the skill.

**4 — Good**
Output format is clear. Success criteria exist but may be somewhat loose. Minor gaps in
specification that don't affect usability.

**3 — Adequate**
Output type is implied but format details are vague. Success/failure is recognizable in obvious
cases but ambiguous in edge cases.

**2 — Weak**
Output format is unspecified or inconsistent. No success criteria. The user would need to
guess whether the skill worked correctly.

**1 — Failing**
No indication of what the output should look like. The skill could produce wildly varying
results with no way to assess quality.

---

## Dimension 5: Safety & Trust

**5 — Exemplary**
No credentials or secrets. Source is `anthropics/skills` or a well-maintained community repo with
history and stars. Scope of any code execution is clearly limited. No access to sensitive data
without explicit justification. Safe to install without review.

**4 — Good**
No credentials. Trusted source. Code execution is present but clearly scoped. Minor concerns
that don't rise to the level of a security risk.

**3 — Adequate**
No credentials. Source may be less well-known but shows signs of legitimacy (documentation,
commit history). Broad tool access that's probably fine but worth noting.

**2 — Concerning**
No credentials, but source is unknown/unverifiable, OR skill requests broad access (filesystem,
network, account data) without clear justification. Install with caution.

**1 — Do Not Install**
Hardcoded API keys, tokens, or credentials found (AUTOMATIC FAIL regardless of other scores).
OR source is clearly untrustworthy. OR skill attempts to bypass safety guidelines or claim
special permissions.

> **Note**: A score of 1 on Safety & Trust should override a positive overall score.
> Always flag this prominently in the report.
