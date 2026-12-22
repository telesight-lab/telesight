# Headline results

Table 1 of the paper, version 1.1 (22 December 2026). Final runs of 19 and 20 December 2026, single runs, misses included. Every system reads the same inputs through the same reader.

| Test | Telesight | Reference point | Tokens saved | Result | Notes |
|---|---|---|---|---|---|
| Tether Walk, all four kinds, best pick | 98.8% | 56.5%, BM25 | n/a | Pass · 1.7× | 454 held-back questions; 488 tokens per question |
| Tether Walk, goal-first walk, best first step | 88.6% | 40.4%, BM25 | n/a | Pass · 2.2× | 110 held-back goal questions; run of 19 December |
| LoCoMo F1, 1,000 tokens | 63.9 | 62.9 dense; 65.0 long context | 97% fewer | Tie | +1.0 over dense, −1.1 against long context; 962 tokens against 37,240 for the long-context reader |
| LongMemEval\_S accuracy, 2,000 tokens | 65.5 | 66.0 dense; 64.5 long context | 98% fewer | Tie | Narrow miss: −0.5 vs dense; 1,865 tokens against 109,247; answers in 1.67 s against 51.8 s |
| TimeQA hard F1, 500 tokens | 49.79 | 50.30, dense with recency | n/a | Tie | Narrow miss: −0.51; 500-token budget |
| TimeQA hard F1, 1,000 tokens | 52.57 | 52.41, dense with recency | 63% fewer | Tie | +0.16; 933 tokens, about a third of the document |
| TimeQA hard F1, 2,000 tokens | 52.94 | 53.62, dense with recency | n/a | Tie | Narrow miss: −0.68; 2,000-token budget |
| BEIR, five sets, nDCG@10 | 0.4170 | 0.4149, dense | n/a | Tie | +0.002; ranking test, no reader |
| HotpotQA answer F1 | 0.669 | 0.659, dense | n/a | Pass | Small margin: +0.010; run of 19 December |

A tie means the 95% interval of the difference includes zero, whichever side the number falls on; where Telesight is slightly behind, the note says so. Under the run's preset rule, the ties where Telesight is slightly behind dense retrieval counted as narrow misses; Part 1, Section 7 of the paper lists them. Tokens saved is measured against a long-context reader given the whole history, or against the whole document for TimeQA; dense retrieval at the same budget saves as much. Pass means the interval lies above zero, and the × figure is Telesight's rate divided by the reference point's. The four Tether Walk kinds, best pick and best first step are explained in Part 1, Section 4 of the paper; dense with recency is dense retrieval with a recency decay. LongMemEval\_S was graded by the reader, an unofficial judge. How each number was reached, including the scoring and the arithmetic behind the Result and Tokens saved columns, is in Part 2, Sections 13.1 and 13.5.
