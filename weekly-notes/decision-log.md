# Decision log

Decisions, assumptions, and why, for the Challenge Advisor (asked for in meeting three). Newest first. Each entry links
to where the work is.

## TL;DR

- **The indices disagree mostly because of education level.** Overall, Frey-Osborne is negatively correlated with
  Eloundou and AIOE. Within each O\*NET Job Zone it is weakly positive (ρ ≈ 0.15–0.4). Job Zone is the confounder
  (Simpson's paradox). Compare occupations within Job Zone, not just overall.
- **Exposure ≠ risk.** Eloundou and AIOE measure how much AI can touch a job; Frey-Osborne measures the chance the
  whole job is automated. High-education jobs are exposed but not at risk. Frey-Osborne is the most consistent match
  for BLS-projected decline (ρ = −0.42 overall), but **not the only one**: within Job Zones 3 and 5 the exposure
  indices track decline as strongly or more. This supersedes the earlier "only risk tracks decline" reading (#34).
- **Agreement beats any single index.** The 49 high-tier occupations all three indices flag are the only group BLS
  projects to shrink (median −1.9%, −2.6% employment-weighted). Highly exposed jobs that Frey-Osborne rates lower are
  projected to grow 4.5% (#34).
- **What a job involves does not predict the disagreement.** A small neural network on 35 grouped O\*NET features
  scores R² = −0.002, no better than the mean, and moves to −0.157 on another seed. A documented null result (#33).
- **The results are robust** to the SOC crosswalk (hand-mapped, automated, or untransformed) and to Kendall vs
  Spearman. The within-Job-Zone result also holds for every Eloundou variant; the overall correlation does not for α.
- **Clustering uses k = 3** (k = 2 ties on silhouette, but k = 3 isolates the jobs all three indices call exposed).

## Decisions

| #   | Date       | Decision                                                                                                                                                                                                      | Why                                                                                                                                                               | Alternatives considered                                                                 | Where                                                                |
| --- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| D11 | 2026-12-01 | Report the optional Keras model as a documented null result rather than tuning for a better score. | R² = −0.002 on the held-out set and −0.023 cross-validated; the same model scores −0.002, −0.157 and −0.010 on three seeds, so with 510 training rows there is no signal to report. Issue #33 anticipates this outcome. | Tuning the architecture or the feature set (little prospect of signal, and #31's trees are the better next test). | [`keras_model.ipynb`](../notebooks/keras_model.ipynb) |
| D10 | 2026-12-01 | **Keep Frey-Osborne.** It stays in the merged table and in the consensus flag. | It disagrees because it measures a different construct, and it is the only index clearly linked to BLS-projected decline (ρ = −0.42). Agreement across all three is what isolates the occupations actually projected to shrink. | Dropping it, which would gain 97 occupations (693 → 790) but lose the one signal that tracks decline. This closes the meeting-four question. | [`bls_projections_check.ipynb`](../notebooks/bls_projections_check.ipynb) §1–2 |
| D9  | 2026-12-01 | BLS comparisons use projected employment change for **2025–2035**, not the 2024–34 the project overview names. | That is the range our BLS file actually covers (`bls_emp_2025`, `bls_emp_2035`); using the overview's years would mean citing numbers we do not have. | Re-sourcing a 2024–34 projection file (more work, no benefit to the comparison). | [`bls_projections_check.ipynb`](../notebooks/bls_projections_check.ipynb) |
| D8  | 2026-10-27 | Read "try the kindle" in the meeting-three notes as Kendall's τ.                                                                                                                                              | It sits next to "if it changes the correlations", and Kendall is the standard second rank correlation.                                                            | — (confirm with the advisor).                                                           | §2                                                                   |
| D7  | 2026-10-27 | Read "trade datasets" as _swap one dataset for an alternative_: Eloundou human-rated, α and γ in place of GPT-4 β.                                                                                            | Uses data we already have; tests whether findings depend on GPT-4 rating. Trading data with other teams needs their agreement first.                              | Exchanging datasets with other teams (still open).                                      | [`advisor_meeting_4.ipynb`](../notebooks/advisor_meeting_4.ipynb) §4 |
| D6  | 2026-10-27 | Case studies picked by 2025 employment among jobs the advisor named: elementary and secondary teachers, general office clerks, secretaries, customer service reps, retail salespersons (+ registered nurses). | Advisor asked for jobs relevant to most people; employment is an objective way to pick them.                                                                      | Picking the largest index disagreements (more dramatic, less relatable).                | §6; full write-ups stay in issue #13                                 |
| D5  | 2026-10-27 | Split occupations into four exposure/risk groups at the 50th percentile; exposure = mean of Eloundou β and AIOE ranks.                                                                                        | Eloundou and AIOE correlate 0.86, so averaging them is a fair single exposure score; the median cut is simple to explain.                                         | Using clusters instead of fixed cuts.                                                   | §5                                                                   |
| D4  | 2026-10-27 | Job Zone is binned to the nearest whole zone (`pd.cut` at 2.5 / 3.5 / 4.5; halves round down).                                                                                                                | 22 occupations have fractional zones because they average several O\*NET occupations.                                                                             | Dropping fractional ones (loses data); `round()` (rounds halves to even, inconsistent). | §1                                                                   |
| D3  | 2026-10-27 | Hand-mapped the 18 SOC 2010 codes the automated crosswalk drops (17 Frey-Osborne, 1 AIOE), by title match, then broad-code prefix, then 2 by hand. Used only as a sensitivity check; **not added to v1**.     | It recovers 75 occupations (physicians, nurses, postsecondary teachers) but moves correlations by ≤ 0.06, so v1 stays as is and the change is documented instead. | Adding them to v1 (would change every downstream number for little gain).               | §3, `data/interim/hand_crosswalk_dropped_codes.csv`                  |
| D2  | 2026-10-27 | Spearman stays the headline correlation; Kendall reported as a check.                                                                                                                                         | Kendall gives the same signs and conclusions with smaller values by construction.                                                                                 | Switching to Kendall.                                                                   | §2                                                                   |
| D1  | 2026-10-27 | Clustering uses k = 3.                                                                                                                                                                                        | Silhouette for k = 2 (0.463) and k = 3 (0.461) is a tie; k = 3 separates the "high on all three" group, the one place the indices agree.                          | k = 2 (briefly used, then reverted).                                                    | [`clustering.ipynb`](../notebooks/clustering.ipynb)                  |

## Assumptions still in force

- Percentile ranks among the 693 occupations scored by all three indices are the comparison scale (Task 7).
- Counts are unweighted: every occupation counts once regardless of employment, except where a figure says otherwise.
- Frey-Osborne (2013) predates LLMs; its "risk" means automation by the technology of that time.
- O\*NET features are averaged over O\*NET children for each SOC 2018 code.

## Open questions for the advisor

- Should agreement results from now on be reported within Job Zone by default?
- The agreed/contested flag uses a 20-percentile-point threshold between AIOE and Eloundou. That is our judgement
  call, not derived, and it decides how many occupations swytch may show a single number for (currently 126 of 693).
- Issues #30, #31 and #32 (regression, tree-based models, feature importance) are still open, so the only modelling
  result on the divergence target is the null one in D11.
