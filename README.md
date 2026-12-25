# HistoryBench

**What Survives When Historical Arguments Become Predictive Models?**

Minghao Liu · December 2026 · Technical report · [BibTeX](CITATION.bib)

[Read the paper](HistoryBench.pdf) · [Worked examples](docs/GUIDE.md) · [Task specification](docs/TASKS.md) · [36 readings](docs/FRAMEWORKS.md) · [Annotated sources](docs/SOURCES.md)

Do divided homelands experience more conflict? Our benchmark asks a narrower question. Can a model predict which regions have at least one recorded event? In 167 of 192 recursive searches, the selected model used only population and area. The starting model had already given both partition measures zero weight. A better forecast alone tells us little about the historical argument.

![On 1,212 regions, the rate and starting pair both score 19.8. Population and area score 14.4. Lower is better.](figures/opener.png)

## What was tested

- **36 illustrative readings across 13 topics.** Each records a conditional interpretation. The cards are unscored and have no independent expert validation.
- **Three prediction tasks.** We used replication records from three studies to define different, measurable questions. The 63 economies, 1,212 homeland intersections and 128 survey groups supply 1,403 observations. The search sees numerical variables and development errors. It never reads a book.
- **One test of recursive search.** All three strategies below received the same number of proposal slots. We measured Brier loss on held-out groups within each study, multiplied by 100. Lower is better.

| Proposal rule | Protection | Events | Trust | Mean |
|---|---:|---:|---:|---:|
| Fixed | 21.31 | 14.61 | 19.31 | 18.41 |
| Recursive | 21.35 | 14.45 | 19.26 | 18.35 |
| Shuffled | 21.52 | 14.42 | 18.61 | 18.18 |

**Recursive search failed the planned test.** It reduced mean error by 0.3% relative to fixed proposals. Reweighting groups gave a range from a 0.3% loss to a 0.8% gain, conditional on the saved fits. The shuffled order had lower mean loss, with an uncertain difference. These are results for a six-variable search space and three selected studies.

## Check a result

Open [the comparison table](data/comparisons.csv). Use the first three rows, one per task. Average the recursive and fixed loss columns separately. Divide their difference (fixed minus recursive) by the fixed average to recover the relative gain. The last two rows repeat the same observations grouped by country. The [data guide](data/README.md) explains every table and the retrospective checks.

This release is a **pilot benchmark specification and aggregate record**. It supports arithmetic checks and inspection of the modeling decisions. Running a new system also requires an evaluator and separately authorized source data. The software, raw records, case predictions and private logs are excluded.

[Browse all six tables](data/README.md) · [Hugging Face dataset](https://huggingface.co/datasets/mikelmh025/historybench-results)

## Citation

[Download both BibTeX entries](CITATION.bib)

**Report** · Cite the research design, methods and findings.

```bibtex
@misc{liu2026historybench,
  author       = {Liu, Minghao},
  title        = {{HistoryBench}: What Survives When Historical Arguments Become Predictive Models?},
  year         = {2026},
  month        = dec,
  howpublished = {Technical report},
  url          = {https://github.com/mikelmh025/historybench-report}
}
```

**Dataset** · Cite the six aggregate tables if you reuse them. Cite the original studies separately when using their underlying data.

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

## AI use

AI agents designed the experiments, implemented the evaluation, analyzed and checked the results, developed counterexamples and drafted the paper. The author proposed the initial question, offered occasional guidance when the research stalled and decided when to conclude. He estimates that AI agents performed more than 99% of the work. This is a retrospective estimate without time tracking.

## License

The original report and aggregate results tables are offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Underlying sources retain their own terms.
