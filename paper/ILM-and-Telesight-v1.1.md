<!-- ILM paper, version 1.1 release copy, 22 December 2026: same results as version 1 (runs of 19 and 20 December 2026); Part 1 is the core, Part 2 the illustrations and full model. Run 600076 goes to version 2. -->

# ILM and Telesight: All That Remains Is Space and Time

*The Missing Layer of the Thinking Machine*

Arun Ghosh Aravindakshan

research@arunghosh.com · https://telesight.ai

Independent researcher. ORCID 0009-0003-8577-0863.

Version 1.1 · Dec 22, 2026

**How this paper is built.** The paper comes in two parts. Part 1 (Sections 1 to 8) is the core, in plain words: the question behind the paper, the tether walk, the results and the limits, short enough to read in one sitting. Part 2 (its own Sections 1 to 15) holds the author's illustrations and the full model: how the memory is laid out, the scale every verdict is read on, every equation, the goal-first walk and its comparison with Markov chains and Monte Carlo methods, the worked examples and the tests in detail. Part 1 points to the exact Part 2 section for each part of the why, nothing is printed twice, and every numbered equation is in Part 2. The first half sets out the problem this paper tries to solve and the path taken, with the results; the second half illustrates the model for the reader and gives the calculations behind it.

## Abstract

A thinking machine rarely has everything it needs, yet it still has to decide. This paper proposes the Infinite Language Model (ILM), a kind of memory layer that keeps learning after training ends, builds one, Telesight, and describes its method, the tether walk: start from where the question stands, take the closest evidence first, and follow the links between records, handing the reader (the language model that writes the answer) a small, dated set instead of everything it holds. On the paper's own test, the Tether Walk test, of 454 questions set in made-up worlds, the tether walk picked the best next step 98.8% of the time, against 56.5% for standard keyword ranking (BM25). A goal-first form, which reasons back from a goal the question names, picked the best first step on 88.6% of 110 goal questions, against 40.4% for BM25.

On public benchmarks it mostly ties rather than wins, while handing the reader 97% to 98% fewer tokens than a long-context reader given the whole history on LoCoMo and LongMemEval\_S. Every number comes from a single run. Table 1 gives the headline results, misses included, and Part 1, Section 7 gives the limits and the narrow misses.

The limits stand beside these numbers. The Tether Walk worlds are generated, not public, and there the reader reached the final answer far less often than the walk picked the right step. On LoCoMo, BEIR and LongMemEval\_S, cross-validation on the practice slice (questions kept apart for tuning, never scored) picked dense retrieval as the starting point, and the model's added features moved practice scores very little, so there the gain is cost and speed against a long-context reader, not accuracy; dense retrieval at the same budget is just as cheap. LongMemEval\_S was graded by the reader itself, not the official judge.

Part 1 is the core, in plain words. Part 2 holds the author's illustrations and the full model: how the memory is laid out, every equation, the comparison with Markov chains and Monte Carlo methods, the worked examples and the tests in detail. The paper invites others to help tune it.

**Keywords:** infinite language model; AI memory; long-term memory for LLM agents; retrieval-augmented generation (RAG); temporal reasoning; goal-directed reasoning; agent memory; Telesight.

# Part 1: The core

## 1 The question behind this paper

This is my recollection, not data. Alongside eleventh and twelfth grade at school, I went to a coaching center that trained students for the state and national entrance exams, which are multiple-choice. Mine was Professor P.C. Thomas's entrance coaching classes in Thrissur, Kerala, which a 2011 YourStory report described as one of the premier entrance coaching institutes in South India, with 16,000 students from across the state, neighboring states and the Gulf. This was in 2006, before I started engineering college. At the time the classes were widely regarded as the best entrance coaching center in the state, and they drew many of the state's top students. Every chapter ended with a test. The rank list went up the next day, and we were seated front to back by rank, so everyone could see where they landed.

One of those chapter tests, on physics, had 35 multiple-choice questions, five choices each, about half an hour, with plus 4 for a right answer and minus 1 for a wrong one. One question showed a solid made of three shapes: a cylinder at the bottom, a cone on top of it and a small ball on the cone's tip. It asked for the height of the solid's center of mass. I do not remember its exact dimensions. The answer choices looked strange, written with roots and fractions, so most people in the room did not even try it, and working it out by formula would have taken most of the time. I looked at the shape instead. The cylinder at the bottom holds most of the mass, and the cone and the small ball lift the center only a little. I drew a line up through the middle of the figure with my pencil, moved along it to where the balance point looked to be, marked it, and judged its height from the floor by eye. When I worked out the rough value of each choice, they were far apart, and only one fell inside my range, so I answered it, and it was right. When students later asked for a review, the professor took about 10 to 15 minutes to reach that point by the proper calculation. The next day my name was at the top of the rank list for the evening session, and nobody shared my score. I had expected neither. On a chapter test many students could share the same score, so a single question could separate them. I did not usually come out on top; it happened once.

Under that scoring, any estimate that rules out even one choice is worth answering on average, and mine ruled out four (Part 2, Section 11.2 works it out). Skipping felt safe, but it was a decision too, and it was the worse one. I did not need the exact answer. I needed enough to tell the right choice from the wrong ones. How much does a thinking machine need to know before it can make a useful decision?

**Now take that question outside the exam room.** A thinking machine loses its connection while the person beside it falls ill, out in a forest or at a campsite with no signal. It has to reach a hospital it has never been to. It cannot look anything up, nobody trained it for this, and it has only what it already holds, so finding the right memory fast, from where it stands, is everything. Offline, it knows only what it learned: no route, however good, finds a hospital that is not already in its memory. What should it do first? The tests in this paper are question-answering benchmarks; this offline machine is the motivating case, not a measured result.

**Finding, not searching.** It does not search every street until a hospital appears. It holds what it knows right now: that a hospital exists, that the ill are cared for there, and the clues around it. From where it stands, it sees which way the hospital lies, takes the best next step the clues allow, and then the next. It finds the hospital rather than searching for it. That is the behavior this paper sets out to build: a decision reached by moving forward from what it holds now toward where it needs to end, without having been trained on that case, held as a lean rather than a certainty, and corrected with each step.

## 2 The tether walk in plain words

**How the memory is laid out.** The method runs over a memory with five plain parts. A *knowledge space* is everything the model holds. A *domain* is a body of knowledge that shares one viewpoint, such as one country's history. A *topic* is a group of records about one context, such as one person's world or one programming language. A *record* is a group of evidence about one thing, such as one event, that together gives a verdict. A piece of *evidence* is one message, one report or one fact, with its date. A knowledge space holds domains, a domain holds topics, a topic holds records, and a record holds evidence. Records that are little used rest in *cold storage*, at the far edge of their topic, keeping what they hold until a question calls them back. A *tether* links one record to another, and it forms and breaks as evidence moves.

**The tether walk.** The tether walk tested in this paper takes four steps:

1. **Fix where you stand.** Pick a starting record from the question's own words, using keyword search and meaning search together.
2. **Take the closest first.** Hand over the records that match the question directly.
3. **Follow the links.** Walk outward from the starting record along its tethers, record to record.
4. **Hand over a small, dated set.** Give the reader only what the walk found, in date order, instead of everything the memory holds.

In the 20 December run, on the paper's own test of made-up worlds, this walk picked the best next step 98.8% of the time, against 56.5% for BM25, while handing the reader 488 tokens per question on average. It uses no stated goal: a goal enters only through the question's words. Picking the right step is not the same as reaching the final answer, which the reader did far less often. Section 5 reports both: the best-pick rate, and that goal reached stayed far below it. Part 2, Section 13.5 shows how the test is scored.

**The goal-first walk.** When a question names a goal, a second form of the walk fixes where the question stands (in these runs, the top BM25 hit), then reasons back from the goal to that point along the tethers, and only then names the first step forward. On the 110 goal questions of the 19 December run it picked the best first step 88.6% of the time, against 40.4% for BM25. Reasoning back from a stated goal is how it differs in design from methods that step forward from the present or simulate many random futures, though these runs do not show that the backward pass drives its gain (Section 7); Part 2, Section 11.2 sets it beside Markov chains and Monte Carlo methods.

**The 80% line.** The full design acts once the evidence leans 80% one way instead of waiting for certainty (Part 2, Section 1.1). In the runs of 20 December, that line was off on every test (BEIR has no answer step), so those scores do not rest on it.

**Context before content.** Many current systems read broadly before the context of a question is settled, and only then weigh what they read. ILM reverses that order: it fixes the context first (the time, the place and the viewpoint the question sits in) and only then picks what to read. Picking is not new; retrieval systems pick too. What this design adds is that every piece of evidence carries a space-and-time address, so the context settles where to look before any weighing starts (Part 2, Sections 8.9 and 8.10).

**Continuation over perfection.** At each step the model keeps moving on the most probable path rather than stalling for certainty. It names the next step without first settling the whole route, and each step corrects the next. A climber who takes the best route known today may see someone reach the summit two months later by an easier path; that does not make the first choice wrong, because it was the best the evidence allowed at the time. This is an illustration, not a result; Part 2, Section 11.2 tells it in full.

**Why it works.** Part 2 answers that with the author's illustrations. How the memory is laid out is in Part 2, Sections 2 to 5; the one scale every verdict is read on, and the 80% line, in Part 2, Section 1.1; how a question finds its evidence in Part 2, Section 6; how many small leans add up to one verdict in Part 2, Section 7; the tether walk of the full design in Part 2, Section 8, while the tested form of Section 2, with the 80% line off, is scored as Part 2, Section 13.5 sets out; and the goal-first walk in Part 2, Section 11.2.

## 3 Headline results

Table 1 sets out where Telesight stands after the runs of 20 December (TimeQA ran on its own that evening), with two rows from the run of 19 December, on one laptop (Apple M5 Max, 128 GB; reader Qwen3.6-35B-A3B at 8 bits, greedy; embedder bge-m3). Every system reads the same inputs, and every test with a reader uses the same reader. Differences are in points (on the 0 to 1 scale for BEIR and HotpotQA), with paired 95% bootstrap intervals. Section 5 sets out each result.

\begingroup\footnotesize

*Table 1. Headline results, single runs, misses included.*

| Test | Telesight | Reference point | Tokens saved | Result | Notes |
|----------------------|-----------|-------------|-------------|--------------|------------------------------|
| Tether Walk, all four kinds, best pick | 98.8% | 56.5%, BM25 | n/a | Pass · 1.7× | 454 held-back questions; 488 tokens per question |
| Tether Walk, goal-first walk, best first step | 88.6% | 40.4%, BM25 | n/a | Pass · 2.2× | 110 held-back goal questions; run of 19 December |
| LoCoMo F1, 1,000 tokens | 63.9 | 62.9 dense; 65.0 long context | 97% fewer | Tie | +1.0 over dense, −1.1 against long context; 962 tokens against 37,240 for the long-context reader |
| LongMemEval\_S accuracy, 2,000 tokens | 65.5 | 66.0 dense; 64.5 long context | 98% fewer | Tie | Narrow miss: −0.5 vs dense; 1,865 tokens against 109,247; answers in 1.67 s against 51.8 s |
| TimeQA hard F1, 500 tokens | 49.79 | 50.30, dense with recency | n/a | Tie | Narrow miss: −0.51; 500-token budget |
| TimeQA hard F1, 1,000 tokens | 52.57 | 52.41, dense with recency | 63% fewer | Tie | +0.16; 933 tokens, about a third of the document |
| TimeQA hard F1, 2,000 tokens | 52.94 | 53.62, dense with recency | n/a | Tie | Narrow miss: −0.68; 2,000-token budget |
| BEIR, five sets, nDCG@10 | 0.4170 | 0.4149, dense | n/a | Tie | +0.002; ranking test, no reader |
| HotpotQA answer F1 | 0.669 | 0.659, dense | n/a | Pass | Small margin: +0.010; run of 19 December |

\endgroup

A tie means the 95% interval of the difference includes zero, whichever side the number falls on; where Telesight is slightly behind, the note says so. Under the run's preset rule, the ties where Telesight is slightly behind dense retrieval counted as narrow misses; Part 1, Section 7 lists them. Tokens saved is measured against a long-context reader given the whole history, or against the whole document for TimeQA; dense retrieval at the same budget saves as much. Pass means the interval lies above zero, and the × figure is Telesight's rate divided by the reference point's. The four Tether Walk kinds, best pick and best first step are explained in Section 4; dense with recency is dense retrieval with a recency decay. LongMemEval\_S was graded by the reader, an unofficial judge. How each number was reached, including the scoring and the arithmetic behind the Result and Tokens saved columns, is in Part 2, Sections 13.1 and 13.5. Figure E shows the token side.

![Figure E. Reader input tokens per question](../figures/figure-E-token-savings-v1.1.png){width=68%}

Figure E. Tokens saved: reader input tokens per question, Telesight against a long-context reader given the whole history, on a log scale. These are the LoCoMo and LongMemEval\_S rows of Table 1, both ties, with 97% and 98% fewer tokens. Single runs.

## 4 How the tests work

Every system in a comparison reads the same inputs, rendered once into the same text, on the same reader and embedding model (Part 2, Section 13.5, Input parity).

The Tether Walk test is closed book. Each question sits in a made-up world that no model can have learned, generated by a fixed script, and its answer is reachable only through k hidden steps, each in a separate dated document that names the next. It has four kinds in equal counts: goal questions (T1: start and goal given, name the first step; Part 2 calls this telediction), forward questions (start given, name what holds after k forward steps; teleforge), cause questions (later state given, name the cause; retrodiction) and past-process questions (rebuild a past process no document states; the retrodiction path). The generator, seeds, questions, gold answers and scorer are hashed before any model sees a question. No model was trained on these questions, and the settings were chosen on a separate practice set and fixed before the scored questions were run. The headline score is the best-pick rate (at each step, was the pick the best the clues at that step allowed); the second score is goal reached (the final answer matches the gold answer). The benchmark, with its data and scoring, is to be released openly at github.com/telesight-lab/telesight so others can test new ideas against it.

The tests in detail, with what would count as a win or a loss and how the comparison is kept fair, are in Part 2, Section 13.

## 5 Results

Every result here comes from a single run on one laptop, not yet repeated, and is reported as it came, misses included. In the runs of 19 and 20 December the headline settings were tuned on the practice slice by cross-validation, with the untuned defaults run beside them (their results will be in the released results), and frozen before that run scored any held-back question; on 19 December they were frozen in a preregistration file.

**The tether walk (20 December).** On the Tether Walk test (454 held-back questions, all four kinds), the walk of Section 2 picked the best step 1.7 times as often as BM25 (Table 1). This run tests the final version of the model, which adds the features the feature-parity check (a check that the model uses the signals published memory systems use, Part 2, Section 13.5) found missing and cheap: a time-range filter from the question, update handling, a fact said again kept once with all its dates, and a starting point from fused keyword and meaning search. Goal reached, across all four kinds, stayed far below the best-pick rate. Earlier versions of the model were scored on the same held-back questions (Section 7).

**The goal-first walk (19 December).** On the 110 held-back goal questions, the goal-first walk of Section 2 picked the best first step 2.2 times as often as BM25, the best reference point (Table 1), a pass. Tuning's one change, a higher minimum tether strength for a link to be followed, mattered most on the deeper questions; those figures will be in the released results. How this number was reached, with the task, its scorer and the pass bar written before scoring, is in Part 2, Section 11.2. The 20 December walk of Section 2, which uses no stated goal, did better on the same kind of question, so these runs do not show that reasoning back from the goal is what drives the gain; a comparison on the same version, with and without the backward pass, would. Both runs scored the same held-back goal questions with the same scorer, on different versions of the model.

**Public benchmarks.** Against the reference points of Table 1:

- **LoCoMo, 1,000 tokens:** a tie with dense retrieval (+1.0) and with the long-context reader (−1.1), on 97% fewer tokens.
- **LongMemEval\_S, 2,000 tokens:** a tie with the long-context reader and a narrow miss against dense retrieval (−0.5), on 98% fewer tokens, with a median reader call of 1.67 seconds against 51.8. The reader graded the answers with the benchmark's prompts, so the grading is unofficial.
- **TimeQA, hard questions:** a tie with dense retrieval with recency at every budget, +0.16 at 1,000 tokens while handing the reader about a third of the question's document, and narrow misses at 500 and 2,000 tokens; against BM25 it led at every budget (figures in the released results).
- **BEIR, five sets:** a tie with dense retrieval (+0.002), a ranking test with no reader.
- **HotpotQA (19 December):** a small pass over dense retrieval (+0.010); the tuned and default settings gave the same answers, so tuning changed nothing there.

On LoCoMo, BEIR and LongMemEval\_S, cross-validation picked dense retrieval as the starting point, and there the model adds little over plain dense retrieval: the gain is cost and speed against a long-context reader, not accuracy, and dense retrieval at the same budget is just as cheap. In a study of the 19 December run's misses on LoCoMo and LongMemEval\_S, the largest group was evidence never handed to the reader (figures in the released results), so the next gain is likely a reranker or fact extraction at index time.

## 6 What this paper is and is not

It sets out a new approach and its math, to be improved together. It is not offered as a method that beats other methods overall. BM25, dense retrieval, long-context readers and the outside memory systems named in Part 2, Section 13.5 are reference points that show where the approach stands today. Every mechanism is a hypothesis until a test confirms it, and every result is reported as it came, misses included.

## 7 Limits

- **Generated worlds.** The strongest results, the tether walk and the goal-first walk, are on the paper's own generated benchmark, not a public one. The author designed it, and an AI assistant wrote its generator and scorer (Contribution and use of AI).
- **The end answer.** On the goal questions the first step was right far more often than the final answer was reached, because the reader, shown the right first step beside the other links out of the starting record, often named a neighboring link or said the question could not be answered.
- **The starting point.** In these runs the goal-first walk started from the top BM25 hit for every question, so its gain adds backward reasoning along tethers to BM25 rather than replacing it. Starting from the record the question's own context lights most is the design, and it is not yet tested.
- **Public benchmarks.** In the 20 December runs, BEIR, LoCoMo at 1,000 tokens, TimeQA at 1,000 tokens and LongMemEval\_S at 2,000 tokens against a long-context reader are ties, and HotpotQA (19 December) is a small pass. Some budgets are ties with a narrow miss against dense retrieval: TimeQA at 500 and 2,000 tokens (−0.51 and −0.68) and LongMemEval\_S at 2,000 tokens (−0.5), and LoCoMo at 500 tokens and LongMemEval\_S at 1,000 tokens were narrow misses as well. Every one of these intervals includes zero, and the run's preset rule counted them as misses; on these benchmarks the gain is cost and speed against a long-context reader, not accuracy.
- **What drives the goal-first gain.** The 20 December walk, which uses no stated goal, did better on the same kind of question, so these runs do not show that reasoning back from the goal is what drives the gain; a comparison on the same version, with and without the backward pass, would.
- **What ran in the 98.8% result.** The run behind 98.8% used the plain walk of Section 2, with salience and the certainty weight set to zero on the practice slice and the 80% line off, so it does not test those parts of the model.
- **A test that suits following links.** The Tether Walk worlds are chains of documents, each naming the next, which suits a walk that follows links, and BM25, the reference point in Table 1, does not follow links. The one outside system that does, HippoRAG 2, ran on only 88 of the questions in an earlier run, so the test does not yet compare link-following systems on equal terms.
- **Single runs.** Every result comes from one run on one machine, with an unofficial judge on LongMemEval\_S. None is yet repeated.
- **Same held-back questions across versions.** Earlier versions of the model were scored on the same held-back Tether Walk questions, and the model was changed between those runs; each run's settings were still fixed on the practice set before its scored questions were run.
- **Hypotheses.** The context layer's token saving (time, place and viewpoint fixed before reading), the per-user caches that point to where answers usually come from, and the steps that span more than one domain are specified and partly measured; Part 2 lists each design choice and the answer adopted (Part 2, Section 14).

## 8 Conclusion

There could be more than one way to get there. This paper sets out one: a memory that holds evidence by where and when it came from, fixes the question's context before it reads anything, and acts on the lean of the evidence instead of waiting for certainty. Its measured strengths are the goal-first walk and the tether walk on the paper's own generated test, on locked, rerunnable items, and ties on public benchmarks at a small share of a long-context reader's tokens (Table 1). Its weak points are in the numbers too, and they are reported in full.

The memory stays owned by the person, the one place everything reconciles to, while the model that reads it can be swapped.


# Part 2: The author's illustrations and the full model

*Part 2 keeps its own section numbers, 1 to 15; a section number inside Part 2 means a Part 2 section unless it says Part 1. Part 1 gives the core in plain words; Part 2 gives the illustrations, the equations and the detail behind it, and points back to Part 1 for the results.*

**For easy illustration, Part 2 now uses picture words.** Part 1 used the technical terms. Section headings keep the short picture word. From here on, each has a picture word, because a picture such as a ball or a bead stays with a reader where a plain term is easily forgotten. The meaning does not change; only the word does.

| Technical term | Illustrated as |
| --- | --- |
| KNOWLEDGE SPACE | a universe |
| DOMAIN | a galaxy |
| TOPIC | a sphere |
| RECORD | a ball |
| EVIDENCE | a bead |
| COLD STORAGE | the Oort cloud |

The tether walk keeps its name in both parts. Part 1 set out the problem and the path taken; Part 2 gives the evidence for why each part makes sense, with the calculations behind it.

**The five tele- terms.** These five words carry the paper. Each is used only in the sense below.

| Term | Meaning |
| --- | --- |
| Telediction | Seeing, from where you stand now, which Telehole and which Teleway lie ahead, and reasoning back from the goal to lay the path (the aim). |
| Teleforge | Walking that Teleway toward the Telehole, one best pick at a time (the walk). |
| Telehole | The point a group of spheres agrees on, positive or negative, that pulls every path but is never reached. |
| Teleway | One of many infinitesimal routes between agreeing spheres that leads toward a Telehole. |
| Telesight | The model this paper builds, an ILM. Its name means sight from a chosen place: the viewpoint decides what you see, including whether a Telehole reads positive or negative. |

Telediction looks ahead to the goal and reasons back to lay the path; teleforge walks it forward from now. Looking back uses the same walk with the anchor set at an earlier date, walked backward in time along the same tethers: the retrodiction path. Where a forward walk meets a path traced back from an endpoint, a path is found that the system has never walked before (Sections 11.2 to 11.6).

**The picture words, explained.** Telesight: the model this paper builds, an ILM; it finds what a question needs from where the question stands, instead of searching everything. Telediction: looking forward in time to the goal and reasoning back from it to lay the path. Teleforge: walking forward along that path one step at a time. Together they make one three-step act. Tether walk: following tethers from ball to ball; the Tether Walk test is the paper's own closed-book test, built from made-up worlds, that scores those steps. The space words that follow are pictures for plain things, so each is given with its plain word. Universe: the knowledge space, everything the model holds. Galaxy: a domain, a group of spheres that share one viewpoint, such as one country's history. Sphere: a topic, many balls about one context, such as one person's world. A topic that is not being asked about drifts away from the center of its galaxy on its own topic's half-life, without losing what it holds, while topics in use move to the front, and salience, what matters to the question right now, pulls it back toward the center when a question calls for it. Ball: a record, a group of beads about one thing, such as one event, that together give a verdict. It is called a record because, like a music record, it holds its beads the way a record holds the music that plays on it, is played often while it matters, goes quiet on the shelf when it stops mattering, and comes back into play. In the same way, a ball dims, drifts to the Oort cloud and returns when a question calls for it. Bead: a piece of evidence, such as one message or one fact, with its date. Tether: any connection between balls, spheres or galaxies, which forms and breaks as evidence moves; one tether firing is a tether spark. Oort cloud: cold storage, where records are kept at the far edge of a sphere; little-used balls rest there, keeping their mass and their beads, until a question calls them in. This cold storage is not a separate vault that records are locked away in: it is the outer edge of the same sphere, still part of it and still in reach, which is why it is pictured as the Oort cloud. S curve: the curve that maps probability to the pi scale, running from −π to +π and approaching the top without ever reaching it. The space words are chosen on purpose: plain terms such as domain, topic and record are easily forgotten, while a picture such as a ball or a bead stays with the reader.

**The principle beneath the picture.** Readers need not think in spheres and beads; another builder may draw the same memory as baskets or cubes, much as the periodic table has been redrawn many times while the periodic order behind it stayed. What this paper argues for is the principle beneath the picture: I believe that a memory built to last holds knowledge in layers of context, weighted by salience, across space and time, and keeps learning and acting on its best lean rather than waiting for perfection. That is a claim for the tests to settle, not a result this paper proves. This paper names a missing piece and shows one way to fill it, with space and time; the tests show where this way helps and where it only ties.

**How the pieces fit.** The pieces of this paper form one chain. First come plain names for the space a memory lives in: a knowledge space holds domains, a domain holds topics, a topic holds records, and a record holds evidence (Section 2.1). Then come two principles: continuation over perfection, which acts on the best lean at the 80% line instead of waiting for certainty, and finding rather than searching. Telediction follows from finding: the thinking machine does not search for a path. Telediction leaps ahead to the goal and reasons back from it to lay the path, and teleforge walks forward along that path, the three-step act (Section 11.2). When there is no path to reason back along, the tether walk changes the context and follows tethers, and tether sparks across domains, to similar records elsewhere. When neither settles the question, the familiar methods take over: Markov chains, Monte Carlo methods or a long-context reader (Section 11.2). The experience layer (the person's own memory) then keeps, overnight, what proved itself, so the next question starts from it (Section 12.6). None of these pieces is offered as final; together they point at a gap that I believe is worth looking at.

**The model in a few lines.** An infinite language model (ILM) is a model whose learning never ends, and what it has been missing is space and time. Telesight is my way to give a thinking machine both, so it can think for itself from the best information it has at each moment, and keep going. Next to Markov chains, which step forward from now, and Monte Carlo methods, which average many random futures, Telesight adds a third way: it reasons back from the goal, anchored to where the question stands now. An infinite language model does not depend on which question it is asked or on how many parameters its model has: the model is only the engine, and any engine can be fitted, from a small one to a Formula One engine. What lasts is the memory, which keeps learning from context, lets what no longer serves it fade, and makes the best prediction it can from the context it has at that moment. Many systems still hand the model everything they hold and hope the answer is in there, and usually it is. This paper asks whether they need to.

**Goal of this paper.** Today's AI models stop learning the day training ends. The Infinite Language Model is built for what comes after: a thinking machine that needs no daily retraining, keeps working when it is cut off from its source, and goes on learning and deciding for itself without limit. It is built to find its way instead of searching, one tether spark at a time. This paper sets out how it works, tests it against today's AI memory systems, and reports every result, including the misses.

Telesight is memory that finds instead of searching. Every fact has a place and a moment, and Telesight follows the hops between them to reach answers it was never directly given. It works in two directions. Forward, telediction senses, from where it stands now, which Telehole (the goal point that pulls every path) and which Teleway (a route toward it) lie ahead, and teleforge pushes forward from what it knows to find something without ever searching for it. Back, along the retrodiction path, it takes the same walk on the same tethers from an anchor, the point a reading starts from, set at an earlier date. When the connection drops, it is designed to keep reasoning from what it holds (untested). At each step it keeps moving on the most probable path rather than stalling for certainty: continuation over perfection. What sets it apart from a large language model fits in the one line that closes this paper.

**ILM.** ILM stands for Infinite Language Model, the kind of model this paper describes: a model built to withstand time. Infinite means that the memory, and the space the model learns in, have no fixed bound and no imposed ceiling; it does not mean infinite compute or infinite context. This meaning follows from the Principle of relative certainty: every verdict approaches ±π and never reaches it, so there is always room left to learn. Telesight is the model this paper builds, an ILM: memory that finds what a question needs instead of searching for it.

**Name note.** Infini-gram (Liu et al., 2024) is an n-gram language model with unbounded n: it counts token patterns over trillions of tokens through a suffix array. Its "infinite" is about the length of the pattern it matches. The ILM's "infinite" is about memory and learning that have no fixed ceiling, so the two share a word and nothing else.

**How to read this paper.** Every mechanism is a hypothesis until a test confirms it. Every part has an equation, with every symbol defined in words. Where a form is still a candidate, or a value is still set on the practice slice, the equation and its text say so. The design choices are listed in Section 14 and can be reversed; values still to be set are test questions that the runs answer. Places where two parts did not fit together are written out in Section 14.3, each with the answer the paper uses.

The paper makes two claims. The first is telediction with teleforge: from where the system stands now, telediction sees which Telehole and which Teleway lie ahead, and teleforge walks that Teleway one best pick at a time, toward a goal it has never experienced. The second is a general method for rebuilding a path from its destination: the retrodiction path sets the anchor at the endpoint's date and walks the same tethers backward in time, along clues that may sit in other spheres, to where things started. A Teleway is one of many routes between spheres that agree, leading toward a Telehole that pulls every path but is never reached. Both are claims the Tether Walk test is built to check, not proven results (Sections 11.2, 11.3 and 11.6).

## 1 Introduction

Most AI today learns by being trained, and what it knows stops on the day the training ends. This paper describes the Infinite Language Model, a different kind of long-term memory for AI agents and large language models (LLMs), one that keeps moving with time. Where retrieval-augmented generation (RAG) fetches stored text that matches a question, this memory is designed to consolidate what it learns in batches, the way memory settles in sleep, and keeps the real date of every event, so it can answer questions about time (temporal reasoning). Every piece of evidence has an address, and an answer is read from where that evidence sits, how sure it is, and how it is moving. The system never claims certainty: every answer sits on one scale from minus pi to plus pi and never reaches either end, so it keeps learning as the world changes. It also moves forward from where it stands toward goals it has never reached. I coin two words for this. Telediction is the aim: from where the system stands now, it sees which Telehole and which Teleway lie ahead. Teleforge is the walk: it follows that Teleway toward the Telehole, taking the best next step the clues allow and then the one after it, and never stops, because the Telehole is never reached. Looking back uses the same walk: the retrodiction path sets the anchor at an earlier date and walks the tethers backward in time. Where a forward walk meets a path traced back from an endpoint, a path is found that the system has never walked before.

**Principle of relative certainty.** Certainty belongs to the observer, not the event. A verdict of exactly plus or minus pi would need an observer who holds the entire universe. Every real observer holds only part of it, so every real verdict stays strictly inside pi: it approaches pi as evidence grows and never reaches it. Nothing is certain; everything is relative to where you stand.

**The coin.** 1,000 coins are tossed at once, each at a different height. A coin about to land can be called with near certainty; one still high up can only be leaned on. A coin spinning upright is zero, not yet known; the harder it leans, the closer it moves toward pi, and once it leans past 80% Telesight decides. Each coin that lands tightens the prediction, but it never reaches certainty, because the next coin is still in the air. Telesight no longer has to wait for the coins to land.

**Coins in a row.** The same holds when 100 coins drop one after another: near the end of its fall, each coin's final tilt all but settles how it will land, so a thinking machine that reads each tilt can call every coin before it touches the floor. It is the late tilt that can be read, not the toss in mid-air. This is an illustration, not a measured result.

### 1.1 Why galaxies, why pi

Galaxies, spheres, balls and beads (domains, topics, records and evidence) form a metaphorical frame for nested groups of evidence. I use the language of the universe and gravity to picture ternary (for, against, or not yet known), multi-dimensional, relevance-weighted probabilistic prediction. Each object is defined by its rules and equations, not by physics, and the paper makes no physics claim. Each space word is paired with its plain word at first use (see the table at the start of Part 2).

Every verdict is read on one scale from −π to +π. Zero means no lean yet, and the sign gives the direction, which a 0-to-1 probability does not show:

```latex
L = \ln\frac{p}{1-p}, \qquad \psi = 2\arctan L \in (-\pi, \pi), \qquad \kappa = \frac{|\psi|}{\pi} \in [0, 1) \tag{1}
```

Here p is the probability that the answer is yes, between 0 and 1 and never equal to either; L is the log-odds of p; ψ is the verdict on the pi scale, positive for (bright) and negative against (hollow); and κ is certainty, how far the verdict sits from a coin toss, 0 at p = 50% and close to 1 when settled. Endless evidence pushes ψ toward ±π but never reaches it, so nothing is ever 100%. Pi here stands for infinity: ψ = 2·arctan(L) reaches ±π only as the log-odds L go to ±∞, that is, with infinite evidence, so ±π is the limit of certainty that no real verdict touches. The zone boundaries sit at about 27%, 50% and 73% (ψ = −π/2, 0, +π/2). The act line is

```latex
|\psi| \ge \psi^{*} = 2\arctan\!\left(\ln\frac{0.8}{0.2}\right) \approx 1.892 \quad\Longleftrightarrow\quad p \ge 0.80 \ \text{ or } \ p \le 0.20 \tag{2}
```

where ψ\* is the act threshold. The bar for judging the model is 80/20.

For a question that states a goal, the yes of Eq. 1 is that the evidence helps the goal, so p is the probability that it helps; L, ψ and κ are as in Eq. 1. Positive ψ is a lean that it helps (bright), negative ψ a lean that it works against the goal (hollow), and zero is not yet known. As evidence grows, ψ approaches ±π and never reaches it: each new piece of evidence that agrees shrinks the gap, but the gap never closes. The gap to π shrinks as 2/|L| for large |L| (Eq. 61).

**The act line.** The 80% line is the default and is tunable per use. A near tie is reported as a near tie, and the next round (one more pass that lights records and rolls up a verdict, Section 8.12) runs in parallel. When a deadline comes before any plan clears the line, the model acts on the best path it has and says how sure it is (the deadline rule, Eq. 74).

**Ties on the scale.** Six readings of the scale are fixed here, so no later section has to guess them.

```latex
\frac{d\psi}{dL} = \frac{2}{1 + L^2}, \qquad \psi = 0 \iff L = 0, \qquad \text{act yes} \iff \psi \ge \psi^{*}, \quad \text{act no} \iff \psi \le -\psi^{*} \tag{3}
```

```latex
N = \sum_j X_j,\ \ X_j \sim \mathrm{Bernoulli}(p_j): \qquad \mathbb{E}[N] = \sum_j p_j, \qquad \operatorname{Var}[N] = \sum_j p_j (1 - p_j) > 0 \ \text{ while any } 0 < p_j < 1 \tag{4}
```

- **The lean.** How far one more piece of evidence moves the verdict is dψ/dL = 2/(1 + L²). It is largest at the spinning coin (L = 0) and shrinks as the verdict grows surer, which is why a near-certain verdict creeps toward π and never reaches it.
- **The zero verdict.** ψ = 0 exactly when L = 0: no bead was lit at the gate, or for and against balance. The system then walks (Section 8) or answers with both sides (Section 8.4); it never acts at zero. The coin toss of Section 2.5 is its worked case.
- **The negative verdict.** ψ ≤ −ψ\* is an act too: the system answers no and acts against the stated goal. One act line serves both signs. The test suite reports accuracy on gold-yes and gold-no items apart.
- **The 1,000 coins in symbols.** Each ball that feeds an answer is one coin, X\_j, landing on its side with probability p\_j. The predicted count and its spread are given above. Each confirmed question lands one coin and takes its term out of the variance; the variance reaches zero only when every coin has landed, which the Principle of relative certainty rules out. Test: calibration of p on the practice slice (Brier score and a reliability curve, test W5 of the test suite).
- **The galaxy.** The galaxy is the set of every sphere a body of knowledge holds (Section 2.1). Each galaxy a question opens gives its own verdict L\_g, and the universe judge weighs them by context (step M8, Section 8.11).
- **The zones.** The scale splits into four zones, two on each side of the coin toss; their boundaries sit at ψ = −π/2, 0 and +π/2 on this scale, and every test states them the same way.

### 1.2 Principles

- **Find, not search.** Every memory has an address, so the system goes to it instead of scanning everything. This holds even for things never experienced, the way a child believes college leads to a job.
- **Continuation over perfection.** The system keeps learning instead of waiting for a perfect answer. Continuation over perfection is what keeps it moving.
- **Nothing is erased.** An unused ball loses share to the others and drifts out on salience, toward cold storage, illustrated as the Oort cloud, but it stays and can be found again.
- **Nothing moves for a question.** A question lights what is already there; it does not rearrange memory.
- **The sphere never moves.** I chose to keep the sphere still. A question picks where the reading starts (its anchor); the sphere and every ball address stay where they are.
- **For and against sit side by side.** A bright ball and a hollow ball are both kept. A reading picks one pole (Section 3.6), so the two never answer at the same time. How this squares with a roll-up that sums for and against in log-odds is Q6 in Section 14.3.

Section 8.14 shows where each principle lives in the equations, once they have been explained.

### 1.3 What this paper claims, and does not

I claim a design: a memory layer that sits beside a base language model at the moment a question is answered, and updates by moving addresses and mass shares rather than by retraining. I do not claim it beats current retrieval methods. On public benchmarks the final results are mostly ties, with a small pass on HotpotQA (Part 1, Table 1). Two large gains are on the paper's own benchmark: anchored telediction on the T1 kind of the Tether Walk test (Section 11.2), and the tether walk's best-pick rate of 98.8% against 56.5% for BM25 in the final 20 December run (Part 1, Table 1). I state every part as a test that can fail, and Section 13 lists the tests that would prove the design wrong.

Telesight doesn't claim perfection; by its own first principle, it can't. I will release the benchmark I built for this problem, predicting before outcomes settle, with its data and scoring openly, so others can test new ideas against it, beside public benchmarks such as LoCoMo and LongMemEval, and improve on these results.

### 1.4 Five figures that show the working

These five figures carry the paper's main line; each has one job. They are lettered A to E. Figure C, below, shows the pi scale. Figures A, B and D draw on the caches, tethers and judge of Section 8, so they sit at the end of Section 8.11, after those are explained. Figure E, in Part 1, Section 3, shows the token side of Table 1. Figures A, B and D are 3D views on the paper's three axes, x = salience, y = learned correctness and z = the context frame in time, each with a 2D panel that fixes z so the figure can be read on paper. Figures C and E are 2D because a third axis adds nothing to them. All positions and weights in A to D are illustrative; E reports measured results.

![Figure C. The pi scale](../figures/figure-C-pi-scale-v1.1.png){width=72%}

Figure C. Job: show where every score lands. The S curve: plotted against the lean of the evidence p, ψ = 2·arctan L, with L = ln(p/(1−p)), maps every score into (−π, +π), and never reaches either end. The coin toss sits at 0; the bead gate is the band |ψ| < 0.942; the act lines are ψ = ±1.892 (p = 0.80 and p = 0.20), the default, tunable per use case. ±π is reached only as L goes to ±∞, and the gap to π is about 2/|L| (0.25 at L = 8).



\needspace{15\baselineskip}

## 2 The objects

### 2.1 Four nested levels

| Level | What it holds | Example |
| --- | --- | --- |
| DOMAIN, illustrated as a galaxy | A group of topics that share one viewpoint, a whole body of knowledge | One country's history |
| TOPIC, illustrated as a sphere | Many records about one context | The world of one person, or one topic such as a programming language |
| RECORD, illustrated as a ball | Many pieces of evidence that together give a verdict | "What a baby needs", or one event |
| EVIDENCE, illustrated as a bead | One piece of evidence, with a time in the ledger; an infinitesimal point with no size or mass | One report, one message, one fact |

A question opens one transient topic, a transient sphere, for itself. Topics, illustrated as spheres, are linked by tethers, each defined by an equation, that form and snap as evidence moves; a tether spark is the one thing that crosses between galaxies.

The pattern continues without limit above the galaxy and below the bead. A sphere is not a perfect sphere; it is closer to a balloon, and a ball is a container, not a point. In symbols, a sphere S holds balls j, and a ball B holds beads i:

```latex
S = \{\, j \,\}, \qquad B = \{\, i \,\}, \qquad i \in B \in S \in \text{galaxy} \tag{5}
```

**How it fits.** A level is a set and nothing more. The galaxy is the set of spheres (Section 1.1); a sphere is the set of balls its roll-up sums over (Section 7.4); a ball is the set of beads its roll-up sums over (Section 7.3). "Without limit above and below" is a statement about nesting; the model works with these four levels.

### 2.2 Beads are evidence

A bead is evidence or a clue, and beads are the lifeline of the model. One bead or many give a verdict, and the verdict changes as beads arrive and as the context changes. A bead that stops giving value is never deleted. It does not go away; it is just looked at less.

**Beads are points with no mass.** A bead has no mass. It is a point, as small as a dot can get, and it becomes active on the question itself. The more correctly its ball answers, with better predictions handed to the sphere, the more that ball grows. Mass lives on balls only (Section 4). A bead's state is one number, its verdict ψ\_i(c) on the S curve, read as a brightness and a side:

```latex
b_i(c) = \frac{|\psi_i(c)|}{\pi}, \qquad s_i(c) = \operatorname{sign}\psi_i(c), \qquad a_i(c) = g_i(c) \tag{6}
```

Here b\_i is how bright bead i shines in frame c, the strength of its lean whichever side it falls on, s\_i is its side (toward +π, likely; toward −π, less likely), and a\_i is whether it is active for the question, which is its gate of Section 7.2. A bead not active for the question stays at zero and carries no weight: beads become active for the question, and those with nothing to do with it do not move from zero.

**Every bead is a point.** It is better for every bead to be a point, because very many beads can sit in one ball, while the ball itself grows the more answers it gets right. A bead has no size and no mass; only its ball grows. Its one value is its verdict ψ\_i on the S curve, and b\_i and s\_i above are the depth and the sign of that same value: toward +π the point is solid, toward −π it is hollow, and at 0 it sits in the funnel. There is no separate fill number. Solid and hollow are that same place on the S curve: the minus side reads more hollow, the plus side more solid. A weak bead does not shrink; its fade weight w\_i falls instead (Section 4.8).

**A bead's place is fixed; its state changes.** A bead can sit anywhere within its ball; it does not move to the center. A bead does not move inside its ball when its answer changes. The bead itself never changes size. Seen from the front, the value of a bead that answers less well moves as a funnel to a point at zero, where it no longer matters, and past zero it reads as hollow; seen from the side, this is the same point moving along the S curve of Section 3.3 from −π to +π. Each bead i carries, per context frame c it has been tested in, a probability p\_i(c) and so a verdict ψ\_i(c) (Section 5).

**Beads fade inside their ball.** A bead that keeps answering wrong is not removed. Its weight w\_i falls on a half-life measured against the other beads of its ball (Section 4.8), so it counts less in the roll-up (Section 7.3) and shines less: its shown brightness is w\_i·b\_i. The ball stays where it is. w\_i is a brightness weight, not mass, so beads still carry no mass. A bead that is only out of date is the other kind of bead (Section 5.2).

### 2.3 Balls are visible, beads are opened on call

Every search can see the balls. A ball's beads are opened only when the ball is called by its coordinates. This keeps each search cheap: it reads balls, and opens beads only where it lands.

**Tie.** When a ball is opened, at most BEAD\_CAP beads are read, brightest first by w\_i·b\_i (test W8). Beads carry no mass, so brightness alone orders them.

### 2.4 What puts beads in one ball

Beads share a ball because they can borrow behavior from one another along context. If a bead does not borrow, there is no reason for it to be in that ball, so beads go into a ball where they can borrow behavior along context. The test for membership, and what happens to a bead that keeps failing to borrow, are written as equations in Section 5.5.

**Placement rule.** A new bead joins the ball it fits best, if the fit is high enough; otherwise it starts a new ball (Section 12.8). It stays while it keeps borrowing (Section 5.5):

```latex
B^{*}(i) = \arg\max_B n_{iB}, \qquad i \to B^{*} \iff n_{iB^{*}} \ge n_{\min}, \ \text{else a new ball}; \qquad i \text{ stays in } B \iff a_{iB} \ge a^{B}_{\min} \tag{7}
```

Here n\_iB is the fused match of bead i to ball B, read on the same scale as n\_j(q) in Section 3.2; n\_min and a\_min^B (the bead agreement floor, named apart from the tether floor a\_min of Section 8.6) are tuned on the practice slice. Test: an ablation with random placement.

### 2.5 The coin toss

Where there is no other option, the center of a sphere holds one solid ball and one hollow ball. Both grow with testing, and neither cancels the other. I count this as the best part of what I learned while building the model. A viewpoint must pick one pole (Section 3.6), so the pair can be stored but is read from one side at a time. In symbols, with ψ⁺ the verdict of the solid ball and ψ⁻ that of the hollow ball, read from pole v (+1 or −1):

```latex
\text{reading}_v = \begin{cases} \psi^{+} & v = +1 \\ -\psi^{-} & v = -1 \end{cases}, \qquad \psi^{+} > 0,\ \psi^{-} < 0 \tag{8}
```

Whether the coin toss is still a pair that grows with testing, read one side at a time, is Q22 in Section 14.3.

**Tie.** The coin toss is the worked case of the zero verdict (Section 1.1). With a solid ball at ψ⁺ and a hollow ball at ψ⁻ = −ψ⁺, of equal weight, the roll-up gives L = 0 and ψ = 0: the coin is still spinning. Neither ball cancels the other; both stay stored, and a reading from pole v picks one (read\_j of Section 3.6). Each confirmed outcome grows the ball on the right side by δ\_M (Section 4.2), so the pair separates with testing. This is the answer to Q22 in Section 14.3.

### 2.6 Named, not yet defined

These names are kept for later work: bead-to-bead pointers (a bead points to another bead, with a time to live, first come first served), bead holes (several can sit inside a sphere; what happens once one is found is open), sphere spin, brightness versus spin, relationship address, triangulation, and shared address book. A name for negative correlation is also open; the hollow ball already carries it.

**Where each name sits.** Bead-to-bead pointers are tethers between beads, with the life ℓ\_T and snap rule of Section 8.2. A bead hole is a frame where a ball has no bead lit at the gate; it starts a walk (Section 8.1). Relationship address and triangulation are the address of Section 3.1 read from two or more anchors: a ball is placed where the readings agree, the intersection of the sets each anchor lifts. The shared address book is the shared sphere (Section 12.7). The name for negative correlation is the hollow ball (Section 4.4). Sphere spin and brightness versus spin stay names only: a spinning sphere clashes with the rule that the sphere never moves (Section 1.2), so both are left to future work and are not part of the model or the tests.

### 2.7 The 2D view

Every verdict can be read in two dimensions without losing anything. Fix the context frame z, and every ball becomes a point on a flat plane: salience x across and learned correctness ψ up, from −π through 0 to +π.

```latex
\mathrm{slice}(z) = \{\, (x_j,\ \psi_j(z)) : j \in S \,\}, \qquad z \text{ fixed and named} \tag{9}
```

Here S is the sphere and ψ\_j(z) is ball j's rolled-up verdict read from frame z (Section 7.3). The 2D slice plots balls against salience instead, all read from one frame. Each slice must name its context. A ball can read bright from one frame and hollow from another, so two slices laid on one plane would set a bright ball and a hollow ball side by side with nothing to show which frame each came from. The slice is not the 2D run of Section 13.2, which drops the context frame altogether; the slice keeps it, fixed and named.

## 3 The address: salience, learned correctness and the context frame

Every record, illustrated as a ball, has an address, and the address is what makes "find, not search" possible. I fixed the axes: x = salience, y = learned correctness, z = context. Relevance is not an axis; it is the ball's mass (Section 4). Time is not an axis either; it is the motion of the whole sphere, and the real date stays in the ledger.

**In brief.** Every ball has an address on three axes. **x is salience**, how much it stands out for this question now; it is the only elastic axis. **y is learned correctness** in context, read from probability through an S curve set on the practice slice only (the part of each test's data kept for tuning; scores come from the held-back part). **z is context**, the frame at a point in time from which a question is answered. Time is not an axis. It is the motion of the whole sphere, and the real date of every event stays in a ledger, so the model can answer as of any date.

### 3.1 The address of a ball

```latex
P_j(t \mid z_q) = \big(\, x_j(t),\; y_j(t \mid z_q) \,\big), \qquad z_q = (\, c_q,\; t_q,\; W_q \,) \tag{10}
```

- P\_j(t | z\_q) is where ball j sits at time t, seen in the frame z\_q of question q.
- x\_j(t) is the salience of ball j: how much it stands out now. It is kept on the record, illustrated as a ball, and moves with use and recall.
- y\_j(t | z\_q) is the learned correctness of ball j, read in that frame: where the ball sits on the pi scale; its certainty is how far that is from zero.
- z\_q is the frame the question is answered from: c\_q is what the question is about (for example a text embedding), t\_q is the moment it is answered from (the time dial), and W\_q = (w₋, w₊) are the widths of the window before and after that moment.

The reading used here: x is stored on the ball, y is read per frame because the verdict of a piece of evidence, illustrated as a bead, depends on context, and z is not stored on the ball but set by the question. For a ball to be lifted by a frame it needs a context descriptor c\_j of its own, so that the fit between ball and frame can be computed (Section 3.4). Whether that is the right split is Q21 in Section 14.3.

### 3.2 x = salience

Salience sits on the x-axis: the less a ball is needed or relevant to the question, the farther out it sits. Farther out on x means less needed for this question; close in means needed now. Salience is separate from mass: a heavy ball can still sit far out when this question does not need it. Mass is what a ball has earned over time; salience is how much this question needs it.

**What salience means.** Salience is what stands out or matters right now. It is read from use and recall, S\_j(t), and is the only quantity that stretches: relevance is mass and never stretches, and correctness on the y wall rises and sinks by its own rule. The rest place is read on a single degree ruler: 0° means the ball matters now, 90° is average and 180° means it does not stand out at all:

```latex
S_j(t) = \sum_{k} e^{-(t - t_{jk})/h_s}, \qquad x^{\text{rest}}_j(t) = \frac{\pi}{2} - \arctan\!\left(\ln\frac{S_j(t)}{\bar S(t)}\right) \tag{11}
```

Elastic recall: a question pulls a ball in by how well it fits, n\_j(q), drawn on the same ruler as X(n) = π/2 − arctan(ln(n/(1−n))). The ball stretches toward the question and springs back to its rest place afterward; only the new time it was lit stays in S\_j.

```latex
x_j(q, t) = x^{\text{rest}}_j(t) + k_e\,\big(X(n_j(q)) - x^{\text{rest}}_j(t)\big), \qquad 0 \le k_e \le 1 \tag{12}
```

Example: a quiet ball resting at 155.5° that fits the question at 0.90 (24.5°) is pulled in to 116.2° with k\_e = 0.3, or 76.9° with k\_e = 0.6. The fit only sets the pull; it is not salience and not relevance.

Here n\_j(q) is the fused match of ball j to the question turned into a probability on held-out data; t\_jk are the times ball j was used or recalled, h\_s is the attention decay scale in days, S\_j(t) is the attention on ball j now and S̄(t) the mean over all balls. In this paper "drifting out" means x rising toward π (180°) and "pulled in" means x falling toward 0. Elastic recall (Section 10) pulls a ball in. The attention sum is the form kept, and the law of motion of Section 10.5 is its ablation (Q20 in Section 14.3).

### 3.3 y = learned correctness

Seen from the side, everything contributing to a ball lies on one S curve that starts near −π, crosses zero and rises toward +π. Learned correctness lives only on y, signed, from −π (sure no, hollow) through 0 (coin toss) to +π (sure yes, bright); certainty κ is how far a reading sits from zero on it:

```latex
y_j(z_q) = \psi_j(z_q) = 2\arctan L_j(z_q), \qquad \kappa_j(z_q) = \frac{|\psi_j(z_q)|}{\pi} \tag{13}
```

**Bead certainty and ball certainty are two different things.** Each bead sits at its own point on the S curve. Combined, they give the ball a verdict, which goes to the topic, illustrated as a sphere, to make an answer. Bead certainty κ\_i is each bead's own spot on its curve, checked by the gate (Section 7.2). Ball certainty κ\_j and the ball verdict ψ\_j are the combined reading rolled up from the pieces of evidence, illustrated as beads, lit at the gate (Section 7); only that is drawn on y and handed to the sphere. There is no double count. The ball's final y is its ±π verdict (Q3 in Section 14.3).

Seen from the side, the y-axis is a wall: every bead takes its own place on this curve, and the ball's combined verdict, drawn as one large circle, sums them and shows how certain the ball is. The curve is an S shape: it flattens near both ends and never touches ±π, so nothing is ever 100 percent. Ledger confirmations move a bead along its curve in the frame where they happened (Section 5.1); beads that agree add up in log-odds and push the ball up the wall.

**What the wall measures.** The wall is correctness as the ball has learned it in this context: the best answer the bead can give in the context of the question, from what it has learned so far. That answer may not be perfect, and that is fine. Learning moves the ball along the same wall, so there is one quantity, not a certainty plus a separate track record. Each ball keeps a learned offset b\_B(c) for each frame c and reads its height as

```latex
\psi_B(c) = 2\arctan\big(L_B(c) + b_B(c)\big), \qquad b_B(c) \leftarrow b_B(c) + \eta_b\,\big(o_B - p_B(c)\big)
```

where o\_B is 1 when the ball helped a right answer and 0 when it helped a wrong one. Balls that keep helping rise; the rest sink. In tests the offset learns only on the practice slice and is frozen before any held-back question.

**Tie.** b\_B learns at the Confirm step of sleep (Section 12.6), from the same confirmed outcomes that rank balls in Section 4.8. η\_b is its step size, named apart from the borrowing shrink β of Section 5.4; o\_B is named apart from the ball score r\_j. The test suite runs the offset on and off (B\_OFFSET).

**The ball decides.** The ball sets its own verdict and decides whether to pass it up. When it sits below the act line (|ψ\_B| < ψ\* = 1.892, so p between 0.20 and 0.80, Eq. 48) it follows a tether to a ball in another sphere where it expects the answer, at most two hops per walk, before it hands up. A ball's sparks fire in parallel (Section 8.6), so the two-hop limit holds for each walk, not for the question as a whole. The sphere does not walk on its own.

### 3.4 z = the context frame, carrying the time frame

Context is the frame at a point in time that is used for answering. It is not an angle. It is set by the question and moves with it, so it has no fixed point, and it carries the time frame: the anchor and the time dial. Take a question about 1941 in the history of the United States: the domain, illustrated as a galaxy, is that history, the anchor is the sphere for that period, and the frame's time dial sits at 1941 with a window on both sides. A candidate measure of how well a ball fits a frame:

```latex
\mathrm{fit}(j, z_q) = \max\!\big(0,\ \cos(c_j, c_q)\big)\cdot \mathrm{win}(t_j - t_q), \qquad \mathrm{win}(\Delta) = \begin{cases} e^{\Delta/w_-} & \Delta < 0 \ \ \text{(before } t_q\text{)} \\ e^{-\Delta/w_+} & \Delta \ge 0 \ \ \text{(after } t_q\text{)} \end{cases} \quad \tag{14}
```

Here cos(c\_j, c\_q) is the cosine between the ball's context descriptor and the question's, t\_j is the ledger date tied to the ball's evidence, taken as the event date t\_e of the ball's newest bead lit at the gate, Δ is how far that date sits from the question's moment, and w₋ and w₊ are the before and after window widths in days. The window widths are settings, picked on held-out data.

**Speed of information.** A constant for how fast information travels to the observer. My analogy is starlight: a star is seen as it was when its light left it, years earlier. It is only an analogy: the constant c\_I carries no physics units and makes no claim about light.

A bead's event happens at time t\_e, and the observer learns of it at time t\_o:

```latex
t_o = t_e + \frac{\mathrm{hops}}{c_I}, \qquad \text{a verdict at } t \text{ uses only beads with } t_o \le t \tag{15}
```

Here hops is the distance from the bead to the observer (named apart from the duplicate discount d of Section 7.3), measured as the number of tether hops from the bead's ball to the anchor ball, and 0 inside the anchor ball. c\_I is the speed of information, in hops per day. A bead enters the model at its arrival t\_o, so the bead fade clock t\_in of step M2 never starts before t\_o, and recency counts from t\_o, not from the event date t\_e. A ball's own clock is unchanged: it still starts when the ball enters the bottom 20% (Section 4.8).

c\_I is never assumed. Its default is c\_I = ∞, which keeps every bead (Section 8.13), and it is set per test on the practice slice. On BEIR and HotpotQA, which carry no dates, the constant has nothing to act on.

**Context is a viewpoint, not a number.** The context of a question says where the reading stands: which sphere, which date or topic, which pole (Sections 3.6 and 6.1). It is not a coordinate given to each ball. The fit above is how well a ball matches the question as seen from there; it is counted once, in the lift (Section 6.2). The model does not turn the fit into an angle per ball on the salience ruler; an angle is kept only as an ablation in the tests.

### 3.5 Time is motion

```latex
\frac{dP_j}{dt} = \left(\frac{dx_j}{dt},\; \frac{dy_j}{dt}\right) \tag{16}
```

Time shows up only as the motion of every ball: dx\_j/dt comes from use, drift and elastic recall (Section 10), and dy\_j/dt comes from ledger confirmations (Section 5). The date of each event is a field in the ledger, read by the time dial, never an axis.

**Velocity, acceleration and the shock alarm.** Time is motion, so the motion is measured. For ball j at address P\_j:

```latex
v_j = \frac{P_j(t) - P_j(t - \Delta t)}{\Delta t}, \qquad a_j = \frac{v_j(t) - v_j(t - \Delta t)}{\Delta t}, \qquad \text{alarm} \iff |\Delta \bar v_S| > k_v\, \sigma_v \tag{17}
```

Here Δt is one step in the clock units of Section 14.1, v̄\_S is the mean velocity of the balls in sphere S, Δv̄\_S its change over one step, and σ\_v the spread of that change on the practice slice. k\_v is set before any run from a false-alarm rate chosen in advance (rate set on the practice slice). A bellwether and a cohort are read from these velocities (Section 10.6). Test: a read-out on TimeQA, LongMemEval and LoCoMo, where timestamps exist.

### 3.6 A viewpoint picks one pole

A reader looks from the side, along the context axis. A viewpoint must take one pole, +π or −π; no viewpoint sits at the center. It has to pick a side, because otherwise two balls could answer the same thing differently.

```latex
\mathrm{read}_j(v, z_q) = v \cdot \psi_j(z_q), \qquad v \in \{+1, -1\} \tag{18}
```

Here v is the pole the viewpoint takes and read\_j is how ball j reads from it. The question's own wording sets v ("is the pharmacy open?" reads from the pole of "open"). How v is set in general is a test question.

### 3.7 The one-eye view

The same balls answer differently from different viewpoints. A family is the union of both parents' spheres: with both eyes open, a reader sees the union; close one eye and you see the father's sphere; close the other and you see the mother's sphere. Nothing moved and nothing was deleted; only the viewpoint changed. This is why the model is called Telesight: sight from a chosen place. Section 12.8 gives the equations.

**Tie.** The one-eye view is the viewpoint of Section 3.6 kept to one parent sphere: closing one eye drops the other parent's balls from T\_q before the roll-up, and both eyes open is the family union of Section 12.8, where a shared ball is counted once. It needs no test of its own; it runs wherever the union does.

## 4 Mass

### 4.1 Relevance is mass

Relevance, or earned weight, is not an axis. It lives on the record, illustrated as a ball, as its mass. Relevance causes mass, and mass is never negative; a ball leans one of two ways, like heads and tails, and its side shows as solid or hollow. A solid ball, like concrete, leans for; a hollow ball, like a balloon next to concrete, leans against the question's context. As a ball's mass falls toward zero it becomes hard to see, which means it matters less.

The dilution rule (Section 4.2) makes mass a share of a fixed whole, and a share is a size, so it cannot be negative. I therefore carry the side on the verdict ψ, not on the share: the share says how much a ball counts, and the sign of ψ in the frame says which way. This is how a ball's side fits with dilution, and it is Q13 in Section 14.3.

### 4.2 Mass dilution at the ball level

Mass is a share of a fixed whole, the topic, illustrated as a sphere, and only balls hold it. Dilution belongs at the ball level. No one ball should grow too large next to the others, so dilution happens within the sphere itself.

```latex
\sum_{j \in S} M_j = 1, \qquad M_{\text{floor}} \le M_j \le M_{\text{cap}} \tag{19}
```

Here M\_j is the mass share of ball j in its sphere S, M\_cap is the largest share any one ball may hold (starting at 20%, tuned on the practice slice), and M\_floor is a small floor so no ball reaches zero.

**A ball grows when it predicts well.** After a question whose answer is confirmed (by the ledger, or on the practice slice in a test), each ball that fed the answer from the right side gains a step; a ball on the wrong side gains nothing, and if it falls into the weakest fifth of its sphere it fades on its relative half-life (Section 4.8):

```latex
\tilde M_j = M_j + \delta_M\, o_j, \qquad M_j \leftarrow \frac{\tilde M_j}{\sum_{k \in S} \tilde M_k}, \qquad o_j = \begin{cases} 1 & \text{ball } j \text{ fed a confirmed answer from the right side} \\ 0 & \text{otherwise} \end{cases} \tag{20}
```

Here δ\_M is the growth step (tuned over 0.05, 0.1, 0.2 and 0.4 on the practice slice). Renormalizing thins every other ball by the same factor: that is dilution.

**The cap, as in a capped index.** If any share is above the cap, it is set to the cap and the excess is handed to the balls under the cap in proportion to their shares; repeat until none is above it:

```latex
E = \sum_{j:\,M_j > M_{\text{cap}}} (M_j - M_{\text{cap}}), \qquad M_j \leftarrow M_{\text{cap}} \ \ (M_j > M_{\text{cap}}), \qquad M_k \leftarrow M_k + E\, \frac{M_k}{\sum_{l:\,M_l < M_{\text{cap}}} M_l} \ \ (M_k < M_{\text{cap}}) \tag{21}
```

Worked example: six balls hold 19, 18, 17, 16, 15 and 15 percent. Ball A predicts well and gains δ\_M = 0.10: after renormalizing, A holds 26.4% and the others 16.4, 15.5, 14.5, 13.6 and 13.6. A is above the 20% cap, so the 6.4 points of excess go to the other five in proportion: A 20.0, B 17.8, C 16.8, D 15.8, E 14.8, F 14.8, still 100 in all.

A new ball gets its first slice by diluting the others, and a ball that goes unused loses share through the growth of others, the 80/20 drift and the unused pull of Section 4.8; it is never deleted (if asked for, it is still there, but its contribution shrinks):

```latex
M_{\text{new}} = \varepsilon_{\text{new}}, \qquad M_j \leftarrow (1-\varepsilon_{\text{new}})\, M_j \ \ \text{for every other } j \in S \qquad \tag{22}
```

Here ε\_new is the new ball's first share of the sphere's mass, named apart from the half-life floor ε of Section 4.8.

Pieces of evidence, illustrated as beads, take no part in any of this. A bead's say inside its ball comes from its one value in the frame, the verdict ψ\_i, weighted by its fade weight w\_i (Section 7.3), and its entries in the ledger are what keep it.

### 4.3 Mass is conserved

The whole is fixed, so total mass is conserved; only the shares move. A ball that goes unused drifts out on salience, past three sigma, and it still exists. A question about 1761 is not answered with "that ball has drifted past 99.7%"; the search goes to its address and reads it, and it can be found because it is still there. A search that asks by coordinates or by time must be able to reach past three sigma.

### 4.4 Hollow is not worthless; size shows mass

A ball's drawn size comes from its mass, and the ball stays as long as its mass does. A hollow ball can be large. Beads have no size at all; they are drawn as points, solid on the plus side and hollow on the minus side, by the sign and depth of their verdict (Section 2.2). As a candidate for drawing, the radius of a ball shows its share as a volume:

```latex
\text{drawn radius}_j \propto M_j^{1/3} \qquad \tag{23}
```

**Tie.** The drawn radius is for display only; no equation reads it. A hollow ball can be large because side and size are separate: the side is the sign of ψ\_B (Section 7.3), the size is M\_j (Section 4.2).

### 4.5 Center of mass

The center of mass is where the strong balls cluster, the zone that keeps answering right. A search starts there and widens outward. Since the shares sum to one, a mass-weighted center needs no division:

```latex
R(z_q) = \sum_{j \in S} M_j\, P_j(z_q), \qquad \sigma^2(z_q) = \sum_{j \in S} M_j\, \lVert P_j(z_q) - R(z_q) \rVert^2 \tag{24}
```

Here R is the center of mass in the (x, y) plane of the frame, P\_j the ball's address from Section 3.1, and σ the spread around R. Because y is read per frame, the center moves with the frame and is computed per question, not stored. The center is weighted by mass share, not by |ψ\_j|, so it is a center of mass, as the name says. That choice is Q17 in Section 14.3.

### 4.6 What mass is made of

Mass could be relevance to the question, correctness earned from feedback over time, or both. It is earned weight from feedback over time, and fit to a given question is what the spotlight picks up when the question is asked (Section 6). Under this choice there is no separate verification weight: the ledger feeds learned correctness (y), and good feedback feeds the share.

**In the equations.** Mass is earned weight (Sections 4.2 and 4.8): M\_j grows by δ\_M when ball j feeds a confirmed answer from the right side, and falls only on the relative half-life of the 80/20 drift. Fit to the question is not mass; it enters through the lift score (Section 6.2).

### 4.7 The Oort cloud

Cold storage is illustrated as the Oort cloud. Picture each sphere as a solar system. Balls that stop answering drift to its outer layer, which I call the Oort cloud, where they rest dormant but can be recalled.

Anything from 88% to 100% of the way out sits in the Oort cloud, as in the solar system, until a question calls it in. A ball whose resting salience place lies in the outer 12% of the sphere is dormant. On the degree ruler of Section 3.2, where 180° does not stand out at all:

```latex
\text{dormant}_j \iff x^{\text{rest}}_j \ge 0.88 \cdot \pi \ \ (158.4^\circ), \qquad \text{called in} \iff \text{a tether walk reaches } j \ \text{or} \ n_j(q) \ge n_{\text{Oort}} \tag{25}
```

A dormant ball stops decaying and stays out of scoring. It keeps its pieces of evidence, illustrated as beads, and its mass is frozen and comes back with it when a question calls it in. The spotlight's first pass does not look there, which keeps a search cheap. A ball is called in when a tether walk (Section 8) reaches it, or when it fits the question so well, n\_j(q) at least n\_Oort (starting at 0.80, tuned on the practice slice), that the question names it. This is how "mass is conserved" (Section 4.3) meets a search that is cheap: nothing past 88% is gone; it is only not looked at first. How a ball leaves the cloud for good, by elastic recall (Section 10.2), is a test question.

**Call-in.** A ball called in from the Oort cloud returns with its frozen mass, restarts its window W of Section 4.8 with empty counts, and has a grace of W confirmed questions before it can be ranked into the bottom 20% again; without the grace it would fall back in at once on its old score. Test: test W22 of the test suite, with and without the grace.

### 4.8 The 80/20 drift: the weakest fifth of balls leaves on a half-life

The rule is the bottom 20%, by the 80/20 principle: the bottom 20% of balls slowly drift away on a half-life. Beads are not dropped on their own; the whole ball drifts, once the verdict it sends toward the sphere center has become irrelevant.

- **Beads never leave on their own.** A bead that keeps answering wrong fades on its own relative half-life. It is already a point, so it does not shrink; its weight w\_i falls toward zero, while the ball stays where it is (relative half-life, below).
- **Balls are ranked inside their sphere.** Each ball is ranked against the other balls in its sphere by how well its verdict answers toward the sphere center. The bottom 20% drift toward the Oort cloud on a half-life, with all their beads. A ball is never wrong as a whole, and hollow is read per question (Section 5.3).
- **The clock starts at the moment the ball enters the bottom 20%.**
- **The rank rolls.** If a ball comes back, another one falls into its place. A drifting ball that answers right again, for example after a call-in from the Oort cloud, leaves the bottom 20%, and the ball that is now weakest takes its place and starts its own half-life.

```latex
r_j = \frac{\text{right}_j + \tfrac12}{\text{fed}_j + 1} \ \text{over the last } W \text{ confirmed questions}, \qquad \mathcal{B}_{20} = \text{the } \lceil 0.2N \rceil \text{ balls with the lowest } r_j \tag{26}
```

```latex
j \in \mathcal{B}_{20}: \quad M_j(t) = M_j(t_{\text{in}}) \cdot 2^{-(t - t_{\text{in}})/T_j}, \qquad x^{\text{rest}}_j(t) = \pi - \left(\pi - x^{\text{rest}}_j(t_{\text{in}})\right) \cdot 2^{-(t - t_{\text{in}})/T_j} \tag{27}
```

Here right\_j counts the confirmed questions where ball j fed the answer from the right side and fed\_j the questions it fed at all (practice slice in a test, the ledger in use); N is the number of balls in the sphere that are not dormant; t\_in is when the ball entered the bottom 20%. The clock starts at t\_in, not at the date of the information, so age alone does not count against a ball. W is picked on the practice slice from 20, 50 and 100, with 50 on a tie. The half-life T\_j is not tuned but measured (relative half-life, below). Shares renormalize after every step (dilution, Section 4.2). The ball goes dormant once its resting salience place reaches 0.88π (Section 4.7). The rank is recomputed after every confirmed question; a ball whose r\_j rises above the cutoff leaves the bottom 20%, its decay stops, and it can grow again by δ\_M (Section 4.2).

This answers Q27 and Q31: balls fade, on a half-life toward the Oort cloud, and are never deleted. Besides the clock rule above, a dormant ball keeps its mass, frozen (Section 4.7), and the bottom-20% drift applies only to spheres with five or more balls, so a smaller sphere keeps every ball. The window W is as above, with a guard against flipping at the cutoff. A ball enters the bottom 20% at the 20th percentile and leaves it only once it rises above the 25th.

**The relative half-life: one law, two levels.** A half-life is a comparison with how well the others contribute: how much the other beads contribute next to this one, and how long they last on net average compared with it. Comparable beads follow the half-life method while their ball stays where it is. If the ball itself acts this way, the ball moves to the Oort cloud. No clock is tuned. A half-life is measured against comparable items:

```latex
T_i = \bar T_B \cdot \frac{\max(c_i, \varepsilon)}{\bar c_B}, \quad w_i(t) = 2^{-(t - t_{\text{in}})/T_i}; \qquad T_j = \bar T_S \cdot \frac{\max(r_j, \varepsilon)}{\bar r_S}, \quad M_j(t) = M_j(t_{\text{in}}) \cdot 2^{-(t - t_{\text{in}})/T_j} \tag{28}
```

- **Bead level:** c\_i = (right\_i + ½)/(fed\_i + 1) over the last W questions, where fed\_i counts gated questions bead i fed and right\_i those on the confirmed side; c̄\_B is the mean of c over the active beads of ball B, and T̄\_B is their mean active life, from first gated contribution to latest right one, read from the ledger. A bead that contributes less than its neighbors fades faster; its weight w\_i enters the roll-up (Section 7.3) and stays 1 for a bead that is not fading. The ball stays where it is. Beads never leave alone. The rule applies to the bottom 20% of active beads in balls with 5 or more active beads (my extension of the 80/20 rule to the bead level).
- **Ball level:** r\_j as above, r̄\_S its mean over sphere S, T̄\_S the mean active life of the balls in S. A ball in the bottom 20% fades on T\_j; while it is there its x\_rest is the farther of its salience rest place (Section 3.2, Eq. 11) and the value from Eq. 27. When x reaches the Oort edge 0.88π, the whole ball goes to the Oort cloud with its beads, and its mass is frozen there (Section 4.7).
- **Why a ratio:** an item that performs like its neighbors lives the average life T̄; one twice as useful lives twice as long. No fixed timer suits every kind of memory, so the pace comes from how long comparable items last.
- **Floor and start:** c\_i and r\_j are floored at ε so T stays positive. Until the ledger holds enough finished lives, T̄ starts at the median on the practice slice. The clock starts on entry, t\_in.
- **Place in the loop:** the Rank and Drift steps of sleep (Section 12.6).
- **Test:** test W22 of the test suite with the rule on; ablation with a fixed half-life of 90 days; ablation with bead fading off.

ε is picked on the practice slice from 0.02, 0.05 and 0.10 of the sphere mean. A ball that is right but unused does not go dormant on disuse alone. It shrinks very slowly, and only when its own sphere is busy, as the next rule sets out.

**Right but unused balls.** Even if a ball is right, if nobody uses it, it shrinks very slowly over time. If its sphere is used less, that is fine, and the ball can be used less too. If the sphere is used more but the ball cannot contribute, the ball averages out with the other balls.

Unused is judged against the ball's own sphere, never against the clock. A quiet sphere leaves its quiet balls alone. In a busy sphere, a ball whose share of the sphere's confirmed answers falls below an even share loses mass slowly toward the sphere's mean mass, and only from above it. This is a usage-share pull, not an age clock: time enters only through the sleep steps the rule runs in.

```latex
u_j = \frac{f_j}{\sum_{k \in S \setminus D(t)} f_k}, \qquad \bar u_S = \frac{1}{n_S}, \qquad U_S = \frac{q_S}{\bar q}
\\
\mathrm{busy}(U_S) = \mathbb{1}\big[\,U_S > \theta\,\big], \qquad \chi_S = 1 - 2^{-\Delta t / (k_{\mathrm{slow}}\,\bar T_S)}
\\
M_j \leftarrow M_j - \chi_S\, \mathrm{busy}(U_S)\, \max\!\big(0,\; 1 - u_j/\bar u_S\big)\, \max\!\big(0,\; M_j - \bar M_{S \setminus D}\big), \qquad j \in S \setminus D(t),\; n_S \ge 5 \tag{29}
```

Here f\_j is the number of confirmed answers ball j fed over the last W questions routed to sphere S, n\_S the number of balls in S that are not dormant, q\_S the questions routed to S over the same window, q̄ the mean per sphere across the domain, illustrated as a galaxy, M̄\_(S∖D) the mean mass share of the non-dormant balls in S, and D(t) the dormant set (Section 4.7). The busy threshold θ is picked on the practice slice from 1.0, 1.5 and 2.0 (1.5 on a tie) and the slowness factor k\_slow from 4, 8 and 16 (8 on a tie), so the pull runs several times slower than the sphere's half-life T̄\_S. The rule runs in sleep, inside the Drift step after Rank (Section 12.6). It moves mass only. Rank reads r\_j, so the pull never puts a ball into the weakest fifth by itself. The pull is shrink-only, so a ball below the mean is never raised by it, and it applies only in spheres with 5 or more balls, as the 80/20 drift does. Where the shed mass goes: it returns to the sphere's other active balls, those not dormant, in proportion to their usage share, so the sphere's total mass is kept, as Section 4.3 keeps it.

```latex
\Delta_j = \chi_S\, \mathrm{busy}(U_S)\, \max\!\big(0,\; 1 - u_j/\bar u_S\big)\, \max\!\big(0,\; M_j - \bar M_{S \setminus D}\big), \qquad A_j = S \setminus \big(D(t) \cup \{j\}\big)
\\
M_j \leftarrow M_j - \Delta_j, \qquad M_k \leftarrow M_k + \Delta_j \, \frac{u_k}{\sum_{l \in A_j} u_l} \quad (k \in A_j), \qquad \sum_{k \in S} M_k \ \text{unchanged} \tag{30}
```

Every Δ\_j in a pass is computed from the masses at the start of the pass, then all moves are applied together, so the order of balls does not matter. A\_j is the set of the sphere's other active balls. If none of them fed a confirmed answer in the window, Δ\_j is split evenly among them. Dormant balls neither give nor receive, since their mass is frozen (Section 4.7). The 20% cap of Section 4.2 is applied after the return, and its excess goes back in proportion, as Section 4.2 already does, so the total stays fixed through both steps. Test: the test suite checks that each sphere's total mass is the same before and after every sleep pass.

Test: the test suite runs the rule on (UNUSED\_DRIFT = sphere\_relative) beside an ablation arm with it off.

## 5 The ledger, the context flip and borrowing

### 5.1 The tether ledger

Memory does not need to copy whole topics, illustrated as spheres. It is a ledger of tether coordinates, each line with its source and destination. Each entry records one link and, for the context flip (Section 5.2), the frame the answer was given in:

```latex
e = (\, \text{src},\ \text{dst},\ t,\ \text{who},\ c,\ s_v,\ n_u,\ w_v \,) \tag{31}
```

Here src and dst are the two ends of the link, t is the real date, who is the account that voted, c is the context frame the answer was given in, s\_v is the vote's score, n\_u is the number of users behind the entry, and w\_v is the voter's weight. The user's next response is read as how acceptable the answer was; my example is 80% acceptable for one user and 67% for another. As a candidate, that acceptability a\_v becomes a score:

```latex
s_v = 2a_v - 1 \in [-1, 1] \qquad \text{(} a_v = 0.80 \mapsto 0.60,\ \ a_v = 0.67 \mapsto 0.34\text{)} \tag{32}
```

The probability of a piece of evidence, illustrated as a bead, in a frame is read from the ledger entries for that frame. A candidate that never reaches 0 or 1, as the pi scale requires:

```latex
p_i(c) = \frac{\alpha_0 + A_i(c)}{\alpha_0 + \beta_0 + A_i(c) + D_i(c)}, \qquad A_i(c) = \sum_{e:\, s_v > 0} w_v\, s_v, \qquad D_i(c) = \sum_{e:\, s_v < 0} w_v\, |s_v| \quad \tag{33}
```

Here A\_i(c) is the weighted confirmation bead i has in frame c, D\_i(c) is the weighted rejection, and α₀ and β₀ are prior counts that keep a fresh bead near 50%. The ledger is kept with hashes, so any change can be detected, without the cost of a full blockchain.

**Ties.**

- **Acceptability a\_v:** read by one fixed classifier on the user's next turn: builds on the answer gives a\_v = 1, corrects it gives a\_v = 0, no next turn gives no entry (silence is no vote). The 80% and 67% figures are my examples of partial acceptance. Test: the test suite's USER\_VOTE stand-in, with the classifier's agreement reported on a hand-labeled sample.
- **Credit:** a confirmed outcome credits only the pieces of evidence, illustrated as beads, lit at the gate for that question (Section 7.2). Test: ablation that credits every bead in the top balls.
- **Confirm step:** the Confirm step of sleep (Section 12.6) moves new ledger entries into A\_i(c) and D\_i(c). Every later step reads these counts.

### 5.2 The context flip

A bead's verdict depends on context. Zero, plus 3.14 and minus 3.14 sit according to that context line, and as the context changes, a wrong answer can become a right one. So the ledger stores the frame with each confirmation, and a bead keeps one reading per frame it was tested in, not one global sign:

```latex
\psi_i(c) = 2\arctan L_i(c), \qquad L_i(c) = \ln\frac{p_i(c)}{1 - p_i(c)}, \qquad c \in C_i \tag{34}
```

where C\_i is the set of frames bead i has been tested in. My worked example: picture, in 2D, a big ball with four big black dots. Once a dot's probability drops for the question the transient sphere asked, it moves back toward minus 2 on the −3.14 to +3.14 scale. Seen from the side, with context running across, the same bead sits near −2 for this question and can sit higher for another.

**The out-of-date bead.** A bead can be right once and out of date later. It is out of date when a newer bead fills the same slot; it stays bright in frames before that time and reads hollow in frames after it. A plain wrong bead has little input in every frame tested so far; it is still not wrong for good, because a frame not yet tested may read it otherwise (Section 5.3).

```latex
v_i = \min\{t_k : k \text{ is a newer bead on the same slot}\}, \qquad p_i(c) \ge \tfrac12 \text{ if } t(c) < v_i, \quad p_i(c) < \tfrac12 \text{ if } t(c) \ge v_i \tag{35}
```

This is the context flip with the time frame as the context. Test: knowledge-update items in LongMemEval and TimeQA, scoring past-time and current-time questions apart; ablation with no valid-until split. How a slot is matched is set on the practice slice.

### 5.3 Proven wrong in a frame: the flip, read per view

A bead proven wrong in a frame flips toward −π in that frame, and nothing is deleted (the solution I prefer). A wrong answer does not turn a record, illustrated as a ball, hollow on its own, and balls do fade: the weakest fifth of balls in a topic, illustrated as a sphere, drift toward cold storage, illustrated as the Oort cloud, on a half-life (Section 4.8). A lower verdict only lowers the ball on y; the ball shrinks only through its relative half-life (Section 4.8). Under the ledger form of Section 5.1, a rejection in frame c raises D\_i(c) until

```latex
p_i(c) < \tfrac{1}{2} \ \Rightarrow\ \psi_i(c) < 0, \qquad \text{ball } B \text{ is hollow in } c \iff \psi_B(c) < 0 \tag{36}
```

where ψ\_B(c) is the ball's rolled-up verdict (Section 7). The flip holds in the frame where the bead was proven wrong, not in every frame (Q16 in Section 14.3). A ball reads hollow for a question when its rolled-up verdict in that question's frame crosses zero, not by a separate switch (Q15 in Section 14.3). Hollow is never a property of the ball as a whole. Beads carry no mass (Section 2.2), so a hollow ball keeps its size; it shrinks only if it falls into the weakest fifth of its sphere (Section 4.8).

**Hollow is read per view.** There is no "completely wrong". The only thing that counts is what is being looked for: whether the answer is there, and how far a reading is from it. Heads at +π does not mean that heads was seen; it means heads is as far as it can be from tails. So bright and hollow belong to one view, a question and its frame, and never to a ball or a bead as a whole. Read from the tails view, a point is hollow; read from the heads view, the same point is closer to a dot. A bead that misses has less input in that frame; it may have more in another frame, or serve as a confidence input to its ball's own view. The funnel and the side view only show this to a reader; they add no state, and the bead stays one infinitesimal point with one value per frame. Nothing cancels, and the question decides which side is read (Section 3.6). The relative half-life, the Oort edge and the act line are unchanged.

### 5.4 Borrowing in a frame never tested

In a frame it has never been tested in, a bead borrows the nearest verdict at low certainty, and the ledger firms it up from there. Borrowing is the whole point. As a candidate:

```latex
c^{*} = \arg\max_{c' \in C_i} \cos(c, c'), \qquad L_i(c) = \beta \cdot \cos(c, c^{*}) \cdot L_i(c^{*}), \qquad 0 < \beta < 1 \quad \tag{37}
```

Here c\* is the tested frame nearest to the new frame c, and β is the borrowing shrink. Shrinking the log-odds pulls ψ toward zero, which is what "low certainty" means on the pi scale, without a second certainty number. How many frames a bead keeps before nearby ones are merged is a test question.

### 5.5 Ball membership by borrowing and the bead that breaks away

Beads share a ball because they can borrow behavior along context. A candidate test of that:

```latex
a_{iB} = \frac{1}{|C_{iB}|} \sum_{c \in C_{iB}} \mathbb{1}\!\left[\, \operatorname{sign} L_i(c) = \operatorname{sign} L_{B \setminus i}(c) \,\right] \quad \tag{38}
```

Here C\_iB is the set of frames where both bead i and the rest of ball B have been tested, L\_(B∖i)(c) is the ball's log-odds without bead i, and a\_iB is the share of those frames where bead i agrees with the rest. A bead whose a\_iB stays under a floor a\_min^B across at least n\_f frames moves to another ball or starts a new one. That is the link to birth of the bead and the breakaway sphere (Section 12.8). It keeps a tether back to the ball it left. Borrowing sits beside tethers and does not replace them: borrowing is implied by being in one ball and needs no ledger entry; tethers are earned links anywhere.

**Tie.** a\_iB is logged for every bead at the Confirm step, and it is the trigger for the bead that breaks away and for the birth of a new ball (Section 12.8). Test: the test suite logs a\_iB and runs breakaway on and off. Free parameters a\_min^B and n\_f are set on the practice slice.

### 5.6 Worked example: the White House ball

Take one ball, "who lives in the White House". It holds two beads: the role, "the president", and the name, the current president's name. Both are true, and both stay in the ball. Which one shines depends on the frame.

| Frame of the question | Bright bead | Hollow bead |
| --- | --- | --- |
| Name the person who lives in the White House | The current president's name | "The president" |
| What is the job of the person who lives there? | "The president" | The current president's name |
| Same name question, time dial set to 1941 | The name of the president in 1941 | Today's name |

The role might not be the correct answer from where the question is asked, and the bead that does not fit is not relevant to the question but still has to live inside the ball. A hollow reading belongs to that one frame. Nothing is deleted, and when the frame changes the same bead can turn bright again. Each viewpoint reads from one pole, so the two beads never give the answer at the same time. The third row shows the time dial at work: the frame z carries the time frame, so the same question set at 1941 lights a different bead.

## 6 How a question finds its balls

Three parts work together, and none of them moves a record, illustrated as a ball:

- **Tethers connect.** Tethers are the earned links that make the first connection from the question to what it touches, and there are two kinds. Tethers between pieces of evidence, records and topics (beads, balls and spheres) are earned through co-activation and form, strengthen and snap by the tether rules (Sections 8.2 and 8.5). Active tethers belong to one user and live only inside that user's coordinate tree, in the coordinate cache and the sphere cache, as the user's lookup base (Section 8.11). What crosses from one domain, illustrated as a galaxy, to another is a tether spark, fired only as needed (Section 8.6), and it travels along the tethers between balls that form by affinity (Sections 8.5 and 8.11).
- **The spotlight lifts.** A beam from the question's frame lifts the balls that fit it.
- **The transient sphere holds.** What was lifted is gathered into one transient sphere for the question.

Why this matters: every ball's relation to the center of the sphere stays as it is. Spheres are not lined up behind the anchor for each question, because then every question would move every ball and two questions at once would fight over the same sphere.

### 6.1 The anchor and the time dial

A question lands on an anchor sphere, the sphere its frame points to, and the sphere does not move for it. When the question has a date, an anchor sphere is selected and its center becomes that date; otherwise the question's nearest subject cluster becomes the anchor:

```latex
\text{anchor}(q) = \begin{cases} t_q & q \text{ has a date} \\ \arg\max_{k} \cos(c_q, \mu_k) & \text{otherwise} \end{cases} \tag{39}
```

Here t\_q is the question's date and μ\_k is the center of subject cluster k in the sphere (the clusters are fit once, never per question). With a date, the frame's time dial sits at t\_q, with a window before it and a window after it (Section 3.4), and the beam lights what sits near t\_q on both sides, inside the question's context. Without one, the beam starts at the nearest subject cluster and widens from there (Section 6.4).

### 6.2 The lift score

```latex
\mathrm{lift}(j \mid z_q) = \mathrm{fit}(j, z_q) \cdot M_j \cdot h(x_j), \qquad T_q(t) = \operatorname{top}_K \{\, j \notin D(t) : \mathrm{lift}(j \mid z_q) \,\} \tag{40}
```

Here fit(j, z\_q) is how well ball j fits the frame (Section 3.4), M\_j is its mass share, h(x\_j) is a weight from salience, K is how many balls the transient sphere holds, D(t) is the dormant set of Section 4.7, skipped unless a question calls a ball in, and T\_q is the set of balls lifted for question q. In this paper h = 1, so salience does not change the score: it orders where the search looks first (Section 6.4) but does not weigh in the answer, in keeping with "searches pull, votes weigh" (Section 10.4).

The lift score is not summed into an answer on the pi scale: the roll-up of Section 7 reads the answer, and two answer rules cannot both stand. The lift therefore chooses which balls enter the transient sphere, and the roll-up reads the answer (Q8 in Section 14.3).

**The spotlight.** Inside the first band, the spotlight is the lift score with the certainty and time weights that test V3 already uses:

```latex
\mathrm{spot}_j = \mathrm{fit}(j, z_q) \cdot M_j \cdot \mathrm{cert}(\kappa_j) \cdot \mathrm{rec}(\Delta t_j), \qquad \mathrm{cert}(\kappa) = 0.5 + 0.5\,\kappa, \qquad \mathrm{rec}(\Delta t_j) = \begin{cases} e^{-\lambda_t (t_q - t_j)} & t_j \le t_q \\ 0 & t_j > t_q \text{ (when dated)} \end{cases} \tag{41}
```

Here λ\_t is the spotlight's time weight, per day (Section 14.1). A ball dated after the question's time cannot light it. "Find, not search" is this rule: the question's frame lights the balls that fit it, and nothing is scanned in order. Test: V3.

### 6.3 One transient sphere per question

A question opens one transient sphere. The spotlight lifts every ball by its fit to the frame, and the balls that rise highest fill it; nothing in the base moves. Inside, each ball weighs in by its mass share and certainty (Section 7). The answer is read from that sphere, and the user's next response goes to the ledger. The transient sphere's size is a setting tied to cache, just like computing power. It vanishes when the cache needs room or the user decides. Its tether trail does not vanish; it goes to the ledger.

The transient sphere is not the session: there is one per question, and the session keeps the chain of them, so the next question starts from what was just gathered (Q19 in Section 14.3).

**Definition.** The transient sphere is T\_q⁺ = T\_q ∪ walk(q): the balls lifted for question q plus those the walk adds (Section 8). It lives for the question and is dropped afterwards, except for balls the Lego reconcile keeps (Section 12.2). Test: V5.

### 6.4 The first band

The search looks first near the center of mass and widens only on a miss. For most questions the first band should be enough; the system is built on an 80% cutoff, ideally 88%. How much a band of a given width covers depends on how many axes it spans. Under a normal spread:

| Coverage | One axis (x only) | Two axes (x and y) | Three axes |
| --- | --- | --- | --- |
| Inside 1σ | 68.3% | 39.3% | 19.9% |
| Radius for 80% | 1.28σ | 1.79σ | 2.15σ |
| Radius for 88% | 1.55σ | 2.06σ | 2.42σ |

For the two axes x and y of one frame, the radius that holds a share q of answers is

```latex
r_q = \sigma_a \sqrt{-2 \ln(1 - q)}, \qquad \sigma_a = \frac{\sigma}{\sqrt{2}}, \qquad r_{0.80} \approx 1.79\,\sigma_a, \qquad r_{0.88} \approx 2.06\,\sigma_a \tag{42}
```

where σ is the spread of Section 4.5, taken over both axes at once, σ\_a = σ/√2 is the spread along one axis, and q is the coverage target. The table above is in units of σ\_a. The one-axis numbers (68% at 1σ\_a, 80% at 1.28σ\_a) hold only if the band is measured on salience alone (Q18 in Section 14.3). The band is therefore stated as coverage: look first where 80% of answers live, ideally 88%, and widen one σ\_a per miss. The search stops after six widening steps; that number is a setting. The 80% here is a search coverage target and is not the same 80% as the act line.

### 6.5 Named, not yet defined

Landing gain (certainty updates at each landing), hop rules (80 and 50 cutoffs), few javelins (only a few search throws), fallback rule, fallback learning, no empty landings, redirect ("not me, look there"), tethers that expire, and token compression (fewer tokens once an answer is known; my rough example is 21 tokens down to 2).

**Where each name sits.**

- **Landing gain:** the change in |ψ| at each landing, Δψ\_h = |ψ\_h| − |ψ\_(h−1)|, logged per hop in test W6 of the test suite.
- **Hop rules:** the 80 cutoff is the act line (p = 0.80, ψ\* = 1.892), where the walk stops; the 50 cutoff is the lean line (p = 0.50, ψ = 0), below which a ball adds against the answer.
- **Few javelins:** the hop budget h\_max of Section 8.3 and the transient sphere size K of Section 6.2.
- **Fallback rule:** a walk that ends below the act line gives the contested answer of Section 8.4. **Fallback learning:** the confirmed outcome then strengthens the tethers used (Section 8.2).
- **No empty landings:** a hop to a ball with no piece of evidence, illustrated as a bead, lit at the gate adds nothing to L and is not counted as a landing.
- **Redirect:** "not me, look there" is a hop that follows the strongest tether of a ball that cannot answer (Section 8.2).
- **Tethers that expire:** the decay and snap rule of Section 8.2.
- **Token compression:** the test suite logs tokens per question; a repeated question whose ball already passes the act line is answered from that ball without a walk, and the log compares first and repeat tokens.

## 7 The probability roll-up: bead to ball to sphere

This section writes the roll-up as math. In words: beads give answers; a piece of evidence, illustrated as a bead, that stays dim under the baseline in the context being asked does not contribute; the beads that do contribute give the record, illustrated as a ball, a probability; and the sphere's center, which is the context itself, the frame or time frame being looked at, consolidates what the balls give and the answer comes out.

### 7.1 The bead in the frame

```latex
L_i(c) = \ln\frac{p_i(c)}{1 - p_i(c)}, \qquad \psi_i(c) = 2\arctan L_i(c), \qquad \kappa_i(c) = \frac{|\psi_i(c)|}{\pi} \tag{43}
```

Here c is the frame of the question (the context at a point in time; it is the frame z\_q of Section 3.1 read at time t, so p\_i(c) here is p\_i(z\_q, t) in step M1 and every (c) in Sections 5 and 7 means that frame), p\_i(c) is bead i's probability in that frame (from the ledger, or borrowed, Section 5.4), and κ\_i(c) is its certainty, how far ψ\_i(c) sits from zero (its y value is ψ\_i(c)).

### 7.2 The gate (the baseline)

```latex
g_i(c) = \begin{cases} 1 & \kappa_i(c) \ge \tau \\ 0 & \text{otherwise} \end{cases} \tag{44}
```

A bead that stays dim at the gate in this frame does not contribute to this answer. It stays stored and may be lit in another frame. The value of τ is set on the practice slice; the example uses τ = 0.3, which on the pi scale means p of at least 62.5% or at most 37.5%. A gate stated as "the 50% zone" would be ambiguous: as τ = 0.5 on certainty it means p of at least 73%, and as p = 50% it means κ = 0 and lights every bead. See Q10 in Section 14.3.

### 7.3 The ball

```latex
L_B(c) = \sum_{i \in B} \frac{\omega_i(c)}{\max_{i' \in B} \omega_{i'}(c)} \, L_i(c), \qquad \omega_i(c) = w_i \, g_i(c) \, d_i \, \kappa_i(c), \qquad \hat L_B(c) = L_B(c) + b_B(c), \qquad p_B = \frac{1}{1 + e^{-\hat L_B}}, \qquad \psi_B = 2\arctan \hat L_B, \qquad \kappa_B = \frac{|\psi_B|}{\pi} \tag{45}
```

Beads carry no mass (Section 2.2), so each active bead counts by its own certainty κ\_i and its fade weight w\_i (Section 4.8; w\_i = 1 for a bead that is not fading). A bead not active for the question has g\_i = 0 and adds nothing; if no bead is lit, L\_B = 0. Each weight ω\_i is divided by the largest weight among the ball's active beads, so the most certain bead counts in full and the others count in proportion. A lone bead therefore enters with weight 1: a single bead at 0.90 gives its ball 0.90, with no shrink. Caution lives in the ball's verdict and in the act line |ψ| ≥ 1.892, not in a discount on a bead. d\_i is the duplicate discount: 1 for a bead that repeats no bead already counted, and ρ^(n\_i) for a bead that near-duplicates n\_i of them, so the same evidence is not counted twice and a lone bead is never discounted; ρ starts at 0.8 and is compared against 0.6 and 1.0. The offset b\_B (Section 3.3) starts at 0 and moves only with confirmed outcomes (Section 3.3), so it is not a caution prior. The sign of ψ\_B gives bright (for) or hollow (against); κ\_B gives how sure.

### 7.4 The sphere, whose center is the frame

```latex
L_S(c) = \sum_{B \in T_q^{+}} \frac{\Omega_B(c)}{\max_{B' \in T_q^{+}} \Omega_{B'}(c)} \, \hat L_B(c), \qquad \Omega_B(c) = g_B(c) \, d_B \, \frac{M_B}{\bar M_S} \, \kappa_B(c), \qquad p_S = \frac{1}{1 + e^{-L_S}}, \qquad \psi_S = 2\arctan L_S \tag{46}
```

Here κ\_S = |ψ\_S|/π is the topic's certainty, used in Eqs. 53 and 55; T\_q⁺ = T\_q ∪ walk(q) is the transient sphere (Section 6.3): the balls lifted (Section 6.2) plus those the walk adds, L̂\_B is the ball verdict with its offset (Eq. 45), M\_B is the ball's mass share in the topic, illustrated as a sphere, M̄\_S the mean share of the lifted balls, g\_B the same gate applied to κ\_B, and d\_B the duplicate discount at this level (1 for a ball that repeats no ball already counted). As at the ball level, each weight is divided by the largest, so a lone ball hands up its own verdict and the strongest ball counts in full.

### 7.5 The act line

```latex
\text{act} \iff |\psi_S(c)| \ge \psi^{*} = 1.892 \quad (p_S \ge 0.80 \ \text{or}\ p_S \le 0.20) \tag{47}
```

The answer's side is the sign of ψ\_S read from the pole the question takes (Section 3.6).

### 7.6 Why certainty grows with more balls

Independent evidence that agrees adds up in log-odds, so agreeing balls that clear the gate are expected to raise |L\_S|, a claim the test below checks. A ledger confirmation in frame c raises that bead's p\_i(c) and the change flows up through the same two sums.

In symbols, k agreeing balls of equal L and equal weight give kL, so |ψ\_S| rises toward π with k and never reaches it. Test: the test suite plots |L\_S| against the count of agreeing balls on the practice slice and checks that it rises.

### 7.7 Where the roll-up meets the rules

- **Certainty is counted twice.** κ\_i is computed from the same p\_i as L\_i, so the weight κ\_i L\_i is a curved function of one number, not two pieces of evidence. It acts as a soft gate that quiets weak beads. See Q4 in Section 14.3.
- **A strong ball alone hands up its own probability**. A cautious roll-up, one that scales a lone bead's log-odds by its certainty and the duplicate discount ρ = 0.8, would hand a lone bead at 0.90 up to its ball as 0.78. I decided against that caution: the ball cannot be cautious, because it is the one making the decision. A lone bead or ball enters with weight 1 (Section 7.3). See Q5 in Section 14.3.
- **Salience is not in the sums.** Balls do not weigh in "by salience and certainty"; the roll-up uses mass share and certainty. Salience orders the search only (Section 6.4), and does not weigh in the answer, so popularity does not sway truth. See Q7 in Section 14.3.
- **For and against are summed.** A hollow ball's negative L\_B lowers L\_S. That reads as cancelling, which the principles rule out. Nothing cancels in storage; the reading at question time is a net, taken from one pole. See Q6 in Section 14.3.
- **A single ρ is not a duplicate discount.** One number times the whole sum would shrink every bead alike, a lone bead included. ρ falls only on beads that repeat a bead already counted: d\_i = ρ to the power n\_i, where n\_i counts the counted beads that bead i near-duplicates (cosine at or above DUP\_COS = 0.92), so a lone bead has d\_i = 1. Weighting near-duplicates by their summed similarity instead is a test question. See Q9 in Section 14.3.

## 8 The tether walk, started by the ball

The walk starts at the record, illustrated as a ball, not the topic, illustrated as a sphere, because the ball knows, before it hands anything over, that it needs more information. A ball whose verdict in the frame is under the act line walks its tethers for more pieces of evidence, illustrated as beads, before it hands its verdict up.

### 8.1 When the walk starts

```latex
\text{walk}(B, c) \ \text{starts} \iff |\psi_B(c)| < \psi^{\ast} = 1.892 \tag{48}
```

Here ψ\_B(c) is the ball's rolled-up verdict in frame c (Section 7.3) and ψ\* is the act line (Section 7.5), so a ball walks until it alone could act (this agrees with Section 3.3 and with the numbers of Section 9).

### 8.2 Each hop

```latex
\Pr(k \mid j) = \frac{T_{jk}(t)\, \mathrm{fit}(k, z_q)}{\sum_{k'} T_{jk'}(t)\, \mathrm{fit}(k', z_q)}, \qquad T_{jk}(t) = T^{0}_{jk}\, e^{-(t - t^{0}_{jk})/\ell_T} \tag{49}
```

Here j is where the walk stands, k a ball tethered to it, T\_jk(t) the tether's strength now, T⁰\_jk its strength when last renewed at time t⁰\_jk, ℓ\_T the tether's life in days (renewed on use; a tether below a floor snaps), and fit(k, z\_q) how well k fits the frame (Section 3.4). The tether life is named ℓ\_T, apart from the gate threshold τ of Section 7.2, so the two do not clash.

**Tether learning.** A confirmed answer strengthens the tethers it used, and a tether left unused fades and snaps:

```latex
T^{0}_{jk} \leftarrow \min\Big(1,\ \max\big(0,\ T_{jk}(t) + \eta_T\, s_v\big)\Big), \quad t^{0}_{jk} \leftarrow t \ \ \text{on a vote that used } j \to k, \qquad \text{snap if } T_{jk}(t) < T_{\min} \tag{50}
```

s\_v is the vote score of Section 5.1, so a rejection weakens the tether, and the strength stays between 0 and 1. This rule is what the paper calls "tethers that expire" and "fallback learning". Test: an arm with this form against a fixed tether strength of 0.5 per hop in the test suite. Free parameters ℓ\_T, η\_T and T\_min are set on the practice slice.

### 8.3 When the walk stops

```latex
\text{stop} \iff |\psi_B(c)| \ge \psi^{\ast} \ \ \text{or} \ \ h = h_{\max} \tag{51}
```

Here h counts hops taken and h\_max is the hop limit, two hops per walk (Section 3.3). After each hop, beads found that are lit at the gate join the ball's sum for this question, and ψ\_B is recomputed. When the walk ends the ball hands up whatever it has. With sparks in parallel (Section 8.6), each lifted ball's walk stops on its own rule, and all walks of one question together read only the balls lit in the current round (Section 8.12). Two further rules apply. If the ball is still under the gate, the sphere's gate gives it zero weight, and the sphere shows it as "below the gate" in the answer rather than hiding it (Q11 in Section 14.3). And beads found on a walk count for this question only; they join the ball for good only through the ledger (Q24 in Section 14.3).

### 8.4 When the sphere stays under the act line

When |ψ\_S| stays under ψ\* = 1.892, the sphere does not walk on its own, because the first move belongs to the ball; it asks the lifted ball with the lowest certainty to walk again, and if that does not lift |ψ\_S| to 1.892 within the budget, the answer is given as "not sure yet" with its ψ\_S. See Q12 in Section 14.3.

**The contested question.** If the walk ends below the act line and both sides carry weight, with the summed L for and the summed |L| against each at least L\_c, the answer gives both poles and their weights; nothing cancels. Test: the test suite counts such items and reports accuracy on them. L\_c is set on the practice slice.

### 8.5 Balls that answer together

When many balls can answer and two keep feeding the same answers, they stay together for a while; that can lead to one eclipsing the other, or to the two merging. The affinity between balls i and j, after each answer:

```latex
A_{ij} \leftarrow \lambda A_{ij} + \eta\, \hat\zeta_i\, \hat\zeta_j, \qquad \hat\zeta_i = \frac{\zeta_i}{\max_k \zeta_k} \tag{52}
```

Here ζ\_i is ball i's share of the answer just given and ζ̂\_i that share divided by the largest share in the same answer, so the ball that leads an answer scores 1; λ (about 0.9) is how much of the old affinity is kept, and η is the step, by default 1 − λ, which keeps A\_ij between 0 and 1. Two balls bind into a pair (a binary) when A\_ij stays above 0.5 for three answers in a row, and a pair counts as one vote in the roll-up. A pair splits when A\_ij stays below 0.25 for three answers in a row. A pair whose meanings are more than 0.9 alike may merge into one ball. A ball sitting right behind another, within a few degrees, is eclipsed; the eclipse flip (sometimes showing the eclipsed ball to learn from what the person keeps) is an idea of mine and is never used in a test.

### 8.6 The spark walk and the anchor reconcile

My picture is electricity passing as sparks between a couple of conducting materials. In the model, the sparks are the walks of every lifted ball still under the act line, started together, each reporting back to one place: the anchor sphere A, the sphere that holds the question's frame. Only the anchor adds. It pools the returns with the same log pooling as Section 7.4, one level up:

```latex
L^{\mathrm{rec}}_A = L_A + \sum_{k=1}^{m} d_k \, f_k \, \frac{M_{S_k}}{\bar M} \, \kappa_{S_k} \, L_{S_k}, \qquad \psi^{\mathrm{rec}}_A = 2 \arctan L^{\mathrm{rec}}_A, \qquad M_{S_k} = \sum_{j \in S_k \cap T_q^{+}} M_j \tag{53}
```

Here f\_k is the fit of sphere S\_k to the frame, d\_k the duplicate discount (1 unless S\_k repeats a sphere already counted; the anchor's own term is never discounted), M̄ the mean of M\_{S\_k} over the spheres reached, and M\_{S\_k} counts only the balls of S\_k lit for this question, those in the transient sphere T\_q⁺ (a sphere's full mass is always 1), and the act line applies to ψ\_A^rec. The reconcile adds no new free parameter, and it sits in the loop after the walk and before the verdict. Test: an arm "anchor reconcile" against "flat union of reached balls" on test W21 of the test suite and on multi-hop items. The sparks run in parallel. Every tether fires at once and nothing waits; whatever lands in time counts, and a slow or empty path adds nothing. One question's sparks reach only the balls lit in the current round (Section 8.12). The sum above is the same whatever order the sparks land in. The process is called the spark walk, and one tether firing is a spark. One more design choice: the anchor only answers and reconciles. It does not change tethers during a question; tethers change only at the sleep step, through η\_T (Section 8.2).

**The tether walk as a Markov chain.** A walk at ball i moves to ball j with probability proportional to tether strength, over the tethers at or above the firing floor a\_min (A\_MIN in the test code; a separate setting from the snap floor T\_min of Section 8.2 and the bead agreement floor a\_min^B of Section 2.4):

```latex
P_{ij} = \frac{T_{ij}\,\mathbf{1}[T_{ij} \ge a_{\min}]}{\sum_{k:\,T_{ik} \ge a_{\min}} T_{ik}}, \qquad \sum_j P_{ij} = 1, \qquad \xi_{n+1} = \xi_n P \tag{54}
```

A tether below the floor gets no share, so each row sums to one: P is row-stochastic, and the walk is a Markov chain, and ξ\_n gives where a walk is likely to be after n hops. Step M5 of the master equation is this chain with each T\_ij weighted by fit(j, z\_q) and renormalized. The walk never runs to its long-run steady state: it is cut at two hops per walk, and one question's parallel sparks reach only the balls lit in the current round (Section 8.12).

### 8.7 The baton pass

When follow-up questions move, the anchor hands off. A sphere answers a question when its term gives the largest share of |L\_A^rec|, with the anchor's own term as k = 0. The anchor gives up the baton only when another sphere answers at least 4 of the last 5 questions, the 80/20 principle again:

```latex
\mathrm{ans}(q) = \arg\max_{k} \Big| f_k\, \frac{M_{S_k}}{\bar M}\, \kappa_{S_k}\, L_{S_k} \Big|, \qquad \text{pass to } S' \iff \#\{ q \in Q_{\text{last } 5} : \mathrm{ans}(q) = S' \} \ge 4 \tag{55}
```

S′ then becomes the anchor. Test: LoCoMo and LongMemEval conversations with a topic shift; accuracy after the shift with passing on and off, and a count of false passes. The old anchor stays tethered, and its tether fades by the normal tether rule (Section 8.2).

The same rule holds one level up. A domain, illustrated as a galaxy, is a group of spheres, and the anchor galaxy passes the spotlight only when another galaxy answers at least 4 of the last 5 questions (Section 8.9).

### 8.8 Origin as context

Background: RNNs read one token at a time, in order. They keep a small running memory, so early context fades over a long text, and nothing runs in parallel because each step waits on the one before. Attention replaced that: every token looks at every other token at once and weighs which ones matter. Because it has no line, attention loses word order and has to add position information back in.

In ILM: the tether sparks. Each spark spools onto a line and stays in orderly sequence, then gets rearranged based on context. The advantage is that the system knows where each spark came from. Origin itself carries the context.

Example: "bank" and "deposit" coming from the financial galaxy can never be the bank of a river. The meaning is settled before any weighing. Plain attention has to work that out from the surrounding words.


Expected benefit, not measured on its own: token savings, because the model weighs only inside the domain, illustrated as a galaxy, a spark came from, instead of working out which meaning a word has from all the text around it.

Edge case: a spark that sits between galaxies (for example, a mortgage on a riverfront property) still needs some cross-weighing; rule (2) below says how.

**Supporting notes.** The attention paper is Vaswani et al., "Attention Is All You Need" (2017).

- Attention settles which bank it is only after weighing every word. The galaxy settles it up front.
- Every token looks at every other token, so doubling the text means four times the work. That is why every model has a context window. Weighing only inside a galaxy is where the design expects a token saving to come from.
- Attention adds positional encoding to recover word order. The tether line keeps order and origin built in.
- Attention mostly moves information between tokens; much of a model's stored factual knowledge has been traced to its MLP (feed-forward) blocks (Geva et al., 2021; Meng et al., 2022).
- Nobody hand-writes attention's weights; the model learns them in training.

**Two rules this section rests on.** (1) How a spark gets its galaxy: a spark carries the galaxy of the ball it leaves, and a ball's galaxy is learned from practice answers, not hand-tagged (the placement rule of Section 2.4, one level up). (2) How a spark that crosses galaxies is weighed: origin does not settle it; it joins the sphere's ranking with the balls of both galaxies, and its meaning comes from the walk's own verdict, as for any ball.

**Status.** The token saving is now measured on public benchmarks, with graded answers, against a long-context reader: on LoCoMo and LongMemEval\_S Telesight tied the long-context reader while handing the reader far fewer tokens (Part 1, Table 1). What is not measured on its own is how much of that saving comes from origin, settling a word's meaning by its galaxy, rather than from the rest of the model. The reader still applies attention over what it is handed; the saving is in how much it is handed: only the balls lit in each round (Section 8.12).

### 8.9 Building on attention

"Attention Is All You Need" (Vaswani et al., 2017) set the stage. It turned meaning into a space that words move through, where every token can weigh every other. ILM does not replace attention. It builds on top of it with two new dimensions: space, which is where a thing came from (its galaxy, sphere and ball), and time, which is when it happened and how it has drifted since. The reader that writes the answer still uses attention. ILM decides what that reader is handed.

**The context layer.** Space and time together form the context layer through which everything is looked at, and that layer determines the answer. A question is placed at its point in time and its viewpoint (the context frame z, Section 3.4) before any weighing starts.

**Worked example: the Battle of Midway, June 1942.** Take the question "As of 8 June 1942, which United States aircraft carrier had been lost at Midway?" Time comes first: the anchor is set at 8 June 1942, so nothing recorded after that date can enter the answer. Space comes next: the viewpoint is American and the subject is military, so the walk opens in the United States galaxy and the military galaxy together, and within them goes straight to the ball for the Pacific Fleet's carriers. From that ball the tether sparks fire in parallel (Section 8.6) to the balls that hold the battle's record: the three American carriers engaged, Yorktown, Enterprise and Hornet; Yorktown disabled by dive bombers and torpedo planes from the Japanese carrier Hiryu on 4 June; Yorktown hit again by the submarine I-168 during salvage on 6 June; and Yorktown sinking on the morning of 7 June. The reader weighs only what those sparks return and answers: USS Yorktown (CV-5). Moving the anchor shows the time dimension at work: asked as of 5 June 1942, the same walk finds no carrier yet lost, only Yorktown disabled and under salvage. Moving the viewpoint shows the space dimension. A single question asked from the Japanese side does not move the conversation: its sparks reach into the Japanese galaxy for that one answer while the anchor stays in the United States galaxy. Only a run of such questions hands the anchor over, as the next two paragraphs show. Sources for the record: Naval History and Heritage Command, USS Yorktown (CV-5) ship history and Yorktown action report; Battle of Midway: 3 to 6 June 1942 Combat Narrative.

**The galaxy-level baton pass.** A galaxy is a wider sphere: a group of spheres that share one viewpoint and one body of knowledge, such as one country's history. The baton pass of Section 8.7 therefore applies one level up without change. A conversation holds one anchor galaxy at a time. A galaxy answers a question when its spheres give the largest share of the reconciled evidence for that question. The anchor galaxy gives up the spotlight only when another galaxy answers at least 4 of the last 5 questions, the 80/20 principle again. One stray question from another viewpoint is answered through sparks into that galaxy and leaves the anchor where it is, so the context stays steady; a sustained run of questions from the other viewpoint moves it. The galaxy therefore follows the conversation's viewpoint through the baton pass, not question by question.

**Galaxy lead at 80%.** A galaxy takes the lead once it answers 80% of the questions, the same 80/20 principle used elsewhere. Over the five-question window of the baton pass, 80% is 4 of the last 5, so the galaxy rule above and the sphere-level baton pass of Section 8.7 are one test applied at two levels. Lead spheres sit below both: they are the spheres inside a galaxy whose sparks are carried forward by their share of recent answers (Section 8.12), and they do not move the galaxy lead on their own.

**Worked example: a viewpoint shift at Pearl Harbor.** A conversation about the Pacific War opens in the United States galaxy. It reaches the attack on Pearl Harbor on 7 December 1941. A Japanese carrier task force had closed undetected to a point slightly more than 200 miles north of Oahu; the attack ended shortly before 10:00 a.m., less than two hours after it began; and 2,403 people, military and civilian, were killed. Questions on that record stay in the United States galaxy and the military galaxy. Then the questions turn to Japan's side: why Japan's government chose war, and how it read the steps the United States took in 1941. The record for those answers sits in the Japan galaxy. After Japan's occupation of southern Indochina in July 1941, the United States froze Japanese assets and imposed an embargo on trade, and Japan's government, leading a country poor in natural resources, viewed these steps, above all the embargo on oil, as a threat to the nation's survival. The first such question is answered through sparks into the Japan galaxy while the anchor stays put. Once the Japan galaxy has answered 4 of the last 5 questions, it takes the anchor, and later questions open there, in its own spheres and from its own viewpoint, until the questions move again. Sources for the record: Naval History and Heritage Command, The Pearl Harbor Attack, 7 December 1941: Overview; Wallin, Pearl Harbor: Why, How, Fleet Salvage and Final Appraisal (Naval History Division, 1968).

**What this is expected to buy.** First, an estimated reduction in token usage and in overall cost. The system does not come to a question empty-handed and leave the reader to sort through raw text. It comes with a context layer already in place: space and time have settled where and when to look before any weighing starts, and each round reads only the balls a sphere lights for the question (Section 8.12). That settled context says more than any amount of extra text, so the reader is handed far less text than a long-context reader for the same question. The cost tables (tokens per question, balls lit and bead reads per round, and accuracy per 1,000 reader input tokens) are its test, and the next paragraph gives what they show so far. Second, answers shaped by better context, because the answer is read from the right place and time rather than from whatever text happens to sit nearest.

**Measured in part.** The saving is measured in part: on LoCoMo at a 1,000-token budget Telesight handed the reader 962 tokens against 37,240 for a long-context reader at a tied score, 97% fewer, and on LongMemEval\_S at a 2,000-token budget it tied a long-context reader with 1,865 tokens against 109,247, 98% fewer (Part 1, Table 1). Both are single runs.

**The principle.** Continuation over perfection. The paper states this as the principle its design follows. The tests of Section 13 are its proof or its disproof.

### 8.10 How the network associates in more dimensions

ILM leaves the neural network as it is and changes what the network associates with. A language model today links two things when they appear together in text: "bank" sits near "river" in one passage and near "deposit" in another, and the network must work out from the surrounding words which link applies. With ILM the same network also links things by their space-and-time address. Yorktown links to Midway not only because the two names appear in the same sentences, but because both sit at June 1942 in the United States and military galaxies. The address arrives with every spark, so the association is made in the right place and time before the reader weighs a single word.

The claim is narrow: the same network, with better associations, because every link carries an address. Nothing in the network's weights or its attention is altered; ILM supplies the context those associations are formed in. The tests of Section 13 measure whether the addressed links give better answers for fewer tokens. This idea is the context layer of Section 8.9.

**Context before content.** As Part 1, Section 2 sets out, ILM fixes the context first and only then picks what to read. Two limits apply. First, picking is not new. Retrieval systems such as retrieval-augmented generation (RAG) and HippoRAG 2 (Gutiérrez et al., 2025) already select passages instead of reading everything, by similarity to the question (RAG) or by a graph walk seeded from it (HippoRAG 2); ILM's difference is that it picks by address (where, when and from whose viewpoint) rather than by resemblance alone. Second, the address has a price. Placing each ball in its sphere and galaxy, and setting up its tethers, is work done at build time, and that cost has to be counted beside any saving at question time. Part 1, Table 1 measures the saving at question time; the test suite reports build tokens, build seconds and build memory beside the tokens and time per question.

### 8.11 Multi-galaxy view

**Two caches, in one line each.** The coordinate cache keeps, per user, pointers to the galaxies that answered the top 80% of that user's questions, so the first step of an answer is a lookup, not a search; the sphere cache keeps pointers to the balls that answered recently inside each sphere. Both hold pointers only, not memory. Each machine's coordinate cache keeps its own pointers, so two machines that hold records under the same names can still differ in what lies near their center.

Attention runs several heads side by side, each looking at the input in its own way. ILM borrows that idea but divides the work by viewpoint rather than by learned pattern. When a question spans more than one galaxy, for example a question about the Pacific War on which both the United States galaxy and the Japan galaxy hold a view, each galaxy fires its tether sparks in parallel into the same context frame, the same point in time. Each galaxy returns its own verdict on the pi scale.

**The judge sits outside and weighs; it does not compare.** No galaxy grades its own answer, and galaxies are not vetted against each other. Each galaxy gives the most probable answer to the part of the context that is asked of it, and the answer from one galaxy has nothing to do with the answer from another. The question's context gives each galaxy its weight. A galaxy that is asked very little only needs to give that little. The knowledge space, illustrated as the universe, one level above the galaxies, combines the galaxies' answers by those context weights and does not pick a winner between them. This extends the pattern of the paper from bead, ball, sphere and galaxy to a fifth level above them, and it follows the principle of relative certainty: only an observer outside the galaxies can weigh them fairly. An answer is acted on only past the line |ψ| ≥ 1.892 (80%).

**Worked example: weighting four galaxies at Pearl Harbor** (percentages illustrative). Take the question "What did the United States lose at Pearl Harbor?" It draws on the four galaxies of the Pearl Harbor example: World War II, the United States, the military and Japan. Pearl Harbor itself is a ball in a sphere of the United States galaxy, because the attack happened on United States soil, the galaxy that holds the record in Section 8.9; Japan's side of the attack, why its government chose war, sits in the Japan galaxy. The user's active tethers (the links of that user's coordinate tree, the per-user map of usual galaxies, spheres and balls set out below) lead down the tree to the Pearl Harbor ball. From that ball, a tether spark crosses to the Japan galaxy, because Japan carried out the attack. That spark is why the Japan galaxy is in play at all, and why its weight is small. The question's context leans heavily on the United States galaxy, so it carries most of the weight; the military and World War II galaxies carry most of the rest. The Japan galaxy carries about 5%: it is asked very little, so it gives only that little, and its answer is not weighed against that of the United States galaxy. The four galaxies remain the starting set, as in the default ceiling below.

**Prior art for weighting by the input.** Weighting experts by the input is established: the sparsely gated mixture-of-experts layer (Shazeer et al., 2017, arXiv 1701.06538) uses a trainable gating network to choose a sparse combination of experts for each example. The universe judge is close to that idea. It differs in that its experts are galaxies of evidence, each a viewpoint answering only its own part of the question, and the weights come from the question's context rather than from a trained gate (how the context sets them is still open, below).

**Four galaxies by default.** By default, no more than four galaxies are looked at for a question at any one time. Four is the starting number, not a universal cap: each use case tunes its own ceiling, and the model can tune itself to it. A team doing heavy coding work might set eleven or twelve, because one task can touch a language, its libraries, the codebase, the build system, security and more at once; a narrow domain that wants to home in might set fewer than four. Whatever the setting, each deployment has a ceiling, so a hard question never widens without end, because the more the system checks, the harder it becomes to handle. The limit applies to galaxies only; spheres, balls and lead spheres have no fixed count. The default of four comes from my 80/20 thinking; it is a design choice, not something the 80/20 rule derives, and the tests are what confirm or reject it. The ceiling is the starting set for every question, not a wall. In later rounds, new galaxies can come in to replace ones that dropped out (Section 8.12), so a conversation may use far more galaxies in total, but never more than the ceiling at once. The military is a galaxy of its own in these examples, as in Section 8.9; a narrower question can be read from fewer galaxies, and the full four are used when the question spans both sides. Likewise, a question in IT security might draw on a language galaxy, a security galaxy and the user's own context galaxy. The ceiling is what bounds the cost of the hardest questions in each setting. World War II counts as one of the four galaxies; the time it spans is read through the context frame z, which carries the time frame (Section 3.4), as for any other galaxy.

**Hypothesis: four is enough by default (untested).** Four is the default and the base number for testing. The hypothesis is that, at the default, at least 80% of questions can be answered with four galaxies or fewer; I hope the share is far higher, perhaps 99%, but that figure is a hope, not a result. The test is a ceiling sweep: the same questions run with limits of 2, 3, 4, 6, 8 and 12 galaxies, measuring accuracy and the share of questions whose final answer used four galaxies or fewer. The hypothesis holds if the limit of four matches six, eight and twelve on at least 80% of questions. The sweep also shows which kinds of question, such as coding, need a higher setting.

**Coordinate cache and sphere cache.**

Most people come back to the same subjects. A question should therefore start where that user's answers usually come from, instead of finding its galaxies from scratch each time. ILM does this with two caches, one for galaxies and one for balls. Both are part of the design from the first question onward, and both act before anything is read.

The coordinate cache is the very first step of every answer. For each user, the model counts which galaxies answered that user's questions over time. Following the 80/20 principle used across this paper, the coordinates of the galaxies that answered the top 80% of the user's questions are saved to the coordinate cache automatically. There is no set number: a user who asks 2,000 questions on many subjects might need five galaxies or a hundred to cover 80% of them, and the cache holds however many that takes. The first round of each new question starts aimed at the cached galaxies, using no more of them at once than the galaxy ceiling allows.

The sphere cache works one level down, inside each sphere. Each sphere keeps pointers to its balls that have been answering recently, and this is how a sphere knows which balls to poke on its first check (Section 8.12). It differs from lead spheres: lead spheres track which spheres answer, across spheres, while the sphere cache tracks which balls answer, inside one sphere.

There are two cache levels and no more: the coordinate cache picks the galaxies, and the sphere cache picks the balls. There is no ball cache or bead cache, by design. A ball checks its own beads for relevance, which is cheap and local, and bead brightness changes as evidence arrives, so a cache at that level would save almost nothing and could freeze a brightness that should update. Each ball reads its beads fresh every time.

**Coordinate tree.** The two caches are one structure, read as a tree. At the root is the user. Under the user sit the galaxies that usually answer for that user, each carrying how many of its spheres usually answer. Under each galaxy sit those spheres, and under each sphere sit the balls that its sphere cache says usually answer. The coordinate cache is the galaxy level of the tree and the sphere cache is its sphere level. The links of the tree are that user's active tethers: user to galaxy, galaxy to sphere, and sphere to ball. Active tethers exist only inside the tree, in the coordinate cache and the sphere cache, and together they are the user's active lookup base. They settle in: each use strengthens them, by the same strengthen-with-use rule the paper already gives tethers, and tethers that go unused fade on the relative half-life like everything else in the model, so the tree follows the user as their work changes. Active tethers never run between galaxies. What crosses galaxies is the tether spark: when a ball needs to look outside, it sends tether sparks, and only sparks go outside and across galaxies, and only as needed (Section 8.6). In principle any path could answer; in practice the active tethers are where answers usually come from. Like both caches, the tree holds pointers only, never content.

Neither cache is a memory cache. Neither stores answers, content or model state, so neither is a response cache or a key-value cache. Each is only a switch: it holds pointers to coordinates, and every answer is still read fresh from the balls. The idea is close to what established systems call a warm start or a per-user prior; what ILM adds is that the prior is a set of space-and-time coordinates.

Example. A developer who keeps asking about one programming language, about security and about their own codebase finds those three galaxies in their coordinate cache, and inside each one the sphere cache points to the balls that have recently answered such questions. Their next question opens there at once. A new user with no history has no cache yet, and starts from the default ceiling of four and the usual first check.

The claim. Context, the time frame, the coordinate cache and the sphere cache together send about 80% of questions straight to the right galaxies and balls, so that those questions are answered in the first round, with no extra rounds. The caches do not answer; they point, and the balls they point to answer. The claim holds once a user has history.

**How the two caches are gated.** The coordinate cache is a lookup gated by context. When a question's context matches the cached galaxies, for example a user who usually asks about IT or finance asks such a question now, the model goes straight deep into those galaxies instead of starting from the base. When the question falls outside them, for example the same user suddenly asks about astronomy, the cache is skipped and nothing is pulled from it; the question starts from the default ceiling and the usual first check. So "each new question starts aimed at the cached galaxies" applies to questions whose context matches the cache. The 80% first-round claim is untested (Section 14.1). The sphere cache follows the same 80/20 principle, and galaxies and balls that stop answering fade from both caches on the relative half-life (Section 4.8), so the caches follow the user as their interests change.

**Prior art for the coordinate tree.** Retrieval over a tree or a graph is established. RAPTOR (Sarthi et al., 2024, arXiv 2401.18059) builds a tree of recursive summaries from the bottom up and retrieves across its levels. GraphRAG (Edge et al., 2024, arXiv 2404.16130) builds an entity graph from the source text and summarizes communities of related entities. The coordinate tree differs in two ways: it is built for each user from which branches answered that user's questions, and it holds pointers to coordinates, not summaries or content. A graph layer over the coordinate tree is named in Section 14.4 but is not part of this design.

**Two kinds of movement, kept apart.** Active tethers are seen only inside a user's coordinate tree and never leave it. Tether sparks are what crosses galaxies, and only when the question needs it. Tether sparks travel along the ball-to-ball tethers that form by affinity (A\_ij ← λA\_ij + η ζ̂\_i ζ̂\_j, Eq. 52); there is no separate path.

**Working rules and test questions.** (a) Several galaxies run together only when the question spans viewpoints; otherwise the anchor galaxy answers alone. (b) Test question: what happens when two heavily weighted galaxies give opposite answers on the same point. Working rule: the answer says plainly that the two views disagree, as with the coin toss in Section 2.5, rather than drop either view, and the next round runs in parallel, as with a near tie (Section 8.12). (c) Each galaxy lights only its own relevant balls (Section 8.12), so there is no shared ceiling to split; the cost of a spanning question is counted as the balls lit across all galaxies. (d) A cross-galaxy answer counts toward the galaxy baton pass only for the galaxy with the largest context weight, and only when the combined answer clears the act line. (e) Test question: how the context sets each galaxy's weight. Working rule: the weights are read from how much of the question falls in each galaxy's viewpoint and are reported as shares that sum to 1; for the verdict each weight is divided by the largest, as at every other level (Section 7.3), so L\* = Σ (w\_g(q) / max\_g′ w\_g′(q)) L\_g and Ψ = 2·arctan L\* on the same pi scale (step M8, Eq. 59). Two galaxies that agree then add certainty, as two agreeing balls do (Section 7.6), and Japan's share in the Pearl Harbor example stays small.

**How it fits.** The anchor galaxy stays the sole reconciler for every question inside one viewpoint; the universe-level judge is the exception, used only for questions that span galaxies, and it does not move the anchor by itself (the baton pass of Sections 8.7 and 8.9 still governs). The galaxy ceiling of each deployment bounds the cost of a spanning question. The test suite compares a single anchor with the multi-galaxy view on questions that span viewpoints.

![Figure A. The path of one question](../figures/figure-A-question-path-v1.1.png){width=72%}

Figure A. Job: show one question's full path, from the user to a verdict. (a) The question "Where is my code? What was the last update?" passes the coordinate cache's context gate, opens the programming galaxy, follows the user's active tethers to the Python sphere (the sphere cache), and reaches the ball that holds the code's last update. Other galaxies are not opened. (b) With z fixed at the question's frame, the ball reads its beads fresh: beads inside the gate band |ψ| < 0.942 stay dim (their lean is too weak to count); the rest roll up to the ball's verdict on the pi scale, which clears the act line |ψ| = 1.892 and never reaches ±π.

![Figure B. Levels and links](../figures/figure-B-levels-and-links-v1.1.png){width=72%}

Figure B. Job: show the four levels and the three kinds of link. (a) Beads are points inside balls; balls sit in spheres; spheres sit in galaxies. Active tethers (thick) are the user's lookup path and exist only inside the coordinate tree. Affinity tethers (thin) join balls that answer together. A tether spark (dashed) is the only thing that crosses galaxies, and it rides the affinity tethers: here it leaves the Pearl Harbor ball in the United States galaxy for the Japan galaxy. (b) to (d), 2D with z fixed: the spark crossing, which is why the Japan galaxy carries any weight at all; an active tether settling in as the user keeps using it, and fading on the relative half-life when unused; and a ball in the weakest fifth drifting out to cold storage, illustrated as the Oort cloud.

![Figure D. The universe judge](../figures/figure-D-universe-judge.png){width=72%}

Figure D. Job: show how answers from several galaxies are combined. (a) For "What did the United States lose at Pearl Harbor?", the question lights four galaxies, its default ceiling. (b) The question's context gives each galaxy a weight (illustrative: United States 60%, military 20%, World War II 15%, Japan 5%); each galaxy answers only its share, and the judge weighs the answers, L\* = Σ (w\_g / max w)·L\_g and Ψ = 2·arctan L\*, without comparing them. (c) A near tie: the answer goes out at once and says it is a near tie, and the next round runs in parallel inside the same galaxy ceiling.

### 8.12 Rounds: the cap is relative to the question

Reading everything is what ILM sets out to avoid, yet no fixed number of balls fits every question. A simple question should settle at once; a question that needs a deeper answer should be allowed to look further, in steps the system can account for. This section therefore bounds each question with narrowing rounds rather than a fixed number of balls or bead reads.

**Narrowing rounds.** A sphere does not fire every ball it holds. On its first check, each sphere uses its own context to choose which balls to poke, and no number limits that choice: it pokes the balls that bear on the question and leaves the rest. The only control is tuning on the sphere's side, which can turn that selection down. Round one sends the question's sparks to every ball the spheres in the context frame have chosen. If round one answers, meaning its verdict clears the act line |ψ| ≥ 1.892 (80%), no further round runs. If it falls short, each later round keeps only the galaxies, spheres and balls that contributed, and compares them against a slightly wider, homed-in set around them. Each later round takes two inputs: how well the last round answered, and the predicted direction of the user's next question, which is telediction applied to the conversation itself.

**Illustration.** A question may reach two galaxies and many spheres, which together light many balls in round one. After round one both galaxies may remain while far fewer spheres and balls have contributed; round two works from those and a slightly wider set around them. No number is fixed at any stage.

**Narrowing that learns.** The spheres and balls that keep answering are held more strongly in the tether: their tether strength grows with each answer they carry, so later questions should start nearer the answer, with round one lighting fewer balls (a claim for the tests). This is the same signal that makes a sphere a lead sphere (below). Tether strength still changes only at the sleep step, through η\_T (Section 8.2), so a question reads tethers and never rewrites them mid-answer.

**An established pattern.** Narrowing rounds belong to a widely used family of methods known as multi-stage ranking, also called coarse-to-fine or cascade retrieval: a cheap first pass keeps a shortlist, and each later stage spends more effort on fewer candidates. Neural search systems are built this way (Nogueira, Yang, Cho and Lin, 2019), and the same keep-the-promising, drop-the-rest idea runs through face-detection cascades (Viola and Jones, 2001) and through hyperparameter search by Successive Halving (Jamieson and Talwalkar, 2016) and Hyperband (Li et al., 2018). What ILM adds is that the funnel learns: the spheres and balls that keep answering are held more strongly in the tether, so the next question's first round starts narrower.

**Known risk.** A cascade cannot recover what an early stage drops: a ball cut early does not come back on its own. Recovery is through the recheck rule: when 4 of the last 5 rounds miss the act line, round one is rerun from the rechecked frame with every contributing ball eligible again. The test suite measures recall lost in each round.

**Homing in and homing out.** The direction of the conversation sets where the next round looks. When the user is homing in, narrowing toward a detail, the next round goes deeper inside the same galaxy. When the user is homing out, broadening the question, the next round stands outside the galaxy and answers from the universe level, as in Section 8.11.

**No maximum, and a recheck.** There is no maximum number of rounds, because a conversation can go on as long as the user keeps asking. Each answer still stops as soon as a round clears the act line or adds nothing new. If 4 of the last 5 rounds fall short of the act line, the model treats its context frame as the likely fault: it rechecks the frame (time, place and viewpoint) and retries from the corrected frame. This is the same 4-of-5 test the baton pass uses. The act line |ψ| ≥ 1.892 is the default, tunable per use case, and the recheck is its recovery step; both go to the tests.

**Near ties.** When a round ends in a near tie, the answer goes out at once and says plainly that it is a near tie; the next round runs in parallel instead of holding the answer back. This follows the paper's principle, continuation over perfection: the user gets an honest answer now, and nothing waits for a certainty the round could not reach. Test questions, left to the runs: if the parallel round changes the answer, how the update reaches the user; and what margin δ\_tie counts as a near tie.

**Refill to the ceiling, in parallel.** Rounds work inside the galaxy ceiling of Section 8.11, four by default. If only some of those galaxies are still answering after a round, the next round brings in new galaxies until the ceiling is reached again; it never goes past it. The rounds run almost in parallel rather than strictly one after another. Because no number limits how many balls a sphere lights (above), the galaxy ceiling is what bounds cost on the hardest questions: however many rounds a question takes, no round looks at more galaxies than the ceiling allows.

**Lead spheres.** The spheres that most of the conversation's answers come from are carried forward together as the lead spheres, in place of a single anchor sphere. Their tether sparks are weighted by their share of recent answers, so the spheres that keep answering speak louder. A lead sphere that stops answering fades on the relative half-life (Section 4.8). No fixed number caps the lead spheres; how many stand at once is set by that fade. The galaxy ceiling of Section 8.11, four by default and tuned per use case, applies to galaxies only.

**Drift is not loss.** The half-life that moves a topic is relative to the topic in hand: as Section 4.8 sets out (Eq. 28), it is measured against comparable items answering in the same context, not against a fixed clock, so a topic that is seldom asked about is judged only against its own neighbors. A sphere or a ball that drifts away from the center is moved, not deleted. Its beads stay where they are, and a ball that reaches the Oort cloud keeps its mass and its beads, frozen, until salience or a tether walk calls it back (Section 4.7).

**Working rules and test arms.** (a) Lead spheres have no fixed cap, so no sphere needs to displace another; the relative half-life decides which fade. (b) Test arm: which gate decides that a ball is lit, the act line |ψ| ≥ 1.892 or the looser bead gate |ψ| ≥ 0.942 (τ = 0.3, Section 7.2); neither sets a number of balls, and the run compares both. (c) Homing in or out is read from whether the user's next question narrows or broadens the one before. (d) Reads spent preparing for a predicted next question are counted in the cost table, because a wrong prediction wastes them. (e) The strongest lead sphere reconciles the set's answer, so one sphere still has the last word inside a galaxy. (f) Recovery through the recheck rule, as set out under Known risk above. (g) On a near tie, the answer says it is a near tie and the next round runs in parallel; nothing is held back.

**How it fits.** The cost claim becomes balls lit per answer, stated as expected: a question settled in round one costs only what round one lit, and each further round is counted as it runs. The cost tables count balls lit, bead reads and recall lost per round, so the claim is measured rather than assumed. The axes are unchanged: z, the context frame, picks the galaxies and spheres; y, learned correctness, and the act line decide which balls light; x, salience, can still move a ball into or out of a round. Lead spheres refine the anchor rule of Section 8.6: during a conversation the anchor sphere is not the sole reconciler; the lead set answers together, with the strongest lead sphere reconciling (working rule (e) above). Narrowing rounds and lead spheres feed each other, because the spheres that survive narrowing are the ones that become lead spheres. The 4-of-5 baton pass still decides which galaxy holds the spotlight (Sections 8.7 and 8.9). Under the multi-galaxy view of Section 8.11, each galaxy lights its own balls and keeps its own lead spheres, with no shared ceiling to split. The recheck rule counts narrowing rounds, and a recheck restarts round one from the corrected frame.

### 8.13 The master equation

One equation pulls the whole loop together and gives the verdict for any question at any time. Every part of Telesight already writes its result in log-odds, so the parts compose into one expression. Read from the outside in, the verdict is the S curve applied to the anchor's reconciled evidence; that evidence is built from spheres, spheres from balls, and balls from beads.

Beads lit at the gate give their ball a verdict, balls give the sphere theirs, summed in log-odds, and the anchor reconciles the spheres. A ball that is unsure starts a tether walk for more evidence before it hands its verdict up.

```latex
\Psi(q,t) = 2\arctan L^{*}(q,t), \qquad \text{act if } |\Psi(q,t)| \ge \psi^{*} = 1.892 \tag{56}
```

The evidence L\* is assembled in seven steps. Each step is a named sub-equation.

```latex
\begin{aligned}
&\text{(M1, bead, 2.2 and 5.1)} && L_i = \ln\frac{p_i(z_q,t)}{1-p_i(z_q,t)}, \quad \psi_i = 2\arctan L_i, \quad \kappa_i = |\psi_i|/\pi \\
&\text{(M2, gate and fade, 7.2 and 4.8)} && g_i = \mathbf{1}[\kappa_i \ge \tau], \quad w_i(t) = 2^{-(t-t_{in})/T_i}, \quad T_i = \bar{T}_B \, \frac{\max(c_i,\varepsilon)}{\bar{c}_B} \\
&\text{(M3, ball, 7.3 and 3.3)} && \hat{L}_B = \sum_{i \in B} \frac{\omega_i}{\max_{i' \in B} \omega_{i'}} \, L_i + b_B, \quad \omega_i = w_i \, g_i \, d_i \, \kappa_i \\
&\text{(M4, lift, 6.2, 6.4 and 4.7)} && T_q(t) = \mathrm{top}_K \{\, j \notin D(t) : \mathrm{fit}(j,z_q) \, M_j(t) \, h(x_j(t)) \,\} \\
&\text{(M5, walk, 8.1 to 8.3)} && T_q^{+} = T_q \cup \mathrm{walk}(q), \quad \Pr(k \mid j) \propto T_{jk}(t) \, \mathrm{fit}(k,z_q) \ \text{ for every } B \text{ with } |\psi_B| < \psi^{*} \text{, all at once, over the balls lit in this round (8.12)} \\
&\text{(M6, sphere, 7.4 and 4.2)} && L_S = \sum_{B \in T_q^{+}} \frac{\Omega_B}{\max_{B' \in T_q^{+}} \Omega_{B'}} \, \hat{L}_B, \quad \Omega_B = g_B \, d_B \, \frac{M_B(t)}{\bar{M}_S} \, \kappa_B \\
&\text{(M7, anchor, 6.1, 8.6 and 8.7)} && L^{*} = L_A^{rec} = L_A + \sum_{k=1}^{m} d_k \, f_k \, \frac{M_{S_k}}{\bar{M}} \, \kappa_{S_k} \, L_{S_k}, \quad A = \mathrm{anchor}(q)
\end{aligned} \tag{57}
```

Each sub-equation is defined once, at the section shown beside it. The arrival filter, the speed of information c\_I, and the galaxy steps that wrap these seven steps for a question that spans galaxies are in Sections 3.4 and 8.11 and in this section. Nearly every concept in the paper has its own equation on this one pi scale, in 86 numbered equations; the few without one point to the equation that does their work (Appendix: Index of concepts).

**Arrival filter.** Before step M1, the bead set is cut to the beads that have reached the observer by time t (Section 3.4). With c\_I = ∞ the filter keeps every bead, and the equation is exactly as written above.

**With and without the speed of information.** Both versions use the same seven steps and the same ±π scale; only the bead set and the fade clock change.

```latex
\text{without } c_I:\ \mathcal{B}_q(t) = \{ i : t_{e,i} \le t \},\ w_i(t) = 2^{-(t - \max(t_{\text{in},i},\, t_{e,i}))/T_i} \qquad \text{with } c_I:\ \mathcal{B}_q(t) = \{ i : t_{e,i} + \mathrm{hops}_i/c_I \le t \},\ w_i(t) = 2^{-(t - \max(t_{\text{in},i},\, t_{o,i}))/T_i} \tag{58}
```

Here t\_in,i is the time bead i entered the bottom 20% of its ball's active beads (Section 4.8); a bead outside the bottom 20% keeps w\_i = 1, and the fade clock never starts before the bead's event date (or, with c\_I, its arrival date t\_o,i). As c\_I → ∞ the second form becomes the first, so the version without the constant is a special case. c\_I is set on the practice slice of each dated test, with c\_I = ∞ as the default.

**Galaxy steps.** The seven steps run inside one galaxy. Two steps wrap them for a question that spans galaxies.

```latex
\begin{aligned}
&\text{(M0, coordinate cache and ceiling, 8.11)} && G_q = \mathrm{top}_{K_G} \{\, g \in \Gamma_q \text{ by } w_g(q) \,\}, \quad \Gamma_q = \begin{cases} C_u & \text{if } \max_{g \in C_u} \mathrm{fit}(g, z_q) \ge \tau_C \\ \text{all galaxies} & \text{otherwise} \end{cases}, \quad K_G = 4 \text{ by default} \\
&\text{(M8, universe judge, 8.11)} && L^{*} = \sum_{g \in G_q} \frac{w_g(q)}{\max_{g' \in G_q} w_{g'}(q)} \, L_g, \quad L_g = L^{rec}_{A_g} \text{ (M7 run inside } g)
\end{aligned} \tag{59}
```

Here C\_u is the user's coordinate cache, the galaxies that answered the top 80% of that user's questions; τ\_C is the context gate; w\_g(q) is the weight the question's context gives galaxy g; and K\_G is the galaxy ceiling, tuned per use case. When only one galaxy is in play, M8 reduces to M7. Pooling divides by the largest weight, as every other level does, so agreeing galaxies add certainty and a lightly weighted galaxy (Japan at about 5% in the Pearl Harbor example, illustrative) adds only its share. M0 is a selection rule and M8 a score; both feed the same Ψ = 2 arctan L\*.

```latex
\mathcal{B}_q(t) = \{\, i : t_{o,i} \le t \,\}, \qquad t_{o,i} = t_{e,i} + \frac{\mathrm{hops}_i}{c_I} \tag{60}
```

In Eq. 57, D(t) is the dormant set, the balls resting in the Oort cloud (x\_rest ≥ 0.88π), which is skipped unless a question calls a ball in; a dormant ball's mass is frozen. M\_B(t) is the ball's mass share after growth, dilution, the cap, the relative half-life and the unused pull, whose shed mass returns to the sphere's active balls (Sections 4.2 and 4.8). The bottom 20% rule applies only in spheres with 5 or more balls. The anchor A holds the baton until another sphere answers at least 4 of the last 5 questions (Section 8.7).

**How feedback enters.** The equation reads the state U\_t left by the last sleep pass, U\_(d+1) = Promote∘Balance∘Oort∘Drift∘Rank∘Dilute∘Credit∘Confirm(U\_d, E\_d) (Section 12.6). A confirmed outcome raises the ledger counts behind p\_i, a ball's mass M\_B, the tethers T\_jk, a bead's contribution c\_i and the ball offset b\_B. The next question reads the changed values, so the loop closes through the inputs of the same equation.

**Three special forms.** A chain question (Sections 11.2 and 11.3) reads its certainty from the walk's own verdict at its last step: L\* = L̂ at k\_N, the rolled-up log-odds (step M3) of the final ball k\_N that teleforge or the retrodiction path reaches. With more than one galaxy in play, each galaxy's last-ball verdict goes to the universe judge (step M8, Eq. 73). So Ψ = 2·arctan L\*; it may act only when |Ψ| ≥ 1.892, and |Ψ| < π holds as for any verdict. No sampled paths are counted. A viewpoint (Section 3.6) reads v·Ψ, where v = ±1 is the pole it takes. A contested question (Section 8.4) keeps L\* as a pair, one per side, when each side reaches L\_c, and reports both poles; nothing cancels.

**The limit.** My test was that if every term is crossed out, what remains should be ±π, or ±1 after dividing by π. That holds only with all evidence known:

```latex
\lim_{L^{*} \to \pm\infty} \Psi = \pm\pi, \qquad \lim_{L^{*} \to \pm\infty} \frac{\Psi}{\pi} = \pm 1, \qquad \pi - |\Psi| \approx \frac{2}{|L^{*}|} \ \text{for large } |L^{*}| \tag{61}
```

For any finite evidence, |Ψ| < π. That is the Principle of relative certainty written in symbols. The coin toss is the opposite end: with no evidence, L\* = 0 and Ψ = 0. The 1,000 coins picture is the same equation applied to many questions at once: the spread of the final count, Var\[N\] = Σ p\_j(1 − p\_j), narrows as each coin lands. Continuation over perfection is the act line: ψ\* = 1.892 sits below π, so Telesight acts before certainty.

**What the equation covers.** Beads, their gate, fade and certainty; balls, their offset, mass, cap, dilution and half-life; salience, the rest place and elastic recall through h(x\_j); the context frame through fit(j, z\_q); the speed of information through the arrival filter (Section 3.4); the lift set and the spotlight; the Oort cloud and dormancy through D(t); the tether walk as a Markov chain, tether learning and the parallel spark walk (Section 8.6); the sphere roll-up and the balls that answer together; the anchor, its reconcile step and the baton pass; telediction, viewpoints and contested questions as the three special forms; Teleways and the Telehole through the bound |Ψ| < π and the sign s\_H read in the viewer's frame (Section 11.6); sleep reconciliation as the state the equation reads. The Index of concepts in the Appendix gives each concept's own equation and section.

**What it does not contain, and why.** Where the memory lives, the drawn radius of a ball and the units of the clock are conventions, not quantities in the verdict. The eclipse flip is never tested and adds no term (Section 8.5). Velocity, acceleration, the shock alarm, the bellwether and the cohort are read-outs of how Ψ and the masses change over time; they summarize the same state and add no term. The S&P 500 explanation motivates the mass cap, which already sits inside M\_B.

In the side view, each bead of one ball sits on the S curve as a point, and the ball reads the beads lit at the gate.

### 8.14 The full cycle at a glance

The model already knows the past: a galaxy of spheres, balls and beads, each at its own address. A question sets a frame, the context at a point in time it is answered from, and lands on an anchor sphere. Tethers make the first connections and a spotlight lifts the balls that fit the frame into one transient sphere for that question, so nothing in the base moves. Beads lit at the gate give their ball a probability; a ball that is still unsure walks its tethers for more beads first; balls give the sphere its probability, and the sphere answers only at the 80% line. Telediction sees which Telehole and Teleway lie ahead and teleforge moves forward along a Teleway, one best pick at a time, where a chain of steps is needed. The user's next response is a vote. The vote goes into the tether ledger with its context, and in sleep reconciliation the votes become mass shares and certainty. Idle balls drift out on salience but are never erased, and balls many people search for are pulled back in by elastic recall. New beads can give birth to new balls and spheres. The person's Lego sphere, the person's own world of interactions with the model (Section 12.1), stays balanced across time, and chains that hold up across many users join the shared galaxy, ready for the next question.

**Where each principle of Section 1.2 lives.**

- **Relative certainty:** ψ = 2·arctan L gives |ψ| < π for every finite L (Section 1.1). Test W1 of the test suite reports the largest |ψ| seen and the smallest gap π − |ψ|.
- **Find, not search:** the spotlight score and the first band (Sections 6.2 and 6.4). The system goes to the best-scored addresses near the center of mass and widens only on a miss; it never scans every ball.
- **Continuation over perfection:** the act line ψ\* = 1.892 < π (Section 7.5). The system acts at 80% because π needs infinite evidence; it never waits for a verdict it cannot reach.
- **Nothing is erased:** the 80/20 drift and the frozen dormant mass (Sections 4.7 and 4.8). A ball fades toward the Oort cloud and keeps its frozen mass there.
- **Nothing moves for a question:** elastic recall stretches x for one question and springs back (Section 3.2); only the attention sum S\_j keeps the new light.
- **The sphere never moves:** the anchor rule (Section 6.1) moves where the reading starts, never the sphere.
- **For and against side by side:** a reading takes one pole (Section 3.6); the roll-up nets both in log-odds; a contested question answers with both poles and their weights (Section 8.4).

## 9 Worked example: "Is the pharmacy open tonight?"

This worked example takes a very simple question answered by two records, illustrated as balls, and a few beads. Two beads stay dim under the baseline, one ball still consolidates and hands its probability up, and the other ball knows it needs more and starts the tether walk. The bead values are illustrative; the roll-up is recomputed here at full precision under the rule of Section 7.3: each weight is divided by the largest at its level, so a lone bead or ball keeps its own value. Settings: τ = 0.3, equal ball shares (so M\_B / M̄ = 1), and no near-duplicate beads, so every d = 1 and ρ does not enter. The frame is "this pharmacy, tonight"; the question reads from the pole of "open".

### 9.1 The beads

| Bead | p | L | κ | Gate (τ = 0.3) |
| --- | --- | --- | --- | --- |
| Ball A (store hours), bead 1 | 0.90 | 2.197 | 0.728 | lit |
| Ball A, bead 2 | 0.85 | 1.735 | 0.667 | lit |
| Ball A, bead 3 | 0.50 | 0 | 0 | dim: a coin toss carries no lean |
| Ball B (holiday calendar), bead 1 | 0.70 | 0.847 | 0.447 | lit |
| Ball B, bead 2 | 0.60 | 0.405 | 0.245 | dim: above 50% but under the gate, kept, not read in this frame |

### 9.2 The steps

1. **Ball A** consolidates the two lit beads. Bead 1 is the more certain (κ = 0.728), so it counts in full and bead 2 counts at 0.667 / 0.728 = 0.916: L\_A = 2.197 + 0.916 × 1.735 = 3.786. So p\_A = 0.98, κ\_A = 0.84. Its verdict ψ\_A = 2.63 is past the act line, so Ball A does not walk and hands up. Its third bead stayed dim in this frame and is still stored.
2. **Ball B** has one lit bead, and a lone bead counts in full: L\_B = 0.847. So p\_B = 0.70, the bead's own probability, and ψ\_B = 1.41, under the act line 1.892 (κ\_B = 0.45). Ball B knows it needs more and starts a tether walk before it hands up.
3. **The topic, illustrated as a sphere, before Ball B's walk ends**, has only Ball A, and a lone ball hands up its own verdict: L\_S = 3.786. So p\_S = 0.98 and |ψ\_S| = 2.63 ≥ 1.892. The sphere can act on Ball A alone; the sparks run in parallel, so Ball B counts only if its walk lands in time (Section 8.6).
4. **Ball B's walk** (illustration only, a made-up bead, not data) finds a piece of evidence, illustrated as a bead, with p = 0.88 (L = 1.992, κ = 0.704, lit). The new bead is now the more certain, so it counts in full and the first bead counts at 0.447 / 0.704 = 0.636: L\_B = 0.636 × 0.847 + 1.992 = 2.531, so p\_B = 0.93 and ψ\_B = 2.39, past the act line (κ\_B = 0.76), and it hands up.
5. **The sphere** consolidates both when Ball B lands in time. Ball A is the more certain, so it counts in full and Ball B counts at 0.760 / 0.836 = 0.910: L\_S = 3.786 + 0.910 × 2.531 = 6.090. So p\_S = 0.998 and |ψ\_S| = 2.82 ≥ 1.892. The sphere acts: "open tonight", bright side.

### 9.3 Check of the numbers

Every figure above was recomputed at full precision; small differences in the third decimal come from rounding between steps. With ρ = 0.8 on the whole sum, Ball B's first probability would be 0.58 (0.8 × 0.447 × 0.847 = 0.303); with no discount on a lone bead it is the bead's own 0.70. The gate τ = 0.3 on certainty means a bead needs p of at least 62.5% (or at most 37.5%) to count, which is why bead B2 at 0.60 stays dim although it leans the right way.

### 9.4 What the example shows

The dim beads did not block the answer: Ball A still consolidated and handed up. The unsure ball did not hand up a weak verdict first; it asked for more. A strong ball alone hands up its own probability: Ball A gives the topic, illustrated as a sphere, 0.98, its own value, so the sphere can act without waiting (Q5 in Section 14.3). Agreeing balls add up fast: with Ball B the sphere reads 0.998. There is no discount for fast agreement, so two agreeing balls can reach 0.998 (99.8%). Whether pooled certainty at that level is well calibrated is checked on the practice slice, with a reliability curve and the expected calibration error on held-back answers, reported for verdicts pooled from two or more balls (Section 13). The check only reports; it adds no setting to tune.

### 9.5 The model in market terms: the S&P 500 (explanation only)

This section explains the model in S&P 500 terms. The comparison is an explanation, not a test, and nothing in it is a trading rule.

| Telesight | In S&P 500 terms |
| --- | --- |
| Sphere | The index: one fixed whole, always 100% |
| Ball | A member company or, closer to the model, a signal that keeps predicting well |
| Ball mass share | Its index weight |
| Mass cap (Section 4.2) | A capped index: no member above a set weight; the excess is spread over the rest in proportion |
| Ball grows when it predicts well | A member whose weight rises because it keeps earning it |
| Bead | One fact behind a member, such as one earnings beat: it moves the picture but has no weight of its own |
| Anchor (Section 6.1) | A date, such as a March rate decision, or a topic, such as whether tech is overheated |
| Oort cloud (Section 4.7) | Rare patterns, such as a 2008-style credit shock: idle for years, still on file, called in when the market starts to look like that again |
| Hollow ball | A signal that has been reading the wrong way in this frame: it keeps its weight and stays on the books |

In a capped index the cap keeps one giant from setting the whole index; in Telesight the cap keeps one ball from answering every question. The index never moves its members around to answer a question either: the question picks the date or the sector to look from.

**Tie.** The S&P 500 picture explains one equation: the cap on a ball's share (Section 4.2), BALL\_CAP in the test code. It has no test of its own.

## 10 Motion over time

A record, illustrated as a ball, has a place on salience (x) that can move both ways. Drift moves it outward, elastic recall pulls it in, and the settling point can hold it. Learned correctness (y) moves only with the ledger (Section 5). Mass moves only with votes (Section 4.2).

### 10.1 Drifting out

A ball that goes unused drifts out on salience, through one, two and three sigma and beyond. It keeps its mass and its pieces of evidence, illustrated as beads (Section 4.3), unless it falls into the weakest fifth of its topic, illustrated as a sphere, where the relative half-life of Section 4.8 applies. Old does not mean gone; it means further out, and a question that fits it well can still pull it back in (elastic recall, Section 3.2). Outside the bottom 20%, a ball's rest place is set only by use and recall, so certainty does not leak into salience. Inside it, the relative half-life also moves the rest place outward (Section 4.8), because the record, illustrated as a ball, has proven weak against its neighbors, not because it is unsure.

### 10.2 Elastic recall

When many people search for something old, it is pulled back in. My example: something from 1941 matters again when a treasure linked to it is found and many people ask about it at once. Pulled in this way, the ball acts like a rubber band: the more people pull, the closer it comes. A short spike snaps back, and the ball returns outward faster once people stop asking.

### 10.3 The settling point

If interest lasts, the band relaxes and the ball stays at its new place: once it holds a place, the elasticity dies. The moment that happens is the settling point. After it, drift starts again from the new place.

### 10.4 Searches pull, votes weigh (my design rule)

Searches and votes are kept apart. A search pull changes where a ball sits on x; only a vote changes its mass share (Section 4.2) or its learned correctness (Section 5). A burst of searches can bring a ball close without making it heavier or surer, so a spike of attention is not mistaken for a correct answer.

### 10.5 A law of motion for salience

A candidate that covers drift, recall, snap-back and the settling point in one law:

```latex
\frac{dx_j}{dt} = \lambda_d\,\big(1 - \tilde u_j(t)\big) - k_p\, \Phi_j(t) - e_j(t)\, \frac{x_j - x_j^{\text{rest}}}{T_{\text{snap}}}, \qquad \frac{de_j}{dt} = -\gamma_e\, \Phi_j(t)\, e_j(t) \tag{62}
```

- ũ\_j(t) is recent use of ball j, between 0 and 1 (not the usage share u\_j of Section 4.8); λ\_d is the drift rate. Salience x rises as a ball drifts out and falls as it is pulled in (Section 3.2), so lack of use moves x up and a search pull moves it down.
- Φ\_j(t) is the pull from searches and k\_p is pull strength.
- e\_j(t) is the elasticity: it starts at 1 and falls toward 0 while interest holds, at rate γ\_e.
- x\_j^rest is where the ball sat before the pull, and T\_snap is how fast it snaps back to it. x\_j is kept inside 0 to π, as the ruler requires.

When the pulls stop while e\_j is still high, the spring term returns the ball quickly to x\_j^rest: the short spike. When interest lasts, e\_j falls toward 0 and the spring dies; when e\_j falls under a floor e\_min, the settling point sets x\_j^rest to the ball's new place. The drift rate, pull strength, γ\_e, T\_snap and e\_min are settings picked on held-out data. This law and the attention form of Section 3.2 are two candidates for the same axis; keeping one is Q20 in Section 14.3 (with the attention sum S\_j of Section 3.2 feeding ũ\_j).

**Chosen form (answers Q20).** I keep the attention form of Section 3.2 as the one law for x, because it needs no new setting beyond h\_s, and the four motions follow from it:

```latex
\frac{dS_j}{dt} = -\frac{S_j}{h_s} + \sum_{k} \delta(t - t_{jk}), \qquad x^{\text{rest}}_j = \frac{\pi}{2} - \arctan \ln \frac{S_j}{\bar S}, \qquad x^{\ast}_j = \frac{\pi}{2} - \arctan \ln \frac{\nu_j\, h_s}{\bar S} \tag{63}
```

- **Drifting out (10.1):** with no use, S\_j decays and x\_rest rises toward π.
- **Elastic recall (10.2):** a burst of use raises S\_j and pulls the ball in.
- **Snap-back:** when the burst stops, S\_j decays on h\_s and the ball returns outward.
- **Settling point (10.3):** steady use at rate ν\_j holds S\_j near ν\_j h\_s, so the ball rests at x\*\_j.

The candidate law of Eq. 62 is kept as the ablation (X\_LAW in the test suite). Within the bottom 20%, Section 4.8 adds its outward pull.

### 10.6 Named, not yet defined

Mass versus usage drift, Bellwether (a sphere that moves first and others follow), and Cohort (spheres that move together).

**Ties.**

- **Mass versus usage drift:** use moves x (Section 3.2) and votes move mass (Section 4.2), as Section 10.4 says; the two meet only in the bottom 20%, where the relative half-life moves both (Section 4.8).
- **Bellwether and cohort:** read from the sphere velocities of Section 3.5. Sphere S is a bellwether for S′ when the correlation of v̄\_S(t) with v̄\_S′(t + ℓ) peaks at a lag ℓ > 0 above ρ\_min; S and S′ are a cohort when it peaks at ℓ = 0. Test: a read-out on timestamped benchmark items. Free parameter: ρ\_min.

## 11 Continuation: telediction and teleforge

### 11.1 Probabilistic chains

At the very core of this continuation are probabilistic chains, and a probabilistic chain is an infinite chain. Every step from one record, illustrated as a ball, to the next is taken with a probability, and the chain never has to end. This is what lets the model keep going where training data stops.

In symbols, a chain's probability is the product of its hops, a sum in log terms, so a chain never reaches certainty and a long chain is honest about its doubt:

```latex
P(\text{chain}) = \prod_{h} p_h, \qquad \ln P = \sum_h \ln p_h \tag{64}
```

Test: V9 in the test suite.

The product above is the doubt a path carries, and it ranks one path against another and nothing more. The verdict a chain question acts on is read where the walk ends, from the rolled-up log-odds of its last ball (Section 8.13).

### 11.2 Telediction

Telediction is the aim. From where the system stands now, it sees which Telehole and which Teleway lie ahead, and so which way the first step goes. What it names is always the next step forward from where the question stands. The act has three steps. Telediction looks forward in time to the goal, the Telehole, and reasons backward from that future point to lay the path to the present; teleforge then moves forward along that path, where confidence is higher, so telediction aims and teleforge walks (Section 11.3). The reasoning runs back from the future, and the movement is always forward. This is not retrodiction, which reasons from the present back into the past to explain what happened; looking back is the retrodiction path, the same tether walk with the anchor set at an earlier date and walked backward in time (Section 11.3). When the question gives the goal, this is anchored telediction (below). Telediction is a method of its own, not a Monte Carlo average, and the hospital example of Part 1, Section 1 illustrates it.

**Climbing Everest.** A climber who wants the summit first pictures standing on it, then works back: the path of least resistance, and the routes, months and stops of everyone who has reached the top. With that path laid, every step moves forward in the best probabilistic way the evidence allows at that moment. Past evidence builds the path back from the goal; it is not used to predict forward from now, as a Markov chain or a Monte Carlo method would. If no one has climbed Everest before, the machine changes the context and borrows routes from similar mountains in other domains, with lower certainty.

**Telediction looks ahead from the question's own point of view and reasons back from the goal to lay the path; the movement itself only goes forward, by teleforge: it puts the question's context and time frame at the center, opens in parallel only the domains, illustrated as galaxies, the goal needs, keeps the three most salient paths alive in each, at each step follows the tether that matters most given what it has picked up so far, drops the weakest, and stops when certainty crosses the 80 percent act line, never at a guessed goal.**

**Why the name.** Prediction reasons from now forward to what will happen. Retrodiction reasons from now back to what already happened; the retrodiction path in this paper does that. Telediction does the same backward reasoning from the far end: it starts at the goal (tele is Greek for far), reasons back to where the question stands, and names the first step forward from there. That is why I named it telediction. Any connection between balls, spheres or galaxies in Telesight is a tether, and to reason back from the goal the system walks those tethers: a tether walk.

Telediction moves the observer. The frame is re-centered on the question's context c\_q and time t\_q, so the question sits at the origin and every distance and every salience is measured from there:

```latex
O_q = (c_q,\ t_q),\qquad z'_k = z_k - t_q,\qquad x'_k = x_k(c_q) \tag{65}
```

Checking a route from an endpoint back is the retrodiction path's job only (Section 11.3). Where a question states a goal, as the Tether Walk test's T1 kind does, anchored telediction reasons back from that goal to the anchor (below); the goal is given, never guessed. The forward beam serves as the walk, teleforge's part of the act, and for questions that state a goal, anchored telediction is the front end, with the forward beam behind it. The forward beam, anchored telediction and Eq. 75 differ only in how the goal is found: read from the question's own frame, given by the question, or taken as the strongest Telehole in view. Reasoning back from a goal is old in planning (backward chaining and means-ends analysis, cited below); what is new here is the memory it runs over.

**Everest, continued.** The climber above lays the path back from the summit and then moves forward one best step at a time. Two months later someone may climb it by a much easier path. That is fine: the choice was made with the best information given at the time. The feet, teleforge's walk, still only move forward. When no one has climbed it before and the machine borrows routes from similar mountains (above), it reaches them with the tether walk, through records in other domains where climbs have been made. A borrowed route is less certain than one taken on the same mountain, so its verdict sits lower on the pi scale and may not cross the act line until more evidence agrees. The context decides which way runs. There are many ways to the solution; the machine just chooses the best possible one. Changing the context also saves tokens, because the walk goes straight to the few records on similar mountains instead of reading everything. This is why the approach exists. It does not promise the summit; it commits to the best path the evidence allows at that moment, and if someone finds an easier path the next day, that is expected, not a failure. A plain-language page with a worked example on Mount Everest, built from public climbing records, is at telediction.com; it is an illustration, not a result of this paper.

**Anchored telediction (the goal-first walk of Part 1).** On the Tether Walk test's T1 kind, the goal is given and the task is to name the first step, at k of 2 and 3 (questions two or three hidden steps deep). A walk that starts from the goal never knows where it stands, so its first step can be right for some start and wrong for this one. Anchored telediction fixes that in two steps. Step 1 fixes where you stand: by design, the anchor a\_0 is the ball that the question's own context lights most strongly. In the runs of this paper the anchor was the top BM25 hit for every question; the design's anchor is not yet tested. Step 2 reasons backward from the goal G to lay the path to that anchor, along the same tethers and with the same score as the retrodiction path, and the step taken is the forward step out of the anchor on that path. The first step d\_0 is the step out of the anchor on the path that meets it:

```latex
a_0 = \arg\max_{k \in \mathrm{Lit}(z_q)} p_k(c) \cdot \mathrm{fit}(k, z_q), \qquad k_0 = G, \qquad k_{n+1} = \arg\max_{k \in N^{-}(k_n)} T_{k_n k} \cdot \mathrm{fit}(k, a_0) \cdot p_k(c)
```

Here Lit(z\_q) is the set of balls the question's frame lights, N⁻(k) the balls tethered to k whose evidence is dated no later than k's, and N⁺(k) those dated no earlier (Section 11.6). The backward reasoning stops when k\_(n+1) is a\_0 or one of its tethered neighbors, or at the hop limit h\_max; d\_0 is then the ball that follows a\_0 on that path read forward. If the walk does not meet a\_0 within h\_max hops, d\_0 falls back to the forward pick from a\_0 toward G, argmax over k in N⁺(a\_0) of T\_(a\_0 k) · fit(k, G) · p\_k(c). This keeps telediction's forward reading: the anchor and the first step are both taken from where the question stands. The walk back from a given goal is the meeting of Section 11.4, which applies only where a question gives an endpoint, as T1 does. Here the goal is given, never guessed. The 19 December run tested anchored telediction on T1, tuned on the practice slice only, against BM25.

**The result.** The 19 December result on the goal questions is in Part 1, Section 5.

**Telediction as a defined, measured task.** The T1 result rests on a task with a fixed definition, fixed items and a fixed scorer, so others can check and rerun it once the package is published. The task: given a question q with context c\_q and time t\_q, a goal G stated in the question, and a memory of balls joined by tethers, name the first step d\_0 to take from where the question stands toward G. The score is the best-pick rate of Part 1, Section 4: a pick counts when it is the best first step that the evidence at that moment allows, judged against the gold chain of the generated world. Anchored telediction answers the task with the anchor a\_0 and the backward reasoning defined above. The items are the held-back T1 items of the Tether Walk test, generated and ordered with fixed seeds; the locked item and scorer files were hashed before any run and the hashes were checked again, all matching, before scoring. Settings were tuned by cross-validation on the practice slice only and frozen before that run scored any held-back item. The pass bar was also written before scoring: the tuned arm had to beat the best reference point on best-pick rate at k of 2 and 3, with the paired 95% bootstrap interval of the difference above zero. It passed: 88.6% against 40.4% for BM25 on the 110 held-back goal questions. The 88.6% is the walk that starts from the top BM25 hit, with its settings tuned by five-fold cross-validation on the T1 practice slice only and frozen before any held-back item was scored. A rerun needs only the locked items, their hashes, the seeds, the scorer and the frozen settings, all of which go into the published package.

**A Markov chain, Monte Carlo methods, and telediction.** A Markov chain steps forward from where it is: the next state is drawn from the current state's row of fixed transition probabilities, with no memory of the path behind it and no notion of where it is headed (Norris, 1997). The tether walk of Section 8.6 is such a chain. Monte Carlo methods estimate an outcome by drawing many random samples from a model of the process (Metropolis and Ulam, 1949); Monte Carlo tree search uses this to choose an action, running many simulated rollouts forward from the current state and taking the move whose rollouts scored best (Kocsis and Szepesvári, 2006; Browne et al., 2012). It needs a model that can be simulated and many rollouts for each decision. As both are usually used for forecasting, they roll forward from the present state, which suits that use. They also trust different things. Monte Carlo leans on repetition and count: it reshuffles or resamples many times and watches how the outcome changes, looking for an edge. A Markov chain leans on counts of past transitions. Telediction is neither of these run in reverse. It leans on relevance: it picks the few pieces of evidence that matter in this context and acts once certainty crosses the act line, without waiting for a large sample, which is continuation over perfection. In the 20 December Tether Walk run, the tether walk, which uses the same tether floor but a different anchor (the top hit of fused keyword and meaning search, where anchored telediction starts from the top BM25 hit), handed the reader 488 tokens per answer on average. The weak spot is the same choice: a few pieces of evidence can mislead, so the certainty score and the act line are the guard, and the tests measure how often the pick is right. Telediction poses a different problem: given a point in the future, the goal, name the next step to take from the present, as an agent must when it heads for a place it has never been. Reasoning backward from a goal is not new by itself. Backward chaining in logic (Russell and Norvig, 2020), means-ends analysis (Newell and Simon, 1961), bidirectional search (Pohl, 1971) and goal-conditioned learning (Kaelbling, 1993) all work from the goal. What this design adds is the anchor: the backward reasoning from the goal is tied to where the question stands (in these runs, its top BM25 hit; the anchor read from context and time is not yet tested), and on the T1 items it picked the best first step on 88.6%, against 40.4% for BM25. The table below sets the three side by side. It is a design comparison, not a tested result: the Tether Walk test has no Markov chain or Monte Carlo arm, and the table gives no numbers for them. The Everest example above shows the difference in one case, and what runs when there is no route to work back along. Together the methods form a cascade. Telediction runs first, when a goal exists and a recent, certain path to it is known. If that path is not certain, the tether walk goes to similar ground in other domains. If neither settles the question, the system falls back to the existing methods: a Markov chain, Monte Carlo, or a long-context reader that reads everything. The method does not claim to solve every question. It tries the cheap, relevant routes before reading everything. The design aims for the first two steps to settle most questions, and how many they settle is for the tests to measure. What is measured so far for the model as a whole, not for telediction alone, is the cost: 962 tokens against 37,240 for a long-context reader at a tied LoCoMo score.

| | Markov chain | Monte Carlo methods, including tree search | Anchored telediction |
|---|---|---|---|
| Uses a given goal | No; the next state depends only on the current state | Only through the score given to simulated outcomes | Yes; the walk starts from the goal G |
| Where it starts | A given starting state or distribution | The current state of a simulator | The anchor a\_0, by design read from the question's context and time (in these runs, the top BM25 hit) |
| Context of the question | Not used beyond the current state | Only what the simulator's state holds | Weights every hop through fit(k, z\_q) |
| Time | Steps are counted, not dated | Simulated steps forward | Only evidence that has reached the question's moment counts |
| How the next step is chosen | Drawn at random from the current row of transition probabilities | The move whose rollouts scored best on average | The step out of the anchor on the backward path that meets it |
| Cost per decision | One draw | Many simulated rollouts | One backward pass of at most h\_max hops to lay the path, then one forward step, with no sampling |
| What it trusts | Counts of past transitions | Repetition and count: resamples many times to see how the outcome changes | Relevance: the few pieces of evidence that matter in this context, acted on at the act line |
| What it cannot do | Aim at a goal | Decide without a model to simulate, or decide well with few rollouts | Reliably turn the first step into the final answer; needs a stated goal; not yet tested on public benchmarks |

Table 2. Design comparison of how each method picks its next step. Not a tested result.

**Worked examples.** The examples below are illustrative, not tested. They show the move the T1 test measures, a step chosen now toward a goal not yet reached, in settings a thinking machine will meet.

**One fire, two homes.** Where a Markov chain steps forward from the present and Monte Carlo methods sample many futures and average them, telediction reasons back from a future point, the goal, to the present. Two thinking machines in neighboring homes see the same fire, at the same moment, in one of the houses. The one next door stands outside the fire, so its best goal is to get help, and its first step is to call 911. The one inside the burning house stands in it, so its goal is to get everyone out, and its first step is toward the people inside. It does not stop to look for a phone; the machine next door is already making that call, so together they cover what the moment needs and neither is wrong. The event is the same; where each stands in space and time sets a different goal, and each reasons back from its own goal to its own first step. A Markov chain whose state held only the event would give both the same next state, and a Monte Carlo planner would need a model of each house to simulate before it could act. This is what the paper means by a thinking machine: telediction sees which Telehole and which Teleway lie ahead, teleforge walks the Teleway one best pick at a time, and the context layer decides whether the best case is read forward from now or back from the goal.

**Hurt at a campsite.** A person is hurt while camping, with a broken arm and no cell signal, and the thinking machine with them is the only one who can act. It splints the arm and moves toward the road, the one step that helps several routes at once; the full telling, with the deadline rule, is below.

**A learner and a job never held.** A student has heard that learning enough leads to graduation and then to a job. The student has never held that job, so no earlier training covers it, yet the student walks that Teleway because many sources around agree that the Telehole is there. Telediction reasons from the goal back to the step that matters now, studying this term, and teleforge walks the Teleway one best pick at a time: at every step the student takes the most probable good next move given what is known then, never a guaranteed one. Each step adds what the surroundings teach: a grade, a teacher's advice, the path a classmate took.

**The exam.** The exam story that opens Part 1, Section 1 is the same move. With plus 4 for a right answer and minus 1 for a wrong one, answering beats skipping whenever 4p − (1 − p) > 0, that is, p > 0.20. A blind guess among five choices breaks exactly even, and any estimate that rules out even one choice wins on average; the estimate there ruled out four. Skipping felt safe, but it was a decision too, and in probabilistic terms it was the worse one. The lesson is to take the best probabilistic answer the evidence allows when acting pays more than waiting, which is continuation over perfection.

**Why this matters.** A thinking machine cannot be trained in advance for every situation it will meet. It has to learn from its surroundings and still act: name the next step toward a goal it has never reached, using what it holds at that moment. The aim is a machine that is not bound to a fixed rule book or to what its parameters already hold. In the fire, the campsite and the student alike, the decision is made at the context layer: the question's context and time decide which beads light up, the pieces of evidence, illustrated as beads, give their verdicts, the balls roll them up, and the thinking machine acts on the best reading they give at that moment, not on a perfect one. Most retrieval benchmarks score whether the right passage comes back, not whether a system names the right next step toward a goal. The T1 test scores that step, and the result in Part 1, Section 5 is a first measurement of it, open to rerun, not a final one.

**Continuation over perfection, and the limits.** The T1 result is where the measurements meet the paper's principle of continuation over perfection (Section 1.2): the system names the next step without first settling the whole route. Its limits are those of Part 1, Sections 5 and 7.

The universe judge, at the level of the whole knowledge space, looks from outside everything; telediction looks from inside, from the question, with the frame re-centered as in Eq. 65 above.

From that center telediction does not fan out to every topic, illustrated as a sphere. It opens only the galaxies the goal needs, in parallel, each read from the observer's own point of view; when the goal is a place, the observer's own position galaxy also opens, because direction needs a starting point. The galaxies opened still pass the context gate of step M0 and count toward the galaxy ceiling (4 by default). Inside each one a beam of three paths starts from the anchor ball that the anchor rule picks at t\_q. Only evidence that has reached the question's moment counts from that center: without the speed of information, a bead counts when t\_e ≤ t\_q; with it, when t\_e + hops/c\_I ≤ t\_q. Paths cross from one galaxy to another only by tether sparks, as everywhere else. The universe judge still reconciles and has the final say. Telediction is the inside observer that feeds it: each galaxy's best path gives that galaxy's L\_g, and the judge combines them by context weight (step M8).

```latex
G_q = \operatorname{top}_{K_G}\big(\,\mathrm{Need}(\text{goal})\ \cup\ \{g_{\mathrm{self}}\ \text{if the goal is a place}\}\,\big),\qquad K_G = 4\ \text{by default} \tag{66}
```

Eq. 66 is the reduced form of step M0 (Eq. 59) for a goal question: Need(goal), with g\_self when the goal is a place, gives the candidate galaxies, which still pass the context gate Γ\_q and are ranked by w\_g(q) as in M0.

**Re-picked at each step.** The galaxy pick M0 (Eq. 59) is not made once per question. After each step the observer's new position O\_n becomes the center (Eq. 67), and M0 runs again from there, so a galaxy can open mid-walk when a step needs it (signal coming into range on the way to the road) and close when it no longer helps. Tether sparks therefore also fire on demand at each step, not only across galaxies at the start. This is the self-prompting step: each new center sets what the next sparks look for. The walk stops at the act line (Eq. 73) or the deadline (Eq. 74), as below. The tests run this with an off arm that picks galaxies once per question.

**Forward beam.** Telediction keeps only the three paths with the highest path score (Eq. 71, kept by Eq. 72), so the walk never fans out without limit. At each new center the beam is rebuilt from that center; a path that falls out of the top three is dropped from the walk, not deleted from memory. Three is a default, and the tests, not this paper, judge it.

```latex
O_n = (c_n, t_n), \qquad G_{q,n} = \operatorname{top}_{K_G}\big(\mathrm{Need}(\text{goal} \mid O_n) \cup \{g_{\text{self}} \text{ if the goal is a place}\}\big), \qquad n = 0, 1, \dots, n_{\text{stop}} \tag{67}
```

**Value of a step.** A step can be worth taking for what it may reveal, not only for where it goes. In the campsite case, moving toward the road may bring a signal bar, and a signal opens the call-for-help route. Each candidate step gets a capped bonus: the chance it reveals something, times how much that would raise certainty, never more than the cap V\_max = 0.3 (Eq. 68). The next step is chosen with this bonus added (Eq. 69). The bonus only ranks steps and never counts as evidence: the stop test (Eq. 73) and the act line still use certainty alone, so a hoped-for signal cannot push a plan over 80 percent.

```latex
V(a) = \min\Big(V_{\max},\; \Pr(\text{reveal} \mid a, O_n)\cdot\big(|\Psi_{\text{after}}(a)| - |\Psi_{n}|\big)^{+}\Big) \tag{68}
```

```latex
a_{n+1} = \arg\max_{a}\big(\Psi(a) + V(a)\big) \tag{69}
```

Here V\_max is the cap (0.3 on the pi scale, about a sixth of the act line, tuned on the practice slice), Pr(reveal | a, O\_n) is read from the beads on the route (for the campsite, how often signal shows up nearer the road), and Ψ\_after(a) is the verdict the judge would reach if the step reveals what it might. The cap keeps a long-shot step from beating a solid route. Ψ(a) is signed, so a step that works against the goal ranks low however sure it is. As above, V(a) only ranks the next step, and the stop test and the act line use |Ψ| alone.

**Worked example: the hospital trip.** A thinking machine has lost its connection and must take an ill person to a hospital it has never been to. Where it stands, its context has nothing to do with hospitals, so it stays in its own point of view and opens, at the same moment, the four galaxies the goal needs, which is exactly the default galaxy ceiling:

1. **Location galaxy:** the state, then the city sphere, then the balls for each hospital, government or private care.
2. **Self-position galaxy:** its own coordinates, which give the direction to each hospital.
3. **Route galaxy:** the easiest distance from where it stands to each hospital.
4. **Medical galaxy:** the person is ill and it is urgent, so calling 911 is a route too.

Each galaxy runs its own beam of three in parallel, and the universe judge weighs their best paths into one verdict over actions, at once: "Five minutes to the hospital: drive there, or call 911?" The values are illustrative. The thinking machine acts on whichever action clears the act line; if the two are a near tie, it says so, acts on the better one, and the next round runs in parallel (Section 8.12).

**Verdict over actions.** When the goal is a choice between actions a in a set A, each galaxy scores each action and the judge combines them on the same pi scale and act line as any verdict:

```latex
L^{*}(a) = \sum_{g\in G_q}\frac{w_g}{\max_{g'} w_{g'}}\,\max_{\varpi\in B^{(g)}} L_\varpi(a),\qquad a^{*} = \arg\max_{a\in A} 2\arctan L^{*}(a),\qquad \text{act when}\ 2\arctan L^{*}(a^{*}) \ge 1.892 \tag{70}
```

Here L\_ϖ(a) is Eq. 72's last-ball verdict for a path that carries out action a. The example is an illustration. No test in this paper asks for a choice between actions.

**Hurt at a campsite.** A person is hurt while camping and cannot act, say with a broken arm and too dazed to move on their own, and the thinking machine with them is the only one who can. There is no cell signal where it stands. From memory it knows how far away the vehicle is, how far the nearest road is, and, from the sun, which way is north. First it does what it can right away: it keeps the broken arm still with a splint. Then it sees the step that matters most: moving toward the road helps several routes at once. It brings the machine closer to the vehicle, closer to the road, and perhaps into signal, which would open a call to 911. At the road it could also stop a passing vehicle and ask the driver for help, to take the person to a hospital, or to drive to a place with signal. If no vehicle comes, it takes the direction along the road that its memory says reaches the nearest town sooner. Each of these is a new tether spark that opens a route, so telediction picks a step not only for where it goes but for what it lets the machine learn (the value of a step, Eq. 68), and the best step is the one that improves the most routes at once. Its plan: move toward the road, check for signal on the way, call as soon as signal appears, and otherwise keep going to the road or the vehicle. This is a continuous process, not a fixed list of what it needs. Each step becomes the new center (Eq. 67), sparks keep firing until a decision is made, and new sparks start only when more information is needed; in effect the machine writes its own prompt for the next step. The deadline is what stops it sparking forever: if no plan clears the 80 percent act line before the deadline, it acts on the best path it has to get the person to a hospital and says how sure it is (the deadline rule, Eq. 74). Offline, it can only use what it already learned; it cannot find a road that is not in its memory. Like the hospital example, this is a motivating case, not a tested result. Machines have learned to move: they backflip, see obstacles and steer around moving things, and that is a real achievement. The next step is a machine that thinks, one whose surroundings shape how it reasons, so that it decides what to do and not only how to get there. Here that means picking the best course of action available at the time, none of them perfect, with no manual to look up; continuing beats waiting for perfection (Section 1.2).

The walk goes on as a loop, each step a new center. At the road it re-centers and re-picks (Eq. 67): still no bars, and no vehicle in either direction. Left or right is below the act line, so the deadline rule (Eq. 74) has it act on its best lean, the side that looks more lived-in. With the arm splinted, it is safe to help the person along that way; it would not move someone with a suspected neck or back injury. Seeing people opens new routes, so the next center is the nearest place with people, a restaurant. There it explains the situation, someone lends a phone, and it calls with exactly what happened and where they are, so help comes to pick them up. At each center fresh sparks opened only the routes the next step needed, until the decision was made.

The rule runs on the same pi scale as every verdict. Start with the anchor ball k\_0 that the anchor rule picks. A path ϖ is a chain of tethered balls; c\_ϖ is the question's context plus the evidence picked up along ϖ. At each step, every path in the beam B\_n is extended by each forward neighbor k in N⁺(last(ϖ)) with tether strength at least a\_min, and the extension is scored by how much k matters now:

```latex
s(\varpi \oplus k) = \Big(1 - \frac{x_k(c_\varpi)}{\pi}\Big)\cdot T_{\mathrm{last}(\varpi),k}\cdot p_k(c_\varpi) \tag{71}
```

where x\_k(c\_ϖ) is k's salience given what the path has picked up, so 1 − x\_k/π is near 1 for a ball that matters now and near 0 at the outer edge, T the tether strength and p\_k(c\_ϖ) the ball's learned correctness in that context. The beam keeps the best three and drops the rest, and each path's certainty is read at its last ball, as for any chain question (Section 8.13):

```latex
B_{n+1} = \operatorname{top}_{3}\,\{\varpi\oplus k\}\ \text{by}\ s,\qquad L_\varpi = \hat L_{\mathrm{last}(\varpi)}(c_\varpi),\qquad \psi_\varpi = 2\arctan L_\varpi \tag{72}
```

Here L̂ at last(ϖ) is the rolled-up log-odds of the path's last ball in the context c\_ϖ, from its own beads (Eq. 45, step M3), so a path does not grow more certain just because it has more balls on it; a path still at the anchor reads the anchor ball's verdict. The path score s and the product of Eq. 64 rank paths; neither is the verdict. The forward beam's test runs (600048 to 600050) used an earlier form that added the weighted log-odds of every ball along the path; their scores are not in Table 1. The walk stops at the first step where the judge's combined certainty clears the act line, and the best path's last ball is the answer. With one galaxy in play this is simply the best path in the beam:

```latex
L^{*} = \sum_{g\in G_q}\frac{w_g}{\max_{g'} w_{g'}}\,\max_{\varpi\in B_n^{(g)}} L_\varpi,\qquad \text{stop when}\ |2\arctan L^{*}| \ge 1.892\ (p = 0.80),\qquad |\Psi| < \pi\ \text{always} \tag{73}
```

**Deadline.** A thinking machine with no help cannot wait forever. If no path clears the act line by the deadline t\_D, the walk stops there, acts on its best path, and states how sure it is by reporting |Ψ| below the act line, so the answer is marked as a lean, not a verdict. Without a deadline (t\_D = ∞) the rule above is unchanged. Acting on the best answer in hand when time runs out is the idea of anytime algorithms (Dean and Boddy, 1988); what is new here is that the answer carries its certainty on the pi scale.

```latex
n_{\text{stop}} = \min\{\, n : |2\arctan L^*_n| \ge 1.892 \ \text{or}\ t_n \ge t_D \,\}, \qquad \text{report } a^* \text{ and } |\Psi_{n_{\text{stop}}}|, \ \text{flag BELOW\_ACT if } |\Psi_{n_{\text{stop}}}| < 1.892 \tag{74}
```

The deadline leaves one risk in place: a path can clear the act line early and still be wrong, so the test reports early-stop errors beside deadline stops.

If no path clears the act line by the hop limit h\_max, the best path is returned and marked as below the act line, as any verdict would be. The beam width 3 and the 80 percent line are defaults, tuned on the practice slice like every other setting.

Teleforge in these terms: the Tether Walk test's T2 kind (what holds after k steps) runs the same forward rule with a beam of one and a fixed number of steps. Meeting in the middle (Section 11.4) does not apply to telediction, since telediction lays its own path back from the goal it looks toward; meeting in the middle stays only where a question gives an endpoint, so that the retrodiction path can walk back from it (Section 11.4), and it is tested as an arm.

Prior art: keeping the best few partial paths and dropping the rest is beam search, first used in the Harpy speech recognition system (Lowerre, 1976, PhD dissertation, Carnegie Mellon University). What is new here is what the beam ranks by (salience given the evidence picked up so far, over a memory whose addresses move with time and context) and when it stops (certainty on the pi scale, not a goal or a fixed length). A known risk, which the test suite checks: a path can clear the act line early on a confident but wrong ball, so the test reports how often the first path to clear the line was wrong.

```latex
H^{*} = \arg\max_{H \in \mathcal{H}(z_q)} \; s_q \, \Psi_H(z_q), \qquad d_0 = \arg\max_{k \in N^{+}(k_{\mathrm{now}})} \; T_{k_{\mathrm{now}} k}\, \mathrm{fit}(k, H^{*})\, p_k(c) \tag{75}
```

Here k\_now is the asker's present state and z\_q the question's frame. ℋ(z\_q) is the set of Teleholes that the agreeing spheres in view of k\_now define in that frame (Section 11.6), Ψ\_H(z\_q) is each one's rolled-up verdict, and s\_q is the side the question reads from (+1 or −1), so H\* is the Telehole that is strongest on the question's side. N⁺(k\_now) is the set of balls tethered to k\_now at or above a\_min whose evidence is dated no earlier than k\_now's, T the tether strength, fit(k, H\*) how well ball k points toward H\*, and p\_k(c) ball k's probability in the frame. The first step d\_0 is the start of the Teleway toward H\*; teleforge then walks it (Section 11.6). This is the same three-step act: telediction looks forward to H\*, the Telehole the agreeing spheres in view already point to (not a guessed goal), reads each candidate step back from that future point through fit(k, H\*), and teleforge moves forward from k\_now. If ℋ(z\_q) is empty or no tethered ball clears a\_min, telediction names no first step and the verdict reads as below the act line. The Tether Walk test's best-pick score (Section 13.5) measures this choice: at each step, was the pick the best the clues at that moment allowed.

**The contrast with Monte Carlo.** Monte Carlo methods estimate an outcome by drawing many random samples from a model of the process (Metropolis and Ulam, 1949; Metropolis et al., 1953; Hastings, 1970). The machine in the hospital example still uses what it holds right now; what it lacks is a model of the new place to simulate, and that is what Monte Carlo planning needs. Telediction and teleforge move forward from now, toward a goal never experienced. To look back, Telesight walks the same tethers from an earlier anchor, the retrodiction path (Section 11.3), without sampling. This paper does not claim that they beat Monte Carlo methods, and the Tether Walk test has no Monte Carlo arm.

Retrodiction is the standard term for inferring an earlier hidden state from later evidence. Here it has no method of its own: it is the retrodiction path, the same tether walk with the anchor set at the earlier date in question and walked backward in time (Section 11.3). It is scored on the Tether Walk test's backward items, all labeled T4 (T4a the cause questions, T4b the retrodiction path; Section 13.5).

### 11.3 Teleforge

Teleforge moves forward along a Teleway toward a Telehole, one best pick at a time. From where the system stands, it takes the best next step that the tethers and clues allow, then the best step after that. In principle it never stops, because the Telehole is never reached (Section 11.6); in practice each walk ends at the stop rule or the hop limit h\_max. A candidate:

```latex
\begin{aligned} k_{n+1} &= \arg\max_{k}\ f(k \mid k_n), \\ f(k \mid k_n) &= \begin{cases} T_{k_n k}\, p_k(c) & \text{tether exists} \\ \phi\, \mathrm{fit}(k, z_q)\, p_k(c) & \text{forged step} \end{cases} \end{aligned} \tag{76}
```

Here k\_n is the ball reached after n steps, f is the score of the next step, p\_k(c) is ball k's probability in the frame, and ϕ, between 0 and 1, is how much a forged step counts next to an earned tether. A forged path is not a tether. Tethers stay what they were: links between beads, balls and spheres that have been lived and earned. A forged path is a guess about what lies ahead. A forged step counts for less than an earned tether until a vote confirms it; once confirmed, it can become a tether.

**Retrodiction path.** Teleforge moves forward only. Looking back uses the same tether walk: set the anchor at the earlier date in question, for example the date of an endpoint a forward walk found, then walk the tethers backward in time along the clues, possibly through other spheres, to where things started. The paper calls this the retrodiction path. It is not a separate method and it does not sample past runs. Walking backward has always been retrodiction. Naming the backward walk this way gives telediction its context. The retrodiction path is designed to rebuild a past process that no document states, and it is the method behind the paper's second claim (Section 11.6). Test: a replay that uses only evidence dated no later than the anchor, scored on the retrodiction path items (T4b) of the Tether Walk test (Section 13.5).

### 11.4 Where they meet

```latex
\mathcal{F}_n \cap \mathcal{B}_m \neq \varnothing, \qquad w(\text{path}) = \prod_{\text{forward steps}} f \ \cdot \prod_{\text{backward steps}} T \tag{77}
```

Here F\_n is the set of balls teleforge reaches in n forward steps from the present, B\_m the set that the retrodiction path reaches in m steps back from an anchor at an earlier date, and w the weight of a path through a ball they share. Telediction never moves backward; it reasons back from the future point to lay the path, and teleforge then walks forward (Section 11.2). Where the two meet, the design expects a path that neither found alone (untested, Section 11.5). In short, telediction and teleforge, the two words I coined, are meant to make memory creation continuous. The meet-in-the-middle idea itself is known in search and planning research as bidirectional search (Pohl, 1971). What this paper adds is what the meeting searches over: a memory whose addresses, shares and verdicts move with time and context.

Because telediction lays its own path and teleforge walks it (Section 11.2), telediction does not meet a second walk by itself. Meeting in the middle happens only when a question gives an endpoint: the forward walk from the anchor meets the retrodiction path walked back from that endpoint.

### 11.5 What to test

On questions whose answer needs a chain of steps (multi-hop questions), compare three arms with the same compute: telediction alone, teleforge alone, and both meeting. A loss for "both" against the better single arm counts against the idea.

### 11.6 Teleways and the Telehole: rebuilding a path from its destination

My second claim is about mathematics in general, not only memory. Forward methods predict where a process goes. This method starts from where it ended. Telediction aims and teleforge moves forward along a Teleway, one best pick at a time, until the clues settle on an endpoint E. The retrodiction path then sets the anchor at E's date and walks back, choosing at each step the earlier ball that best explains the next, until it reaches a starting point. The clues on that path need not sit in the sphere where the search began; the walk crosses spheres along tethers. The forward walk is teleforge, and the walk back is the retrodiction path, the same tether walk run backward in time, not a separate method.

```latex
\begin{aligned}
\text{teleforge:}\quad & k_0 = k_{\mathrm{now}}, \qquad k_{n+1} = \arg\max_{k \in N^{+}(k_n)} T_{k_n k}\, \mathrm{fit}(k, H^{*})\, p_k(c), \qquad t(k_{n+1}) \ge t(k_n) \\
\text{retrodiction path:}\quad & t_a < t_{\text{now}}, \quad k_0 = B(t_a), \qquad k_{n+1} = \arg\max_{k \in N^{-}(k_n)} T_{k_n k}\, \mathrm{fit}(k, H^{*})\, p_k(c), \qquad t(k_{n+1}) \le t(k_n), \qquad \text{beads with } t_o > t_a \text{ not read}
\end{aligned} \tag{78}
```

Here k\_now is the asker's present state and H\* the Telehole that telediction aims at (Section 11.2). On the retrodiction path, t\_a is the anchor date, earlier than now, B(t\_a) the ball the anchor rule picks at that date (for the second claim, the endpoint E the forward walk settled on, taken at E's date), and H\* is the earlier state the question asks for. N⁺(k\_n) is the set of balls tethered to k\_n whose evidence is dated no earlier than k\_n's, and N⁻(k\_n) the set dated no later. The teleforge line is Eq. 76's tethered branch aimed at a Telehole: it adds the goal's fit, fit(k, H\*), and keeps time order on dated evidence; Eq. 76's forged branch is not used in either direction here. The score T · fit(k, H\*) · p\_k(c) is the same in both directions, so each step is the best pick the clues at that moment allow, which is what the Tether Walk test's best-pick score checks. On the retrodiction path, beads whose arrival time t\_o is later than t\_a are not read, the same arrival filter as the speed of information (Section 3.4). The walk stops when the next step no longer raises |Ψ| by more than the practice-slice tolerance, or at the hop limit h\_max. It comes ever closer to the event horizon and never crosses it, so |Ψ| < π.

**Teleways.** A Teleway is one of many infinitesimal routes between spheres that agree, leading toward a Telehole. It does not sit inside any one sphere and belongs to no quadrant of a sphere's address. It sits at the galaxy level, between the spheres whose verdicts agree, and it exists only relative to those spheres: it is their shared decision. It sits somewhere in the galaxy where a group of spheres agree, and they circle around it. A Teleway runs along the strong tethers between the agreeing spheres (Section 8.6), so the tether walk is how a subject travels it.

**The Telehole.** The agreeing spheres create a Telehole: the point they agree on, which pulls every Teleway toward it but is never reached. Teleways circle a Telehole without crossing its event horizon, the edge at plus or minus pi that no finite evidence reaches. A subject that has never experienced the Telehole still moves toward it by aiming along a Teleway. It finds rather than searches: it knows the Telehole can be found, so it never sweeps the galaxy looking for it.

A Telehole has a sign, and the sign is read per view, by the same rule as bright and hollow (Section 5.3). For the question's frame z\_q and the set 𝒜 of agreeing spheres:

```latex
\Psi_H(z_q) = 2\arctan L^{*}_{\mathcal{A}}(z_q), \qquad s_H = \operatorname{sign}\Psi_H(z_q), \qquad 0 < s_H\,\Psi_H(z_q) < \pi, \qquad \pi - s_H\,\Psi_H \approx \frac{2}{|L^{*}_{\mathcal{A}}|} \ \text{for large } |L^{*}_{\mathcal{A}}| \tag{79}
```

Here a sphere S belongs to 𝒜 when its own verdict ψ\_S(z\_q) clears the gate (|ψ\_S| ≥ 0.942) on the same side as the others; L\*\_𝒜(z\_q) is the rolled-up log-odds of those spheres read in the viewer's frame, by steps M5 to M7 of the master equation (Section 8.13); and s\_H is the Telehole's sign. A positive Telehole (s\_H = +1) sits toward +π and a negative one (s\_H = −1) toward −π. Neither is ever reached: more agreeing evidence brings a Teleway closer to the event horizon, but no finite evidence crosses it. This is the Principle of relative certainty applied at the galaxy level. The same agreement can read positive from one view and negative from another, so which Telehole a subject circles depends on the view.

**Examples.** The lead example is the thinking machine of Part 1, Section 1 that loses its connection and takes a patient to a hospital it has never seen. The hospital is a positive Telehole that many spheres agree exists. How telediction and teleforge reach it is in Section 11.2. The learner moving toward a job never held (Section 11.2) is the same case. A company sliding toward bankruptcy shows a negative Telehole: analysts, lenders and the share price agree it is failing, and its holders circle that outcome without ever being certain it lands.

Picture the galaxy this way: solid spheres on one side agree on a positive Telehole and hollow spheres on the other side agree on a negative one; spheres that agree with neither take no part. Each Teleway curves in toward its Telehole and closes on the event horizon without crossing it. A subject that has never seen the Telehole aims along a Teleway rather than searching the galaxy.

**How it is tested.** Telediction and teleforge both move forward from now: telediction picks the aim and the first step toward a Telehole, and teleforge walks the Teleway. The retrodiction path, the second claim, walks the same tethers backward in time from an anchor at an earlier date and rebuilds the whole path back along a Teleway. None of these is a proven result. The telediction, teleforge and retrodiction path items of the Tether Walk test (Section 13.5), scored by the best-pick score, are built to check them against the outside methods. The Telehole's sign has no test of its own; it is a read-out of the roll-up (Section 8.13).

## 12 The person's own memory: how it learns and grows

### 12.1 The Lego sphere is the person's world

The Lego sphere is the user's world: the user's interaction with the model. It is built from many curved blocks, each bent to fit the topic, illustrated as a sphere, such as one block for the person's job context. Blocks can move, some toward the top and some toward the bottom, and the sphere grows and shrinks. It is called a Lego sphere because it is made of separate blocks that fit together into a round shape, even though the blocks themselves are not round. I note that this resembles how recommendation systems group a person's interests.

### 12.2 Transient spheres are rented; the Lego sphere keeps what holds

Each question opens one transient sphere (Section 6.3). The Lego sphere is the one place answers are reconciled to. As a candidate:

```latex
\text{reconcile } q \text{ into } U \iff |\psi_S(z_q)| \ge \psi^{*}_U, \qquad \psi^{*}_U = 1.892 \ \ (\text{the 80\% bar}) \tag{80}
```

Here U is the person's Lego sphere, ψ\_S(z\_q) the verdict of the transient sphere for question q in its frame, and ψ\*\_U the person's certainty bar. What is reconciled is the ledger entry, with its frame, not a copy of the transient sphere. A person's bar is 80% by default, which a person may raise but not lower (Q23 in Section 14.3).

**Test of the whole loop.** The test suite adds a simulated-user arm, W23: one practice month replayed in date order, one question at a time, with sleep (Section 12.6) run each night. It is the test for the Lego reconcile above, the balance cap (Section 12.3), promotion with one user (Section 12.7), the breakaway sphere and the birth of a record, illustrated as a ball (Section 12.8), and the order of the sleep steps (an order ablation).

### 12.3 The sphere stays balanced

The sphere has to stay balanced. No one period of a person's life should crowd out the rest. Time is not an axis, so the periods are read from ledger dates. A candidate cap that runs beside dilution:

```latex
M_j \leftarrow M_j \cdot \min\!\left(1,\ \frac{Q_{\max}}{\sum_{k \in \Pi(j)} M_k}\right), \ \text{then rescale so } \sum_j M_j = 1 \quad \tag{81}
```

Here Π(j) is the period ball j's evidence falls in (by ledger date) and Q\_max is the largest share any one period may hold. How it works with drift and the coin toss is a test question.

### 12.4 Where it lives

The person's sphere sits on the person's device or in the cloud: device first, with a cloud backup in case the device is lost.

**Tie.** Where it lives is a deployment choice, not a part of the model: no equation reads it, and every rule here runs the same on a device or in the cloud. It matters for privacy (Section 12.7) and for keeping the ledger safe. Nothing to test.

**Embed, walk, hand off.** ILM is the walk. A small off-the-shelf embedding model turns text into a place in the sphere; that is the way in, not the layer. The walk is the ILM layer: picking domains, illustrated as galaxies, firing tether sparks, scoring on the ±π scale and telediction, which are the master equation's steps M0 to M8 (Eq. 57 and 59). The reader, a transformer or decoder model, takes the handoff and sits outside the layer; ILM only gives it a smaller, better set of evidence to read. ILM replaces plain RAG retrieval rather than sitting on top of it. It adds no trained network of its own (no MLP), because the S curve is a formula. This idea has no equation of its own, because it states where the layer starts and ends, not how it scores. The CPU-only claim applies to the walk alone; the embedding model and the reader keep their own hardware needs. That claim has no equation either, because it is about hardware.

### 12.5 Feedback mass and the community vote

**Not tested.** The community vote, and the feedback mass it would add, runs in no test arm.

The person's next response is read as a probability of how acceptable the answer was (Section 5.1), and it strengthens mass along the trail, in the way page rank does: by how the answer served the person's first request. Only users who responded are counted. Users vote through how they interact, so the community decides, not any one person. One person cannot fake a vote with one account but could with many fake accounts. So each vote's weight comes from that account's track record, the way link-ranking methods learned to resist link farms, together with a minimum number of users:

```latex
w_v = \frac{\alpha_w + r_v}{\alpha_w + \beta_w + n_v} \qquad \tag{82}
```

Here n\_v is how many past votes the account has cast, r\_v how many of them later held up in the ledger, and α\_w and β\_w are prior counts so a new account starts low. A next response is a noisy signal, because users often leave without saying anything.

**Tie.** The vote enters the model in one place: the ledger entry e of Section 5.1, where a\_v (read by the fixed classifier of Section 5.1) gives s\_v and w\_v weighs it. From there it moves bead probabilities (Section 5.1), ball mass (Section 4.2), tether strength (Section 8.2) and, for a shared sphere, promotion (Section 12.7). The 80% and 67% figures are my examples, not settings. Test: the test suite's USER\_VOTE stand-in.

### 12.6 Sleep reconciliation

The ledger reconciliation is like the way I process information into memory while I sleep. By day the model only records; in a batch it applies the day's ledger in a fixed order:

```latex
U_{d+1} = \mathrm{Promote} \circ \mathrm{Balance} \circ \mathrm{Oort} \circ \mathrm{Drift} \circ \mathrm{Rank} \circ \mathrm{Dilute} \circ \mathrm{Credit} \circ \mathrm{Confirm}\,(U_d,\ E_d) \tag{83}
```

Here U\_d is the person's sphere after cycle d and E\_d the ledger entries since then. Confirm updates each bead's p\_i(c) per frame (Section 5.1), which may flip a piece of evidence, illustrated as a bead, in that frame or make a ball read hollow there, and updates the ball offsets b\_B (Section 3.3); Credit scores beads and balls on beads lit at the gate only (Section 5.1); Dilute moves mass shares (Section 4.2); Rank picks the bottom 20% of beads and balls (Section 4.8); Drift applies the relative half-life (Section 4.8) and moves salience (Section 10.5); Oort marks a ball that reached the Oort edge as dormant and freezes its mass (Section 4.7); Balance applies Section 12.3; Promote applies Section 12.7. The order is a design choice. This mirrors what memory research describes as consolidation in sleep; it is an analogy, not a claim about brains. Reconciliation runs nightly, and also when the ledger fills.

Relevance is mass, and only balls carry it. A ball grows when it predicts well; its share of the sphere is capped so no one ball crowds out the rest, and nothing is deleted. A bead is an infinitesimal point with no size and no mass; its one value is its verdict on the pi scale. Weak beads fade on a half-life but are never erased, and balls at the far edge rest in an Oort cloud until a question calls them in. A bead's verdict depends on context: proven wrong in one frame, it leans toward minus pi there, while it may stay right in another. Bright or hollow (whether a lean helps the goal or works against it, Section 1.1) is read per question and frame, never fixed to a ball or a bead. The user's next response is read as a vote, kept in the ledger with its context, and applied in a batch, the way memory settles in sleep (Sections 4 and 5).

**Overnight consolidation and the experience layer.** A thinking machine is not only its billions of parameters. On top of the base model, which knows the world, sits a second layer, the experience layer, which knows its own home, its people and what has worked for it. The experience layer is filled by overnight consolidation, the nightly reconciliation of the ledger described in this section, much as sleep is thought to settle the day into long-term memory (the complementary learning systems account of McClelland, McNaughton and O'Reilly, 1995). The general idea of a lasting layer over fast memory is old, and AI memory layers are an active field today. What this paper puts forward is one specific form: an experience layer placed in space and time, built through overnight consolidation, owned by the person, and carried across engines. By day, what a session learns lives in day memory: the transient sphere and the day's ledger. Overnight it is settled into the experience layer, whose home is the record store itself (the balls and beads), not weights tied to one model, so the experience stays with the person when the engine changes. Only records that have proven themselves, high on the S curve, gain lasting weight, and a record that gains it can still drift on its half-life. A small learned layer could be rebuilt from the record store for any engine. The experience layer does not wait to be perfect before it keeps something: continuation over perfection. This is how the thinking machine inside the burning house knows the house is its home. It is a claim for the tests, not a measured result. Overnight consolidation is also where new records and topics can form. When two topics keep answering together, consolidation can form a joined topic, as when a family is seen as the union of both parents' topics (their spheres), while each source topic stays as it is. The join is a way of looking, not a second physical copy: closing one eye shows one parent's topic, and both eyes open show the union. This, too, is a design for the tests to check. What a thinking machine was brought up on (its home, its people and its context) lives in this layer, and none of it can be placed except in space and time. That is why, once the model is set aside as only the engine, space and time are all that remain. How a thinking machine decides and acts on what its experience layer has learned, the drive to act, is the subject of a companion paper in progress, which will follow this one. The invitation at the end of this paper covers it too.

**Selective, not a nightly download.** Overnight consolidation is not a bulk download of new data each night. Only records that have proved themselves near this machine's own center, by salience and by where they sit on the S curve, gain lasting weight; the rest stay far out, or rest in the Oort cloud, until a question calls them in. A thinking machine in Virginia Beach does not pull last night's Sydney sports result into its center. Adding everything every night would only bury what matters under what does not, and cost the reader more tokens on every question. This is a design choice for the tests to check, not a measured result.

### 12.7 Shared spheres: the Python example

When many users contribute to one sphere through the ledger, everyone can gain. My example: the Python sphere would hold the vulnerability context across time, so a Python user would get the latest information (untested), and another language is easy to pick up because it sees 10 different spheres. A chain moves into the shared galaxy only when it holds up across many users. As a candidate:

```latex
\text{promote chain } \gamma \iff n_{\text{reuse}}(\gamma) \ge n_r \ \wedge \ n_{\text{users}}(\gamma) \ge n_{\text{share}} \ \wedge \ |\psi_\gamma| \ge \psi^{*} = 1.892 \quad \tag{84}
```

Here n\_reuse is how often the chain γ was used again, n\_users how many distinct users it held up for, n\_share the minimum user count, and ψ\_γ its rolled-up verdict. The same rule, with one user, decides when a transient sphere's chain becomes a real sphere in the person's world. A shared sphere needs the minimum user count before anything is promoted, so one bad or planted tether cannot spread to everyone, and the count also helps protect privacy.

### 12.8 How memory grows

**Birth of the bead.** New information arrives as a bead. Beads can cause a new ball, and balls a new sphere, without anyone building them by hand. My example: the birth of a baby is a bead, "baby born" is the ball, and a parent's world is the sphere. A new ball or sphere is born when questions keep reaching across three levels together. As a candidate:

```latex
\text{new ball} \iff C_{abc}(W) = \#\{\, q \in W :\ q \text{ lifts bead } a,\ \text{ball } b,\ \text{sphere } c \text{ together} \,\} \ge n_{\text{birth}} \quad \tag{85}
```

Here W is a window of recent questions and n\_birth the count that triggers a birth. I read this as the same kind of rule used to promote a chain (Section 12.7), not a separate threshold.

**Tie.** A fresh bead starts at the prior counts of Section 5.1, so p is near one half and ψ near 0: a coin still spinning (Section 2.5). It is placed by the placement rule of Section 2.4. Test: the simulated-user arm W23, which counts births and the questions that caused them. The free parameter n\_birth is set on the practice slice.

**Born balls stay.** Once born, a ball or sphere stays, and it drifts further away. This follows from mass being conserved: a born ball that goes unused drifts out like any other, but it is not dissolved.

**Breakaway sphere.** Items asked about together in a similar context gather into one nearby ball, such as "what baby needs" for a bottle and a baby bed. "Baby born" becomes a second ball. As more such balls appear that cannot fit in the father's or the mother's sphere, they have to jump out into a sphere of their own. The bead-level signal is the failing borrow test of Section 5.5. Tethers back to the parents' spheres stay, so the family link is never lost.

**Tie.** The breakaway sphere reuses the split rule of Section 8.5 one level up: a group of balls whose affinity to the rest of their sphere stays below 0.25 for three answers in a row leaves to form its own sphere, keeping tethers back. The bead-level trigger is a\_iB of Section 5.5. Test: the simulated-user arm W23, with breakaway on and off.

**Family union and the one-eye view.** A family is the union of both parents' spheres, and the view depends on the viewpoint:

```latex
S_{\text{view}} = \begin{cases} S_F \cup S_M & \text{both eyes} \\ S_F & \text{one eye} \\ S_M & \text{the other eye} \end{cases}, \qquad M_j^{F} = M_j\, \frac{T_{jF}}{T_{jF} + T_{jM}}, \quad M_j^{M} = M_j\, \frac{T_{jM}}{T_{jF} + T_{jM}} \tag{86}
```

Here S\_F and S\_M are the father's and mother's spheres, and for a ball j in the union, T\_jF and T\_jM are its tether strengths to each parent, so its mass is split by how strongly it is tied to each. In the spotlight design, the viewpoint picks which sphere's tethers light up.

**Tie.** In the union a shared ball is counted once, because log pooling (Section 7.4) would otherwise count the same beads twice. The one-eye view is the same union restricted to one parent (Section 3.7). This part is stated in the paper only; no test data has two parents' spheres.

## 13 Tests

The systems this section compares against (BM25, dense retrieval and the outside systems) are reference points that show where a new approach stands, not rivals to beat or a leaderboard. The public benchmarks are BEIR (Thakur et al., 2021), TimeQA (Chen et al., 2021), HotpotQA (Yang et al., 2018), LoCoMo (Maharana et al., 2024) and LongMemEval (Wu et al., 2025). The in-house reference points are BM25 (Robertson and Zaragoza, 2009) and dense retrieval with the bge-m3 embedder (Chen et al., 2024). All results in this section are initial results from single runs, reported as the tests showed them; they have not yet been confirmed by repeat runs.

### 13.1 What has been run

The results are those of Part 1, Table 1, from the runs of 19 and 20 December; Part 1, Sections 3 and 5 set them out.

**How the Table 1 numbers are computed.** The best-pick rate is the share of held-back steps at which the pick was the best the clues at that step allowed, judged by an oracle given the same clues (Section 13.5); the headline uses questions two or three hidden steps deep. The ratio in the Result column is Telesight's rate divided by the reference point's: 98.8 ÷ 56.5 ≈ 1.7 and 88.6 ÷ 40.4 ≈ 2.2. Tokens saved is one minus the tokens handed to the reader divided by the tokens a long-context reader is given: 1 − 962 ÷ 37,240 ≈ 97% on LoCoMo and 1 − 1,865 ÷ 109,247 ≈ 98% on LongMemEval\_S; on TimeQA it is measured against the question's whole document. Every difference is in points, Telesight minus the reference point, with a paired 95% bootstrap interval over questions; a result is a tie when that interval includes zero. Each setting was tuned on the practice slice and frozen before that run scored any held-back question.

### 13.2 What can be tested now

A test plan compares four arms with the same compute: spotlight lift with the roll-up, the same with the ball-started tether walk, dense retrieval, and dense retrieval with a plain recency decay. Datasets with dates: TimeQA, and the dated parts of LoCoMo and LongMemEval, with HotpotQA as a control. Settings (window widths, gate τ, discount ρ, hop limit h\_max, first band) are picked on a held-out split, never on the test set. Extra measures:

- the share of answers found inside the first band;
- whether old facts past three sigma on salience are still found when asked for by time;
- how often the topic, illustrated as a sphere, declines to act (|ψ\_S| < 1.892) and how often it was right to;
- ablations on the same splits: drop the context frame (a 2D run on salience and learned correctness only), drop salience, drop learned correctness (all equal), and swap learned correctness for abstraction depth.

In a first run the masses start equal and the ledger is empty, so certainty can come only from agreement among pieces of evidence, illustrated as beads, inside each record, illustrated as a ball. The ledger loop itself is not tested there.

### 13.3 What would count as a win or a loss

- **Win:** the lift with the roll-up and the walk beats dense retrieval with recency decay on the dated sets by a margin that holds across seeds, and does not lose the control.
- **Loss:** it ties or loses to dense retrieval with recency decay. A tie means the extra structure buys nothing in accuracy on these sets; Part 1, Table 1 still reports such results as ties, with their token savings beside them.
- **Loss for "mass is conserved":** old facts past three sigma are found less often than with plain retrieval.
- **Loss for the ball-started walk:** the walk arm does not beat the arm without it at the same compute.
- **Loss for telediction and teleforge meeting:** the combined arm does not beat the better single arm on multi-hop questions (Section 11.5).

### 13.4 What cannot be tested yet

- Feedback mass, the community vote, elastic recall, the settling point and sleep reconciliation need query logs with real follow-up responses, or simulated users.
- The Lego sphere balance and shared spheres need data from many users.
- The context flip needs test sets with more than one frame per question; current sets have one.
- Birth of the bead, breakaway spheres and the family union need a stream of new information over time.

Until these are tested, they are hypotheses.

### 13.5 The Tether Walk test and fair comparison

The Tether Walk test is described in Part 1, Section 4. Its four kinds carry these labels in Part 2 and in the test files: T1, the goal questions (telediction); T2, the forward questions (teleforge); T4a, the cause questions (retrodiction); and T4b, the past-process questions (the retrodiction path). Every kind, T4a included, has its answer k hidden steps away, and the headline counts k of 2 and 3 for all four kinds. Two details sit outside that description. A leak check removes any question the reader can answer with no memory, and the best-pick rate is judged by an oracle given the same clues at that step; answer F1 is reported only, never used as a bar. The test exercises the tether walk (Section 8), the spark walk and anchor reconcile (Section 8.6), telediction and teleforge (Section 11) and the call-in from cold storage, illustrated as the Oort cloud (Section 4.7). The code, test scripts, settings and results for every test will be published with the benchmark at github.com/telesight-lab/telesight.

**Input parity.** A new method may miss a signal that other tools use, so the comparison has to be fair without tuning to the test. Every system in a comparison, Telesight, the in-house baselines and the outside reference systems, reads the same inputs. Each stored item is rendered once into the same text: a header with the date, place and speaker where the data has them, followed by the item itself, and each reference system also gets those values in its own date, group or tag fields where its published interface has them. Where a benchmark gives the date a question is asked, every system's query begins with that date. Image captions in LoCoMo, both speakers' turns in LongMemEval and document titles in BEIR and HotpotQA reach every system in the same form. Labels that name a question's kind or point at its answer (HotpotQA type and level, the LongMemEval question type, the LoCoMo category and evidence, and every supporting-fact and answer-session field) are read by the scorer only, and Telesight never picks a method by them. Every system uses the same reader, the same bge-m3 embedder, ten items passed to the reader and the same context length. Fairness is also checked in the other direction: Telesight tunes its own settings, the speed of information among them, on a practice slice, while the reference systems run at their published defaults and call the reader at index time. So the Tether Walk test adds Telesight at untuned defaults beside the reference systems, and every run logs, per test and per system, each field fed and each field held back.

**Feature parity.** Input parity makes sure every system reads the same data. Feature parity asks the next question, whether Telesight uses every signal that the published memory systems use, such as Mem0 (Chhikara et al., 2025) and Zep (Rasmussen et al., 2025). The table lists those features, who uses them, and whether ILM has them. Where one was missing and cheap, it was added to the model as a named feature, fixed before the final run scored any held-back question, and tested on the held-back questions in that run. What is still missing is reported as missing.

| Feature | Used by | In ILM |
| --- | --- | --- |
| Session date and recency | Zep, LongMemEval paper, Letta (Packer et al., 2023) | Added in Telesight v5.2, the model version run on 20 December (recency weight on each item's date) |
| Time range in the question narrows the search | LongMemEval paper (time-aware query expansion) | Added in Telesight v5.2 |
| A newer fact replaces an older one | Zep, Mem0 | Yes (out-of-date bead rule), used in the order |
| BM25 and dense search together | Zep | Added in Telesight v5.2 (fused anchor) |
| Turns stored as separate items | LongMemEval paper (session decomposition) | Yes (turns are beads) |
| Entity links and a graph walk | Zep, Mem0 graph, HippoRAG 2 | Yes (tethers) |
| Facts or keywords extracted at index time | LongMemEval paper, Mem0, A-Mem (Xu et al., 2025) | Missing |
| Cross-encoder reranking | Zep | Missing |
| Session or community summaries | Zep, Letta, LoCoMo | Missing |
| Chain-of-Note reading prompt (Yu et al., 2024) | LongMemEval paper | Missing (would change the reader for every system) |

Two more features are part of Telesight v5.2: salience (the model's own measure of what stands out right now) can weigh the search order, and a fact said again in several sessions is kept once with all its dates. In the runs of 20 December, cross-validation on the practice slice kept salience only on LongMemEval\_S and set it to zero on every other test. The run that tests Telesight v5.2 on LoCoMo and the LongMemEval\_S held-back questions was the final run of 20 December, which also ran the full Tether Walk (Part 1, Table 1).

## 14 Limits and open questions

### 14.1 Limits

**Default of four domains, illustrated as galaxies (untested).** The claim that, at the default, at least 80% of questions need four galaxies or fewer (Section 8.11) has not been tested, nor has the per-use-case setting, such as eleven or twelve for coding. Four is a design choice from my 80/20 thinking, and the ceiling sweep of Section 8.11 is its test.

**Coordinate cache and sphere cache, the cache of topics, illustrated as spheres (untested).** The paper's claim that context, the time frame, the coordinate cache and the sphere cache together answer about 80% of questions in the first round, with no extra rounds (Section 8.11), has not been tested. It applies once a user has history; a new user has no cache yet. How many domains, illustrated as galaxies, cover 80% of a user's questions is a measurement, not a target. Also untested: how well the context gate tells a matching question from one outside the cached galaxies.

- **Thin proof.** No public benchmark run so far shows a clear win. The two large gains, anchored telediction on T1 (Section 11.2) and the tether walk's 98.8% best-pick rate (Part 1, Table 1), are on the paper's own generated benchmark, and the full design in this paper has not been run end to end.
- **Many settings.** Window widths, gate τ, discount ρ, hop limit, transient sphere size, reconciliation cadence, drift rate, pull strength, how fast elasticity relaxes, learning rate η and the minimum user count all need values. Each is picked on held-out data, and each is a place where a result could be tuned by mistake.
- **Feedback is noisy.** Reading a next response as a vote assumes users respond. Many do not.
- **Privacy.** A person's sphere and a shared galaxy hold personal context. Permissions on each piece of evidence, illustrated as a bead, and a minimum user count before anything is shared, are design requirements, not solved problems.
- **Metaphor.** The language of galaxies and gravity is a frame. A reader should judge the model by its rules, its equations and its tests.

**Clock units.** Each time constant is its own setting, with its unit stated, so none is read in the wrong unit:

| Constant | What it times | Unit |
| --- | --- | --- |
| h\_s | attention decay (3.2, 10.5) | days of question time |
| ℓ\_T | tether life (8.2) | days of question time |
| T̄\_B, T̄\_S | mean active life of beads and balls (4.8) | days, measured from the ledger, not tuned |
| λ\_t | spotlight time weight (6.2) | per day |
| W | ranking window (4.8) | confirmed questions |
| Δt | velocity step (3.5) | one clock step, set per data set |

The gate τ is a certainty, not a time, which is why the tether life is named ℓ\_T. Test: a consistency check in the test suite that every constant is read in its stated unit.

### 14.2 Design choices

| Question | Choice adopted |
| --- | --- |
| What is mass made of? | Earned weight from feedback; fit to the question is what the lift picks up |
| How often does sleep reconciliation run? | Nightly, and also when the ledger fills |
| Ledger or blockchain? | A ledger with hashes |
| Device or cloud? | Device first, cloud backup |
| Do tethers to the parents stay after a breakaway? | Yes |
| Does a bead that breaks away keep a tether to the ball it left? | Yes |
| Does a union ball count once or twice? | Once in each parent sphere, mass split by tether strength |
| When does a transient chain become a real sphere? | When it is reused and holds up (Section 12.7) |
| How much does a forged step count before a vote? | Less than an earned tether (ϕ < 1) |

### 14.3 Where parts did not fit: answers in force

Each line names a question that came up while the model was built and the answer the paper uses.

| # | What did not fit | Answer used |
|---|----------------------------|--------------------------------|
| Q1 | Salience as a radius, or salience as the x-axis | Keep x as an axis; "drift out" means x rises toward π (Section 3.2) |
| Q2 | Earlier notes gave two dates for the evening call that set the rules | The rules date from 14 December 2026 |
| Q3 | Where the plus or minus pi reading lives once y is learned correctness | Each bead keeps ψ per frame; y is the signed verdict ψ itself (Eq. 13); the sign shows as solid or hollow |
| Q4 | The roll-up weights L by κ, but κ comes from the same p | Keep it as a stated soft gate (Section 7.7) |
| Q5 | One strong ball handed up less than its own probability (0.90 to 0.78) | A lone bead or ball enters with weight 1; each weight is divided by the largest at its level (Section 7.3) |
| Q6 | "Nothing cancels" against a roll-up that sums for and against | Nothing cancels in storage; the answer is a net read from one pole |
| Q7 | Weighing by salience, against a roll-up that does not | Salience orders the lift and search only; votes weigh |
| Q8 | Two answer rules: a spotlight sum and the roll-up | The lift picks balls; the roll-up answers |
| Q9 | A single ρ shrinks every bead, not only duplicates | Discount only near-duplicates among the lit beads, d\_i = ρ to the power n\_i (Section 7.3) |
| Q10 | Gate units: "the 50% zone" means κ = 0 or p = 73% depending on the scale | Gate on certainty κ; τ = 0.3 to start, tuned on the practice slice |
| Q11 | A ball still under the gate after its walk "hands up" but gets zero weight | Show it in the answer as below the gate, with zero weight |
| Q12 | The sphere reaching out on its own sits against the ball-started rule | The sphere asks its weakest ball to walk again, else answers "not sure yet" |
| Q13 | A ball's side against mass as a share of a whole | Shares stay positive; the sign rides on ψ per frame |
| Q14 | Does bad feedback lower a share? | No; it lowers the bead's p in that frame |
| Q15 | Does a wrong answer turn a ball hollow at once, or when its beads cross 50%? | When its rolled-up verdict in the question's frame crosses zero; hollow is read per question |
| Q16 | Does a proven-wrong flip hold in every frame? | Only in the frame where it was proven wrong |
| Q17 | Center of mass weighted by the size of ψ or by mass share | By mass share, as the name says |
| Q18 | Sigma numbers: on x and y together, 1σ covers 39%, not 68% | State the first band as coverage on x and y |
| Q19 | One transient sphere per question or per session | One per question; the session keeps the chain |
| Q20 | Two candidate forms for salience (attention sum, law of motion) | Keep the attention form of 3.2 as the one law; the law of motion is the ablation (10.5) |
| Q21 | Is z stored on a ball or only set by the question? | The ball keeps a context descriptor; z is the question's frame |
| Q22 | Is the coin toss still a pair that grows with testing? | Yes, stored as a pair and read one side at a time |
| Q23 | Is the 80% bar the same for every person? | 80% by default; a person may raise it, not lower it |
| Q24 | Do beads found on a walk join the ball? | For this question only; for good only through the ledger |
| Q25 | Which related memory systems the paper compares with | Mem0, Zep, HippoRAG 2, A-Mem, MemGPT and Chain-of-Note |
| Q26 | Beads have no mass; does mass live only on balls, and is "mass is conserved" about ball shares only? | Yes: ball shares sum to one; each bead keeps only its verdict ψ, read as brightness and sign, and its ledger entries |
| Q27 | Does a ball that fed a wrong answer shrink, or only turn hollow? | It reads hollow for that question only and gains nothing; it shrinks only in the weakest fifth, on its relative half-life (4.8) |
| Q28 | Can a tether walk wake a dormant ball in cold storage, illustrated as the Oort cloud, and is a strong direct match enough to call one in? | Yes to both; the match threshold starts at 0.80 |
| Q29 | Context is a viewpoint; does the question-to-ball fit still count in the lift? | Yes, once, in the lift (Section 3.4) |
| Q30 | What cap stops one ball growing too big? | 20% of the sphere to start, tuned on practice data |
| Q31 | Does "no fading" also cover the time fades of Section 10? | Balls fade on the relative half-life (4.8); time fades follow 10.5 |

### 14.4 Further design choices

Every design question below has an answer. Where an answer here settles a question in the table above, it is the one the paper uses.

1. **ε, the half-life floor:** picked on the practice slice from 0.02, 0.05 and 0.10 of the sphere mean (Section 4.8).
2. **Retrodiction path:** looking back is the same tether walk with the anchor set at the earlier date, walked backward in time; no separate method and no Monte Carlo, tested by a replay that uses only evidence dated no later than the anchor (Sections 11.3 and 11.6).
3. **Sphere spin and brightness versus spin:** left to future work; not part of the model or the tests (Section 2.6).
4. **Anchor and tethers:** the anchor only answers and reconciles; tethers change only at the sleep step through η\_T (Sections 8.2 and 8.6).
5. **Old anchor after a baton pass:** stays tethered and fades by the normal tether rule (Section 8.2).
6. **Right but unused balls:** a record, illustrated as a ball, that is right but unused does not go dormant on disuse. It shrinks very slowly, and only in a busy sphere, toward the sphere's mean mass (Section 4.8).
7. **Name:** spark walk for the process, spark for one tether firing.
8. **Window W:** picked on the practice slice from 20, 50 and 100; 50 on a tie (Section 4.8).
9. **Flip guard:** a ball enters the bottom 20% at the 20th percentile and leaves only above the 25th (Section 4.8).
10. **Walk fan-out and budget:** every tether at or above a\_min fires, but only to the balls each sphere lights for the question; no fixed number of balls or bead reads; narrowing rounds bound the cost (Section 8.12).
11. **Vertical axis:** ψ = 2·arctan L.
12. **Embedder:** bge-m3 everywhere.
13. **Practice-slice tuning:** every grid and its order fixed in the preregistration; each pick logged with the run.
14. **Weights:** shares normalized to sum to 1. Inside each roll-up, every weight is divided by the largest, so a lone bead or ball keeps its own value: a single bead at 0.90 stays 0.90, with no cautious shrink (Section 7.3).
15. **Duplicate discount:** 0.8, compared against 0.6 and 1.0. It falls only on near-duplicates (d\_i = ρ^(n\_i), Section 7.3), never on a lone bead or ball.
16. **Eclipse margin δ\_ecl:** left unset; the eclipse flip is never tested.
17. **Step sizes:** λ from 0.9, 0.95 and 0.99 on the practice slice, with η = 1 − λ by default.
18. **User vote:** runs in no test arm.
19. **Shared spheres:** listed as untested at scale.
20. **Family union:** listed under limits as untested.
21. **Drift out:** the salience place x rises toward π.
22. **Hollow and glow:** read per view.
23. **Ternary:** three states, for, against, or not yet known (Section 1.1).
24. **Tether Walk test chain depth:** up to 3 steps scored; a separate 4 to 5 step arm scored apart.
25. **Tether Walk test reference systems:** published defaults, versions pinned, same reader, embedder and budget.
26. **Tether Walk test judge:** best-pick per step, judged by an oracle given the same clues at that step, plus goal reached (the final answer matches the gold answer), with steps found reported; answer F1 is reported only, never a bar. There is no "completely wrong" (Section 5.3).
27. **Tether Walk test size:** 454 held-back questions at k of 2 and 3; paired bootstrap 95% confidence intervals; worlds added only if an interval is wider than 5 points.
28. **Tether Walk test stranded steps:** reported; the generator is fixed if they pass 5%.
29. **Ledger date t\_j:** the event date of the ball's newest bead lit at the gate (Section 3.4).
30. **Distance hops for the speed of information:** tether hops from the bead's ball to the anchor ball, 0 inside it (Section 3.4).
31. **Telediction with no path:** names no first step; the verdict reads as below the act line (Section 11.2).
32. **Meta loop:** name only. The improvement rounds mirror Telesight itself, where what predicts well grows and what fails fades.
33. **Origin as context:** Section 8.8. Where a spark came from carries its meaning.
34. **Learned galaxy:** Section 8.8, with its equation in appendix row 103. A spark's galaxy is learned from practice, not hand-tagged.
35. **Heads as views:** folded into the multi-galaxy view (Section 8.11; appendix row 109). Parallel tether sparks play the part of attention heads; glow or hollow is read per question.
36. **Memory vs moving:** folded into building on attention (Section 8.9; appendix row 106). Balls and beads hold stored knowledge, like the MLP blocks; tethers do the moving that attention does.
37. **Galaxy-first meaning:** folded into origin as context (appendix row 102). Origin settles a word's meaning before any weighing.
38. **Measured cost:** Tokens and reader time per question against a long-context reader are reported in Part 1, Table 1.
39. **Context layer:** Section 8.9. Space and time together form the layer through which everything is looked at, and it determines the answer.
40. **Galaxy baton pass:** the anchor galaxy changes only when another galaxy answers 4 of the last 5 questions, that is 80% of the time.
41. **Chronotopic Association:** the idea that the network links things by their space-and-time address, which is the context layer (Section 8.9). World War II is a galaxy and its time is read through the context frame z, which carries the time frame (Section 3.4).
42. **Cherry-pick, don't count the basket:** ILM picks only what a question needs, the few balls each sphere lights, instead of reading everything, so its cost is meant to stay flat as the stored context grows. I expect this to cut GPU use and cost; that is a stated expectation, and the token, time and accuracy check against the long-context reader in Part 1, Table 1 is its first test.
43. **Multi-galaxy view:** when a question spans more than one galaxy, each fires its tether sparks in parallel into the same context frame, like attention's heads but split by viewpoint (Section 8.11).
44. **Universe-level judge:** one level above the galaxies, it combines their answers by weights the question's context gives each galaxy; galaxies are not compared or vetted against each other, and a galaxy asked very little gives only that little (Section 8.11; Pearl Harbor example; prior art: mixture-of-experts gating).
45. **Four galaxies by default:** no more than four galaxies are looked at at any one time. Four is a starting number, tuned per use case (for example eleven or twelve for heavy coding, fewer for a narrow domain), and a design choice from my 80/20 thinking that the tests are still to confirm. A round that loses some refills to the ceiling (Sections 8.11 and 8.12).

- **Coordinate cache:** the very first step of every answer, before anything is read; a lookup gated by context that points to galaxy coordinates; for each user, the coordinates of the galaxies that answered the top 80% of their questions are saved automatically, with no set number; used when a question's context matches them, skipped when it does not; not a memory cache, it stores no answers or content (Section 8.11).

- **Sphere cache:** inside each sphere, pointers to the balls that have been answering recently, which is how a sphere knows which balls to poke on its first check; lead spheres track spheres, the sphere cache tracks balls; pointers only, no content. With the coordinate cache, context and the time frame, it carries the paper's claim that about 80% of questions are answered in the first round, untested (Section 8.11).

- **Coordinate tree:** the coordinate cache and the sphere cache read as one tree (user, galaxies, spheres, balls); its links are that user's active tethers, the user's active lookup base, which exist only inside the tree, settle in with use and fade on the relative half-life; active tethers never cross galaxies, only tether sparks do, and only as needed; pointers only, no content (Section 8.11). Tether sparks ride the ball-to-ball affinity tethers.

- **Graph layer:** a graph layer over the coordinate tree (name only; prior art RAPTOR and GraphRAG, Section 8.11).

- **Telediction, the aim (it reasons back from the goal; the movement itself is forward, by teleforge):** defined, with its rules, in Section 11.2.

- **Hospital trip:** the worked example for telediction; location, self-position, route and medical galaxies open at once and the judge gives one verdict over actions, drive to the hospital or call 911 (Section 11.2).

- **Self-prompting step:** at each step of telediction the new position becomes the center (Eq. 67) and fresh tether sparks fire only for what it now needs to know, so the machine writes its own prompt for the next step until it decides or hits the deadline (Section 11.2, campsite case).

- **CPU-only ILM:** the memory layer (walk, sparks, scoring) may not need a GPU, because it makes far fewer model calls; the embedding model and the reader stay heavy, so the claim is about the memory layer only. No equation, since it is a hardware claim.

- **Embed, walk, hand off:** ILM's scope is the walk (Eq. 57 and 59); embedding goes in before it and the reader takes the handoff after it. No equation of its own, since it sets the layer's edges (Section 12.4).
46. **Rounds:** a round that clears the act line ends the search; one that falls short is followed by a narrowing round, guided by how well the last round answered and where the user is heading (Section 8.12).
47. **Homing in / homing out:** a narrowing conversation sends the next round deeper into the same galaxy; a broadening one sends it outside the galaxy to the universe level (Section 8.12).
48. **Lead spheres:** the spheres that most answers come from are carried forward together, their sparks weighted by their share of recent answers, fading on the relative half-life when they stop answering; no fixed cap, the fade sets how many stand (Section 8.12).
49. **Recheck rule:** when 4 of the last 5 rounds miss the act line, the model rechecks its context frame and retries (Section 8.12).
50. **Near ties:** the answer says it is a near tie and goes out at once; the next round runs in parallel, nothing is held back (Section 8.12).
51. **Narrowing rounds:** a sphere lights only the balls that matter, chosen on its first check; each later round keeps only what contributed and compares it with a slightly wider, homed-in set, and the spheres and balls that keep answering grow stronger in the tether. A learning form of multi-stage ranking (Section 8.12).

### 14.5 Summary of design choices

Remaining unknowns are test questions, answered by the runs.

1. **Settled design:** galaxy ceiling 4 by default, tuned per use case (sweep 2, 3, 4, 6, 8, 12); no cap on how many balls a sphere lights (narrowing rounds bound the cost; the mass cap of Section 4.2 still holds); lead spheres with no cap; coordinate cache as a context-gated lookup and sphere cache (Section 8.11); no bead cache; coordinate tree with active tethers; tether sparks are the only thing that crosses galaxies; universe judge weighs galaxies by context and never compares them; Pearl Harbor ball in the United States galaxy with a spark to the Japan galaxy; near tie answered as a near tie with the next round in parallel; galaxy lead at 80% (4 of the last 5); act line 1.892 as the default, tunable, with the 4-of-5 recheck as recovery, both tested.
2. **Also settled:** tether sparks travel along ball-to-ball affinity tethers; universe judge pools by dividing by the largest weight; World War II is a galaxy and its time is read through the context frame z (Section 3.4); the strongest lead sphere reconciles; homing read from whether the next question narrows or broadens; recovery through the recheck rule; sphere cache fade by 80/20 and the relative half-life.
3. **Test questions:** how context sets galaxy weights; two heavily weighted galaxies that disagree; how a changed answer from a parallel round reaches the user; accuracy of the context gate; the 80% first-round claim; act line versus bead gate for lighting a ball; the value of c\_I.

## 15 Findings

The findings below are hypotheses, apart from the results notes at the end. Section 13 does not yet test them, and they are stated here so that later tests can confirm or drop them.

**One-eye view.** The same records, illustrated as balls, give different answers depending on where they are seen from (Section 3.7). Nothing moves and nothing is deleted; only the viewpoint changes, and the viewpoint decides which answer comes back.

**Wrong here, right there.** A piece of evidence, illustrated as a bead, is wrong only in a frame, never for good. The ledger keeps the frame with every confirmation, so the same evidence can flip toward minus pi under one question and stay bright under another, and a frame never tested borrows the nearest reading at low certainty. Memory then holds what was true, and also where and when it was true.

**Holding memory and finding new goals.** The same structure that lets a thinking machine walk back to what happened (the retrodiction path) lets it see, from where it stands, a goal it has never reached and the way toward it (telediction) and move forward along a Teleway, one best pick at a time (teleforge). Memory held over time is what makes all three possible.

**Closing.** This is one path by which a thinking machine can hold its memory for the long run and use it to find goals it has never experienced before. In it, the person's Lego sphere is their own world, the one place everything reconciles to, and each AI is a transient sphere rented for one question; whichever answer clears the person's certainty bar is reconciled back into that world, so the memory stays owned by the person while the intelligence can be swapped. Continuation over perfection. The coins are still in the air, and a thinking machine no longer has to wait for them to land.

**Strongest and weakest points.** The strongest points are the idea and its math. The call is made from the lean: a verdict sits on a ternary scale, leaning bright, leaning hollow or not yet decided, and the model acts once the lean crosses the 80% line instead of waiting for certainty. The vision is finding, not searching: deciding in a new situation without being retrained for it. Nearly every concept has its own equation, in 86 numbered equations on one pi scale that never claims certainty, and the few without one are tied to the equation that does their work. In the measurements, the headline numbers are those of Part 1, Table 1: the tether walk's best-pick rate of 98.8% against 56.5% for BM25, anchored telediction's 88.6% against 40.4% on T1, ties on LoCoMo and LongMemEval\_S with 97% and 98% fewer tokens, and a small pass on HotpotQA. The weakest points are in the numbers. The largest gains are on the paper's own generated benchmark, and there the reader reached the final answer far less often than the walk picked the right step. On public benchmarks the model mostly ties dense retrieval and the long-context reader, with narrow misses against dense retrieval on TimeQA at 500 and 2,000 tokens and on LongMemEval\_S at 2,000 tokens (Part 1, Table 1), so there the gain is cost and speed, not accuracy. The hospital example is a motivating case, not a measured result.

**What the 19 to 20 December runs add.** Anchored telediction, which sets where the question stands before reasoning back from a given goal to lay the path, picked the best first step on 88.6% of T1 items at k of 2 and 3, against 40.4% for BM25 (Section 11.2). The 20 December tether walk, which uses no stated goal, did better still on the same kind of question, so these runs do not show that reasoning back from the goal drives the gain. Both walks are on the paper's own generated benchmark, and the end answer rose far less. On public benchmarks HotpotQA answer F1 passed by a small margin, and the final 20 December run of Telesight v5.2 gave ties on LoCoMo, LongMemEval\_S and BEIR, with LongMemEval\_S at 2,000 tokens tying the long-context reader with 98% fewer tokens (Part 1, Table 1). Section 11.2 sets out the telediction task, how to rerun it, and how it compares with Markov chains and Monte Carlo methods. One strong score on one benchmark is not the aim. A thinking machine cannot be trained in advance for every situation, so it has to learn from its surroundings and still name its next step; the T1 test is an initial, rerunnable measurement of that ability. TimeQA (20 December) tied at 1,000 tokens (hard F1 52.57 against 52.41 for dense retrieval with recency) and was a tie with a narrow miss at 500 and 2,000 tokens (−0.51 and −0.68; Part 1, Table 1).

**Where this stands.** This paper sets out a new approach and its math, to be improved together. It is not offered as a method that improves on other methods. The results are reported as they came, misses included, and the final numbers are in Part 1, Table 1. BM25, dense retrieval and the other systems in Section 13 are reference points that show where the approach stands today. For questions that state a goal, anchored telediction (Section 11.2) is the front end. The code, test scripts, settings and results for every test, and the machine each ran on, will be published at github.com/telesight-lab/telesight. The project site is https://telesight.ai. We invite industry participants to help tune the system as we move forward. Will you help us tune it? Researchers and builders who would like to work on it with me, or on the companion paper, are welcome to write to research@arunghosh.com.

**"ILM is context before content, and continuation over perfection."**

## Contribution and use of AI

The ideas, stories, coined words, design and hypotheses in this paper are mine. AI assistants helped draft and edit, check the math, draw the figures and run the tests, under my direction. I designed the Tether Walk test. Claude, an AI assistant, wrote the script that generates its worlds, questions and answers, and the script that scores them, under my direction. All of it was locked before any system was scored. No model was trained on these questions. The settings were chosen on a separate practice set and fixed before the scored questions were run.

## Acknowledgments

The author decided to pursue this work after watching Veritasium's video "The Strange Math That Predicts (Almost) Anything" (July 2025), and is grateful for it.

## About the author

Arun Ghosh Aravindakshan (also known as Arun Ghosh) is an independent researcher and engineer, ORCID 0009-0003-8577-0863. The author holds a master's degree from the University of Florida and is a retired officer of the U.S. Army Reserve. The author's interest in this area goes back to school, where the author once came first on a physics chapter test at an entrance coaching center; a question from that test, answered by estimating and ruling out choices rather than by formula, is told in Part 1, Section 1. The code, test scripts, settings and results will be published under the Telesight Lab organization on GitHub, at github.com/telesight-lab/telesight. Project site: https://telesight.ai. Contact: research@arunghosh.com.

## References

The paper cites only what it uses. The related memory systems cited are Mem0, Zep, HippoRAG 2, A-Mem, MemGPT (the system behind Letta) and Chain-of-Note.

**Historical sources for the worked examples (Section 8.9).** Naval History and Heritage Command: The Pearl Harbor Attack, 7 December 1941: Overview; H. N. Wallin, Pearl Harbor: Why, How, Fleet Salvage and Final Appraisal (Naval History Division, 1968); USS Yorktown (CV-5) ship history and action report; Office of Naval Intelligence Combat Narrative, The Battle of Midway, June 3 to 6, 1942.

**Source for the setting of the exam story (Part 1, Section 1).** "P.C. Thomas Classes launches Online Entrance Preparation Programs", YourStory, 26 June 2011. https://yourstory.com/2011/06/p-c-thomas-classes-launches-online-entrance-preparation-programs

**Source for the acknowledgment.** "The Strange Math That Predicts (Almost) Anything", Veritasium, YouTube, 25 July 2025. https://www.youtube.com/watch?v=KZeIEiBrT_w

- Browne, C. B. and others (2012). A survey of Monte Carlo tree search methods. IEEE Transactions on Computational Intelligence and AI in Games, 4(1), 1 to 43.
- Chen, J., Xiao, S., Zhang, P., Luo, K., Lian, D. and Liu, Z. (2024). M3-Embedding: multi-linguality, multi-functionality, multi-granularity text embeddings through self-knowledge distillation (BGE M3). arXiv:2402.03216.
- Chen, W., Wang, X. and Wang, W. Y. (2021). A dataset for answering time-sensitive questions (TimeQA). NeurIPS 2021 Datasets and Benchmarks Track. arXiv:2108.06314.
- Chhikara, P. and others (2025). Mem0: building production-ready AI agents with scalable long-term memory. arXiv:2504.19413.
- Dean, T. and Boddy, M. (1988). An analysis of time-dependent planning. Proceedings of the Seventh National Conference on Artificial Intelligence (AAAI-88), 49 to 54.
- Edge, D. and others (2024). From local to global: a graph RAG approach to query-focused summarization (GraphRAG). arXiv:2404.16130.
- Geva, M., Schuster, R., Berant, J. and Levy, O. (2021). Transformer feed-forward layers are key-value memories. Proceedings of EMNLP 2021.
- Gutiérrez, B. J., Shu, Y., Qi, W., Zhou, S. and Su, Y. (2025). From RAG to memory: non-parametric continual learning for large language models (HippoRAG 2). ICML 2025. arXiv:2502.14802.
- Hastings, W. K. (1970). Monte Carlo sampling methods using Markov chains and their applications. Biometrika, 57(1), 97 to 109.
- Jamieson, K. and Talwalkar, A. (2016). Non-stochastic best arm identification and hyperparameter optimization. Proceedings of the 19th International Conference on Artificial Intelligence and Statistics (AISTATS), PMLR 51, 240 to 248.
- Kaelbling, L. P. (1993). Learning to achieve goals. Proceedings of the 13th International Joint Conference on Artificial Intelligence (IJCAI-93), 1094 to 1098.
- Kocsis, L. and Szepesvári, C. (2006). Bandit based Monte-Carlo planning. Machine Learning: ECML 2006, Lecture Notes in Computer Science 4212, 282 to 293.
- Li, L., Jamieson, K., DeSalvo, G., Rostamizadeh, A. and Talwalkar, A. (2018). Hyperband: a novel bandit-based approach to hyperparameter optimization. Journal of Machine Learning Research, 18(185), 1 to 52. arXiv:1603.06560.
- Liu, J., Min, S., Zettlemoyer, L., Choi, Y. and Hajishirzi, H. (2024). Infini-gram: scaling unbounded n-gram language models to a trillion tokens. Conference on Language Modeling (COLM 2024). arXiv:2401.17377.
- Lowerre, B. T. (1976). The Harpy speech recognition system. PhD dissertation, Carnegie Mellon University.
- Maharana, A., Lee, D.-H., Tulyakov, S., Bansal, M., Barbieri, F. and Fang, Y. (2024). Evaluating very long-term conversational memory of LLM agents (LoCoMo). Proceedings of ACL 2024. arXiv:2402.17753.
- McClelland, J. L., McNaughton, B. L. and O'Reilly, R. C. (1995). Why there are complementary learning systems in the hippocampus and neocortex: insights from the successes and failures of connectionist models of learning and memory. Psychological Review, 102(3), 419 to 457.
- Meng, K., Bau, D., Andonian, A. and Belinkov, Y. (2022). Locating and editing factual associations in GPT. NeurIPS 2022.
- Metropolis, N. and Ulam, S. (1949). The Monte Carlo method. Journal of the American Statistical Association, 44(247), 335 to 341.
- Metropolis, N., Rosenbluth, A. W., Rosenbluth, M. N., Teller, A. H. and Teller, E. (1953). Equation of state calculations by fast computing machines. Journal of Chemical Physics, 21(6), 1087 to 1092. doi:10.1063/1.1699114.
- Newell, A. and Simon, H. A. (1961). GPS, a program that simulates human thought. In H. Billing (ed.), Lernende Automaten, 109 to 124. Munich: R. Oldenbourg.
- Nogueira, R., Yang, W., Cho, K. and Lin, J. (2019). Multi-stage document ranking with BERT. arXiv:1910.14424.
- Norris, J. R. (1997). Markov Chains. Cambridge University Press.
- Packer, C., Wooders, S., Lin, K., Fang, V., Patil, S. G., Stoica, I. and Gonzalez, J. E. (2023). MemGPT: towards LLMs as operating systems (the basis of Letta). arXiv:2310.08560.
- Pohl, I. (1971). Bi-directional search. In B. Meltzer and D. Michie (eds.), Machine Intelligence 6, 127 to 140. Edinburgh University Press.
- Rasmussen, P. and others (2025). Zep: a temporal knowledge graph architecture for agent memory (Graphiti). arXiv:2501.13956.
- Robertson, S. and Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond. Foundations and Trends in Information Retrieval, 3(4), 333 to 389.
- Russell, S. and Norvig, P. (2020). Artificial Intelligence: A Modern Approach, 4th edition. Pearson. Section 9.4, Backward chaining.
- Sarthi, P. and others (2024). RAPTOR: recursive abstractive processing for tree-organized retrieval. ICLR 2024. arXiv:2401.18059.
- Shazeer, N. and others (2017). Outrageously large neural networks: the sparsely-gated mixture-of-experts layer. ICLR 2017. arXiv:1701.06538.
- Thakur, N., Reimers, N., Rücklé, A., Srivastava, A. and Gurevych, I. (2021). BEIR: a heterogeneous benchmark for zero-shot evaluation of information retrieval models. NeurIPS 2021 Datasets and Benchmarks Track. arXiv:2104.08663.
- Vaswani, A. and others (2017). Attention is all you need. Advances in Neural Information Processing Systems 30 (NeurIPS 2017). arXiv:1706.03762.
- Viola, P. and Jones, M. (2001). Rapid object detection using a boosted cascade of simple features. Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR).
- Wu, D., Wang, H., Yu, W., Zhang, Y., Chang, K.-W. and Yu, D. (2025). LongMemEval: benchmarking chat assistants on long-term interactive memory. ICLR 2025. arXiv:2410.10813.
- Xu, W., Liang, Z., Mei, K., Gao, H., Tan, J. and Zhang, Y. (2025). A-Mem: agentic memory for LLM agents. NeurIPS 2025. arXiv:2502.12110.
- Yang, Z., Qi, P., Zhang, S., Bengio, Y., Cohen, W. W., Salakhutdinov, R. and Manning, C. D. (2018). HotpotQA: a dataset for diverse, explainable multi-hop question answering. Proceedings of EMNLP 2018.
- Yu, W., Zhang, H., Pan, X., Ma, K., Wang, H. and Yu, D. (2024). Chain-of-Note: enhancing robustness in retrieval-augmented language models. EMNLP 2024. arXiv:2311.09210.

## Appendix: Index of concepts

Every concept in this paper, with where it is defined, its equation or rule, and how the test suite released with the code tests it. SPECIFIED means it has an equation, a place in the loop and a test or ablation. TIED means it has no equation of its own and is tied by a written statement to the equation or step it illustrates, or is untestable by design or for want of data. Names kept for later work are listed in Sections 2.6, 6.5 and 10.6 and in the name-only items of Section 14.4, not here.

| # | Concept | Section | Equation or tie | Test | Status |
|---|----------|------|-----------------------|-----------|-----------|
| 1 | Principle of relative certainty | Opening, 1.1 | ψ = 2 arctan L, abs(ψ) < π for finite L | W1 assert: largest abs(ψ), smallest gap to π | SPECIFIED |
| 2 | Pi scale | 1.1 | ψ in (−π, π) | every test | SPECIFIED |
| 3 | S curve | 1.1 | ψ = 2 arctan L | every test | SPECIFIED |
| 4 | Negative verdict | Opening, 1.1 ties | act no when ψ ≤ −1.892 | gold-yes and gold-no reported apart | SPECIFIED |
| 5 | Coin and the zero verdict | Opening, 1.1 ties | ψ = 0 iff L = 0 | count of no-gated-bead items; never acts | SPECIFIED |
| 6 | Spinning coin, act on the lean | Opening | sign of ψ | every test | SPECIFIED |
| 7 | 1,000 coins picture | Opening, 1.1 ties | E\[N\] = Σ p\_j, Var\[N\] = Σ p\_j(1 − p\_j) | W5 Brier score and reliability | SPECIFIED |
| 8 | Act line | 1.1, 7.5 | abs(ψ) ≥ ψ\* = 1.892 (p ≥ 0.80 or p ≤ 0.20) | every test | SPECIFIED |
| 9 | Find, not search | 1.2, 6.2 | tied to the spotlight, Eq. 41, and the first band, Eq. 42 (Section 1.2 names both) | V3 (through the spotlight) | TIED |
| 10 | Continuation over perfection | 1.2, closing | tied to the act line: act at 0.80, never wait for π | every test (through the act line) | TIED |
| 11 | Nothing cancels | 1.2, 8.4 | both poles kept in the sum | contested-item count | SPECIFIED |
| 12 | S&P 500 explanation | 9.5 | tied to the mass cap, Eq. 21 (Section 4.2) | BALL\_CAP (through 4.2) | TIED |
| 13 | DOMAIN, illustrated as a galaxy | 1.1 ties, 2.1, 4.7 | tied to the galaxy as its picture | through 4.7 | TIED |
| 14 | TOPIC, illustrated as a sphere | 2.1 | sphere roll-up, 7.4 | every test | SPECIFIED |
| 15 | RECORD, illustrated as a ball | 2.1 | ball roll-up, 7.3 | every test | SPECIFIED |
| 16 | EVIDENCE, illustrated as a bead | 2.2 | bead in the frame, 7.1 | every test | SPECIFIED |
| 17 | Bead is a point: one value ψ\_i, no size, no mass | 2.2, 7.3 | b\_i(c) = \|ψ\_i(c)\|/π, s\_i(c) = sign ψ\_i(c) (Eq. 6); no bead mass or size | W8 by brightness; bead mass as an ablation | SPECIFIED |
| 18 | Out-of-date bead | 5.2 | v\_i = min t\_k; p\_i(c) ≥ ½ if t(c) < v\_i, < ½ after (Eq. 35) | LongMemEval, TimeQA updates; no-split ablation | SPECIFIED |
| 19 | Bead fades (relative half-life) | 2.2 tie, 4.8 | T\_i = T̄\_B · max(c\_i, ε)/c̄\_B | W22; fixed 90 days and fade off as ablations | SPECIFIED |
| 20 | Balls visible, beads on call | 2.3 | BEAD\_CAP per ball, best by brightness | W8 | SPECIFIED |
| 21 | What puts beads in one ball | 2.4 | B\*(i) = argmax n\_iB if ≥ n\_min, else new ball | random placement ablation | SPECIFIED |
| 22 | Coin toss example | 2.5 | tied to the zero verdict as its worked example | through item 5 | TIED |
| 23 | Address x, y, z | 3.1 | P\_j(t \| z\_q) = (x\_j(t), y\_j(t \| z\_q)), z\_q = (c\_q, t\_q, W\_q) (Eq. 10) | every test | SPECIFIED |
| 24 | x = salience, rest place | 3.2 | x\_j^rest(t) = π/2 − arctan ln(S\_j(t)/S̄(t)) (Eq. 11) | V8 in radians | SPECIFIED |
| 25 | y = learned correctness | 3.3 | y\_j(z\_q) = ψ\_j(z\_q) (Eq. 13) | every test | SPECIFIED |
| 26 | Ball learned offset b\_B | 3.3 | b\_B(c) ← b\_B(c) + η\_b(o\_B − p\_B(c)) at Confirm | B\_OFFSET on and off | SPECIFIED |
| 27 | z = context frame | 3.4 | fit(j, z\_q) | every test | SPECIFIED |
| 28 | Time is motion | 3.5 | dP\_j/dt = (dx\_j/dt, dy\_j/dt) (Eq. 16) | velocity and acceleration read-outs (Section 3.5); timestamped benchmark items | SPECIFIED |
| 29 | Viewpoint picks one pole | 3.6 | read\_j(v, z\_q) = v · ψ\_j(z\_q) (Eq. 18) | existing | SPECIFIED |
| 30 | One-eye view | 3.7, 12.8 | tied to the union, one parent only | stated in paper only; no data | TIED |
| 31 | Relevance is mass | 4.1 | M\_j | every test | SPECIFIED |
| 32 | Dilution, cap and floor | 4.2 | shares under BALL\_CAP | W19 | SPECIFIED |
| 33 | Ball growth | 4.2 | M̃\_j = M\_j + δ\_M o\_j | MASS\_STEP | SPECIFIED |
| 34 | Mass is conserved | 4.2, 4.3 | Σ M\_j = 1 (Eq. 19) | W19 check | SPECIFIED |
| 35 | Hollow ball | 4.4, 5.3 | hollow iff ψ\_B(z\_q) < 0, read per question | W17 | SPECIFIED |
| 36 | Drawn radius | 4.4 | tied as display only; no equation reads it | none needed | TIED |
| 37 | Center of mass | 4.5 | mass-weighted mean address | existing | SPECIFIED |
| 38 | What mass is made of | 4.6 | tied: answered by 4.2 and 4.8 | through 4.2 and 4.8 | TIED |
| 39 | COLD STORAGE, illustrated as the Oort cloud | 4.7 | x\_j^rest ≥ 0.88π (Eq. 25) | W22 | SPECIFIED |
| 40 | Oort call-in | 4.7 | return with frozen mass; window restarts, grace W | W22 with and without grace | SPECIFIED |
| 41 | Dormant mass frozen | 4.7 | M\_j fixed while dormant | DRIFT\_DORMANT\_MASS ablation | SPECIFIED |
| 42 | Ball score r\_j | 4.8 | r\_j = (right\_j + ½)/(fed\_j + 1) | W22 | SPECIFIED |
| 43 | Bottom 20%, five-ball minimum | 4.8 | B20 = ceil(0.2N), N ≥ 5 | W22 | SPECIFIED |
| 44 | Half-life (relative, ball level) | 4.8 | T\_j = T̄\_S · max(r\_j, ε)/r̄\_S | W22; fixed 90 days ablation | SPECIFIED |
| 45 | Rolling swap | 4.8 | leave B20 when r\_j rises above the cutoff | W22 | SPECIFIED |
| 46 | Tether ledger entry | 5.1 | e = (src, dst, t, who, c, s\_v, n\_u, w\_v) | existing | SPECIFIED |
| 47 | Bead probability, Beta counts | 5.1 | p\_i(c) = (α₀ + A\_i(c))/(α₀ + β₀ + A\_i(c) + D\_i(c)) (Eq. 33) | existing | SPECIFIED |
| 48 | Context flip | 5.2 | p\_i(c) per frame | existing | SPECIFIED |
| 49 | Proven wrong, bead flips | 5.3 | p\_i(c) < ½ ⇒ ψ\_i(c) < 0 | existing | SPECIFIED |
| 50 | Borrowing | 5.4 | L\_i(c) = β · cos(c, c\*) · L\_i(c\*), c\* the nearest tested frame (Eq. 37) | existing | SPECIFIED |
| 51 | Membership a\_iB | 5.5 | share of frames where bead agrees with ball | logged; breakaway on and off | SPECIFIED |
| 52 | Anchor and time dial | 6.1 | anchor(q) = t\_q if q has a date, else argmax\_k cos(c\_q, μ\_k) (Eq. 39) | existing | SPECIFIED |
| 53 | Lift score | 6.2 | fit · M\_j · h(x\_j) | existing | SPECIFIED |
| 54 | Transient sphere | 6.3 | T\_q⁺ = T\_q ∪ walk(q) | V5 | SPECIFIED |
| 55 | First band | 6.4 | r\_q = σ\_a √(−2 ln(1 − q)) with σ\_a = σ/√2, look first at q = 0.80, widen one σ\_a per miss (Eq. 42) | existing | SPECIFIED |
| 56 | Spotlight | 6.2 | spot\_j = fit · M\_j · cert(κ\_j) · rec(Δt\_j) | V3 | SPECIFIED |
| 57 | Gate | 7.2 | κ ≥ τ = 0.3 | every test | SPECIFIED |
| 58 | Ball roll-up | 7.3 | L\_B = Σ (ω\_i / max ω) L\_i, ω\_i = w\_i g\_i d\_i κ\_i; L̂\_B = L\_B + b\_B (Eq. 45, M3) | every test | SPECIFIED |
| 59 | Sphere roll-up | 7.4 | L\_S = Σ over B in T\_q⁺ of (Ω\_B / max Ω) L̂\_B, Ω\_B = g\_B d\_B (M\_B/M̄\_S) κ\_B (Eq. 46, M6) | every test | SPECIFIED |
| 60 | Certainty grows with more balls | 7.6 | k agreeing balls of equal weight give kL | plot of abs(L\_S) against agreeing count | SPECIFIED |
| 61 | Walk start | 8.1 | abs(ψ\_B) < 1.892 | W6 | SPECIFIED |
| 62 | Tether hop and strength | 8.2 | T⁰\_jk ← min(1, max(0, T\_jk(t) + η\_T s\_v)); snap if T\_jk(t) < T\_min (Eq. 50) | arm against fixed 0.5 per hop | SPECIFIED |
| 63 | Walk stop | 8.3 | abs(ψ\_B) ≥ ψ\* or h = h\_max | W6 | SPECIFIED |
| 64 | Sphere asks weakest ball | 8.4 | re-walk lowest κ ball | existing | SPECIFIED |
| 65 | Affinity | 8.5 | A\_ij ← λA\_ij + η ζ̂\_i ζ̂\_j, ζ̂\_i = ζ\_i / max\_k ζ\_k | existing | SPECIFIED |
| 66 | Binary, split, merge | 8.5 | 0.5 and 0.25 for three answers | existing | SPECIFIED |
| 67 | Eclipse flip | 8.5 | tied to the affinity rule, Eq. 52, whose pairs it would act on; paper only, never tested, adds no term to Eq. 57 | not in the ablations | TIED |
| 68 | Drifting out | 10.1, 10.5 | S\_j decays; x\_rest → π | X\_LAW ablation | SPECIFIED |
| 69 | Elastic recall | 10.2, 10.5 | burst raises S\_j | V8 in radians; X\_LAW ablation | SPECIFIED |
| 70 | Settling point | 10.3, 10.5 | x\_j\* = π/2 − arctan ln(ν\_j h\_s/S̄) (Eq. 63) | X\_LAW ablation | SPECIFIED |
| 71 | Searches pull, votes weigh | 10.4 | pull moves x only; votes move M only | ablation where pull also moves mass | SPECIFIED |
| 72 | Law of motion for salience | 10.5 | dS\_j/dt = −S\_j/h\_s + Σ δ(t − t\_jk) | X\_LAW ablation (law of motion, Eq. 62) | SPECIFIED |
| 73 | Probabilistic chain | 11.1 | P = Π p\_h | V9 | SPECIFIED |
| 74 | Telediction | 11.2 | forward beam of three, Eq. 71 and 72; stop at the act line, Eq. 73 | V9, W21 T1 | SPECIFIED |
| 75 | Teleforge | 11.3 | k\_(n+1) = argmax\_k f(k \| k\_n) (Eq. 76) | V9, W21 T2 | SPECIFIED |
| 76 | Meet in the middle | 11.4 | F\_n ∩ B\_m ≠ ∅ | V9 | SPECIFIED |
| 77 | Forged step weight | 11.3 | ϕ | FORGE\_W | SPECIFIED |
| 78 | Retrodiction | 11.2 | tether walk from an anchor at an earlier date, backward in time | W21 T4a, T4b | SPECIFIED |
| 79 | Retrodiction path | 11.3, 11.6 | T · fit · p walked back from an anchor at an earlier date, t(k\_(n+1)) ≤ t(k\_n) | W21 T4 | SPECIFIED |
| 80 | Lego sphere reconcile | 12.2 | reconcile iff abs(ψ\_S(z\_q)) ≥ ψ\*\_U = 1.892 (Eq. 80) | W23 | SPECIFIED |
| 81 | Sphere stays balanced | 12.3 | period cap Q\_max | W23 | SPECIFIED |
| 82 | Where it lives | 12.4 | tied as a deployment choice: it sets where the state U of Eq. 83 is stored; no equation reads it | none needed | TIED |
| 83 | Feedback mass, community vote | 5.1, 12.5 | a\_v classifier; s\_v = 2a\_v − 1; w\_v | USER\_VOTE stand-in; hand-label agreement | SPECIFIED |
| 84 | Sleep reconciliation (overnight consolidation; the experience layer) | 12.6 | Confirm, Credit, Dilute, Rank, Drift, Oort, Balance, Promote | W23 with order ablation | SPECIFIED |
| 85 | Shared spheres | 12.7 | promotion rule | one-user case in W23; many users not testable (13.4) | TIED |
| 86 | Birth of the bead | 12.8 | prior counts; new ball at n\_birth | W23 | SPECIFIED |
| 87 | Tether Walk test | Part 1, 4; 13.5 | four kinds, locked before any run | W21 | SPECIFIED |
| 88 | Anchor reconcile | 8.6 | L\_A^rec = L\_A + Σ d\_k f\_k (M\_Sk/M̄) κ\_Sk L\_Sk | anchor reconcile against flat union | SPECIFIED |
| 89 | Baton pass | 8.7 | pass iff another sphere answers ≥ 4 of last 5 | topic-shift items, on and off | SPECIFIED |
| 90 | Breakaway sphere | 12.8 | split rule one level up | W23, on and off | SPECIFIED |
| 91 | Family union | 12.8 | union, shared ball counted once | stated in paper only; no data | TIED |
| 92 | Velocity | 3.5 | v\_j = ΔP\_j/Δt | velocity read-out; timestamped items | SPECIFIED |
| 93 | Acceleration | 3.5 | a\_j = Δv\_j/Δt | acceleration read-out | SPECIFIED |
| 94 | Shock alarm | 3.5 | abs(Δv̄\_S) > k\_v σ\_v (Eq. 17) | read-out on TimeQA, LongMemEval and LoCoMo | SPECIFIED |
| 95 | Contested question | 8.4 | both poles when each side ≥ L\_c | contested-item count | SPECIFIED |
| 96 | Clock units | 14.1 | one unit per constant, table: the units of Δt in Eq. 17 and of h\_s, ℓ\_T, T̄\_B, T̄\_S, λ\_t and W in Eq. 11, 49, 28, 41 and 26 | consistency check only | TIED |
| 97 | Teleway | 11.6 | k\_(n+1) = argmax over N⁺(k\_n) or N⁻(k\_n) of T\_(k\_n k) · fit(k, H\*) · p\_k(c) (Eq. 78) | W21 T2, T4 | SPECIFIED |
| 98 | Telehole | 11.6 | s\_H = sign Ψ\_H(z\_q), \|Ψ\_H\| < π | read-out of the roll-up | TIED |

**Also indexed.** Speed of information: Section 3.4, t\_o = t\_e + hops / c\_I, and the arrival filter before step M1 (Section 8.13). Tether walk as a Markov chain: Section 8.6, P\_ij and ξ\_(n+1) = ξ\_n P. Telediction as the forward aim (Telehole H\* and first step d\_0): Section 11.2. Retrodiction path, the same tether walk from an anchor at an earlier date, walked backward in time (Monte Carlo kept only as a contrast): Sections 11.2, 11.3 and 11.6. Teleway, Telehole and the second claim: Section 11.6, with s\_H = sign Ψ\_H(z\_q) and |Ψ\_H| < π.

The second table below gives the equation for first-table rows that were tied and adds rows 99 to 123. Count: 122 concepts (rows 1 to 98 above and rows 99 to 123 below, 123 rows with row 38 folded into rows 33 and 44); 115 with an equation (84 marked SPECIFIED in the first table and 31 marked EQUATION in the second), 7 tied by a stated reason (rows 9, 12, 67, 82, 96, 106 and 122), 0 left loose.



| # | Concept | Section | Equation or rule | Feeds | Status |
|---|----------|------|-----------------------|-----------|-----------|
| 10 | Continuation over perfection | 1.2, closing | ψ\* = 1.892 < π: Telesight acts before certainty | ψ\* < π | EQUATION |
| 13 | DOMAIN, illustrated as a galaxy | 1.1 ties, 2.1, 4.7 | see row 104: L\_g, the galaxy verdict | M8 | EQUATION |
| 22 | Coin toss example | 2.5 | Eq. 8: reading\_v = ψ⁺ for v = +1 and −ψ⁻ for v = −1, ψ⁺ > 0, ψ⁻ < 0; with equal weight the roll-up gives L = 0 and ψ = 0, the zero verdict of Eq. 3 | read from pole v (Eq. 18) | EQUATION |
| 30 | One-eye view | 3.7, 12.8 | Eq. 86: one eye: S\_view = S\_F (or S\_M); both eyes: S\_F ∪ S\_M | set read in M6 | EQUATION |
| 36 | Drawn radius | 4.4 | Eq. 23, display only: r\_j = r̄ (M\_j / M̄)^(1/3), so drawn volume tracks mass | display of M\_B | EQUATION |
| 38 | What mass is made of | 4.6 | folded into rows 33 and 44 |  | FOLDED |
| 85 | Shared spheres | 12.7 | Eq. 84: promote chain γ iff n\_reuse(γ) ≥ n\_r and n\_users(γ) ≥ n\_share and \|ψ\_γ\| ≥ ψ\* = 1.892 | state U | EQUATION |
| 91 | Family union | 12.8 | Eq. 86: S\_view = S\_F ∪ S\_M with both eyes, a shared ball counted once, mass split M\_j^F = M\_j T\_jF/(T\_jF + T\_jM) | set read in M6 | EQUATION |
| 98 | Telehole | 11.6 | s\_H = sign Ψ\_H(z\_q), \|Ψ\_H\| < π | sign of Ψ\_H | EQUATION |
| 99 | Speed of information, c\_I | 3.4, 8.13 | t\_o = t\_e + hops / c\_I; a verdict at t reads only beads with t\_o ≤ t; c\_I = ∞ keeps every bead | bead set before M1 | EQUATION |
| 100 | Tether walk as a Markov chain | 8.6 | P\_ij = T\_ij / Σ\_k T\_ik, both over tethers at or above a\_min; ξ\_(n+1) = ξ\_n P | M5 | EQUATION |
| 101 | Parallel spark walk | 8.6 | every tether at or above a\_min fires at once; L\_A^rec is a sum, so the order sparks land in does not change it | M5, M7 | EQUATION |
| 102 | Origin as context (folds: galaxy-first meaning) | 8.8 | a spark carries the galaxy of the ball it leaves, g(k) = g(j); inside one galaxy Pr(k \| j) ∝ T\_jk(t) fit(k, z\_q) 1\[g(k) = g(j)\] | M5 | EQUATION |
| 103 | Learned galaxy | 8.8 | G\*(S) = argmax\_g n\_Sg: a sphere joins the galaxy its answers come from (row 21, one level up) | M8 | EQUATION |
| 104 | Galaxy as a wider sphere (galaxy verdict) | 2.1, 8.13, 8.9 | L\_g = L\_A^rec of the anchor sphere inside galaxy g (M7 run inside g); ψ\_g = 2 arctan L\_g | M7, M8 | EQUATION |
| 105 | Context layer (folds: Chronotopic Association, 8.10 addressed association) | 8.9, 8.10, 3.4 | z\_q = (c\_q, t\_q, W\_q) of Eq. 10, which carries the galaxy, anchor sphere, time dial and pole the question is read from; read through fit(j, z\_q) | M4 fit | EQUATION |
| 106 | Building on attention (folds: memory vs moving) | 8.9 | none: a comparison with prior work. ILM decides what the reader is handed; the cost equation of row 108 measures it | reader input | NO EQUATION |
| 107 | Galaxy baton pass and galaxy lead at 80% | 8.7, 8.9 | pass to g' iff #{q in last 5 : ans\_G(q) = g'} ≥ 4, where ans\_G(q) = argmax\_g \|w\_g L\_g\| | M8 anchor galaxy | EQUATION |
| 108 | Cost: cherry-pick, measured cost, build cost | 8.9, 8.10, 8.12 | C\_q = Σ\_rounds (input + output tokens) + build tokens / N\_q; claim: C\_q grows with balls lit, not with stored size; score per 1,000 tokens = acc / (C\_q / 1000) | test metric | EQUATION |
| 109 | Multi-galaxy view (folds: heads as views) | 8.11 | each g in G\_q gives L\_g in parallel in one frame z\_q | M8 | EQUATION |
| 110 | Universe judge | 8.11 | L\* = Σ\_(g in G\_q) (w\_g / max w) L\_g, w\_g ≥ 0, Σ w\_g = 1, w\_g ∝ share of the question in g; Ψ = 2 arctan L\* | M8 | EQUATION |
| 111 | Galaxy ceiling (folds: four-is-enough test, military and World War II as galaxies) | 8.11 | G\_q = top\_(K\_G) of galaxies in Γ\_q by w\_g(q) (M0, Eq. 59), K\_G = 4 by default, tuned per use case; test: share of questions with \|G\_used\| ≤ 4 that match K\_G = 12, bar 80% | M8 G\_q | EQUATION |
| 112 | Narrowing rounds | 8.12 | R\_(n+1) = contrib(R\_n) ∪ widen(contrib(R\_n)); stop when \|Ψ^(n)\| ≥ ψ\* or R\_(n+1) adds nothing | M4, M5 per round | EQUATION |
| 113 | Homing in and homing out | 8.12 | h\_n = cos(c\_(q\_n), c\_(q\_(n−1))); h\_n ≥ θ\_h: next round inside the anchor galaxy; below: at the universe level (θ\_h set on practice) | M8 G\_q | EQUATION |
| 114 | Lead spheres | 8.12 | f\_k scaled by share\_k = ñ\_k / Σ ñ, ñ\_k = answers of S\_k faded on the relative half-life; no cap | M7 weights | EQUATION |
| 115 | Recheck rule | 8.12 | #{misses of \|Ψ^(r)\| ≥ ψ\* in last 5 rounds} ≥ 4 ⇒ recheck z\_q and rerun round one | z\_q | EQUATION |
| 116 | Near tie | 8.12, 8.4 | near tie iff \|Ψ\_a − Ψ\_b\| < δ\_tie for the best two answers; report both and run round n+1 in parallel; when both clear L\_c it is the contested form | output form | EQUATION |
| 117 | Coordinate cache (context gate) | 8.11 | C\_u = smallest set S with Σ\_(g in S) ñ\_ug ≥ 0.8 Σ\_g ñ\_ug; used iff max\_(g in C\_u) fit(g, z\_q) ≥ τ\_C, else skipped | M8 G\_q | EQUATION |
| 118 | Sphere cache | 8.11 | K\_S = smallest ball set with Σ\_(j in K) ñ\_Sj ≥ 0.8 Σ\_j ñ\_Sj; round one lights K\_S first | M4 round one | EQUATION |
| 119 | Coordinate tree | 8.11 | tree: user → C\_u → spheres → K\_S; a lookup follows the edges with the largest A\_u(e) | M8, M4 | EQUATION |
| 120 | Active tethers | 8.11 | A\_u(e) ← min(1, A\_u(e) + η\_T) on each answer that uses e, the strengthen-with-use form of Eq. 50; unused edges fade on the relative half-life; inside the tree only | order of the lookup | EQUATION |
| 121 | Tether sparks across galaxies | 8.11, 8.6 | a spark leaves galaxy g only along an affinity tether with A\_jk > a\_min (A of Eq. 52) and g(k) ≠ g(j) | M5 | EQUATION |
| 122 | No bead cache | 8.11 | none: it states an absence. Each round evaluates M1 fresh from p\_i(z\_q, t), so nothing at bead level is stored between rounds | M1 | NO EQUATION |
| 123 | 80% first-round claim | 8.11, 14.1 | P\_1 = #{q : \|Ψ^(1)\| ≥ ψ\* and right} / #{q from users with history} ≥ 0.80, untested | test metric | EQUATION |

Section 8.13 writes these rows into one master equation, Ψ(q,t) = 2 arctan L\*(q,t). Each row is either a term of that equation, the state it reads, one of its three special forms, or a read-out listed there with the reason it adds no term.

## Appendix: Equation numbers and old labels

The numbered display equations run 1 to 86, all in Part 2, in order, beside two short unnumbered displays (the ball offset rule of Section 3.3 and the anchored step of Section 11.2); Part 1 has none. The master equation's steps sit in two of them: M1 to M7 in Eq. 57, and M0 (galaxy pick) and M8 (universe judge) in Eq. 59.

The released test scripts cite older equation labels. The table maps the 35 old labels that the test suite cites to the numbers here. Direct means the same rule. Nearest means the closest rule here, which is not identical. Replaced means a later rule took its place. Retired means no equation in this paper matches it. Baseline means the label names a reference arm, not a rule of the model.

| Old label | What it was | Here | Match |
| --- | --- | --- | --- |
| (51a) | Read-count decay b(k) | None; fading is Eq. 27 and 28 | Retired |
| (51b) | Attention scaled by b(k) | None; nearest Eq. 41 (spotlight) | Retired |
| (51e) | Dilution by a heavier neighbor | Eq. 20 and 21 | Nearest |
| (51f) | Rate of that dilution | Eq. 20 | Nearest |
| (72d) | Dark energy rate | None | Retired |
| (72e) | Running center | Eq. 24 (center of mass) | Nearest |
| (72g) | Backward check against a placebo | None | Retired |
| (72k) | Mirror rule for the negative side | Eq. 36 (hollow side) | Nearest |
| (72t) | Stop after steady estimates | Eq. 51 and 73 | Nearest |
| (72u) | z from the tolerance | Eq. 47 | Nearest |
| (72v) | Act only on a strong lean | Eq. 2 and 47 (80 percent act line) | Replaced |
| (73a), (73b) | Fused base match | None; baseline for the identity check | Baseline |
| (73c) | Centering in the embedding | Eq. 10 to 13 | Nearest |
| (73d) | Mass-over-distance link | Eq. 50 and 52 (tethers) | Nearest |
| (73e) | Title bead | None | Retired |
| (73f) | Gate on every key | Eq. 44 (bead gate) | Nearest |
| (73g) | Question word expansion | None | Retired |
| (73h) | Group-centered feature | None | Retired |
| (73i) | Standing from a link walk | Eq. 54 (link walk) | Direct |
| (73k) | Not stated in the earlier test scripts | None found | Retired |
| (73l) | Core score | Eq. 43 to 46 (roll-up) | Replaced |
| (73m) | Rank score on the pi scale | Eq. 56 and 43 | Nearest |
| (74a) | Log-odds L | Eq. 1 | Direct |
| (74b) | Pi scale and zones | Eq. 1 and 47 | Direct |
| (74c) | Never reaches plus or minus pi | Eq. 61 | Direct |
| (75a) | Coordinate frame | Eq. 10 | Nearest |
| (75b) | Scaled galaxy radius | Eq. 12 and 13 | Nearest |
| (75c) | Position on the sphere | Eq. 12 and 13 | Nearest |
| (75d) | Ball volume | Eq. 19 (relevance is mass) | Replaced |
| (75e) | Last coordinate rule | Eq. 10 to 18 | Nearest |
| (77a) | Fixed time-decay weight | Eq. 28 (relative half-life) | Replaced |
| (77b) | Fade plus new evidence | Eq. 3 | Nearest |
| (77c) | Strengthen over a window | Eq. 20 | Nearest |
| (77d) | Fade of the weakest | Eq. 27 | Nearest |



What changed in each version is listed on the paper's Zenodo page.
