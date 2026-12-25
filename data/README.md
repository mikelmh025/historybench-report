# HistoryBench data guide

[Paper](../HistoryBench.pdf) · [Task specification](../docs/TASKS.md) · [Walkthrough](../docs/GUIDE.md) · [BibTeX](../CITATION.bib)

All six tables are aggregate results. A Brier loss of 0.18 appears as 18.0 in the main tables. Lower is better. Gains use percentages relative to a comparator, with positive values favoring the revised method. A change in the predicted probability itself uses probability points. These units are different.

| File | Rows | Used for |
|---|---:|---|
| [baselines.csv](baselines.csv) | 5 | Table 3, five reference predictors |
| [diagnostics.csv](diagnostics.csv) | 5 | Figures 8–9, alternative splits and input retention |
| [comparisons.csv](comparisons.csv) | 5 | Tables 4–5, single inputs, constrained search and retrospective selectors |
| [uncertainty.csv](uncertainty.csv) | 7 | Figure 10 and two additional exploratory comparisons |
| [results.csv](results.csv) | 8 | Figure 17, feedback comparisons across surveys and decades |
| [trust-replay.csv](trust-replay.csv) | 66 | Figure 18, changing the proposal count retrospectively |

## Historical tasks

The baseline table has one row per predictor and one column per task plus their equally weighted mean. The [task guide](../docs/TASKS.md) defines the five diagnostic rows and their columns. The comparison table follows those same rows. Only the first three enter the main score. All columns ending in `_brier` are unscaled. Each row has a task and a grouping field. Frozen estimates are displayed to eight decimals to allow recalculation.

| Column prefix or name | Meaning |
|---|---|
| base, calibrate, rival | Smoothed fitting rate, fitted starting pair, fitted alternative pair |
| one, two | Fit the first input alone or the second alone under the same nonnegative slope rule |
| select, refit | Four-model development selector, six-weight ridge predictor |
| initial | Starting strategy only, with one inner search |
| fixed, recursive, random | Two-level searches with fixed, recursive or shuffled outer proposals |
| anchored | Recursive search restricted to models retaining the first variable |
| mute | Final recursive models with the first signed rank set to zero, all parameters held fixed |
| enum1, enum2 | Select the best of all 64 subsets by model-selection loss alone or by the row-weighted loss on both development folds |
| first_only_zero, second_only_zero | Number of zero slopes in the six fits of each single input |
| start_first_shift, final_first_shift | Mean absolute probability change when setting the first signed rank to zero in the starting or selected model. Multiply by 100 for Table 5. Include unchanged predictions. |
| active_first | Recursive searches retaining the first input with a positive common multiplier, out of 192. This need not change every prediction. |

The single-input checks, starting shift and exhaustive selectors are retrospective. Both exhaustive selectors used stored development losses rounded to twelve decimal places. Ties go to the lowest integer mask. These selectors view development information differently from the two-level search. No fitting or new test outcomes entered these checks.

## Reading the uncertainty table

The comparison field uses the prefixes above. The Brier column is the equally weighted mean loss of that control. The gain equals 100 times (control loss minus recursive loss) divided by the observed control loss. For the primary fixed comparison, the losses are about 0.184105 and 0.183531. The gain is 0.31%, or about 0.06 points on the paper's display scale.

For each task in table order, draw a matrix of 4,000 rows of independent exponential weights with mean one, one column per sorted group ID. Use NumPy PCG64 seeded once at 22001. Keep a group's weight common to all its rows and procedures. Normalize by the sum of row weights within each task, then average tasks equally. Low and high are the 0.625th and 99.375th percentiles of the weighted loss difference divided by the original comparator mean, expressed as percentages. The paired ranges are conditional on the chosen predictions. Reproducing the draws requires the nonpublic group losses.

The role field distinguishes the four primary controls, the shuffled reference and two retrospective selectors. The latter rows are descriptive. None establishes a population-wide ranking. The original decision rule remains unchanged.

## Agent studies

**[Trust replay](trust-replay.csv)** contains six sessions, each with the start (step 0) and ten successive selections. The reference pair identifies a matched pair of sessions. The selector could start from the reference or the simpler model. Each loss is a group average for the model selected on earlier data up to that point. Lower is better. The development score drives selection. The later survey scores are for retrospective analysis only. These are aggregate results without individual respondents, formulas or session transcripts.

**[Study summary](results.csv)** covers the four agent experiments.

Each row corresponds to one comparison in Figure 17. The first three fields identify the task, design and test period. Two columns report differences in Brier loss versus the start and the search without interim scores. The final columns give the loss without scores and the relative error reduction from feedback. The figure uses `feedback_gain_pct`, rounded to one decimal. The last row averages three decades. Rows overlap.

The report discusses prior exposure to the outcomes and sources of uncertainty. This release excludes code, raw data, respondent records, group predictions and private logs. No independent historical expert review or endorsement from source authors is claimed.

## Cite the aggregate tables

```bibtex
@misc{liu2026historybenchdata,
  author       = {Liu, Minghao},
  title        = {{HistoryBench} Aggregate Results},
  year         = {2026},
  month        = dec,
  howpublished = {Hugging Face dataset},
  url          = {https://huggingface.co/datasets/mikelmh025/historybench-results}
}
```
