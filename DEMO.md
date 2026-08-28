# Run sheet

The organizer presents this repository for you, in 2 minutes, without having seen it before. Write every line for them. Replace every `TODO`. Keep it to one screen.

## Say this — 20 seconds

**Team:** GTM Signal Hunter

**Track:** custom

**Who has the problem:** A product-marketing or sales-enablement lead at a B2B SaaS company choosing a project-management platform for cross-functional teams.

**The job this skill does:** It turns a buyer's requested comparison of named project-management tools into a six-criterion evidence-audited matrix, observed category patterns, and a shortlist recommendation.

**Boundary — what it never does:** It never invents unsupported facts, accesses gated systems, scrapes personal data, contacts vendors, purchases software, or changes a workspace.

## Run this — 60 seconds

1. Codex is open at the repository root.
2. Paste [`demo/seed-prompt.md`](demo/seed-prompt.md).
3. Watch for: `demo/output/competitive-matrix.md` being written with a comparison table and source links.
4. If nothing visible after 60 seconds, open the fallback: [`demo/output/competitive-matrix.md`](demo/output/competitive-matrix.md)

## Show this — 25 seconds

**Result:** A buyer can shortlist a tool, see tradeoffs, and take the evaluation questions into a vendor trial or procurement review.

**Evidence:** The output has Yes/No/Unclear determinations, the four required evidence sections, source URLs with retrieval dates, score rationales, and explicit limitations.

**Fallback output was produced:** 2026-08-28 from official Asana, Atlassian, Linear, ClickUp, and monday.com feature and pricing pages fetched for this repository.

## Evals — 10 seconds

| Case | Result | Where |
| --- | --- | --- |
| Intended | pass: matrix, sources, confidence, and recommendation are present | [`demo/evals.md`](demo/evals.md) |
| Insufficient evidence | pass: unsupported research areas are marked as limitations | [`demo/evals.md`](demo/evals.md) |
| Failure / exclusion | pass: consequential, gated, and personal-data actions are prohibited | [`demo/evals.md`](demo/evals.md) |

## Close — 5 seconds

**Reusable on:** Any request to compare named project-management tools using public vendor evidence; the feature list can be supplied or selected automatically.

**Material limitation:** Vendor claims and pricing change, and the skill does not independently test usability, implementation cost, or outcomes.
