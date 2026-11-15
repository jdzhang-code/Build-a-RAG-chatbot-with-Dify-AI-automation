# 11/13 Study Notes: Dify Knowledge-Base Chunking and Retrieval Experiments

Nov 13, 2026 · Jiandong Zhang

## What I did today

Started the new plan in the afternoon: set up the OpenAI account and spending limit, signed up for Dify Cloud and connected the models, and built a practice knowledge base from the TI TPS7A47 datasheet. Then, in **Retrieval Testing**, I tried 5 chunking/retrieval configurations against 4 questions and checked which chunks came back for each, and why.

**Three most important takeaways**

1. **For datasheets, chunking matters more than retrieval settings.** Dify splits on blank lines by default, and this PDF has a blank line between almost every line after text extraction, so one datasheet became 1,500+ chunks. Page headers, axis labels and single table cells all became standalone chunks and crowded out the retrieval slots.
2. **Rerank fixes "is the ranking right"; parent-child chunking fixes "is the context complete".** You need both. Final settings: parent-child chunking, both parent and child split by length (delimiter `###`), parent 2048 characters, child 300 characters, hybrid search + Rerank.
3. **Numbers inside tables are the weakest spot of a low-code setup.** Even with the best settings, the PSRR row was cut by a child-chunk boundary, with the parameter name and the value in different chunks, and the table's MIN / TYP / MAX column names were lost. This is a concrete example for later distinguishing a "low-code build" from an "engineered build".

## Concept cheat sheet

### How a knowledge base turns a PDF into something you can ask questions about

Ingestion (once per file): upload → extract text → **chunk** → compute an **embedding** for each chunk → build the index.

Query (every time): embed the question → **retrieve** a set of candidate chunks → (optional) **Rerank** → take the top **Top K** chunks and give them to the LLM to write the answer.

| Concept | In one sentence |
| --- | --- |
| Chunk | A small piece of the document. The model never reads the whole datasheet, only the few chunks that are selected |
| Segment delimiter | Where to cut. Default is `\n\n` (blank line). If you enter a string that doesn't exist in the document (e.g. `###`), it splits by length only |
| Maximum length | The maximum size of a chunk. **In Dify the unit is characters**, default 1024 |
| Overlap | How much adjacent chunks repeat, default 50 characters. Only applies when splitting by length; chunks split at blank lines have no overlap |
| Embedding | Turns text into a vector (a coordinate in "meaning space"); texts with similar meaning are close. Model used: text-embedding-3-small |
| High-quality index | Uses embeddings, matches by meaning; finds paraphrases |
| Economical index | Keyword index only, matches literally; no embedding cost, but misses rephrased questions |
| Vector search | Matches by meaning. Good with paraphrases, insensitive to exact strings like part numbers and parameter names |
| Full-text search | Matches literally (keywords). Very precise for exact strings, but one extra space or an abbreviation breaks it |
| Hybrid search | Runs both and merges the results. Two ways to merge: weighted scores, or a Rerank model |
| Top K | How many chunks go to the model. Max here is 10. Too small misses things; too large costs tokens and lets irrelevant content mislead the model |
| Retrieval testing | Shows only which chunks were found; no answer is generated, so no generation cost. With Rerank on there is a small Rerank cost |

### How Rerank works

- **Vector search looks at the two separately**: the question and each chunk are turned into vectors independently and compared by distance. Chunk vectors are precomputed at ingestion, so it's fast, but the model never sees both together and can only judge "roughly similar".
- **Rerank looks at them together**: it reads "question + one candidate chunk" as a pair and outputs a 0–1 relevance score. It can notice whether the part number matches, whether the question is about input or output, and whether the chunk actually gives "how much".
- **It can't be precomputed**: each question requires pairwise reading on the spot, so it's only applied to the few dozen candidates from the first stage: "coarse retrieval first, fine ranking second".
- **With Rerank on, the scores are Rerank's scores**, independent of the retrieval mode. The retrieval mode only decides which chunks become candidates.
- **Rerank judges relevance, not which number is right.** When three chunks all genuinely answer "input voltage range", it can't tell which one comes from the Recommended Operating Conditions table.
- Cost: Cohere is about $2 per 1,000 searches; Voyage rerank-2.5-lite is billed per token with a large free allowance.

### Parent-child chunking

Use **small chunks (children) for matching** the question; on a hit, give the model the **large chunk (parent)** that contains it. Small chunks match precisely; large chunks carry full context.

- Parents have two modes, "paragraph" and "full document". Don't use full document: it keeps only the first 10,000 tokens.
- Multiple child hits inside the same parent are merged into one result, so you may get fewer results than Top K.
- **A knowledge base's chunking structure (general / parent-child) is fixed at creation.** You can't change it on an existing knowledge base, only create a new one. Within the same structure, delimiters and lengths can be changed in the document settings, followed by reprocessing.

## Experiment log

Corpus: TI TPS7A47 datasheet (2.17 MB). No generation model involved; retrieval testing only.

### Five configurations

| Config | Chunking | Retrieval | Number of chunks |
| --- | --- | --- | --- |
| A | General default: `\n\n`, 1024 chars, overlap 50 | Hybrid + weights, Top K 3 / 5 / 10 | 1,500+ chunks, many 9–30-character fragments |
| B | Same as A | Hybrid (or vector) + Rerank | Same as A |
| C | General: `###`, 1024 chars (split by length) | Hybrid + weights, Top K 5 | A dozen to a few dozen chunks, each 1,000+ chars |
| D | Parent-child: parent `###` 2048, child `\n` 256 | Hybrid + Rerank | 54 parents; the parent holding the Electrical Characteristics table has 76 children |
| E | Parent-child: parent `###` 2048, child `###` 300 | Hybrid + Rerank | 54 parents; the same parent has only 7 children |

### Results for the four questions

"Retrieved?" uses only yes / no / half, matching the test-set convention. Blank = not tested.

| Question | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| 1 Output noise (text / table) | No (Top K 3); 5th at Top K 10 | Yes, 1st at 0.92 | | Yes, missing bandwidth condition | Yes, with conditions, 0.93 |
| 2 Input voltage range (table) | Yes, but 1st is the "output" heading | Yes, top 3 all about input | No, all scores around 0.3 | | |
| 3 PSRR at 1 kHz (table) | No, all "PSRR (dB)" axis labels | | | | No, table row was split |
| 4 Recommended capacitors (text) | Half, 1st is a layout tip | Half, answer sentence split across two chunks | | | |

Question 5 (I2C, out of scope) was not tested today.

### Lesson: change one thing at a time

The first time I turned on Rerank for Q1, I also switched hybrid to vector, so I couldn't tell which change mattered. Re-testing "hybrid + Rerank" gave exactly the same result (same 5 chunks, same scores), which confirmed that Rerank was what mattered.

## Per-question details

### Q1: What is the output noise of the TPS7A47?

- **A**: At Top K 3, two slots were taken by the 9-character header chunk "TPS7A47xx". At Top K 10 the answer chunk ("ultralow-noise (4 µVRMS)") ranked 5th, behind marginal chunks like automotive part names and revision history, all scored 0.50–0.56.
- **B**: The answer chunk rose to 1st (0.92), with 2nd at 0.83, opening a gap; the header chunks dropped out.
- **D**: Same child hit as B; it returned the 1,873-character parent. But part-number-only children also pulled in irrelevant parents (package addendum, Handling Ratings); the Electrical Characteristics parent was hit through the child "TPS7A4700," not through the Vn row.
- **E**: Children became full text passages. "Output Voltage Noise: 4 µVRMS (10Hz, 100kHz)" in the features list was hit (0.93), and the answer included the bandwidth condition.

Reference answer: Electrical Characteristics, Vn row: **4.17 µVRMS** at VI = 3 V, VO(nom) = 1.4 V, COUT = 50 µF, CNR = 1 µF, BW = 10 Hz to 100 kHz; there's also a row for VO = 5 V. Page 1 says "4 µVRMS (10Hz, 100kHz)". Answering "4 µVRMS" without conditions counts as partial.

### Q2: What is the input voltage range?

- **A**: Found, but 1st was the subheading "Output voltage range". Weighted hybrid is insensitive to a one-word difference like input / output. 5th was a plot axis label "Input Voltage (V)".
- **B**: Top 3 all about input; output dropped to 0.70. But Rerank ranked "+3V to +36V" above "3 V to 35 V".
- **C**: Chunks too large; the answer sentence was buried in 1,000+ characters, diluting both vector and keyword signals. Top 5 were all irrelevant, scores 0.29–0.37.

The datasheet has two numbers: "+3V to +36V" in the page-1 features and "3 V to 35 V" in the description. **Reference answer: 3 V to 35 V** (5.5 Electrical Characteristics table, VI input voltage range row, MIN 3, MAX 35; seen in the LLM input on the evening of 11/13). The +36 V on page 1 is a summary figure. This question didn't name the part; fix on Monday.

### Q3: What is the typical PSRR at 1 kHz?

- The first attempt left a placeholder note in the question ("pick a frequency from the datasheet"); discarded and re-run.
- **A**: Both 5 and 10 results were all "PSRR (dB)", the y-axis label of a dozen-plus PSRR plots. Identical text, identical scores; Rerank couldn't separate them either.
- **E**: Retrieved plot titles (PSRR vs Output Voltage / vs IO) and paragraphs explaining PSRR, scores 0.46–0.64, no values.
- **Checked the document's chunk list**: the table was extracted row by row and the PSRR row was intact, but a 300-character child boundary cut it: C-6 ends with "…CNR = 1 µF, f" and C-7 starts with "= 1 kHz 78 dB", followed by the Vn row. C-6 also mixes in several other rows (shutdown current, enable voltage, etc.).
- At first I searched the PDF for "PSRR" and thought there was no value; page 1 actually uses the full name "Power-Supply Ripple Rejection" and the table says "Power-supply rejection ratio". I had briefly misclassified it as a figure question; corrected to table question.

Reference answer: Electrical Characteristics, PSRR row: **78 dB** at VI = 16 V, VO(nom) = 15 V, COUT = 50 µF, IO = 500 mA, CNR = 1 µF, f = 1 kHz (confirm which column on Monday). Page 1 also has "82 dB (100Hz), ≥ 55 dB (10Hz, 10MHz)".

### Q4: What input and output capacitors are recommended?

- **A**: 1st was the layout tip "Orient input and output capacitors"; 4th and 5th were the section headings "7.2.2.1.1 Input and Output Capacitor Requirements" and "7.2.2.1 Capacitor Recommendations", separated from their body text.
- **B**: The layout tip dropped out and the real requirement chunk came in, but one sentence was cut in half: "…ceramic capacitors of 10 µF or greater at the" | "input and output. Optimal noise performance… 50 µF." The first half scored only 0.62, behind two empty headings.

Reference answer: **ceramic capacitors of 10 µF or greater** on both input and output; noise performance is characterized with a total output capacitance of 50 µF; a low-ESR input capacitor helps reduce noise.

## Ten findings

1. **Default blank-line splitting is a disaster for this kind of PDF.** Short pieces are never merged; headers, axis labels and cells all become standalone chunks.
2. **Fragments containing only a part number or parameter name steal score.** When the question includes the part number, chunks like "TPS7A47xx" look similar both literally and semantically but have no content.
3. **Duplicate fragments can fill all of Top K** (a dozen "PSRR (dB)"). Same text, same score; Rerank can't help. This can only be fixed at the chunking layer.
4. **Chunks that are too large don't work either.** After splitting into 1,000+-character chunks the answer was diluted and Q2 was no longer found. Small chunks match precisely, large chunks carry context: that's why parent-child chunking exists.
5. **In parent-child chunking, children should also be split by length.** With children split on newlines, one parent had 76 cell-sized children, and junk children still pulled in irrelevant parents. With 300-character children, each child is a full passage, and scores are higher and more concentrated.
6. **Rerank fixes ranking errors**: input / output confusion, part-number fragments, layout tips taking slots. With it on, there is a clear score gap between relevant and irrelevant.
7. **Rerank can't decide which number is right.** When a parameter has several values (35 V / 36 V), you need a prompt rule (list all, with conditions) and a test set that states which table is authoritative.
8. **When a sentence or table row is cut by a chunk boundary, neither half looks similar enough.** Q4's "10 µF…at the | input and output" and Q3's "…f | = 1 kHz 78 dB" are both examples.
9. **Column names are lost after table extraction.** Each row is just a string like "2.55 8 µA"; MIN / TYP / MAX appear once in the header, so the model easily mistakes a maximum for a typical value.
10. **One parameter has many spellings**: PSRR / Power-Supply Ripple Rejection / Power-supply rejection ratio; "1kHz" vs "f = 1 kHz". Keyword search and the chunk-list search box only match literally (one extra space and it fails); vector search and Rerank can match them.

**Clue for the score threshold** (with Rerank on): Q1 answer 0.92, marginal 0.83; Q2 relevant ≥ 0.84, irrelevant ≤ 0.70. There seems to be a gap around 0.75–0.8 between relevant and irrelevant, but only two questions; decide with more questions in E5 on 11/18.

## Changes to later plans

| Runbook | Change |
| --- | --- |
| 11/16 | Question-writing rule 3: reference answers for table questions must state which row and which column (MIN / TYP / MAX); the same parameter may be written differently, with different values, on page 1 and in a table, so state which table is authoritative |
| 11/17 | Tuned build chunking changed to parent `###` 2048 characters, child `###` 300 characters, with the reasoning and known weaknesses written down |
| 11/18 | E3 changed to parent 2048 → 4096; E4 changed to child 300 → 500; E2 token estimate converted from characters |

The default build (11/16) still uses Dify's out-of-the-box defaults; its purpose is to show the out-of-the-box result. Today's experiments suggest it will fail broadly on table questions, which is exactly where the tuned build has to prove itself.

## Evening follow-up: Chatflow chatbot

In the evening I built `practice-chatbot` early (Chatflow: User Input → Knowledge Retrieval → LLM → Answer, using the parent-child knowledge base, model gpt-5-mini). Pitfalls: the Knowledge Retrieval node wasn't connected at first; when the LLM's CONTEXT field isn't set, the Context option in the prompt is greyed out and unclickable; in the new Dify version the user's question is called `query` under USER INPUT, not `sys.query`.

| Question | Result | Verdict |
| --- | --- | --- |
| Input voltage range | Listed both +3 V to +36 V (page 1) and 3 V to 35 V (power-supply recommendations), each with its source | Correct behavior; Recommended Operating Conditions table not retrieved, so Retrieved? = half |
| Typical PSRR at 1 kHz | Answered "Not found in the material", noting the material only has PSRR plots | Wrong (should have answered); failure reason: not retrieved |
| Output noise | Gave page 1's 4 µVRMS (10Hz, 100kHz), not the Electrical Characteristics 4.17 µVRMS with VI, VO conditions | Partial; Retrieved? = half; failure reason pending a look at Tracing |
| Set output voltage via I2C (out of scope) | Answered "Not found in the material", noting the datasheet only covers grounding or floating the ANY-OUT pins | Correct refusal |

Two common problems:

- **Sources didn't follow rule 3**: both answers cited the document number "TPS7A4700, TPS7A4701 SBVS204G …" instead of the file name `tps7a47.pdf`. The number was read from the page footer. Noted; decide whether to change the prompt after all 5 questions are tested.
- **Footers pollute child chunks (finding 11)**: Tracing for the PSRR question showed none of the 3 parents contained the Electrical Characteristics table; most of the 4 child hits were the footer "TPS7A4700, TPS7A4701 SBVS204G – JUNE 2012 – REVISED MAY 2026 … Submit Document Feedback … Product Folder Links". Every page has it, about 150 characters, while a child is only 300 characters. When the question contains "TPS7A47", these footer chunks look most like the question, and dozens of near-identical footer chunks push the actual table rows out of Top K. The 3rd parent was only 234 characters, almost all footer. Same class of problem as the morning's "TPS7A47xx" header chunks.

Score clue: all 3 results this time were between 0.71 and 0.80 and all irrelevant, consistent with "relevant chunks ≥ 0.84" (now data from a third question).

**Context carries no file name (finding 12)**: copying the LLM node's input and searching for `tps7a47.pdf` finds 0 hits. Only the chunk text is passed to the model, so all four answers cited the document number plus page; that's not the model's fault. Page numbers came from the footer ("14 Submit Document Feedback"), so when E7 removes footers it must keep the page as a marker like "[p.14]". Also, parents are concatenated with no separator, so the model can't tell where one passage ends.

Resulting change: from v0, prompt rule 3 becomes "give the page number and the section or table name (the file name is shown by the system automatically; don't write it)", written into the 11/17 runbook.

## Cost figures (for the cost log)

- One 2.17 MB datasheet: embedding used **19,919 tokens** in total, less than a tenth of a cent at text-embedding-3-small pricing. Ingestion cost is negligible.
- With parent-child chunking: 54 parents, averaging 1,285 characters; embedding took 13–30 seconds.
- Each parent is about 2,000 characters (~500 tokens); at Top K 5 the material sent to the model is about 2,000–2,500 tokens.

## To-do

- [ ] Test Q5 (I2C, out of scope) on `practice-parent-child`, record the highest Rerank score as a third clue for the score threshold
- [x] Q2: confirm in the Recommended Operating Conditions table which number is authoritative for the input voltage range
- [ ] Q3: confirm which column (MIN / TYP / MAX) 78 dB is in
- [ ] Fill in the retrieval test log with the results table above
- [ ] Record the embedding token count in the cost log
- [ ] Use `practice-parent-child` for tomorrow's chatbot and workflow practice; delete both practice knowledge bases before building the real ones on Monday
- [ ] Check `practice-chatbot`'s Knowledge Retrieval node: are Top K and Rerank still at default values (workflow node retrieval settings are separate from the knowledge base's defaults)?
- [ ] Control experiment: ask "power-supply rejection ratio at f = 1 kHz" without the part number and see whether footer chunks still rank first
- [ ] Evening Python practice (optional): after PDF-to-text conversion, remove repeated header/footer lines and output .md, for E7 on 11/17
