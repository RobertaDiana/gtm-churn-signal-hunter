---
name: competitive-feature-matrix
description: Produces a concise, source-backed competitive feature matrix for product marketing, with evidence classification, observed category patterns, confidence, and limitations. Use when a product-marketing or sales-enablement user needs to analyze named competitors and criteria without treating unclear evidence as a missing capability.
---

# Competitive feature matrix

1. Read the supplied input file. Extract the product-marketing context, named competitors, comparison criteria, and any required output format. If competitors are missing, state the gap and ask for them before making a matrix. If comparison criteria are missing, continue directly to the automatic feature-selection procedure in step 3; do not ask the user to supply criteria.
2. Resolve the feature list before researching vendors. If the user supplied a feature list, copy it exactly, preserve its order and wording, and do not add, remove, merge, rename, or silently normalize items. Record that the list was user-provided.
3. If the feature list is missing, ambiguous, or the user explicitly asks you to select features, generate candidate features that are meaningful for the stated product-marketing analysis. Reject features that are vague, purely subjective, authenticated/gated, or unique to one competitor. Select automatically the 4–6 most decision-relevant features only after scoring every candidate.
4. Score every candidate feature from 0–2 on each dimension: positioning relevance, comparability across competitors, differentiation potential, public-source verifiability, and specificity/non-overlap. Give one short reason per dimension. Use the total only to select useful comparison criteria; never use it to score or rank competitors. Keep the top 4–6, explain the selection rule, and list up to three excluded features with their scores and exclusion reasons.
5. Use public, first-party sources where possible. Choose source types that fit the category and requested criterion: official product or capability pages, documentation, pricing, comparison tables, security or compliance pages, technical references, public filings, or other authoritative public sources. Do not assume that every competitor has a product, pricing, integrations, or security page. Prefer pages that directly support the requested claim, and do not use a search-result snippet as evidence.
6. For a live run, create the requested output file immediately with a minimal draft containing the context and scope. Use a 30-second target for automatic criterion selection and focused research, a 45-second target for writing, and a hard 90-second stop for the complete artifact. The full demo must fit within 150 seconds including the prompt, file inspection, and presentation handoff. Research only the requested criteria and named competitors; use one strong public source per vendor and criterion where possible, and stop gathering new sources once every cell is determined or the time budget is reached. If time expires, complete the already-created artifact with `Unclear` cells and the required evidence sections rather than expanding the scope.
7. Record the exact source URL and retrieval date for every material row or group of closely related claims. Distinguish vendor-stated facts from your interpretation.
8. For every feature-by-company cell, record an evidence determination: `Yes` only for a documented positive claim, `No` only for an explicit documented absence or non-availability, and `Unclear` for missing, indirect, inaccessible, login-gated, or ambiguous evidence. Never convert `Unclear` to `No`. Keep the determination auditable beside any 1-to-5 fit star score.
9. Build a compact Markdown matrix with one row per retained criterion and one column per competitor. When the input asks for visual scoring, use a 1-to-5 star scale (`★`), where each score is an analytical assessment against the stated context, not a universal competitor rating. Add a one-line rationale or evidence note for every scored row. Use `Not verified` when a source does not support a claim, and do not infer that a missing feature is absent.
10. Immediately after the matrix, generate all four required sections below from the evidence determinations. Count only documented `Yes` and explicit `No`; do not count `Unclear` as absence evidence. Sections may overlap, but explain the evidence limit when they do.
	- `CATEGORY PATTERNS`: include features with documented `Yes` for at least three companies. Say only that the feature repeats in the analyzed sample, never that it is a universal category requirement.
	- `DIFFERENTIATED TERRITORY`: include features whose documented `Yes` evidence is concentrated at one or two companies. Describe the observed territory without claiming superiority or exclusivity. If other competitors are `Unclear`, say explicitly that their lack of the feature cannot be concluded.
	- `POTENTIAL WHITESPACE`: include only context-relevant features with at most one `Yes`, at least two explicit `No` values, and at least three clear determinations (`Yes` or `No`). Use the exact phrase `underused în sample-ul analizat`. Do not call it market demand, an opportunity, or an unmet need without separate demand evidence.
	- `INSUFFICIENT EVIDENCE`: include features with fewer than three clear determinations, inaccessible/login-gated sources, or indirect evidence. State concretely what evidence is missing.
	If a section has no valid results, write `None supported by this sample.`
11. Add product-marketing implications with observed positioning patterns, documented differentiation, claims requiring validation, evidence gaps, and positioning or messaging questions. Label interpretations as `Assessment` and keep them tied to cited facts. Never declare a winning competitor or advise a purchasing decision.
12. Add a sources section with vendor, page title or topic, URL, retrieval date, and the claims supported. Add a limitations section covering dynamic pricing, plan restrictions, marketing claims, regional differences, and anything not verified.
13. Never present vendor marketing language as an independently verified outcome. Never scrape personal data, access gated pages, sign up for trials, contact vendors, change systems, or take an external commercial action.

## Output contract

Write the requested artifact to the path named by the user, or return it in the response when no path is supplied. The artifact is complete only when it contains:

- the decision context and comparison scope;
- a matrix covering every requested criterion and named competitor, with a legend for any star scores;
- an evidence determination (`Yes`, `No`, or `Unclear`) for every feature-company cell;
- the exact four sections `CATEGORY PATTERNS`, `DIFFERENTIATED TERRITORY`, `POTENTIAL WHITESPACE`, and `INSUFFICIENT EVIDENCE` immediately after the matrix;
- no use of `Unclear` as evidence of absence, and `None supported by this sample.` for any section with no valid results;
- a feature-selection audit stating whether the list was user-provided or automatically selected;
- for automatic selection: candidate scores from 0–2 on all five dimensions, the 4–6 retained features, and up to three excluded features with reasons;
- source URLs and retrieval dates for material claims;
- confidence labels (`High`, `Medium`, or `Low`) for the overall assessment;
- product-marketing implications and explicit limitations;
- `Not verified` or `Insufficient evidence` wherever the public evidence does not support a conclusion.

When live web access fails, say so. Produce a partial matrix only from supplied or already captured sources, label it as not live, classify unsupported cells as `Unclear`, include the four required sections with their missing evidence, and do not fill gaps from memory.

## Done when

The output is complete only when the matrix, evidence determinations, all four required sections, sources, limitations, product-marketing implications, and a valid feature-selection audit are present; every category statement counts only documented `Yes` or explicit `No`; and `Unclear` is never used as proof that a competitor lacks a feature. Neither the feature-selection scores nor the matrix stars may be presented as a competitor ranking or purchasing recommendation.