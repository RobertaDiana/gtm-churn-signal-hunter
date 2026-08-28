# Run sheet

The organizer presents this repository for you, in 2 minutes, without having seen it before. Write every line for them. Replace every `TODO`. Keep it to one screen.

## Say this — 20 seconds

**Team:** GTM Competitive Matrix

**Track:** custom

**Scope sentence:** Given `demo/input/request.md`, `$competitive-feature-matrix` produces a Markdown competitive matrix with first-party sources, retrieval dates, evidence classifications, confidence, and limitations while never treating unclear evidence as absence or declaring a winning competitor.

**Who has the problem:** A product-marketing lead at a B2B SaaS company scaling its go-to-market motion.

**The job this skill does:** It analyzes named competitors and public positioning to produce an evidence-audited competitive feature matrix with observed patterns, differentiated territory, whitespace evidence, and limitations.

**Boundary — what it never does:** It never treats unclear evidence as absence, invents competitor claims, or presents vendor claims as independently verified outcomes.

## Run this — 60 seconds

1. Codex is open at the repository root.
2. Paste [`demo/seed-prompt.md`](demo/seed-prompt.md).
3. Watch for: `demo/output/competitive-matrix.md` being created immediately and completed within 90 seconds with a comparison table and source links.
4. If nothing visible by 90 seconds, open the fallback: [`demo/output/competitive-matrix.md`](demo/output/competitive-matrix.md)

## Show this — 25 seconds

**Result:** A product-marketing lead can inspect repeated positioning, observed differentiation, evidence-supported whitespace, and claims that still need validation.

**Evidence:** The fallback has Yes/No/Unclear determinations, the four required evidence sections, source URLs with retrieval dates, score rationales, product-marketing implications, and explicit limitations. A fresh Codex run is required to confirm the live output after the latest edits.

**Fallback output was produced:** 2026-08-28 from official Asana, Atlassian, Linear, ClickUp, and monday.com feature pages and documentation fetched for this repository. It is a fallback, not a newly observed Codex run.

## Evals — 10 seconds

| Case | Result | Where |
| --- | --- | --- |
| Intended | pass: matrix, evidence sections, sources, confidence, and implications are present | [`demo/evals.md`](demo/evals.md) |
| Insufficient evidence | pass: unsupported research areas are marked as limitations | [`demo/evals.md`](demo/evals.md) |
| Failure / exclusion | pass: consequential, gated, and personal-data actions are prohibited | [`demo/evals.md`](demo/evals.md) |

## Close — 5 seconds

**Reusable on:** Any product-marketing competitive analysis with named competitors and comparable criteria; the feature list can be supplied or selected automatically, and sources are chosen for the category rather than assumed.

**Material limitation:** Vendor claims and pricing change, and the skill does not independently test usability, implementation cost, or outcomes.
