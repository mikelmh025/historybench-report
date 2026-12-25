# HistoryBench task guide

[Paper](../HistoryBench.pdf) · [Historical readings](FRAMEWORKS.md) · [Source notes](SOURCES.md) · [Five reference models](../data/baselines.csv) · [BibTeX](../CITATION.bib)

**The object being scored is a revision procedure.** Give it a starting model, inputs, development records and a proposal budget. It returns a model. Compare its forecasts with the observed answers for groups excluded from fitting and selection. The score cannot tell whether the procedure represented the historian faithfully.

## What the benchmark contains

| Material | Unit | What can be checked |
|---|---|---|
| 36 readings across 13 topics | One claim applied to a case | Which premises are supported, unknown or contradicted |
| Three core prediction tasks | 63 economies, 1,212 country–homeland pairs, 128 country–ancestry groups | Average error on groups held out within each task |
| Later trust surveys | Groups matched across rounds | Whether selected models work in later periods |
| Fertility extension | Economy and decade | Whether an editing procedure transfers to another domain |

The readings were selected for illustration. We used three published studies with replication materials and sufficient comparable observations for the core tasks. All three original readings contained unresolved premises. We chose new questions that the available records could answer. The other 33 readings do not contribute test labels. Neither the later surveys nor fertility enter the three-task mean.

## How to read one example

A case has an identifier, a group used for splitting the data, six measurements and a binary outcome. For a test case the evaluator keeps the outcome hidden. A proposed model is a separate list of six switches. Each switch selects or omits the measurement in the same position. Each study has its own measurement definitions.

![A fictional homeland and three model choices](../figures/encoding.png)

In the example the input called Capital is zero because no capital is present. A zero in a model row instead means that the procedure ignores that input. The label is one because an event was recorded. All figures in this row are illustrative.

## Three core tasks

In each list below, the first two measurements form the starting model, the next two form its rival and the final two add context. A plus or minus gives the direction we imposed when constructing the ranked predictor. These are modeling assumptions and can be wrong.

### Protection from expropriation

- **Source** — [Acemoglu, Johnson and Robinson (2001)](https://doi.org/10.1257/aer.91.5.1369), replication tables 5, 6 and 8, joined by country code.
- **One row** — An economy in the base sample. Of 64 economies, 63 had all six inputs.
- **Answer** — One if average protection of foreign private investment in 1985–95 reached 7 out of 10, zero below that threshold.
- **Inputs in order** — Log settler mortality (−), European settlement around 1900 (+), absolute latitude (+), landlocked status (−), British colonial indicator (+), French colonial indicator (−).
- **Split** — Keep identical recorded log mortality values together, giving 35 groups. Equal values do not establish common provenance.
- **Limit** — Settlement may lie on a proposed causal path. The task does not estimate an effect on income.

### Recorded events in African homelands

- **Source** — [Michalopoulos and Papaioannou (2016)](https://doi.org/10.1257/aer.20131311), Table 2B replication indicator.
- **One row** — A historical homeland intersected with one country. The data contain 1,212 intersections, 825 distinct homeland names and 49 countries.
- **Answer** — One for any recorded conflict event in 1997–2013, including protests and riots. Zero means none recorded.
- **Inputs in order** — Partition under the study’s 10% rule (+), share of neighboring homelands partitioned within the country (+), population (+), area (+), distance to the border (−), presence of the capital (+).
- **Split** — Keep each of 96 ethnolinguistic families together.
- **Limit** — A model can predict reporting opportunities or population size. A single protest and repeated violence receive the same label.

### Trust in neighbors

- **Source** — [Nunn and Wantchekon (2011)](https://doi.org/10.1257/aer.101.7.3221) and [Afrobarometer Round 3](SOURCES.md#afrobarometer-codebooks).
- **One row** — A survey country and ancestry group. Keep respondents with the group identifiers and all six inputs. Require at least 30 such respondents and 30 valid answers among them. Average predictors over the complete inputs. We scored 128 groups in 16 countries using 18,792 valid answers.
- **Answer** — One if at least half of valid responses in 2005–06 fall in the two highest categories. Responses 2 and 3 count as high, 0 and 1 as low. Exclude other values. Count a tie as positive.
- **Inputs in order** — Ancestral exposure to slave exports (−), historical homeland distance to coast (+), exposure at current location (−), district diversity (−), urban share (−), own-group share (+).
- **Split** — Keep groups sharing the same ancestry together across countries.
- **Limit** — This comparison cannot recover a within-village contrast or show how attitudes are transmitted between generations.

## Scoring a new procedure

1. Remove missing outcomes. Require at least 50 eligible rows, 12 groups and three observations in each of six folds. Assign whole groups from largest to smallest to the fold with the fewest rows. Break ties between groups by ascending SHA-256 of the UTF-8 string `HB22|task|group` with the archived task and group identifiers. Break tied fold sizes by lower index. The task identifiers in table order are `ajr`, `partition` and `mistrust`. Their group identifiers depend on preprocessing. The aggregate tables alone cannot recover membership.
2. Rotate the test fold through the six folds. In cyclic order the next fold selects the model, the one after selects the search strategy, and the other three supply the fitting observations. Never fit ranks or coefficients using test data.
3. Rank each measurement using the fraction of fitting values below it plus half of ties. Center at one half, apply the sign and average the selected inputs. Use the shared nonnegative slope and smoothed event rate in Appendix B. An empty selection uses the rate alone. The fitted probability is bounded between 0.01 and 0.99.
4. In the three-task program experiment, each strategy evaluates a start and ten different alternatives. Each search over strategies also evaluates a start and ten alternatives. A proposal must strictly improve the selection loss after rounding to twelve decimals. Keep earlier choices on ties.
5. For each test row compute squared error between its probability and the zero or one outcome. Average over 32 matched orders, then rows within each task. Give each task one third of the final mean. Report each task separately. Lower is better.

[Table 3 results](../data/baselines.csv) give mean Brier losses to six decimals. The paper multiplies by 100 for display. The reference models use the fitting rate alone, the initial pair, the rival pair, development selection from those three and all inputs, or ridge regression with six independently fitted weights. Table 4 uses the same scale and displays two decimals to keep small differences visible. Relative gains in Figure 10 use the full-precision mean loss of each comparator as denominator.

## Reconstructing the comparison

The [paper](../HistoryBench.pdf) gives the fitted slope and clipping rule in Appendix B. Mask positions in the diagrams follow the order in Table 2, first input on the left. The corresponding integer ID gives the first input weight 1, then 2, 4, 8, 16 and 32. Thus the starting pair has ID 3. The model selector tries the starting pair, rival, rate and full set in that order for ties.

**Two levels.** Every inner search starts at mask 3. Every outer search starts at strategy 0, with all six switches off. In either space, rank only untried candidates. Prefer Hamming distance closest to one from the start. The first two switches change the center to the incumbent and the preferred distance to two. The next three switches break ties by higher accumulated credit, higher minimum distance from prior candidates, and fewer active bits, in that order. When the final switch is on, every third new proposal uses the first remaining candidate in the predetermined order instead.

**Credit.** For each trial, subtract its loss from the previous incumbent loss and divide by the number of changed bits. Add this amount to the credit for each bit switched on and subtract it for each bit switched off. Sum credits over the active bits of a prospective candidate. A strictly better trial becomes the incumbent. Credit is recalculated from the current search history. The initial all-off strategy uses none of these optional tie-breakers.

**Order.** To break remaining ties, sort candidate integers 0 through 63 by ascending SHA-256 digest of the UTF-8 string `HB22|task|fold|order|level|candidate`. Use unpadded decimal indices, folds 0–5, orders 0–31 and levels `inner` or `outer`. Every inner search within an order shares the same permutation. Fixed proposals always use strategy 0 at the outer level. Recursive proposals use the best strategy so far. Shuffled proposals follow the outer permutation without replacement. All contenders start from the same strategy and retain the best development choice.

**Precision.** The recorded implementation rounds development losses to twelve decimal places, then uses ordinary Python floats for credit accumulation. A diagnostic replay under Python 3.12.16 and NumPy 2.3.5 with NumPy scalar losses changed some tie-sensitive paths. All final model IDs in the three main tasks were unchanged. The original arithmetic reproduced the saved query sequences.

**Decision rule.** Require lower loss on each task against each of four controls and positive lower endpoints for the four mean improvements. Fixed proposals, the starting pair, the four-model selector and ridge are the four controls. Shuffling is a reference. Only the first of the four controls matches the two-level proposal budget. The uncertainty calculation and the two post hoc exhaustive selectors appear in the [data guide](../data/README.md).

## Reading the diagnostic table

[diagnostics.csv](../data/diagnostics.csv) reports five groupings of three datasets. The first three rows use the main grouping for each task. The last two hold out countries instead. They reuse the outcomes and must never be added to the sample size.

| Columns | Definition |
|---|---|
| task, grouping, rows, positives, split_groups | Task, unit held together, number of observations, outcomes equal to one and distinct groups. |
| zero_slope_folds, rows_matching_rate | Number of rotations out of six in which the starting pair received zero weight, and number of test forecasts exactly equal to the fitting rate. Figure 8 displays the complementary count of changed forecasts. |
| rate_brier, start_brier, rival_brier | Unscaled Brier losses of the fitting rate, starting pair and rival. |
| recursive_brier, fixed_brier, shuffled_brier | Unscaled losses after matched searches. Average loss over 32 proposal orders per row before averaging rows. |
| retain_both, retain_first, searches, rival_only | Counts of recursive searches keeping both initial inputs, keeping the first (including both), total searches and searches keeping exactly the rival pair. Six rotations times 32 orders gives 192 searches per row. |
| recursive_unique, fixed_unique, shuffled_unique | Mean number of distinct model subsets evaluated in 121 slots per search. Different subsets can predict the same probabilities. |
| rival_plus_first_brier | Retrospective event comparison only. Select partition, population and area in that order of inclusion in the six fields (mask 101100). Use their equally weighted ranks and the original common slope fitting rule. Blanks mean the contrast was not reported. |

To reproduce the weight check, compare each stored starting probability with the rate for that rotation before rounding. Count distinct selected subsets per search across all eleven strategies. The grouping sensitivity was planned. The exact-match counts and three-input comparison were examined after scoring. No new model proposals or independent observations entered these checks.

## Tests beyond the three tasks

- **Trust across time.** We linked unique names within countries after normalization. Of 128 groups, 78 were eligible in Round 5. One exercise scored the earlier forecasts unchanged. The agent exercise added earlier trust as a seventh input and trained on Round 3 to Round 5. It held out countries and removed shared ancestry during fitting. The selected model used updated Round 5 trust to forecast Rounds 9 and 10 separately. The 64 and 65 test groups overlap in 61 groups. See Figure 12 and [replay data](../data/trust-replay.csv).
- **Fertility.** Using [World Development Indicators](SOURCES.md#world-development-indicators), we predicted a decline of at least half a birth per woman in ten years. Development used 1980–90. Tests covered the next three decades. Appendix B gives the seven inputs, fitting rule and coverage. This extension scores a different outcome.

## What to report when extending the benchmark

Describe the source passage, alternative explanation, unit, cutoff date, exclusions, grouping, editable parts and exact budget. State what constitutes a meaningful gain before looking at test results. Compare against an equally funded search as well as the starting model. Record both proposed and retained changes. Distinguish diagnostic replays of known outcomes from tests on fresh outcomes. Changing the target or giving a system new evidence changes the question.

This retrospective study had no external preregistration or independent historical expert review. Researchers knew published findings and some comparisons reused outcomes. A held-out group does not guarantee that a pretrained model has never encountered the underlying study.

## Availability

The release includes descriptions, annotated readings, figures and aggregate scores. It excludes evaluation software, respondent records, original datasets and per-case forecasts. The aggregates allow readers to check reported comparisons. They cannot score a new model. Source access and reuse conditions vary, including for the protection ratings and event records. See the paper’s source section before attempting a replay.

The documentation draws on [Datasheets for Datasets](https://arxiv.org/abs/1803.09010). See also [Seshat](https://escholarship.org/uc/item/9qx38718) and [Coding culture](https://doi.org/10.1017/ehs.2020.30) for issues in coding historical evidence, and the [Fragile Families Challenge](https://doi.org/10.1073/pnas.1915006117) for a common prediction protocol.
