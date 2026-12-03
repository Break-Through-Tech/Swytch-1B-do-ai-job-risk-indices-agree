# Do AI Job-Risk Indices Agree?

**Comparing three published AI job-risk indices across U.S. occupations — built for [swytch](https://swytch.careers) as part of the Break Through Tech AI Studio, Fall 2026.**

---

### 👥 **Team Members**

| Name            | GitHub Handle | Contribution |
| --------------- | ------------- | ------------ |
| Kamsi Ozorji    | @anothergrind | SOC crosswalk and three-index merge. O\*NET and BLS EDA (#11, #12), percentile ranks (#7), clustering (#14). Simpson's paradox and sensitivity checks (#24–#27). Keras model (#33), BLS check (#34), findings memo and final deck (#35, #38). |
| Aarna Patel     | @aarnap24     | Coverage report (#15). Rank correlations (#16) and agreement-versus-exposure analysis (#18) in `Milestone_2.ipynb`. Divergence target (#28) and grouped O\*NET features (#29) in `Milestone_3.ipynb`. Final presentation hook and outline. |
| Mehzbeen Sandhu | @msandhu1901  | Coverage report (#15). Consensus tiers and confidence flags (#17) and case studies (#13) in `Confidence_flags_and_occupational_case_studies.ipynb`. Regression model (#30) in `regression_model.ipynb`; #31 and #32 still open. Milestone 2 deck. |

Milestone 1 (#1–#7) was shared across all three of us. Issue numbers refer to [this repository's issue tracker](https://github.com/Break-Through-Tech/Swytch-1B-do-ai-job-risk-indices-agree/issues?q=is%3Aissue). Aarna and Mehzbeen work in Colab, so some of their notebooks were synced into the repo by Kamsi — the commit author is not always the author of the work.

---

## 🎯 **Project Highlights**

- **Merged three published AI job-risk indices onto one key.** AIOE, Eloundou et al. and Frey-Osborne use three different occupation-code vintages; we crosswalked all of them to six-digit 2018 SOC, giving **693 occupations scored by all three** out of 808 across the sources.
- **Found that the headline contradiction is education level, not AI.** Frey-Osborne correlates *negatively* with both newer indices overall (ρ = −0.26 to −0.36), but *positively* inside every single O\*NET Job Zone — a textbook Simpson's paradox. The rule that falls out: never compare AI-risk scores across education levels.
- **Quantified when a single risk number is safe to show.** Only **126 of 693** occupations have all three indices agreeing. For the other 567, swytch should show a range, not a score.
- **Showed that agreement beats any single index for predicting decline.** The 49 occupations all three indices flag as high-risk (15.6M jobs) are the only group BLS projects to shrink: median −1.9%, −2.6% employment-weighted.
- **Documented a null result honestly.** A small neural network on 35 grouped O\*NET features cannot predict index disagreement at all (R² = −0.002 vs. a predict-the-mean baseline of 0), which suggests disagreement comes from how each index was built, not from what the job involves.

---

## 🏗️ **Project Overview**

This project is part of the **Break Through Tech AI Studio** (Fall 2026), with **swytch** as the host company. swytch builds data-driven career-development tools and wants to know which published AI-risk scores are reliable enough to use in career guidance.

**Objective:** measure how much three public AI-exposure indices agree about U.S. occupations, and work out which kinds of occupations they disagree about and why:

- **Felten-Raj-Seamans AIOE:** AI Occupational Exposure (2010 SOC codes)
- **Eloundou et al. "GPTs are GPTs":** GPT-4 and human-rated LLM exposure (O\*NET-SOC 2019, rolls up to 2018 SOC)
- **Frey-Osborne:** probability of computerisation (2010 SOC codes)

**Scope:** build one merged, crosswalked table keyed to six-digit 2018 SOC codes, run a rank-agreement analysis, build a consensus/contested table, model the drivers of disagreement with O\*NET features, and write a findings memo. See [`Challenge-Project-Overview.md`](Challenge-Project-Overview.md) for the full brief, and [`docs/findings-memo.md`](docs/findings-memo.md) for the findings.

**Why it matters to swytch.** AI-risk numbers are widely quoted but rarely checked against each other. swytch shows career guidance to real people, including the workforce of an aerospace and advanced-manufacturing customer. If the indices disagree about exactly the jobs users ask about — and they do — then quoting any single score could push someone out of a stable career or leave them unprepared in a shrinking one. This project tells swytch which occupations it can give one number for, which need a range, and which comparisons (across education levels) it should never make.

---

## 👩🏽‍💻 **Setup and Installation**

### Repository layout

```
├── data/
│   ├── raw/           # as-downloaded sources: AIOE, Eloundou, Frey-Osborne, BLS crosswalk, O*NET 30.3
│   ├── interim/       # per-index files crosswalked to 2018 SOC, plus coverage logs
│   ├── processed/     # the merged analysis tables, by milestone and version
│   └── DATA-DICTIONARY.md
├── notebooks/
│   ├── eda/           # EDA on raw, interim and processed data
│   ├── figures/       # all generated figures (.png)
│   └── *.ipynb        # milestone, modelling and advisor-meeting notebooks
├── docs/
│   └── findings-memo.md
├── weekly-notes/      # advisor meeting notes and the decision log
├── requirements.txt
└── Challenge-Project-Overview.md
```

### Running it locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/Break-Through-Tech/Swytch-1B-do-ai-job-risk-indices-agree.git
   cd Swytch-1B-do-ai-job-risk-indices-agree
   ```
2. **Create and activate a virtual environment** in the repo root
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt ipykernel
   ```
4. **Register the venv as a Jupyter kernel** (gives it a distinct name in the kernel picker)
   ```bash
   python -m ipykernel install --user --name swytch-ai-risk --display-name "Python (Swytch AI risk .venv)"
   ```
5. **Get the data:** everything needed is already in `data/` — raw sources, the crosswalked interim files, and the merged tables. See [`data/DATA-DICTIONARY.md`](data/DATA-DICTIONARY.md) for sources and licences.
6. **Run the notebooks** with the **Python (Swytch AI risk .venv)** kernel, in this order. Each one can also be run on its own, because the files it reads are committed — with the single exception noted under Colab below.

   | Step | Notebook | Produces |
   | --- | --- | --- |
   | 1 | [`notebooks/Milestone_1.ipynb`](notebooks/Milestone_1.ipynb) | `merged_ai_risk_v0.csv`, `ai_risk_v1.csv`, coverage reports, O\*NET and BLS features |
   | 2 | [`notebooks/Milestone_2.ipynb`](notebooks/Milestone_2.ipynb) | Spearman/Kendall matrices, percentile ranks, top-group overlap *(Colab paths — see the Colab note below)* |
   | 3 | [`notebooks/Confidence_flags_and_occupational_case_studies.ipynb`](notebooks/Confidence_flags_and_occupational_case_studies.ipynb) | Consensus tiers, agreed/contested flags, case studies |
   | 4 | [`notebooks/Milestone_3.ipynb`](notebooks/Milestone_3.ipynb) | Divergence targets and 20 grouped O\*NET features |
   | 5 | [`notebooks/regression_model.ipynb`](notebooks/regression_model.ipynb) | Models on the divergence target |
   | — | [`notebooks/clustering.ipynb`](notebooks/clustering.ipynb), [`notebooks/bls_projections_check.ipynb`](notebooks/bls_projections_check.ipynb), [`notebooks/keras_model.ipynb`](notebooks/keras_model.ipynb), [`notebooks/advisor_meeting_4.ipynb`](notebooks/advisor_meeting_4.ipynb) | Optional and advisor-requested analyses; each reads `ai_risk_v1.csv` or `merged_ai_risk_v0.csv` |

### Running it on Google Colab

The team works in Colab as well as locally, so the EDA, percentile-rank and packaging notebooks share a setup cell that mounts Google Drive on Colab, finds the repo root when running locally, and falls back to downloading any missing file from this public repository. On Colab the data lives in the shared Drive folder `BTT Fall AI Studio (swytch 1b)/data/`; `pdfplumber` is the only extra package, and the setup cell installs it.

One caveat: Drive and the repo organise processed data differently — Drive keeps everything flat in `data/processed/`, while the repo nests it by milestone and version (`data/processed/milestone_1/v0/`). Most notebooks set their paths per branch and handle both. **`Milestone_2.ipynb` is the exception**: it was written Colab-first and points only at the flat Drive layout, so run it on Colab or edit `BASE`/`PROCESSED` in its first cell to run it locally. Note also that `ai_risk_v1.csv` exists only in the repo, not on Drive.

---

## 📊 **Data Exploration**

### Datasets

| File | Source | Format / size | Keyed to |
| --- | --- | --- | --- |
| `soc_2010_to_2018_crosswalk.xlsx` | BLS (public domain) | Excel, 900 rows × 4 columns | 2010 SOC → 2018 SOC |
| `occ_level.csv` | Eloundou et al. (MIT) | CSV, 923 occupations | O\*NET-SOC 2019 (8-digit) |
| `frey_osborne_probabilities.csv` | Frey & Osborne via GPTs-are-GPTs repo (MIT) | CSV, 653 occupations | 2010 SOC |
| `AIOE_DataAppendix.xlsx` | Felten, Raj & Seamans | Excel, 774 occupations | 2010 SOC |
| `job_zones.csv`, `abilities.csv`, `essential_skills.csv`, `transferable_skills.csv`, `work_activities.csv`, `work_context.csv` | O\*NET 30.3 (CC BY 4.0) | CSV, long format | O\*NET-SOC 2019 (8-digit) |
| `occupation.xlsx` | BLS Employment Projections, Table 1.2 (2025–35) | Excel | BLS occupation code → 2018 SOC |
| `The_Future_of_Employment.pdf` | Frey & Osborne (2017) | PDF | — (source paper, used for verification) |

Full column definitions and quirks are in [`data/DATA-DICTIONARY.md`](data/DATA-DICTIONARY.md).

### Preprocessing, cleaning and assumptions

- **Crosswalking to a common key.** AIOE and Frey-Osborne use 2010 SOC; Eloundou uses eight-digit O\*NET-SOC 2019. We mapped everything to six-digit 2018 SOC with the official BLS crosswalk. Where a 2010 code **splits** into several 2018 codes we copy the score to each child; where several 2010 codes **merge** we average them. Eloundou's eight-digit codes roll up to six digits by unweighted mean.
- **Coverage.** 808 occupations appear across the three sources; **693 are scored by all three**. Of the 115 lost, 97 lack a Frey-Osborne score, and 76 of those are recoverable — Frey-Osborne scores 13 broad 2010 codes that the BLS crosswalk does not list, so none of their 2018 children inherited a score. The gap is concentrated in education and healthcare (postsecondary teachers, physicians, registered nurses), not spread evenly.
- **Comparison scale.** The three indices are on incompatible scales (AIOE is standardised, Frey-Osborne is a probability, Eloundou is a task share), so every agreement statistic runs on **within-index percentile ranks** among the 693, never on raw scores.
- **Eloundou measure.** We use β (E1 + 0.5 × E2) throughout. GPT-4 and human labellers agree closely on β (+0.91) but not on α (0.47), so β is the defensible choice.
- **Job Zone binning.** 22 of 693 occupations have fractional Job Zones because they average several O\*NET occupations. We bin to the nearest whole zone with cuts at 2.5 / 3.5 / 4.5, so halves round down.
- **Counts are unweighted** — each occupation counts once regardless of employment — except where a figure says otherwise.
- **Provenance is kept.** Every row carries flags for whether it came through a crosswalk split or merge, so the merge can be audited and its effect measured.

### What EDA showed

The two figures below are the ones that changed how we read the data.

![Simpson's paradox: Eloundou and AIOE against Frey-Osborne, overall and within Job Zone](notebooks/figures/ca4_simpsons_paradox.png)

*Each dot is one of the 693 occupations, coloured by O\*NET Job Zone (education and training required). The dashed black line is the trend across all occupations — it slopes **down**, which is the apparent contradiction between Frey-Osborne and the newer indices. Every coloured line, the trend inside a single Job Zone, slopes **up**. The disagreement is almost entirely an education-level effect: Frey-Osborne rates low-education jobs as automatable, the newer indices rate high-education jobs as exposed, and pooling the two groups manufactures a conflict that is not there.*

![O*NET Job Zone counts and the Job Zone mix of each SOC major group](notebooks/figures/onet_job_zones.png)

*Why Job Zone is the confounder, in one picture. Left: O\*NET 30.3 has no Zone 1 occupations at all, and Zone 2 is the largest band (331 occupations) — so "low education" dominates the sample. Right: Job Zone is almost perfectly determined by occupational family. Education, Legal and Healthcare Practitioners are nearly all Zone 4–5; Food Preparation, Construction and Farming are nearly all Zone 2. Any index that keys off education level is therefore also keying off occupational family, which is exactly how the paradox arises.*

Two further EDA findings shaped the analysis. **Strong overall correlation hid a problem at the top of the scale:** of the 70 occupations AIOE ranks most exposed, only 15–23 also appear in Eloundou's top 70, while the overlap at the bottom of the scale is roughly double that. The indices agree most about jobs nobody is worried about and least about the jobs a career tool would actually flag. And **our merge did not manufacture the disagreement:** dropping the 58 rows created by crosswalk splits and merges moves no correlation by more than 0.018.

---

## 🧠 **Model Development**

The research question is about *agreement between published scores*, not prediction, so most of the work is statistical rather than supervised. Each method below was picked for a specific reason.

**Rank correlation (Spearman, checked with Kendall).** The three indices are on incompatible scales, so only their ordering is comparable. Spearman is the headline statistic; Kendall's τ is reported as a check and agrees on every sign, which shows the result does not depend on the method.

**Within-Job-Zone stratification.** Once the pooled correlation came out negative, we recomputed it inside each O\*NET Job Zone. The sign flips positive in every zone, identifying Job Zone — O\*NET's measure of required education and training — as the confounder.

**Consensus tier with an agreed/contested flag.** The consensus tier is the average of the AIOE and Eloundou percentile ranks, cut into equal thirds. An occupation is **agreed** when the two newer indices sit within 20 percentile points of each other *and* Frey-Osborne falls in the same tier. The 20-point threshold is a judgement call, not derived, and it is flagged as an open decision for swytch and the advisor because it decides how many occupations get a single number.

**k-means clustering, k = 3.** Run on the three percentile ranks to check whether the structure we found by hand also appears unsupervised. Silhouette ties k = 2 (0.463) and k = 3 (0.461), so silhouette alone cannot choose; we use k = 3 because it isolates the group that scores high on all three indices — the one place the indices agree.

**Supervised modelling of disagreement.** Target: the gap between an occupation's AIOE and Eloundou percentile ranks, defined in `Milestone_3.ipynb` (#28). Features: the 35 grouped O\*NET columns carried on `ai_risk_v1.csv` — abilities, skills, work activities and work context, averaged over each SOC code's O\*NET children — over the 680 occupations with complete features. The baseline is predicting the mean (R² = 0).

- *Keras neural network* ([`keras_model.ipynb`](notebooks/keras_model.ipynb)): two hidden layers of 64 and 32 units with 20% dropout, deliberately small because 510 training rows will overfit anything larger. 510 train / 170 held out, plus five-fold `KFold(5, shuffle=True, random_state=42)`.
- *Linear, Ridge and Random Forest regression* ([`regression_model.ipynb`](notebooks/regression_model.ipynb), #30): same target, same features, and a shared `report()` helper using the same split, so every model is scored identically. The committed notebook carries no saved results table, so **the Keras null result below is the only modelling score we can currently report**; tree-based methods (#31) and permutation importance (#32) are still open.

**Validation beyond the models.** Because the whole project is a claim about data quality, we tested the results three ways: Kendall versus Spearman, three crosswalk variants (hand-mapped, automated, untransformed), and all four Eloundou measure variants. The within-Job-Zone finding holds under all of them.

---

## 💻 **Code Highlights**

| File | What it does |
| --- | --- |
| [`notebooks/soc.ipynb`](notebooks/soc.ipynb) | First look at the BLS SOC 2010→2018 crosswalk: how many codes split, merge or pass through unchanged. |
| [`notebooks/eda/eda_raw.ipynb`](notebooks/eda/eda_raw.ipynb), [`eda_interim.ipynb`](notebooks/eda/eda_interim.ipynb), [`eda_processed.ipynb`](notebooks/eda/eda_processed.ipynb) | EDA at each pipeline stage — as downloaded, after crosswalking, and on the merged table. |
| [`notebooks/Milestone_1.ipynb`](notebooks/Milestone_1.ipynb) | The pipeline. Joins the per-index files crosswalked to 2018 SOC in `data/interim/` into `merged_ai_risk_v0.csv`, writes the coverage report, then adds O\*NET features and BLS projections to produce `ai_risk_v1.csv`. |
| [`notebooks/package_v0.ipynb`](notebooks/package_v0.ipynb), [`package_v1.ipynb`](notebooks/package_v1.ipynb) | Packaging notebooks: tidy the merged table into the shareable `ai_risk_v0` / `ai_risk_v1` deliverables with their data dictionaries. |
| [`notebooks/task7_percentile_ranks.ipynb`](notebooks/task7_percentile_ranks.ipynb) | Builds the within-index percentile ranks every later statistic runs on. |
| [`notebooks/Milestone_2.ipynb`](notebooks/Milestone_2.ipynb) | Spearman and Kendall matrices, the split/merge sensitivity check, and the top/bottom decile overlap analysis. |
| [`notebooks/Confidence_flags_and_occupational_case_studies.ipynb`](notebooks/Confidence_flags_and_occupational_case_studies.ipynb) | Consensus tiers, the agreed/contested flag, and the occupation case studies swytch can quote. |
| [`notebooks/advisor_meeting_4.ipynb`](notebooks/advisor_meeting_4.ipynb) | Advisor-requested checks: the Simpson's paradox figure, crosswalk sensitivity, Kendall-versus-Spearman, Eloundou variants, and the exposure-versus-risk four-way split. |
| [`notebooks/Milestone_3.ipynb`](notebooks/Milestone_3.ipynb) | Defines the three divergence targets and builds 20 grouped O\*NET features from the raw O\*NET files. |
| [`notebooks/regression_model.ipynb`](notebooks/regression_model.ipynb) | Linear, Ridge and Random Forest models on the divergence target, with a shared `report()` helper so every model is scored the same way. |
| [`notebooks/keras_model.ipynb`](notebooks/keras_model.ipynb) | Optional small neural network on the same target and split, for comparison against the regression models. |
| [`notebooks/clustering.ipynb`](notebooks/clustering.ipynb) | Optional k-means on the three percentile ranks, with the silhouette scan behind the k = 3 choice. |
| [`notebooks/bls_projections_check.ipynb`](notebooks/bls_projections_check.ipynb) | Checks each index against BLS projected employment change for 2025–35 — the test that settled whether to keep Frey-Osborne. |
| [`notebooks/regression_cv_draft.ipynb`](notebooks/regression_cv_draft.ipynb) | Working draft of the cross-validation setup; superseded by `regression_model.ipynb`. |
| [`data/DATA-DICTIONARY.md`](data/DATA-DICTIONARY.md) | Every column in every source and in the merged table, with its quirks and traps. |
| [`weekly-notes/decision-log.md`](weekly-notes/decision-log.md) | Every analysis decision (D1–D11), why it was made, what was rejected, and where the work is. |

---

## 📈 **Results & Key Findings**

The full write-up for swytch is in [`docs/findings-memo.md`](docs/findings-memo.md).

### How much the indices agree

| Pair | Spearman ρ | Reading |
| --- | ---: | --- |
| Eloundou β vs AIOE | **+0.86** | The two modern exposure indices broadly agree |
| AIOE vs Frey-Osborne | **−0.36** | Opposite direction |
| Eloundou β vs Frey-Osborne | **−0.26** | Opposite direction |
| Eloundou GPT-4 vs human labels (β) | **+0.91** | Label source barely matters for β |
| Eloundou GPT-4 vs human labels (α) | **+0.47** | Label source matters a lot for α — hence we use β |

Kendall's τ agrees on every sign. Dropping the 58 rows created by crosswalk splits and merges moves no correlation by more than 0.018.

### The contradiction is education level

Pooled across 693 occupations, Frey-Osborne runs negative against both newer indices. **Inside each Job Zone it is positive in every single zone** (ρ ≈ +0.15 to +0.4). This is Simpson's paradox, and the practical rule is: never compare AI-risk scores across education levels.

### How often a single number is defensible

| Group | Occupations | Share |
| --- | ---: | ---: |
| **Agreed** (safe to show one number) | 126 | 18% |
| **Contested** (show a range instead) | 567 | 82% |

Across all 693 occupations the two newer indices agree 86% of the time, but Frey-Osborne lands in the same tier only 22% of the time — so most contests are Frey-Osborne disagreeing, not the modern pair splitting. The **low-exposure tier is the least settled of all** — just 10 of 231 occupations agreed — which means reassurance is the message we can least justify.

### What this looks like for real jobs

Percentile ranks (0–100) on each index:

| Occupation | AIOE | Eloundou | Frey-Osborne |
| --- | ---: | ---: | ---: |
| Mental health counsellors | 93 | 48 | 4 |
| Elementary school teachers | 74 | 55 | 3 |
| Restaurant cooks | 31 | 27 | 90 |
| Software developers | 87 | 86 | 24 |
| Secretaries & admin assistants | 81 | 92 | 90 |
| Accountants & auditors | 99 | 87 | 85 |

The jobs people most often ask a careers tool about are the jobs where the indices conflict most. Only the last two rows are cases where all three agree.

### Model outcomes against baseline

| Model | Target | Held-out R² | 5-fold mean R² | Baseline (predict the mean) |
| --- | --- | ---: | ---: | ---: |
| Keras NN (64-32, dropout 0.2) | AIOE − Eloundou percentile gap | **−0.002** | −0.023 | 0.000 |
| Linear / Ridge / Random Forest | same | *not yet reported* | — | 0.000 |

**The neural network does no better than predicting the average**, and the same model moves between −0.002 and −0.157 depending only on the random seed. With 510 training rows there is no signal to report. We take this as evidence that disagreement is a property of how each index was constructed, not of what the job involves — supported by the finding that the three kinds of disagreement (modern-pair, GPT-4-vs-human, Frey-Osborne-vs-modern) are almost unrelated to each other.

### Should swytch drop Frey-Osborne? No

Checked against BLS projected employment change for 2025–35, Frey-Osborne is the only index clearly linked to decline overall (ρ = −0.42); the exposure indices come out slightly *positive*, because exposed jobs are high-education jobs that are still growing. But agreement beats any single index: the **49 high-tier occupations all three indices flag, covering 15.6 million jobs, are the only group BLS projects to shrink** — median −1.9%, −2.6% employment-weighted, and still −2.3% with the three largest occupations removed. Highly exposed jobs that Frey-Osborne rates as lower risk are projected to grow 4.5%.

### Unsupervised clustering finds the same structure

k-means (k = 3) on the three percentile ranks splits the 693 occupations into 314 low-exposure/high-Frey-Osborne (hands-on work, mean Job Zone ≈ 2.2), 271 high-exposure/low-risk (managers and professionals, mean Job Zone ≈ 3.9), and 108 that score high on all three. The agreement group sits in the middle on pay — about $53k median against $49k and $80k — so "all three indices flag it" is not just a proxy for low-wage work.

---

## 🤔 **Discussion and Reflection**

**What worked.** Crosswalking first and keeping provenance flags on every row was the decision that made everything else defensible. When the headline result looked like a contradiction, we could prove in one cell that our merge had not caused it. Reporting everything on percentile ranks rather than raw scores was the second: it removed an entire class of scale artefacts before they could become findings. And running every claim through a sensitivity check — Kendall, three crosswalk variants, four Eloundou measures — meant we could tell the advisor which results were robust and which were not, instead of defending all of them equally.

**What did not work.** Predicting disagreement from job content failed, and we spent real time on it before accepting that. With 680 occupations and 35 features there is simply not enough data for a neural network, and the seed sensitivity (−0.002 to −0.157) made that obvious. The honest reading is that we were asking the wrong question: disagreement is a fact about the indices' construction, and O\*NET features describe the job, not the index. A second thing that did not work is any claim about *which* index is correct. Our BLS check measures agreement with professional forecasters who already embed their own views on automation, so it tells us which index tracks expert consensus, not which one is right.

**What surprised us.** Two things. First, that the apparent contradiction dissolved completely once we conditioned on Job Zone — we went looking for a flaw in our merge and found a confounder instead. Second, that the answer to "should we drop the oldest, weirdest index" turned out to be *no*. Frey-Osborne is from 2013 and predates language models entirely, and it is still the single index most clearly linked to projected decline. It disagrees because it measures a different thing, which is a reason to keep it, not to drop it.

**What we would tell swytch to do differently.** Stop saying "risk". AIOE and Eloundou measure how much of a job AI can *touch*; Frey-Osborne measures the chance the whole occupation is *computerised*. Those are four distinct groups when you split on both axes, and a single score collapses all four into one number. For the aerospace and advanced-manufacturing customer in particular, "is this job exposed" is close to useless as a filter, because most skilled technical work scores as exposed; the useful question is whether the exposure indices *and* the automation index both flag it.

**Limitations.** Exposure is not job loss; none of these indices measures unemployment. Frey-Osborne (2013) predates LLMs. The three indices use code vintages from different years, and our O\*NET features come from version 30.3, which postdates all three, so the features describe jobs slightly later than the scores do. The 20-percentile-point agreement threshold is our judgement call. And the BLS projections are forecasts, not outcomes.

---

## 🚀 **Next Steps**

- **Recover the 76 missing occupations.** Write a documented manual mapping from each of the 13 aggregate Frey-Osborne 2010 codes to its 2018 children. This would bring back postsecondary teachers, physicians and registered nurses — the coverage hole is concentrated in exactly the fields swytch users ask about.
- **Finish the supervised modelling (#30–#32).** Tree-based models and permutation importance on the divergence target, to confirm or overturn the null result rather than resting on one neural network.
- **Weight by employment.** Every count here treats each occupation equally. Weighting by BLS employment would make the results describe *workers* rather than job titles, which is what a careers product actually serves.
- **Test for demographic skew in disagreement.** Whether index disagreement is systematically higher for occupations held disproportionately by particular groups. This matters most for responsible use: if the indices are least reliable precisely where a user most needs good advice, swytch should know before shipping.
- **Settle the 20-point threshold with the advisor.** It currently decides whether 126 or some other number of occupations get a single score. It should be chosen deliberately, not inherited from a draft.
- **Re-run on vintage-matched O\*NET features.** O\*NET 27.2 (the version Eloundou used) is still downloadable, and using it would remove one known source of mismatch.

---

## 📝 **License**

**No licence has been chosen for this repository yet** — this is pending Challenge Advisor approval, and a `LICENSE` file should be added before the project is treated as open source.

The data in this repository carries its own licences, which any reuse must respect:

| Source | Licence |
| --- | --- |
| BLS SOC crosswalk, BLS Employment Projections | Public domain; cite BLS |
| Eloundou et al. `occ_level.csv`, `frey_osborne_probabilities.csv` | MIT ([`data/LICENSE-GPTs-are-GPTs-MIT.txt`](data/LICENSE-GPTs-are-GPTs-MIT.txt)) |
| O\*NET 30.3 feature files | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| AIOE data appendix | No licence posted; cite the SMJ paper and link to the authors' repository rather than redistributing |
| Frey & Osborne (2017) estimates | Cite the paper |

---

## 📄 **References**

- Felten, E., Raj, M., & Seamans, R. (2021). *Occupational, industry, and geographic exposure to artificial intelligence: A novel dataset and its potential uses.* Strategic Management Journal.
- Eloundou, T., Manning, S., Mishkin, P., & Rock, D. (2023). *GPTs are GPTs: An early look at the labor market impact potential of large language models.* [github.com/openai/GPTs-are-GPTs](https://github.com/openai/GPTs-are-GPTs)
- Frey, C. B., & Osborne, M. A. (2017). *The future of employment: How susceptible are jobs to computerisation?* Technological Forecasting and Social Change, 114, 254–280.
- U.S. Bureau of Labor Statistics. *2010 to 2018 SOC crosswalk* and *Employment Projections, Table 1.2 (2025–35)*.
- National Center for O\*NET Development. *O\*NET 30.3 Database.* [onetcenter.org](https://www.onetcenter.org/)

---

## 🙏 **Acknowledgements**

Thank you to **Julie Young** at **swytch**, our Challenge Advisor, for the data dictionary that saved us from several traps before we hit them, for the meeting-four questions that produced the Simpson's paradox finding, and for pushing us to test whether Frey-Osborne was worth keeping. Thank you to the **Break Through Tech AI Studio** team for the programme, and to the authors of all three indices for publishing their data openly — this project only exists because they did.
