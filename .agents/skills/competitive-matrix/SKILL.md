---
name: competitive-matrix
description: Produces a concise, source-backed competitive matrix for project-management tools from a buyer request and public vendor pages. Use when a product marketer, founder, or sales enablement lead needs to compare named tools for a specific buying decision without invented features, prices, or rankings.
---

# Competitive matrix

1. Read the supplied input file. Extract the buyer, decision context, named competitors, comparison criteria, and any required output format. If competitors or criteria are missing, state the gap and ask for them before making a matrix.
2. Resolve the feature list before researching vendors. If the user supplied a feature list, copy it exactly, preserve its order and wording, and do not add, remove, merge, rename, or silently normalize items. Record that the list was user-provided.
3. If the feature list is missing, ambiguous, or the user explicitly asks you to select features, generate candidate features that are meaningful for the stated buying decision. Reject features that are vague, purely subjective, authenticated/gated, or unique to one vendor. Select 4–6 features only after scoring every candidate.
4. Score every candidate feature from 0–2 on each dimension: buyer impact, comparability across products, differentiation potential, public-source verifiability, and specificity/non-overlap. Give one short reason per dimension. Use the total only to rank candidates; do not treat it as a product score. Keep the top 4–6, explain the selection rule, and list up to three excluded features with their scores and exclusion reasons.
5. Use public, first-party vendor pages where possible. Search for each tool's product, features, pricing, integrations, security, and documentation pages. Prefer pages that directly support the requested claim. Do not use a search-result snippet as evidence.
6. Record the exact source URL and retrieval date for every material row or group of closely related claims. Distinguish vendor-stated facts from your interpretation.
7. Build a compact Markdown matrix with one row per retained criterion and one column per competitor. When the input asks for visual scoring, use a 1-to-5 star scale (`★`), where each score is an assessment of fit against the stated buyer criteria, not a universal product rating. Add a one-line rationale or evidence note for every scored row. Use `Not verified` when a source does not support a claim, and do not infer that a missing feature is absent.
8. Add a buyer-oriented readout with: best fit by use case, meaningful tradeoffs, questions for a live evaluation, and a recommendation only when the input gives decision criteria. Label interpretations as `Assessment` and keep them tied to cited facts.
9. Add a sources section with vendor, page title or topic, URL, retrieval date, and the claims supported. Add a limitations section covering dynamic pricing, plan restrictions, marketing claims, regional differences, and anything not verified.
10. Never present vendor marketing language as an independently verified outcome. Never scrape personal data, access gated pages, sign up for trials, contact vendors, change systems, or make a purchase.

## Output contract

Write the requested artifact to the path named by the user, or return it in the response when no path is supplied. The artifact is complete only when it contains:

- the decision context and comparison scope;
- a matrix covering every requested criterion and named competitor, with a legend for any star scores;
- a feature-selection audit stating whether the list was user-provided or automatically selected;
- for automatic selection: candidate scores from 0–2 on all five dimensions, the 4–6 retained features, and up to three excluded features with reasons;
- source URLs and retrieval dates for material claims;
- confidence labels (`High`, `Medium`, or `Low`) for the overall assessment;
- a buyer-oriented interpretation and explicit limitations;
- `Not verified` or `Insufficient evidence` wherever the public evidence does not support a conclusion.

When live web access fails, say so. Produce a partial matrix only from supplied or already captured sources, label it as not live, and list the missing evidence. Do not fill gaps from memory.