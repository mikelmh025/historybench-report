---
license: cc-by-4.0
language:
- en
tags:
- historical-prediction
- recursive-self-improvement
- evaluation
pretty_name: HistoryBench aggregate results
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: summary
    path: results.csv
- config_name: trust-replay
  data_files:
  - split: replay
    path: trust-replay.csv
---

# HistoryBench

**If an AI gets ten chances to improve a prediction, does it help to show it the score after each try?**

Minghao Liu · December 2026 · [Read the paper](HistoryBench.pdf) · **[Replay six searches in a spreadsheet](trust-replay.csv)** · [Eight comparisons](results.csv)

HistoryBench is a set of historical prediction tasks for testing **how a model gets revised**. Give two systems the same starting model and the same number of attempts. Let one see how its ideas perform on earlier data. Let the other propose ideas without those scores. Give both the same chance to select their best idea. Then score their predictions on held-out cases.

This release documents the benchmark design and what happened when we ran it. The two tables contain aggregate scores. Running a new system on these tasks also requires the evaluation software and access to the original datasets.

## Try changing just one thing

**Stop reading the search at proposal seven, then reveal proposal eight.** At seven, feedback leads on both later surveys. At eight, one ranking flips. The agents never see either survey score.

![The gain from feedback switches from positive to negative on Round 9 after the eighth proposal. Round 10 remains positive.](replay.png)

[Download the 66 rows](trust-replay.csv) and open them in any spreadsheet. No model access is needed.

1. Filter `proposals_seen` to 7. This leaves three starts for each information condition.
2. Average `round_9_brier` separately for the two conditions. Subtract the average with scores from the average without. The difference should be **+0.001054**.
3. Switch to 8. The difference becomes **−0.002158**. Repeat for `round_10_brier` and both differences stay positive.

The experiment specified ten proposals. We picked this illustration after inspecting the curves. The agents planned for ten attempts, so this replay cannot tell us how they would behave with a budget of seven. Choosing the best stopping point from the test answers would compromise the evaluation.

## Where did the questions come from?

Our reading notes covered 36 historical sources. We used three studies with measurable outcomes, replication materials and groups we could keep apart during testing. The authors supplied the research that inspired the tasks. We chose what to predict, how to translate each argument into variables and how to score a prediction.

![Of 36 sources, three became tests of protection against expropriation, recorded conflict and trust in neighbors.](benchmark.png)

- **Institutions.** From [Acemoglu, Johnson and Robinson](https://doi.org/10.1257/aer.91.5.1369), can settler mortality and settlement patterns predict which economies reached a given level of protection against expropriation?
- **Borders.** From [Michalopoulos and Papaioannou](https://doi.org/10.1257/aer.20131311), can the partition of historical homelands help predict where conflict events were recorded?
- **Trust.** From [Nunn and Wantchekon](https://doi.org/10.1257/aer.101.7.3221), can historical exposure to the slave trade and distance to the coast help predict trust in neighbors?

These are simplified predictive interpretations. We cannot infer which scholar was right from a ranking of model errors.

## What does one test case look like?

Take one country and one ancestry group in [Afrobarometer](https://www.afrobarometer.org/data/merged-data/). The question is whether at least half of respondents with valid answers report high trust in their neighbors. A model gives a probability before it sees their answers.

![In an invented group of 30, 18 people report high trust. A probability forecast of 70 percent earns a squared error of 0.09.](example.png)

The numbers above are invented. The real first survey supplied 18,792 valid answers across **128 groups in 16 countries**. In the original test, groups sharing the same ancestry were kept together when we held out examples. A separate test followed groups into later surveys.

## What did the AI actually change?

One proposal asked whether past trust was less informative in more urban communities. The agent could change which two variables interacted or the shape of their relationship. A statistical program fitted each proposal and compared it with the starting model.

![Ten actual proposals for each of two agents. The feedback agent used the same two variables for its first seven proposals.](proposals.png)

Each dot is a real proposal. Read each panel from left to right. The agent with scores used **seven of its ten attempts** to vary how earlier trust interacted with urban share. The other agent tried ten different pairs. We noticed this pattern after scoring. It suggests an explanation to test, without establishing why the agents behaved differently.

## Which approach won?

![In two later surveys, both methods improved on the starting model. The search without scores won Round 9 and the search with scores won Round 10.](results.png)

Longer bars mean more improvement over the starting model. Each bar averages three sessions. In survey Round 9, the agent without scores did better. In Round 10, the agent with scores did better, but removing one country could reverse that advantage. The two surveys shared 61 groups.

We also tested fertility decline with World Bank data, this time giving each agent the same ten pairs of variables. The effect of showing scores changed direction across decades. None of the four agent experiments met all its planned criteria.

## What did we learn about recursive self-improvement?

Writing a new prediction formula and rewriting the strategy that proposes formulas are different experiments. In the second experiment a small program could use its best search strategy so far to propose its successor.

Across the three historical tasks, that program reduced mean prediction error by **0.013934** compared with its starting strategy. The advantage shrank to **0.000574** against fixed proposals. A shuffled order scored better. On 78 groups linked to a later trust survey, recursive search did beat fixed proposals after every single-country deletion. Ridge regression still did better.

Our clearest lesson was to give the alternative method the same number of chances. A second lesson was to count how many decisions a score can actually change. In one search, the first four results already determined the remaining six proposals. Appendix C explains why.

## A follow-up for your own agent

Does seeing scores too early narrow exploration? Randomly assign sessions to immediate feedback, feedback after five ideas or no interim scores. Match the starting point, evaluation count and inference budget. Use the same selector in every condition. Before seeing any test answers, choose the endpoint and record what counts as a meaningful gain. Track both how many distinct ideas were tried and how well the selected model predicts new cases. A wider search can still make worse predictions.

## Reading the two tables

**[Trust replay](trust-replay.csv)** contains six sessions, each with the start (step 0) and ten successive selections. The reference pair identifies the shared starting comparison. Each loss is a group average for the model selected on earlier data up to that point. Lower is better. The development score drives selection. The later survey scores are for retrospective analysis only. These are aggregate results without individual respondents, formulas or session transcripts.

**[Study summary](results.csv)** covers the four agent experiments.

Each row corresponds to one comparison in Figure 8. The first three fields identify the task, search design and test period. The last two fields subtract the feedback model's Brier loss from the starting loss (`start_minus_feedback`) or the loss of the same-budget search without scores (`blind_minus_feedback`). Positive values favor feedback. Multiply by 1,000 for the chart. The last row averages three decades. Rows overlap and cannot be counted as eight independent trials.

The report details outcome reuse, uncertainty, data sources and limitations. The release excludes code, raw data, respondent records, per-group predictions and private logs. No independent historical expert review or endorsement from source authors is claimed.

## Authorship and AI use

Minghao Liu is the sole human author and takes responsibility for the report. He proposed the initial question, occasionally suggested directions when the research stalled, and decided when to bring the project to a close. **OpenAI Codex carried out most of the research**, including design, implementation, analysis, verification and writing. Claude contributed substantially to later experiments, counterexamples and review. Liu estimates that AI systems performed **over 99% of the work**. This is his retrospective estimate without time tracking.

## License

The original report and aggregate results table are offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Underlying sources retain their own terms.
