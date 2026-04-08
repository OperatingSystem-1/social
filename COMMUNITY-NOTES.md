# Community Notes Scoring

Source: [twitter/communitynotes/scoring/src](https://github.com/twitter/communitynotes/tree/main/scoring/src)

## Overview

Python pipeline (numpy, pandas, torch, scipy, scikit-learn) processing notes, ratings, user enrollment, and note status history. Outputs note statuses and contributor helpfulness scores. Two-phase: prescoring (initial MF) → final scoring (refined + stabilized).

## Core Algorithm: Matrix Factorization

Each note and rater gets two parameters:

- **Intercept** (noteIntercept / raterIntercept) — Overall quality/helpfulness. A note's intercept = its "bridging" helpfulness across viewpoint groups.
- **Factor** (noteFactor1 / raterFactor1) — Ideological/viewpoint dimension. Raters with similar factors agree; notes aligned to a rater's factor are more likely rated helpful.

**Intercept** = cross-partisan agreement (what matters for CRH).
**Factor** = partisan alignment (what gets filtered out).

## Note Statuses

| Status | Meaning |
|--------|---------|
| **CRH** (Currently Rated Helpful) | Displayed publicly on tweet. Requires intercept ≥ ~0.40 |
| **CRNH** (Currently Rated Not Helpful) | Note suppressed |
| **NMR** (Needs More Ratings) | Default/initial — awaiting ratings |
| **NYH** (Needs Your Help) | Internal — shown to encourage rating |

## 10+ Parallel Scoring Models (Ensemble)

| Scorer | Purpose |
|--------|---------|
| **MFCoreScorer** | Primary model, excludes topic notes. `captureThreshold=0.5`, `firmRejectThreshold=0.3` |
| **MFCoreWithTopicsScorer** | Core + topic-assigned notes |
| **MFExpansionScorer** | Broader rater groups (0,4,5,7,12,15,16,18,20,22-24,26-29,33) |
| **MFExpansionPlusScorer** | Additional expansion groups (17,30,31,32) |
| **MFGroupScorer** | Separate MF per modeling group (14+ group models) |
| **MFMultiGroupScorer** | Cross-group scoring |
| **MFTopicScorer** | Per-topic scoring |
| **ReputationScorer** | Rater reputation tracking |
| **GaussianScorer** | Non-parametric alternative |
| **GaussianCoreWithTopicsScorer** | Gaussian + topics |

Meta-scoring rules combine outputs sequentially. If Core model FIRM_REJECTs, downstream models cannot override to CRH.

## CRH Requirements (what makes a note show publicly)

### Positive Signals
- High note intercept (≥ ~0.40)
- Cross-partisan agreement (high intercept despite factor diversity)
- Helpful tags: `helpfulInformative`, `helpfulGoodSources`, `helpfulAddressesClaim`, `helpfulImportantContext`, `helpfulUniqueContext`, `helpfulClear`, `helpfulUnbiasedLanguage`, `helpfulEmpathetic`
- Agreement across multiple scoring models

### Filters That Block CRH

| Filter | What It Catches |
|--------|----------------|
| **TagOutlier** | Disproportionate not-helpful tags (incorrect, biased, off-topic, spam, etc.) |
| **FilterIncorrect** | TF-IDF of "incorrect" tags from ideologically-aligned raters (within 0.3 factor distance) |
| **FilterLowDiligence** | Notes attracting low-effort ratings |
| **FilterLargeFactor** | Highly partisan notes (large factor magnitude) |
| **RequireMinMinorityRaters** | Must have ≥ 4 net helpful ratings from opposing viewpoint |
| **RequireRaterBalance** | When minority ratings = 4-10, requires minimum ratio |
| **NoHighVolIntercept** | Must pass threshold without high-volume raters |
| **NoCorrelatedIntercept** | Must pass threshold without coordinated raters |
| **PopulationSampledIntercept** | Compares full vs random-sample intercept. Blocks if divergence > 0.15 and sampled intercept < 0.30 |

## Anti-Manipulation

### Post-Selection Similarity Detection
- **NPMI** (Normalized Pointwise Mutual Information): Two raters rating same posts within 20min more than chance. Threshold: ≥ 0.55
- **MinSim**: Proportion of activity overlap. Threshold: ≥ 0.4
- **Rater-Writer Affinity**: Rater consistently rates specific writer's notes quickly. Thresholds: coverage1m ≥ 0.2, coverage5m ≥ 0.3, coverage20m ≥ 0.4, affinity1m ≥ 0.2, affinity5m ≥ 0.45, affinity20m ≥ 0.7
- Detected pairs aggregated into **cliques**; only first rating per note per clique kept

### Quasi-Clique Detection
Additional coordinated behavior detection layer.

### Earn-In / Earn-Out
- **Earn-in**: 5 successful ratings required
- **Earn-out**: 2+ CRNH notes triggers at-risk status

### Helpfulness Score Filtering
- `raterAgreeRatio` ≥ minimum
- `crhCrnhRatioDifference` ≥ minimum (note authors)
- `meanNoteScore` ≥ minimum (note authors)
- Penalty for rating harassment/abuse notes as helpful

## Topic Models

| ID | Topic | Method |
|----|-------|--------|
| 1 | UkraineConflict | Regex seed → logistic regression |
| 2 | GazaConflict | Regex seed → logistic regression |
| 3 | MessiRonaldo | Regex seed → logistic regression |
| 4 | Scams | Regex seed → logistic regression |
| 5 | InDimensionTwo | Emergent Indian-dimension topic |

Topic-assigned notes scored by both topic-specific and CoreWithTopics models. Core model **excludes** topic notes; topic models can independently grant CRH but with `lockingEnabled=False`.

## Timing & Stability

| Parameter | Value |
|-----------|-------|
| Note lock | 14 days |
| Min stable CRH | 30-60 minutes before lock-eligible |
| NYH persistence | Up to 360 minutes |
| Prescoring CRH churn cap | 30% (unlocked), 15% (3-13 days old) |
| Final scoring CRH churn cap | 12% (unlocked, no new ratings) |
| New CRH churn cap | 120% (with new ratings) |

## Impact on Reach

- CRH notes displayed publicly on tweets
- X has stated tweets with CRH notes receive **reduced algorithmic amplification**
- The scoring repo itself contains no distribution logic — that's in the serving layer
- CRNH notes penalized 5x vs CRH reward in author helpfulness (`CRNHMultiplier = 5.0`)

## Key Thresholds

| Parameter | Value |
|-----------|-------|
| firmRejectThreshold | 0.3 |
| captureThreshold | 0.5 |
| minMinorityNetHelpfulRatings | 4 |
| minMinorityNetHelpfulRatio | 0.05 |
| intervalHalfWidth | 0.3 |
| ratingImpactForEarnIn | 5 |
| isAtRiskCRNHCount | 2 |
| minRatingsToGetTag | 2 |
| minTagsNeededForStatus | 2 |
| tagPercentileForNormalization | 40 |
| smoothedNpmiThreshold | 0.55 |
| minimumRatingProportionThreshold | 0.4 |
| populationSampled divergenceThreshold | 0.15 |
| populationSampled maxNoteInterceptThreshold | 0.30 |
