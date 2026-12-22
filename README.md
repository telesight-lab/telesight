# ILM and Telesight: All That Remains Is Space and Time

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25540019.svg)](https://doi.org/10.5281/zenodo.25540019)

*The Missing Layer of the Thinking Machine.* Version 1.1, 22 December 2026. All versions: https://doi.org/10.5281/zenodo.25472011.

ILM, an infinite language model, is a kind of memory layer for AI, and Telesight is the model the paper builds. It fixes the context of a question first (the time, the place, the viewpoint) and only then weighs content, so the reader is handed only what the question needs. Results are reported as they came out, misses included.

## What is here

- `paper/ILM-Telesight-v1.1-Arun-Ghosh-2026.pdf`: the paper, version 1.1. Part 1 is the core; Part 2 holds the illustrations and the full model.
- `paper/ILM-and-Telesight-v1.1.md`: the same text in Markdown.
- `paper/ILM-Telesight-v1-Arun-Ghosh-2026.pdf` and `paper/ILM-and-Telesight-v1.md`: version 1, kept for the record.
- `results/TABLE-1.md`: the headline results, Table 1 of the paper.
- `figures/`: Figures A to E; files ending in `-v1.1.png` are the ones in version 1.1.
- `CHANGELOG.md`, `CITATION.cff` and `LICENSE-PAPER.md`.

## Headline results

Final runs of 19 and 20 December 2026, on one laptop, single runs, misses included. Every system reads the same inputs through the same reader.

| Test | Telesight | Reference point | Tokens saved | Result |
|---|---|---|---|---|
| Tether Walk, all four kinds, best pick (454 questions, 488 tokens each) | 98.8% | 56.5%, BM25 | | Pass |
| Tether Walk, goal-first walk, best first step (110 goal questions) | 88.6% | 40.4%, BM25 | | Pass |
| LoCoMo F1, 1,000 tokens | 63.9 | 62.9 dense; 65.0 long context | 97% fewer | Tie |
| LongMemEval\_S accuracy, 2,000 tokens | 65.5 | 66.0 dense; 64.5 long context | 98% fewer | Tie |
| TimeQA hard F1, 1,000 tokens | 52.57 | 52.41, dense with recency | | Tie |
| BEIR, five sets, nDCG@10 | 0.4170 | 0.4149, dense | | Tie |
| HotpotQA answer F1 | 0.669 | 0.659, dense | | Pass |

TimeQA at 500 and 2,000 tokens and the token counts are in `results/TABLE-1.md`.

## How to cite

```bibtex
@misc{aravindakshan2026ilm,
  author = {Aravindakshan, Arun Ghosh},
  title  = {ILM and Telesight: All That Remains Is Space and Time},
  year   = {2026},
  month  = dec,
  publisher = {Zenodo},
  version = {1.1},
  doi    = {10.5281/zenodo.25540019},
  url    = {https://doi.org/10.5281/zenodo.25540019}
}
```

## License

The paper, figures and results are under CC BY 4.0. See `LICENSE-PAPER.md`.

## Contact

Arun Ghosh Aravindakshan (Arun Ghosh), research@arunghosh.com. ORCID 0009-0003-8577-0863. Website: https://telesight.ai. Paper record: https://doi.org/10.5281/zenodo.25540019 (all versions: https://doi.org/10.5281/zenodo.25472011).
