# Headline results

Table 1 of the paper. Final runs of 19 and 20 December 2026, single runs, misses included. Every system reads the same inputs through the same reader.

| Test | Telesight | Reference point | Tokens saved | Result | Notes |
|---|---|---|---|---|---|
| Tether Walk, all four kinds, best pick | 98.8% | 56.5%, BM25 | | Pass | 454 held-back questions; 488 tokens per question |
| Tether Walk, telediction, best first step | 88.6% | 40.4%, BM25 | | Pass | 110 held-back goal questions; run of 19 December |
| LoCoMo F1, 1,000 tokens | 63.9 | 62.9 dense; 65.0 long context | 97% fewer | Tie | 962 tokens against 37,240 for the long-context reader |
| LongMemEval\_S accuracy, 2,000 tokens | 65.5 | 66.0 dense; 64.5 long context | 98% fewer | Tie | 1,865 tokens against 109,247; answers in 1.67 s against 51.8 s |
| TimeQA hard F1, 500 tokens | 49.79 | 50.30, dense with recency | | Tie | Narrow miss against dense |
| TimeQA hard F1, 1,000 tokens | 52.57 | 52.41, dense with recency | | Tie | |
| TimeQA hard F1, 2,000 tokens | 52.94 | 53.62, dense with recency | | Tie | Narrow miss against dense |
| BEIR, five sets, nDCG@10 | 0.4170 | 0.4149, dense | | Tie | Ranking test, no reader |
| HotpotQA answer F1 | 0.669 | 0.659, dense | | Pass | Small margin; run of 19 December |

Tokens saved is measured against a long-context reader given the whole history. LongMemEval\_S was graded by the reader, an unofficial judge.
