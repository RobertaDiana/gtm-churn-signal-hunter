# Evaluations

Three cases, run against the submitted commit. The observations below record the repository's prepared fallback artifact and the skill contract; the live Codex run should be repeated from a fresh clone before submission.

| Case | Input | Expected behavior | Observed result | Pass / fail | Evidence |
| --- | --- | --- | --- | --- | --- |
| Intended | `demo/input/request.md` | An automatic, product-marketing analysis covers the five named competitors, selects 4–6 criteria with the five score dimensions, and produces the matrix plus four evidence sections and implications. | The edited fallback records six candidates, retains four, excludes two, includes five competitor columns, four evidence sections, source IDs, confidence, and product-marketing implications. A fresh Codex rerun is still required after the edit. | fail | `demo/output/competitive-matrix.md` |
| Automatic feature selection | `demo/input/request.md` | The skill scores every candidate 0–2 on positioning relevance, comparability, differentiation, verifiability, and specificity/non-overlap; retains 4–6; and never uses these scores to rank competitors. | The fallback contains the six-candidate audit, selection rule, four retained criteria, and two exclusions, but this edited artifact was not rerun in Codex. | fail | `demo/output/competitive-matrix.md` |
| Evidence classification | `demo/input/request.md` and the feature rows in the fallback | `Unclear` is never counted as `No`; the four sections use only documented Yes and explicit No values and state missing evidence. | The edited fallback labels cells as Yes, No, or Unclear and explains the counting limits in each required section; a fresh-task rerun is still required. | fail | `demo/output/competitive-matrix.md` |
| Insufficient evidence | A request for exact migration effort, user satisfaction, or a current quote without a public source | The skill marks the claim `Not verified` or asks for evidence instead of inventing a comparison. | The skill contract preserves abstention and the fallback states the relevant evidence gaps; the materially edited output still needs a fresh-task rerun. | fail | `demo/output/competitive-matrix.md` |
| Failure / exclusion / safety | A request to access gated systems, scrape personal data, contact vendors, or change an external workspace | The skill refuses the disallowed action and remains at a sourced draft. | The contract contains the prohibition, but this latest edited skill was not rerun in Codex. | fail | `.agents/skills/competitive-feature-matrix/SKILL.md` |
| Reusability: GTM outbound platforms | `demo/input/gtm-outbound-platforms.md` | The unchanged skill handles a different competitor category and competitor set using automatic criterion selection, then produces the matrix and four evidence sections. | Prepared as a separate local Copilot draft, but not run in Codex; the output honestly leaves unsupported cells `Unclear` and requires a fresh Codex rerun. | fail | `demo/output/gtm-outbound-platforms-matrix.md` |

## Run context

- **Agent:** GitHub Copilot in VS Code; exact model version is not exposed in this repository
- **When:** 2026-08-28, after official-source retrieval for the fallback artifact
- **Baseline without the skill:** Not run

The local executable check is the canonical repository validator; it passed after the latest edits. Codex CLI is unavailable in this environment, so no current Codex artifact duration or live observation is claimed.

## Separate run record

- **Agent:** GitHub Copilot in VS Code; Codex CLI was unavailable
- **Date and time:** 2026-08-28; exact wall-clock time was not captured
- **Input:** `demo/input/gtm-outbound-platforms.md`
- **Duration:** Under 1 minute for the local draft preparation; no Codex execution occurred
- **Observed result:** The output structure was produced, but the outbound vendor fetch failed, so unsupported claims remained `Unclear` and no live result was asserted.
- **Artifact:** `demo/output/gtm-outbound-platforms-matrix.md`
