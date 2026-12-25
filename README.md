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
- config_name: historical-baselines
  data_files:
  - split: baselines
    path: baselines.csv
---

# HistoryBench: From Historical Arguments to a Benchmark for Model Revision

**How do you turn a claim from a history book into a prediction that can be wrong?**

Minghao Liu · December 2026 · [Paper](HistoryBench.pdf) · [Task guide](TASKS.md) · [36 readings and their rules](FRAMEWORKS.md) · [Sources](SOURCES.md)

HistoryBench compares ways to revise predictive models inspired by historical research. We document the interpretation behind each rule and the decisions that turn a historical question into a measurable one.

![36 readings and three scored tasks with their units and outcome definitions](benchmark.png)

**Start with a question.** If a border divides a historical homeland, does that help predict where conflict will be recorded? More populous places may simply have more chances to record an event. HistoryBench lets a researcher test a model suggested by the historical account against a model that just uses population and area.

The public materials include the benchmark design, historical interpretations and aggregate results. Running a new system also requires the original data and evaluation software, which are outside this release.

## 1. Choose the claim and the time of the prediction

![Two questions about Han and Chu have different cutoffs for the same evidence](han.png)

Take the promise of aid from Chu to Han. One rule asks if the aid will arrive. Another takes the failure of relief as a known fact and asks whether Han will join Qin against Chu. The same detail would give away the answer to the first question.

![Two Qing fiscal examples and a hypothetical reimbursement demonstrate why missing evidence matters](decision.png)

For provincial budgeting in Shanxi we asked if transfers were reliable, past spending was checked and the governor had lost authority over the funds. Our answers were yes, yes and no. In a separate Fujian case, we could not tell whether the province reimbursed a county. We left the rule unresolved.

We made [36 structured notes across 13 topics](FRAMEWORKS.md). Each pairs a reading with a case, two premises, an exception and a predicted direction. Ten initially gave a direction, 24 lacked evidence and two fell outside the rule. These are judgments of applicability. A later check changed one answer among 24 in eight selected cards.

![Topics, historical examples and the original judgments on all 36 cards](topics.png)

## 2. Build a scorable task

The three studies below had replication data we could use to construct comparable cases. **All three original cards still had unresolved premises.** To make prediction possible we changed the questions. The [task guide](TASKS.md) documents those changes and lists the outcome, inputs, grouping and limitations for each task.

- **Institutions.** From [Acemoglu, Johnson and Robinson](https://doi.org/10.1257/aer.91.5.1369), can settler mortality and settlement patterns predict which economies reached a given level of protection against expropriation?
- **Borders.** From [Michalopoulos and Papaioannou](https://doi.org/10.1257/aer.20131311), can the partition of historical homelands help predict where conflict events were recorded?
- **Trust.** From [Nunn and Wantchekon](https://doi.org/10.1257/aer.101.7.3221), can historical exposure to the slave trade and distance to the coast help predict trust in neighbors?

For each study we chose two starting inputs, a rival pair and two contextual inputs. We kept related cases together across six folds so that the same group could never appear on both sides of a split. This gave us three tasks for comparing search programs. We later used the trust groups to test agents across time, adding earlier trust as a seventh input.

These are simplified predictive interpretations. We cannot infer which scholar was right from a ranking of model errors.

### Which data belong to the case and which to the model?

![Invented country and homeland intersection above three models that choose different inputs](encoding.png)

For one part of a historical homeland, a protest or riot can make the event label equal to one. No recorded event gives zero. The dataset already contains this indicator. The six switches below the example are a separate record of which variables the model uses. The starting rule selects division by a border and neighboring division. The rival selects population and area. The third combines division with population. These are alternative forecasts of the same hidden answer.

### How do survey answers become one label?

Take one country and one ancestry group in [Afrobarometer](https://www.afrobarometer.org/data/merged-data/). The question is whether at least half of respondents with valid answers report high trust in their neighbors. A model gives a probability before it sees their answers.

![In an invented group of 30, 18 people report high trust. A probability forecast of 70 percent earns a squared error of 0.09.](example.png)

The numbers above are invented. The real first survey supplied 18,792 valid answers across **128 groups in 16 countries**. In the original test, groups sharing the same ancestry were kept together when we held out examples. A separate test followed groups into later surveys.

The threshold is our choice. If a model forecasts a 70% chance that the group will qualify, moving from 14 to 15 high-trust answers out of 30 cuts its squared error from 0.49 to 0.09. Moving from 15 to 30 changes nothing in the score. The distinction matters if you care about the depth of trust in the community.

## 3. Evaluate a model

![The six folds separate fitting, choice of model, choice of strategy and testing](folds.png)

Each candidate predicts a probability before the test answer is revealed. We square the difference between that probability and the answer. Lower is better. We average within a task, then give each task equal weight.

| Reference model | Protection | Recorded events | Trust | Mean |
|---|---:|---:|---:|---:|
| Fitting rate alone | 24.5 | 19.8 | 20.9 | 21.7 |
| Starting pair | **21.3** | 19.8 | 20.9 | 20.6 |
| Rival pair | 23.5 | 14.4 | 21.1 | 19.6 |
| Select one of four | 21.5 | 14.4 | 20.7 | 18.8 |
| Fit separate weights | 24.2 | **13.9** | **17.4** | **18.5** |

[Download the five reference scores by task](baselines.csv). As in Table 3 of the paper, the table above multiplies mean squared error by 100. Values are not percentages of wrong answers.

**A challenge for another method.** On the events task, population and area alone beat the two partition variables. Does partition add any information once size is held fixed? Compare models with and without partition using otherwise identical inputs. Use fresh cases to assess whether the result transfers.

## 4. An application to recursive self-improvement

**The result is mostly negative for the kind of self-improvement we tested.** None of the four agent studies passed all its planned checks. The program that revised its own search strategy also fell short. A few comparisons favored feedback, but the advantage did not consistently survive a change of baseline, sample or period.

The reward only measures prediction error. A system can improve its historical explanation without moving that number. The tasks and comparison rules can still be used to test a new way of revising models, provided the test outcomes are fresh.

Writing a new prediction formula and rewriting the strategy that proposes formulas are different experiments. In the second experiment a small program could use its best search strategy so far to propose its successor.

Across the historical tasks the recursive program reduced mean forecast error by **7.1% relative to its starting strategy**. Against a fixed strategy with the same number of proposals the reduction was **0.3%**. A shuffled order did better.

One exception is worth examining. On the 78 trust groups we could follow to a later survey, recursive search reduced error by 0.8% versus fixed proposals. Its lead survived every single-country deletion. Using each group's own earlier survey answers reduced error by 25.2% versus fixed proposals. That much larger advantage required access to a measurement the other systems did not have.

Our clearest lesson was to give the alternative method the same number of chances. A second lesson was to count how many decisions a score can actually change. In one search, the first four results already determined the remaining six proposals. Appendix C explains why.

## 5. A separate application to agent feedback

We followed trust groups into later surveys and gave each model its earlier trust share. This seventh input changes the problem. A later survey can test whether the model transfers over time.

### What would a good revision look like?

**Our conjecture.** An agent that notices errors in urban groups might suggest that earlier trust matters less there. It would predict the direction before fitting, check other countries and reconsider the idea if the evidence points the other way. We did not score this behavior.

**Our test.** In the sequential trust experiment we asked for lower prediction error than both the starting model and a search with ten attempts and no interim scores, on both later surveys. The wins also had to survive removing any single country. That is a test of whether feedback helped forecasts travel to new cases. Two historical accounts that predict the same probabilities always tie.

### What did the AI actually change?

One proposal asked whether past trust was less informative in more urban communities. The agent could change which two variables interacted or the shape of their relationship. A statistical program fitted each proposal and compared it with the starting model.

![Ten actual proposals for each of two agents. The feedback agent used the same two variables for its first seven proposals.](proposals.png)

Each dot is a real proposal. Read each panel from left to right. The agent with scores used **seven of its ten attempts** to vary how earlier trust interacted with urban share. The other agent tried ten different pairs. We noticed this pattern after scoring. It suggests an explanation to test, without establishing why the agents behaved differently.

### Which approach won?

![In two later surveys, both methods improved on the starting model. The search without scores won Round 9 and the search with scores won Round 10.](results.png)

Longer bars mean more improvement over the starting model. Each bar averages three sessions. In survey Round 9, the agent without scores did better. In Round 10, the agent with scores did better, but removing one country could reverse that advantage. The two surveys shared 61 groups.

We also tested fertility decline with World Bank data, this time giving each agent the same ten pairs of variables. Which method performed better changed across decades.

### Try changing just one thing

**Stop reading the search at proposal seven, then reveal proposal eight.** At seven, feedback leads on both later surveys. At eight, one ranking flips. The agents never see either later survey score.

![The gain from feedback switches from positive to negative on Round 9 after the eighth proposal. Round 10 remains positive.](replay.png)

[Download the 66 rows](trust-replay.csv) and open them in any spreadsheet. No model access is needed.

1. Filter `proposals_seen` to 7. This leaves three sessions per condition. The first two reference pairs both yielded the same starting model.
2. Average `round_9_brier` separately for each condition. Lower means better forecasts. Divide the difference (without scores minus with scores) by the average without scores. Express the result as a percentage.
3. Switch to step 8. The finding changes, even though every agent gets one more try.

| How much error did feedback remove? | After 7 proposals | After 8 | After 10 |
|---|---:|---:|---:|
| Survey Round 9 | +0.8% | −1.7% | −1.7% |
| Survey Round 10 | +0.2% | +1.0% | +1.0% |

A negative number means feedback increased error. These percentages compare average squared probability errors across groups. They cannot be read as the percentage of people predicted correctly.

The experiment specified ten proposals. We picked this illustration after inspecting the curves. The agents planned for ten attempts, so this replay cannot tell us how they would behave with a budget of seven. Choosing the best stopping point from the test answers would compromise the evaluation.

## Where the feedback loop ends

A formula could earn a better score while leaving the historical question unanswered. In the borders task, 167 of 192 recursive searches selected population and area alone. A shuffled order did so 170 times. The searches reused six folds and 32 orders per fold. This observation came after scoring. To learn whether partition contributes information beyond size, we would need to keep size in both models and vary access to partition.

Agents saw earlier errors in the feedback condition, but each proposal added only one term to the original formula. They could not accumulate terms, collect missing evidence or change our target. The program could change how it searched, yet each strategy started its model search afresh. We kept test answers out of both loops deliberately.

The restrictions may have limited what feedback could accomplish. It is also possible that the development scores were a poor guide to later outcomes, or that ordinary search was already enough. We cannot tell these explanations apart from the results here.

## A follow-up for your own agent

Does seeing scores too early narrow exploration? Randomly assign sessions to immediate feedback, feedback after five ideas or no interim scores. Match the starting point, evaluation count and inference budget. Use the same selector in every condition. Choose a fresh test outcome that no procedure has been scored on. Before seeing any test answers, choose the endpoint and record what counts as a meaningful gain. Track both how many distinct ideas were tried and how well the selected model predicts new cases. A wider search can still make worse predictions.

## Download the aggregate data

**[Historical baselines](baselines.csv)** reports the mean Brier loss for five reference models, separately for each of the three historical tasks and averaged across tasks.

**[Trust replay](trust-replay.csv)** contains six sessions, each with the start (step 0) and ten successive selections. The reference pair identifies a matched pair of sessions. The selector could start from the reference or the simpler model. Each loss is a group average for the model selected on earlier data up to that point. Lower is better. The development score drives selection. The later survey scores are for retrospective analysis only. These are aggregate results without individual respondents, formulas or session transcripts.

**[Study summary](results.csv)** covers the four agent experiments.

Each row corresponds to one comparison in Figure 15. The first three fields identify the task, design and test period. Two columns report differences in Brier loss versus the start and the search without interim scores. The final columns give the loss without scores and the relative error reduction from feedback. The figure uses `feedback_gain_pct`, rounded to one decimal. The last row averages three decades. Rows overlap.

The report discusses prior exposure to the outcomes and sources of uncertainty. This release excludes code, raw data, respondent records, group predictions and private logs. No independent historical expert review or endorsement from source authors is claimed.

## AI use

AI agents designed the experiments, implemented the evaluation, analyzed and checked the results, developed counterexamples and drafted the paper. The author proposed the initial question, offered occasional guidance when the research stalled and decided when to conclude. He estimates that AI agents performed more than 99% of the work. This is a retrospective estimate without time tracking.

## License

The original report and aggregate results tables are offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Underlying sources retain their own terms.
