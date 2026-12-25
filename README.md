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
  - split: test
    path: results.csv
---

# HistoryBench

**Does iterative feedback improve historical models?**  
Minghao Liu · Technical report · December 2026

[Read the nine-page report](HistoryBench.pdf) · [Download the eight comparisons in Figure 2](results.csv)

A researcher gives an AI agent ten attempts to improve a prediction. The final model beats the starting rule. Would ten ideas written without seeing any interim scores have done just as well?

In one neighborhood trust test, the starting rule scored **0.129190**. Proposals written with feedback reached **0.126531**. Proposals written without interim scores reached **0.124373**. Lower is better. Both groups used the same development criterion to select their final models.

## What we found

| Comparison | Result | What limits the conclusion |
|---|---|---|
| Recursive versus fixed proposals on three historical tasks | Mean Brier gain of 0.013934 over the initial policy and 0.000574 over fixed proposals | The latter's conditional 98.75% reweighting range was −0.000506 to +0.001521. A shuffled schedule scored better on average. |
| Earlier trust predictions scored on a later survey | Recursive search beat fixed proposals by 0.001851, including a positive margin after every single-country deletion | Only 78 of 128 groups could be matched. Ridge and shuffled search scored better. |
| Four agent studies of trust and fertility | None met its full study-specific criterion | Some outcomes were reused. Matching the number of proposals leaves inference cost and generation variability uncontrolled. |

These results support a narrower claim than general success or failure of recursive self-improvement (RSI). An improvement over the starting rule can coexist with a loss to another search with the same proposal budget.

## Lessons from the research process

- **Give the comparison group a real search.** Both groups can benefit from selection. Change which results the proposer sees and score the selected models on later outcomes.
- **Count decisions a score can change.** In one procedure, four probes determined all six remaining proposals. Ten evaluations gave the policy one opportunity to reallocate the budget.
- **Check the direction of the mechanism.** A shared nonnegative slope can force the prediction to rise when a historical feature increases. Better prediction alone cannot validate that direction.

Discussion and Appendices A–B cover the favorable exception, failed tests, a worked example with invented observations, and which results were already known to the project. The study uses simplified interpretations of published research. The source authors have not endorsed these representations. No independent review by historians is claimed.

## Using the table

Each CSV row contains a study, a test period, and two differences in mean Brier loss. The columns `start_minus_feedback` and `blind_minus_feedback` subtract the loss of the feedback arm from that of the named comparator. Positive values favor feedback. Multiply by 1,000 to recover Figure 2. The final row averages three decades using repeated sessions at one starting rule. Rows overlap. They cannot be treated as independent observations or used as fresh test cases.

The table contains project-level comparisons only. See the paper for data sources, sample definitions and limitations. This release excludes code, third-party datasets, respondent records, prediction files and private research logs.

## Authorship and AI use

Minghao Liu is the sole human author and takes responsibility for the report. He proposed the initial question, occasionally suggested directions when the research stalled, and decided when to bring the project to a close. **OpenAI Codex carried out most of the research**, including design, implementation, analysis, verification and writing. Claude contributed substantially to later experiments, counterexamples and review. Liu estimates that AI systems performed **over 99% of the work**. This is his retrospective estimate without time tracking.

## License

The original report and aggregate results table are offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Underlying sources retain their own terms.
