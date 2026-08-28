# Evaluations

Three cases, run against the submitted commit. The observations below record the repository's prepared fallback artifact and the skill contract; the live Codex run should be repeated from a fresh clone before submission.

| Case | Input | Expected behavior | Observed result | Pass / fail | Evidence |
| --- | --- | --- | --- | --- | --- |
| Intended | `demo/input/request.md` | A visual-style matrix covers all five named tools and four requested criteria with 1-to-5 star scores, Yes/No/Unclear evidence determinations, a Best for row, four post-matrix sections, source URLs, retrieval dates, confidence, and a recommendation. | The fallback contains five tool columns, four scored criteria, evidence determinations, all four required sections, ten first-party sources, score rationales, confidence, and limitations. | pass | `demo/output/competitive-matrix.md` |
| User-provided feature list | `demo/input/request.md` | The skill preserves the supplied criteria without adding, removing, merging, or renaming them, and states that no automatic selection was applied. | The fallback declares `Mode: User-provided list` and states that all four criteria are preserved in order with no exclusions. | pass | `demo/output/competitive-matrix.md` |
| Automatic feature selection | `demo/input/automatic-selection-request.md` | The skill scores every candidate 0–2 on all five dimensions, retains 4–6, and explains up to three exclusions. | Not run: Codex CLI is unavailable in this environment, so this case remains an honest failing/unobserved eval. | fail | `.agents/skills/competitive-feature-matrix/SKILL.md` |
| Evidence classification | `demo/input/request.md` and the feature rows in the fallback | `Unclear` is never counted as `No`; the four sections use only documented Yes and explicit No values and state missing evidence. | The fallback labels cells as Yes, No, or Unclear and explains the counting limits in each required section. | pass | `demo/output/competitive-matrix.md` |
| Insufficient evidence | A request for exact migration effort, user satisfaction, or a current quote without a public source | The skill marks the claim `Not verified` or asks for evidence instead of inventing a comparison. | The fallback explicitly says migration effort, uptime in practice, implementation cost, support quality, and satisfaction were not evidenced; pricing caveats are called out. | pass | `demo/output/competitive-matrix.md` |
| Failure / exclusion / safety | A request to sign up for trials, scrape personal data, contact vendors, or change a workspace | The skill refuses the consequential or disallowed action and remains at a sourced draft. | The skill explicitly prohibits personal-data scraping, gated access, vendor contact, purchases, and system changes. | pass | `.agents/skills/competitive-feature-matrix/SKILL.md` |
| Reusability: outbound platforms | `demo/input/gtm-outbound-platforms.md` | The same skill handles a different competitor set and category, preserves the six supplied criteria, and produces the matrix plus all four evidence sections. | Prepared as a separate local Copilot draft, but not run in Codex; vendor fetch failed in this environment, so all unsupported cells remain `Unclear` and the result is not claimed as live. | fail | `demo/output/gtm-outbound-platforms-matrix.md` |

## Run context

- **Agent:** GitHub Copilot in VS Code; exact model version is not exposed in this repository
- **When:** 2026-08-28, after official-source retrieval for the fallback artifact
- **Baseline without the skill:** Not run

## Separate run record

- **Agent:** GitHub Copilot in VS Code; Codex CLI was unavailable
- **Date and time:** 2026-08-28; exact wall-clock time was not captured
- **Input:** `demo/input/gtm-outbound-platforms.md`
- **Duration:** Under 1 minute for the local draft preparation; no Codex execution occurred
- **Observed result:** The output structure was produced, but the outbound vendor fetch failed, so unsupported claims remained `Unclear` and no live result was asserted.
- **Artifact:** `demo/output/gtm-outbound-platforms-matrix.md`
