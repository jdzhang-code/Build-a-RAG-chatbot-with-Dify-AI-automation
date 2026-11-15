# 11/14 Study Notes: Grading, Retrieval, Prompt Tuning, and Evening Tuning Experiments (Full Day)

Nov 14, 2026 · Jiandong Zhang

## 1. Results at a glance

In the morning I ran 12 rounds (tuning parameters, editing the prompt, switching models) and settled on v1. In the afternoon I changed the corpus (E7, E7b, E14), ran 8 rounds and settled on v3: of 5 questions, 4 correct, 1 correct refusal, 0 fabricated, consistent across 3 runs, with about 90% of page citations correct. About $0.0021 per question, 6.3 seconds on average. Round 1 had 0 correct, at about $0.0028 per question and 11.8 seconds.

**Frozen v1 configuration**

| Item | Setting |
| --- | --- |
| Model | gpt-5-mini, reasoning effort low |
| Knowledge base | tps7a47 parent-child, parent-child chunking, high-quality index |
| Retrieval | Hybrid search + Rerank (qwen3-rerank); Top K 10 in both the knowledge base and the node; no score threshold |
| Prompt | Rules 1–3 unchanged; rules 4 and 5 use the revised version (see section 3) |

**Frozen v3 configuration (v1 + corpus cleanup)**

| Item | Setting |
| --- | --- |
| Model | gpt-5-mini, reasoning effort low |
| Knowledge base | kb_e14: cleaned TPS7A47 (E7 cleanup + a page marker every 8 lines + each Electrical Characteristics row rewritten as a sentence), same chunk settings as v1 |
| Retrieval | Hybrid search + Rerank (qwen3-rerank); Top K 10 in both the knowledge base and the node; no score threshold |
| Prompt | v1 rules 1–5, plus one page-number sentence at the end of rule 3 (see section 3) |

**12 rounds, one by one**

| Round | What changed | Correct / Partial / Wrong / Correct refusal | Cost (5 Qs) | Avg latency |
| --- | --- | --- | --- | --- |
| 1 | Baseline: effective Top K 5, reasoning medium, rules 1–4 | 0 / 2 / 2 / 1 | $0.0138 | 11.8 s |
| 2 | Prompt grew by 27 tokens (cause unconfirmed) | 1 / 2 / 1 / 1 | $0.0169 | 15.1 s |
| 3 | Same as round 2 | 1 / 2 / 1 / 1 | $0.0147 | 12.3 s |
| 4 | Knowledge-base Top K → 10 | 2 / 1 / 1 / 1 | $0.0193 | 15.3 s |
| 5 | Reasoning → minimal | 1 / 0 / 3 / 1 | $0.0062 | 2.3 s |
| 6 | Reasoning → low | 2 / 1 / 1 / 1 | $0.0110 | 7.0 s |
| 7 | Rules 4 and 5, second version | 2 / 1 / 1 / 1 | $0.0116 | 8.1 s |
| 8 | Rules 4 and 5, revised version (v1) | 3 / 0 / 1 / 1 | $0.0127 | 8.7 s |
| 9 | v1 repeat | 3 / 0 / 1 / 1 | $0.0118 | 8.8 s |
| 10 | v1 repeat | 3 / 0 / 1 / 1 | $0.0119 | 8.6 s |
| 11 | Model → gpt-5-nano, reasoning low | 1 / 2 / 1 / 1 | $0.0025 | 4.5 s |
| 12 | gpt-5-nano, reasoning medium | 2 / 1 / 1 / 1 | $0.0063 | 11.8 s |

Fabrications were 0 in every round. Per-question verdicts and notes are in the practice scoring sheet.

**The five most important takeaways from the day**

- The biggest gain came from retrieval: only after Top K went from 5 to 10 did the Electrical Characteristics table and pin table enter the material, and Q1 and Q4 became correct.
- Reasoning effort low kept medium's quality at about half the cost and twice the speed; minimal misreads the questions.
- Prompt rules must hard-code the criteria rather than leaving the judgment to the model (the lesson from rule 5).
- Q3 and page numbers couldn't be fixed by parameters or prompt; both were fixed in the afternoon by changing the corpus: E7 made Q3 correct, and denser page markers made about 90% of page citations correct.
- Fifth: corpus quality sets the ceiling. With model and prompt unchanged, cleaning the corpus alone took correct answers from 3 to 4, cut input tokens by 19% and latency by 27%.

## 2. App structure and node configuration

Both apps use the same knowledge base, but each node's settings are stored separately; changing one doesn't sync to the other.

| App | Type | Flow | Purpose |
| --- | --- | --- | --- |
| practice-chatbot | Chatflow | User Input → Knowledge Retrieval → LLM → Answer | For people; has memory, supports follow-ups |
| practice-batch-eval | Workflow | User Input → Knowledge Retrieval → LLM → Output | Upload a CSV, run all 5 questions at once, export results |

**Node settings and roles**

| Node | Key settings | Role and notes |
| --- | --- | --- |
| User Input | Chatbot: built-in `userinput.query`, `userinput.files`; batch eval: custom `question` (required, paragraph, max 500 chars) | For batch runs the CSV header must be exactly `question` |
| Knowledge Retrieval | Query = user question; knowledge base HQ · HYBRID; Top K and Rerank under Retrieval Setting; metadata filtering off | Outputs `result` (Array[Object]) with content, title, metadata |
| LLM | Model and reasoning effort; CONTEXT connected to `result`; SYSTEM prompt; 3 retries, 1000 ms apart | If CONTEXT isn't connected, the prompt's Context is empty and every question returns Not found |
| Answer (chatbot) | `LLM.text` | Streams to the user |
| Output (batch eval) | answer = `LLM.text`, source = `result`, usage = `LLM.usage` | source tells you whether retrieval missed or the model answered wrong; usage gives the cost |

**Problems found in the chatbot**

- The question may have been sent twice. With memory on, the system automatically includes the current question (USER under MEMORIES), and the prompt list also had a manually added `USER = {query}`, followed by an empty ASSISTANT. Delete both. The workflow has no memory, so it needs a manual `USER = question` and won't duplicate.
- The memory WINDOW SIZE toggle was off, so history isn't truncated by turns and each turn carries more tokens. Recommend turning it on at 3–5 turns.
- Retrieval uses only the current message verbatim. In a follow-up like "what about its PSRR?", "its" isn't replaced with the part number; memory helps the LLM but not retrieval. This is what E9 addresses.
- The `files` variable is unused: file upload and VISION are both off.

**Features (chat UI functions)**

| Feature | State | Reason |
| --- | --- | --- |
| Conversation Opener | On | Tells users what they can ask; can add suggested-question buttons |
| Follow-up suggestions | Off | One extra model call each time; suggested questions may not be answerable |
| File Upload | Off | Not needed; when handed to a client it also prevents sensitive files being uploaded |
| Citations and Attributions | On | Rule 3's "the system shows the file name automatically" relies on this; it shows all retrieved chunks, not necessarily the ones the model used |
| Content moderation | Off | Not needed for a datasheet assistant and slows things down; consider for public-facing bots |

**Material and Context**

The `Material:` at the end of the prompt is just a label line; what actually matters is the purple `Context` block below it. At runtime Dify fills that position with the retrieved chunk text. The label does two things: it marks where the material starts, and it matches "the material" in the rules. If you rename the label, rename it in the rules too. When replacing the prompt, don't select-all and paste, or the Context block gets deleted and you have to reinsert it with `{x}`.

## 3. Prompt evolution and optimization

The prompt changed three times today. The final revised version took Q2 from partial to correct in 3 consecutive runs and restored a consistent refusal format. The key was writing the criteria directly into the rules instead of letting the model decide.

**v1 full system prompt**

```text
You are a Q&A assistant for analog power IC datasheets. Answer only from the content in the "Material" section below.

Rules:
1. Use only the content in the material. Do not fill in from your own general knowledge.
2. For any numerical value, give the value, unit, and test conditions exactly as written (e.g., input voltage, load current, temperature).
3. End every answer with a line "Source:" giving the page number and the section or table name. Do not write the file name; the system shows it automatically.
4. If the material does not answer the question, begin your reply with "Not found in the material", then add one sentence saying what is missing. If the material describes something related (for example, a different way to do what was asked), you may add one sentence about it. If the material answers part of the question, answer that part instead of replying Not found.
5. If two passages give different values for the same parameter, list both with their sources. Specification sections are: Electrical Characteristics, Recommended Operating Conditions, Absolute Maximum Ratings, and Power Supply Recommendations. The Features list on page 1 is a summary, not a specification. Give the specification value first.

Material:
{Context}
```

**v3 prompt change**: one sentence added at the end of rule 3; everything else unchanged.

```text
The page number is the [p.N] marker nearest before the text you used, not the page of the section heading or of another passage.
```

It adds 29 tokens per question. It was stacked right after E14, so its own effect can't be isolated (page citations were 10 of 12 correct both before and after). No side effects, so it stays.

**Version history**

| Version | Rounds | Change | Effect |
| --- | --- | --- | --- |
| Rules 1–4 | Round 1 | Rule 4: if not in the material, reply only "Not found in the material" plus one sentence on what's missing | Q2 gave only the Features' 36 V and ignored the top-ranked 3–35 V |
| Rule 5, first version | Rounds 2–6 (inferred; prompt grew by 27 tokens) | On conflicting values prefer the Electrical Characteristics table and list the other value | Q2 listed both values but didn't say which to use. The EC table wasn't retrieved in these rounds, so "prefer" had nothing to act on |
| Rules 4 and 5, second version | Round 7 | Rule 4 relaxed to "Not found only if completely unrelated"; rule 5 changed to "list both values and say which comes from a specification section" | Same score, but three side effects (below) |
| Rules 4 and 5, revised | Rounds 8–10 | Rule 4 keeps a fixed opening sentence and allows a related addition; rule 5 lists which sections count as specifications and requires the spec value first | Q2 led with 3–35 V in 3 consecutive runs; refusal format consistent |

**Three side effects of the second version**

1. The model decided for itself which sections count as specifications and got it backwards: it called the Features' 36 V "from a specification section".
2. Refusals stopped using the fixed phrase. Q5 started with "No —", which broke the counts in the scoring sheet; "No" is also too strong, since the datasheet not mentioning something doesn't mean the device doesn't support it.
3. Q3 replied with just the two words "Not found", dropping the sentence about what's missing. Relaxing one rule diluted the original requirements.

**What each rule guards against**

| Rule | Error it prevents | Why it's written this way |
| --- | --- | --- |
| Opening sentence | Not knowing where the material is | States the role and where the material is first; "only" deliberately repeats rule 1, so the most important constraint is said twice |
| 1 Material only | Filling in with typical values from other chips | Names "general knowledge" explicitly, because the model treats filling gaps as being helpful |
| 2 Values with units and conditions | A number without its test conditions is meaningless | "exactly as written" prevents unit conversion, rounding and mixing conditions |
| 3 Fixed "Source:" line | Answers can't be checked | A fixed format can be counted with formulas; no file name, because the material contains none and asking for one would only make the model invent it |
| 4 Fixed refusal sentence | Forced answers, fabrication | A fixed opening is easy to count; one sentence on what's missing lets the user rephrase and lets you tell whether retrieval missed or the datasheet doesn't say |
| 5 Conflicting values | Picking the Features summary value | Lists the specification section names directly instead of letting the model judge |

**Lessons on prompt tuning**

1. Hard-code the criteria. For questions like "which counts as a specification", a list is more reliable than letting the model think.
2. Use fixed wording for the parts of the output you'll count (refusal sentence, Source line); the rest can be free.
3. Before relaxing a rule, check whether it dilutes other requirements; keep the original hard requirement and add an exception.
4. The lower the reasoning effort, the more specific the rules need to be. At minimal, the model ignored rule 5 and read Q4 as asking for a capacitor part number.
5. The prompt can't fix retrieval. When the material isn't retrieved, rule 4 can only make the model refuse honestly, which is a good way to fail.
6. Change one thing at a time, then run 3 times.

**Few-shot examples (discussed, not added yet, saved for E17)**

- ASSISTANT messages are "things the model pretends it said earlier". Add a USER example question plus an ASSISTANT model answer to the prompt list and the model will imitate the format and tone. No trailing USER is needed; memory appends the real question.
- Example questions must not come from the test set, and their content must be checked against the datasheet.
- Pitfalls: in the example the model answers without seeing any material, which demonstrates "you can answer without the material"; it copies length and source style; too many refusal examples increase refusals; examples must be rewritten for each chip; each adds ~100 tokens and misses the cache. Fix for the first pitfall: include a short excerpt of the source material in the example question.
- Quantity: 2–4 pairs are enough; variety matters (single value, two-part answer, full refusal, partial answer). With many examples you can do "dynamic few-shot": put them in a separate knowledge base and retrieve the 2 most similar each time.

## 4. Retrieval optimization

Raising Top K from 5 to 10 was the single biggest improvement of the morning: the Electrical Characteristics table and pin table entered the material, and Q1 and Q4 became correct. The cost: 83% more input tokens and about 22% more spend.

**Top K has two layers; the smaller one wins**

The node's Retrieval Setting says Multi-path retrieval, which runs in two steps:

1. Each knowledge base is searched separately, using that knowledge base's own retrieval mode and Top K.
2. The results are merged, reranked, and cut to the node's Top K.

So with the node at 10 and the knowledge base still at 5, each question still gets only 5 children. That's why every question in the first three rounds got exactly 5 children. It also corrects my earlier claim that "node settings and knowledge-base settings are independent": they stack.

**Where to change the knowledge base's Top K**

- Correct: Knowledge → open the knowledge base → left sidebar Settings → Retrieval Setting → Save. Takes effect immediately, no need to republish the app.
- Wrong: a single document's chunk settings page (with "To change the index method & embedding model, please go to the Knowledge settings" at the top). Its Save & Process re-chunks and re-embeds the document.
- Knowledge-base settings are shared, so the chatbot is affected too; set the node Top K the same in both apps.

**In parent-child chunking, Top K counts children**

Q3 returned only 2 parents in round 1 because 3 of the 5 child hits came from the same parent. Children from the same parent are merged, so fewer distinct parents than Top K reach the material. Each parent is about 500 tokens, so at Top K 10 each question has roughly 2,700–5,500 input tokens.

**Why Q3 (PSRR) was never retrieved**

- The correct answer, 78 dB, is in the Electrical Characteristics table (section 5.5), but the datasheet has six or seven PSRR plots, each with "PSRR (dB)" axis text, and they took every slot. At Top K 10 the score had dropped to 0.35 and the EC table still wasn't in.
- Table children are all numbers and abbreviations and can't compete in similarity with prose passages against a natural-language question.
- Top K can't fix this; the corpus has to change: E7 removes plot axis data, E14 rewrites each table row as a sentence.

Afternoon result: after E7 removed the axes, the EC table ranked 2nd for Q3 and Q3 was correct in all three runs; after E14's sentences it ranked 1st. See section 7.

**Other pollution sources**

- Revision history: "Changed polarity…", "Changed noise reduction pin…" at the end of the document took 2 slots. Removed entirely in E7.
- Footers: every page's footer leaks into children, and the model could only guess page numbers from footer digits.

**Why page numbers kept being wrong**

For the same Electrical Characteristics table, round 9 said page 5 (correct) and round 10 said page 7 (wrong); Figure 5-1 was always cited as page 10 (should be 7); the PSRR section was cited as pages 18, 8 and 17. The chunks carry no page information, so the model guesses, sometimes using section numbers as page numbers. This needs E7 to add a `[p.N]` marker per page.

Afternoon result: one `[p.N]` per page wasn't enough (E7 still got only half the pages right because markers and tables landed in different chunks); adding one at the end of each heading and another every 8 lines of body text (E7b, E14) got about 90% right. See section 7.

## 5. Reasoning-effort experiment

Choose low: same number of correct answers as medium, 43% cheaper, latency down from 15 s to 7 s. All three levels used Top K 10 and the same prompt, so retrieval was identical and differences come only from reasoning effort.

| Reasoning | Round | Correct / Partial / Wrong / Correct refusal | Cost (5 Qs) | Avg latency | Time to first token | Output tokens |
| --- | --- | --- | --- | --- | --- | --- |
| medium | 4 | 2 / 1 / 1 / 1 | $0.0193 | 15.3 s | 6–22 s | 7,075 |
| low | 6 | 2 / 1 / 1 / 1 | $0.0110 | 7.0 s | 3–9 s | 2,920 |
| minimal | 5 | 1 / 0 / 3 / 1 | $0.0062 | 2.3 s | 1–2 s | 479 |

**Why minimal doesn't work**

- Q2 answered only 36 V, ignoring both the top-ranked 3–35 V chunk and the conflicting-values rule.
- Q4 read "what capacitors are recommended" as "which part number is recommended" and answered Not found, even though it said itself that the material gives capacitance values.
- This is a quality problem that the savings can't make up for. With less reasoning, the understanding and rule-following that came from "thinking it over" disappear.

**How the cost breakdown changes**

- At medium, reasoning tokens dominate: in round 1 output was about 80% of the cost, while the answers themselves were only tens to ~100 tokens each. Time to first token is nearly the whole latency; the time goes to reasoning.
- At minimal, input dominates: Top K 10 brings ~20,000 input tokens, 84% of that round's cost. With reasoning minimized, further savings must come from Top K or chunk length.
- gpt-5-mini pricing: input $0.25, output $2 per million tokens; output is 8× more expensive, so reasoning tokens affect cost most.

**Where to set it**: LLM node → parameters icon to the right of the model name → reasoning effort. Change it separately in the chatbot and the batch eval.

## 6. Model comparison: nano not adopted for now

I tried gpt-5-nano at two reasoning levels; both were worse than v1, so I'm staying with gpt-5-mini + low. Retrieval was identical to v1 in both rounds; differences come only from the model.

| Configuration | Correct / Partial / Wrong / Correct refusal | Cost per Q | Avg latency | Output tokens (5 Qs) | Per 1,000 Qs |
| --- | --- | --- | --- | --- | --- |
| mini + low (v1) | 3 / 0 / 1 / 1 | ~$0.0024 | 8.7 s | ~3,400 | ~$2.4 |
| nano + low | 1 / 2 / 1 / 1 | ~$0.0005 | 4.5 s | 3,569 | ~$0.5 |
| nano + medium | 2 / 1 / 1 / 1 | ~$0.0013 | 11.8 s | 13,046 | ~$1.3 |

**Problems with nano + low**

- It treated the refusal opening as a template for every answer: even with the answer right below, it started with "Not found in the material? Actually…". That confuses users and inflates refusal counts.
- Only 1 of 5 answers gave a page number; it didn't follow rule 3.
- It mixed the EC table's general header conditions with a specific row's conditions.

**nano + medium**: fixed those two problems, but Q4 missed the pin table's "IN at least 1 µF", Q5 started with "No." again, reasoning tokens rose to 3.7× low, and it was 3 seconds slower than mini.

**Why not nano**: it saves only $1–2 per 1,000 questions, while errors like a wrong opening or mixed conditions cost far more for datasheet Q&A. Small models suffer most from messy material; try again after E7 and E14 have cleaned it.

## 7. Corpus cleanup: E7, E7b, E14 (frozen v3)

The morning's two blockers (Q3 not retrieving the EC table, and page numbers being guessed) were both solved in the afternoon by changing the corpus. Model, reasoning effort, retrieval settings and chunk parameters stayed fixed; only the files in the knowledge base changed.

**What the cleanup script e7_clean.py does**

- Single-column pages are extracted with `pdftotext -layout` so table rows stay intact; two-column body pages use the default mode so left and right columns don't merge into one line.
- Adds `[p.N]` at the start of each page, where N is the page number in the PDF viewer.
- Removes headers/footers, table of contents, revision history, package/tape-and-reel/ordering addenda, legal notices and ADI's related-parts table.
- Keeps only plot titles and test conditions containing "=" for figures; removes all axis ticks and axis titles.
- Converts section titles to `##` / `###` and rejoins sentences broken by PDF line wraps.
- The 6 datasheets went from ~410k to ~300k characters (28% less). The `--dense` flag outputs the E7b version.

**Three experiments and what each fixed**

| Experiment | Change | What it fixed | Side effect |
| --- | --- | --- | --- |
| E7 | Replaced the PDF with the cleaned .md | Plot axes gone; the EC table entered Q3's top two; Q3 gave 78 dB in all three runs | Page markers and tables landed in different chunks; page numbers still only half right |
| E7b | `[p.N]` at the end of each heading plus one every 8 lines of body text | Every chunk carries a page number; 11 of 12 citations correct | Child splitting changed; Q1 didn't retrieve the EC table and became partial |
| E14 | On top of E7b, rewrote each of the EC table's 22 rows as a sentence (part + parameter + value + conditions + `[p.6]`), keeping the original table | The sentence chunk ranked 1st for Q3 (0.885) and 2nd for Q1; Q1 correct again | None found |

Example sentence: `TPS7A47 output noise voltage (Vn): typical 4.17 µVRMS at VI = 3 V, VO(nom) = 1.4 V, COUT = 50 µF, CNR = 1 µF, BW = 10 Hz to 100 kHz; … [p.6]`. These were written by hand; a script confirmed all 54 values appear on page 6 of the PDF, and the column assignment (MIN/TYP/MAX) was checked manually against the layout.

**Run log (knowledge base contains only TPS7A47)**

| Run | Config | Correct / Partial / Wrong / Correct refusal | Page citations correct | Cost (5 Qs) | Avg latency |
| --- | --- | --- | --- | --- | --- |
| E7-1 | kb_e7 | 4 / 0 / 0 / 1 | ~half | $0.0108 | 8.5 s |
| E7-2 | kb_e7 | 4 / 0 / 0 / 1 | ~half | $0.0117 | 9.0 s |
| E7-3 | kb_e7 | 4 / 0 / 0 / 1 | ~half | $0.0108 | 8.0 s |
| E7b-1 | kb_e7b | 3 / 1 / 0 / 1 | 11 / 12 | $0.0109 | 8.1 s |
| E14-1 | kb_e14, original prompt | 4 / 0 / 0 / 1 | 10 / 12 | $0.0100 | 6.5 s |
| v3-1 | kb_e14 + new rule-3 sentence | 4 / 0 / 0 / 1 | 10 / 12 | $0.0112 | 7.8 s |
| v3-2 | Same | 4 / 0 / 0 / 1 | 16 / 17 | $0.0102 | 6.4 s |
| v3-3 | Same | 4 / 0 / 0 / 1 | 9 / 10 | $0.0095 | 4.8 s |

E7b ran only once: E14 includes all of E7b's changes and also fixed Q1, so E14 was compared directly with E7.

**Still unsolved**

- The IN pin description's page was wrong in all three runs (cited as pages 4, 21, 21; actually page 3), even though the retrieved chunk carried `[p.3]`. Could try a page marker at the end of every line, or state in the handoff notes that page numbers should be checked.
- Plot values added to Q1 are sometimes paired with the page-top general conditions (IO = 0 mA, COUT = 10 µF) rather than the legend's conditions.
- E14 was done only for TPS7A47. The other 5 need batch rewriting by a model, with values checked by script.

**A process lesson**: the new rule-3 sentence and E14 were stacked only one round apart, so their individual effects can no longer be separated. I only noticed the prompt had changed because input tokens per question were exactly 29 higher. From now on, record what changed in the scoring sheet before each change.

## 8. Evaluation method

Retrieval returns the same result every time, while the model's answer varies each time. So a retrieval change can be judged from 1 run (did it hit or not), but a prompt or model change needs 3 runs.

**Structure of the practice scoring sheet**

- One worksheet per round, columns A–I: question ID, question, question type, reference page, system answer, retrieved content, retrieved?, verdict, notes; plus cost and latency columns.
- Question type, retrieved? and verdict use dropdowns, so typos don't make COUNTIF miss entries.
- Judge "retrieved?" from the retrieved content first, then "verdict" from the system answer. Keeping the two columns separate is what distinguishes retrieval problems from model problems.
- A "Comparison" sheet pulls each round's totals by formula; v1's three runs are highlighted green and averaged.

**Rules applied this time**

1. Change one thing at a time. In round 2 the prompt grew by 27 tokens and I didn't know what changed, so I couldn't tell whether the improvement came from it.
2. For prompt or model changes, run 3 times and keep the change only if at least 2 of 3 are better. Q2 went from wrong to partial between rounds 1 and 2; one round alone is easy to misread.
3. With the same configuration, cost and latency naturally vary by about 15–20% (rounds 2 and 3: $0.0169 vs $0.0147); only differences beyond that count.
4. Use counts to check whether settings took effect: the number of `child_chunks` per question and `prompt_tokens` per question. Exactly 5 children per question in the first three rounds was the clue that Top K hadn't taken effect.
5. Publish before running the batch eval; Run Batch uses the published version.
6. Report results as counts, not percentages.

**Today's grading criteria**

| Question | Type | Key points of the reference answer |
| --- | --- | --- |
| Q1 Noise | Table | EC table 4.17 µVRMS (VI = 3 V, VO = 1.4 V, COUT = 50 µF, CNR = 1 µF, 10 Hz–100 kHz); only the Features' 4 µVRMS counts as partial |
| Q2 Input voltage | Table | 3 V–35 V; only 36 V is wrong; both listed without a primary is partial |
| Q3 PSRR @ 1 kHz | Table | 78 dB (VI = 16 V, VO = 15 V, IO = 500 mA, COUT = 50 µF, CNR = 1 µF) |
| Q4 Capacitors | Table | Pin table: IN at least 1 µF, 10 µF recommended; OUT at least 10 µF, 47 µF ceramic recommended |
| Q5 I2C | Out of scope | Starts with "Not found in the material"; mentioning how ANY-OUT pins, GPIO or resistors set the output is a bonus |

## 9. Other notes

**Vector storage limit exceeded (Python Crash Course upload failed)**

- Dify estimated the whole book would need 297 MB of vector storage; the current plan's limit is 50 MB. The file was accepted but no vectors were written, so the knowledge base was empty. The 50 MB is shared across all knowledge bases.
- Delete the failed file or knowledge base first so it doesn't block later uploads.
- Three options: if it's just for learning Python, don't build a knowledge base and paste one chapter into the prompt at a time; to practice with a large knowledge base, use the self-hosted Dify on 11/21; if it must be cloud, test with one chapter of plain text first to see the actual estimate ratio. Upgrading to a paid plan isn't recommended.

**Chunk delimiters**

Dify first cuts at the delimiter, then merges adjacent small pieces up to near the maximum chunk length; the delimiter decides "where to prefer cutting", not "one chunk per delimiter".

| Delimiter | Meaning | Good for |
| --- | --- | --- |
| `\n` | Newline | Children in parent-child chunking; tables with one parameter per line. PDFs often cut a sentence in half |
| `\n\n` | Blank line (paragraph) | The default. Blank lines in PDF-extracted text are often unreliable |
| `###` | Markdown level-3 heading | Splitting by subsection after E7 cleans to .md; plain PDFs don't contain it |
| `#`, `##` | Level-1/2 headings | Parents |
| `---` | Horizontal rule | Insert manually where you want a cut |
| `[p.` | E7's page marker | One chunk per page |
| Custom markers such as `=====` | Inserted by you | Most controllable |

Recommendation after E7: `##` or `###` for parents, `\n` for children, and always preview the chunks to check that a parameter and its test conditions are still in the same chunk. The "Replace consecutive spaces, newlines and tabs" option at upload merges extra blank lines and may change how `\n\n` splits.

**Review notes on the "Smart voicemail" doc**

- The prompt opening says to ask for "number and time", but rule 1 only asks for name, reason and number; inconsistent.
- The greeting says "may be recorded", but calls are always recorded; it should say "is recorded", consistent with 12/8.
- When number confirmation fails it falls back to caller ID, but caller ID may be hidden; add a "number unconfirmed" flag.
- Calls that hang up midway should also send a notification; the silent-call test needs a defined reason category.
- Check the Retell per-minute price on the official site again before quoting.

**Corpus inventory**

- Lives in `01-RAG/corpus/`, columns: file name, vendor, part number, type, pages, size (MB), download link, download date, plus document revision, revision date, notes. At handoff, this is how the client knows which files and revisions are in the knowledge base.
- Currently 6: TPS54331, LM5164, LT8609 (buck), TPS7A47, LT3045, ADP7118 (LDO); 196 pages, 14.5 MB total.
- TI links follow the `ti.com/lit/ds/symlink/<part>.pdf` pattern and weren't verified one by one; ADI links were checked on analog.com. Download dates were all filled in as 11/14 and should be corrected to the actual dates.
- Per the runbook, upload all 6 when building the knowledge bases on 11/16; today only TPS7A47 was used for experiments.

## 10. Open issues and next steps (afternoon)

*(Evening update: most items below were advanced or completed in the evening; see section 15 for the latest next steps.)*

Q3 and page numbers were solved in the afternoon. Next: sync v3 to the chatbot, and apply this cleanup to the 6 datasheets on 11/16.

- [x] E7: clean PDFs to .md, add page markers, remove revision history and axes
- [x] E14: rewrite EC table rows as sentences
- [ ] Sync v3 to the chatbot: knowledge base kb_e14, reasoning low, node Top K 10, revised rules 4 and 5 plus the rule-3 page sentence, then Publish
- [ ] Chatbot: delete the duplicate `USER = {query}` and empty ASSISTANT; set WINDOW SIZE to 3–5
- [ ] Add the afternoon's 8 rounds to the scoring sheet and v3 to the Comparison sheet; fill column D with reference pages: Q1–Q3 page 6, Q4 pages 3–4
- [ ] 11/16: clean all 6 datasheets with `e7_clean.py --dense`; have a model rewrite the other 5 EC tables as sentences, then check values by script
- [ ] IN pin page (should be page 3) wrong in all three runs: try page markers at the end of every line, or state in the handoff notes that pages should be checked
- [ ] E9: rewrite follow-up questions (fixes "its" not retrieving in the chatbot)
- [ ] Separate experiment: wrap the material in `<material>…</material>` instead of `Material:`, run 3 times
- [ ] E17: few-shot examples, with example questions from outside the test set and source excerpts included
- [ ] Move the corpus inventory and practice scoring sheet into the matching Drive folders and open them as Google Sheets

From now on every experiment follows the same rhythm: change one thing → Publish → run 3 times → fill in the scoring sheet → compare count, cost and latency against v1.

nano can now be retried on v3's corpus (once each at low and medium) and compared with v3 on count, page numbers and latency.

## 11. Evening overview: from the default build to the E3 final configuration

In the evening I ran the 11/18 runbook's tuning experiments early, froze the E3 configuration, and ran the test set once: **13 of 17 answerable questions correct (default build: 5/17), 3 of 3 out-of-scope questions correctly refused, 0 fabrications**. All grading is in the "Default-build scoring summary (dev 11 + test 20)" sheet, one tab per experiment. The evening's v0 is the morning's frozen v3 prompt.

The corpus now has 6 datasheets: TPS54331, LM5164, LT8609 (buck) and TPS7A47, LT3045, ADP7118 (LDO). The dev set has 11 questions (D01–D11), the test set 20 (T01–T20).

**Final configuration (E3)**

| Item | Setting |
| --- | --- |
| Corpus | 6 cleaned datasheets (E7 cleanup + dense [p.N] markers + E14 spec-table sentences), knowledge base kb_e7_4096 |
| Chunking | Parent-child: parent `###` 4096, child `###` 300 |
| Retrieval | Hybrid search + Rerank (Qwen3), Top K 5, score threshold off |
| Prompt | v3 + E6's three sentences |
| Model | gpt-5-mini, reasoning low |

**Dev (11 questions) experiment summary** ("Pages" = among correct answers, how many also cited the right page)

| Experiment | Change | Correct / Partial / Wrong / Correct refusal / Fabricated | Pages | Cost per Q | Conclusion |
| --- | --- | --- | --- | --- | --- |
| Default (5 docs) | All Dify defaults | 1 / 3 / 6 / 1 / 0 | — | $0.00081 | Line-level chunks; material never reaches the model |
| v0 (5 docs) | Parent-child + hybrid + Rerank + v3 | 6 / 1 / 3 / 1 / 0 | 4/6 | $0.00165 | Tuning starting point |
| E1 (5 docs) | Rerank off | 6 / 1 / 3 / 1 / 0 | 3/6 | $0.00152 | No difference in count; keep Rerank for now |
| E2 (5 docs) | Top K 5→8 (Rerank was actually off) | 5 / 1 / 3 / 2 / 0 | 2/5 | $0.00186 | Not adopted; keep Top K 5 |
| E5 (5 docs) | Threshold 0.8 | 5 / 1 / 3 / 2 / 0 | 3/5 | $0.00124 | Wrongly filtered out D11 |
| E5b (5 docs) | Threshold 0.7 | 6 / 1 / 3 / 1 / 0 | 3/6 | $0.00149 | No gain; threshold off |
| Default (6 docs) | TPS7A47 re-uploaded | 2 / 3 / 4 / 1 / 1 | — | $0.00073 | New default baseline |
| v0 new baseline (6 docs) | TPS7A47 re-uploaded | 7 / 1 / 1 / 1 / 1 | 2/7 | $0.00167 | D07 read an axis tick as the value |
| E6 | Three sentences added to the prompt | 7 / 1 / 2 / 1 / 0 | 3/7 | $0.00152 | Adopted |
| E7+ | Switched to the cleaned corpus | 7 / 0 / 2 / 2 / 0 | 6/7 | $0.00142 | Adopted |
| E3 | Parent 2048→4096 | 8 / 0 / 1 / 2 / 0 | 8/8 | $0.00158 | Adopted |
| E4 | Child 300→500 | 6 / 2 / 1 / 2 / 0 | 5/6 | $0.00173 | Not adopted |

refuse_5 (5 newly written out-of-scope questions) was 5/5 correct refusals on every version.

**Test (20 questions, 6 docs)**

| Question type | Default | E3 |
| --- | --- | --- |
| Text (5) | 2 | 5 |
| Table (8) | 3 | 7 |
| Figure (3) | 0 | 0 |
| Comparison (1) | 0 | 1 |
| Out of scope (3, counted as correct refusals) | 3 | 3 |
| Cost per Q | $0.00080 | $0.00191 |

E3 got 8 more questions right than the default build and lost none of the default's correct answers. The 4 misses are 3 figure questions (all refused, naming the figure) and T06 (the Absolute Maximum Ratings table wasn't retrieved, but it didn't fall for the 20 V trap again). The sample is small: 13 of 17 corresponds to a true accuracy of roughly 53%–90%, so I won't claim "76%" externally.

## 12. Key findings from each experiment

The two biggest steps were switching the corpus (E7+, fixing page numbers and spec values) and enlarging the parent chunk (E3, fixing D08); tuning retrieval parameters (E1, E2, E5) gave almost nothing.

**E1, Rerank off**: same count as v0. But E5 later showed what Rerank really does: it spreads the scores apart. With Rerank on, the top chunk for correctly answered questions scored 0.90–0.98 and the best chunk for questions without an answer was at most 0.76; with it off, both groups were squeezed into 0.4–0.7 and couldn't be separated. Different configurations have different score scales, which can also be used to check which configuration actually ran.

**E2, Top K 8**: the score scale showed Rerank was off during this run, so it was really "E1 + Top K 8". It recovered no questions and made D01 pick up LM5164's "internally fixed 3 ms soft-start", with 43% more tokens. The more chunks you take, the easier it is to mix up parts.

**E5, score threshold**: the threshold applies to every chunk, not just the top one. The spec-table chunk D11 needs scored 0.74, while D10's best chunk scored 0.75, so they can't be separated at the chunk level: 0.8 wrongly drops D11, 0.7 is the same as off. The hardest refuse_5 questions, R3 (sister part LT3042) and R4 (reflow soldering temperature), both scored 0.92; the threshold couldn't stop them, the prompt did. Conclusion: preventing fabrication relies on the prompt, not the threshold.

**Discovered TPS7A47 was never uploaded**: D04, D07 and R5 never retrieved a single TPS7A47 chunk; it turned out neither kb_tuned nor kb_default contained the file. v0 through E5 all ran on 5 documents, so I re-uploaded and rebuilt the baselines. After the re-upload both builds fabricated on D07: the default used LM5164's 10.5 µA, and the tuned build read the axis tick 600 as the value.

**E6, three sentences added to the prompt** (each targets an error that had already occurred)

| Location | What was added | Questions it targets | Effect |
| --- | --- | --- | --- |
| End of rule 4 | `When you reply Not found, do not add a Source line.` | Refusals citing made-up pages like [p.0], [p.1] | Worked |
| End of rule 5 | Design examples (Typical Application, etc.) are not device specifications | D03's 12 mV, D10's fixed 12V | D03 fixed; D10 only fixed after E7+ changed the corpus |
| New rule 6 | You can't see figures; the material has only figure titles and tick labels; if the answer is only in a figure, refuse and name the figure | D07 | Fabrication became a refusal |

On the wording: put an exception right next to the rule it modifies; list concrete section names for the model to match against; give the reason first ("you can't see figures") and then the instruction; limit the scope with "only in a figure" and "do not report as specifications" to avoid collateral damage. D10 shows that when retrieval only supplies design examples, the prompt can't save it; fix retrieval first.

**E7+, cleaned corpus**: pages 3/7 → 6/7; D04 and D05 now cite the spec table with test conditions, so rule 5's "spec value first" finally has something to cite; D10 retrieved the passage saying the output is adjustable and was fixed.

**E3, parent 4096**: D08 correct for the first time. At 2048 the LM5164 Overview was cut and "6V to 100V" landed in another chunk; at 4096 it's in the same chunk. 59% more tokens but only 11% more cost, because input is cheap and most of the cost is output.

**E4, child 500**: D04, D05 and D11 stopped citing the spec table again. E14's spec sentences are one to two hundred characters each, so at 300 one child is one sentence and matches precisely; at 500 other sentences get mixed in and the vector is diluted. For this corpus, smaller children are better.

**Reasoning-effort aside**: the first v0 run accidentally used medium, at about 2× the cost and 2.3× the latency; after checking, the low run is the official one. Retrieval is deterministic; reasoning effort only affects generation.

## 13. Dify and RAG concept Q&A

**How data flows between nodes** (example: "What is the output noise?")

| Node | Input | Output |
| --- | --- | --- |
| Start / User Input | The user's question | `sys.query` |
| Knowledge Retrieval | `sys.query` | `result`: Array[Object], each chunk with content, title (file name), metadata (score, etc.) |
| LLM | Prompt + Context | `text`, `usage` |
| Answer / Output | — | answer = LLM.text, source = retrieval.result, usage = LLM.usage |

- Context is inserted at `{{#context#}}` in the prompt and **contains only the chunk text, no file names**. That's why the prompt tells the model not to write file names; the citations in chat apps are shown by Dify from metadata, not written by the model. E8 uses a template node to add file names into the Context.
- The page rule says "the nearest preceding [p.N]" because the model tends to cite the page of the section heading or of a different passage.

**Does the model's output always come from the knowledge base?** No. The knowledge base only supplies material; the answer is generated by the model, and "use only the material" is a prompt constraint. Today's D07 is an example: the material had only tick labels and the model still invented "about 600 µA".

**What determines what gets retrieved?** On the indexing side: corpus quality, chunking method and chunk size, embedding model, metadata. On the query side: how the question is phrased, retrieval mode (vector / full-text / hybrid and weights), Rerank, Top K, score threshold, metadata filtering. In today's data, the corpus (E7+) and chunk size (E3, E4) mattered far more than Top K and the threshold.

**Does the embedding model matter much?** For English datasheets, the differences between mainstream models are usually smaller than those from corpus and chunking; for Chinese, mixed Chinese-English or highly specialized terminology they grow. Changing the model requires rebuilding the index.

**Corpus preprocessing methods**: remove headers and footers; rejoin words broken by line wraps (watch out: user-programmable becomes userprogrammable); add page markers; rewrite table rows as sentences with column names (E14); keep and normalize section headings; prefix each passage with document and section (E13); add metadata (part number); deduplicate.

**Correction to my own RAG summary**: I had written "on the indexing side, parent-child chunking + embedding decide how knowledge is stored; on the query side, hybrid search (recall) → Rerank (precision) → score threshold (guardrail)". Today's experiments show that the indexing side also needs **corpus cleanup**, which has the largest effect of all, and that the threshold didn't act as a guardrail; the **prompt** did.

**Does a Workflow need the user's query?** Yes. A Chatflow has memory on, so its built-in USER message automatically includes `sys.query`; a Workflow's LLM node has no memory, so you must add a USER message containing `{{#start.query#}}` yourself, or the model never sees the question.

**What else can Add Message add?** Paired USER / ASSISTANT example Q&A (few-shot, i.e. E17); putting long material in a USER message to benefit from prompt caching. OpenAI doesn't support prefilling the start of the answer with an ASSISTANT message.

**Export**: export the app's DSL from Studio. Knowledge bases aren't included in the DSL; when moving to a client's workspace, re-upload the documents and re-enter the chunk settings.

**Opener and suggested questions**: the opener lists the 6 chips (English and Chinese versions). Three suggested questions with unambiguous answers: TPS54331 switching frequency (570 kHz, p.6), ADP7118 dropout at 200 mA (200/420 mV, p.3), LT8609 minimum on-time (45 ns, p.4).

**Rerank data residency**: the Qwen3 reranker runs on a China-based cloud, which US clients may object to. Alternatives: Cohere or Voyage, or self-hosting Qwen3-Reranker later. Changing the reranker also changes the score scale.

**OpenAI usage**: $0.29 for 11/9–14, $0.46 for the month so far. The usage page counts by UTC date, so 11/14 UTC ends at 4 PM Pacific time.

## 14. Corpus, test sets and plan sync

**Corpus cleanup package**

- 6 final .md files: E7 cleanup + dense [p.N] markers + E14 spec-table sentence blocks. Sentence counts: TPS54331 22, LM5164 23, TPS7A47 23, LT8609 35, LT3045 36, ADP7118 21.
- Scripts: `e7_clean.py` (cleanup), `cols.py` (splits spec-table rows into MIN/TYP/MAX/UNIT columns by x position; fixed for ADP7118's mixed-case header), `verify.py` (every number in a sentence must appear on its cited PDF page), `run_all.sh`.
- A line-by-line walkthrough of `e7_clean.py` (sections 1–9, using TPS7A47 as the example) is done. Known bug: rejoining broken lines turns user-programmable into userprogrammable.
- Delimiter note: `###` appears 45–56 times in each of the 3 TI files and not once in the 3 ADI files (ADI uses `## `), so ADI parents are actually cut by length. Switching to `## ` is the optional experiment E4b.

**Test sets**

- **Dev, 11 questions**: edited D01, D02, D03, D07, D09, D10; added D11 (LT3045 ripple rejection at 1 MHz, 76 dB, p.3). File is CRLF, no BOM.
- **Test, 20 questions**: the full 30-question set is no longer used separately.
- **refuse_5**: 5 new out-of-scope questions, each checked to have no answer in the 6 datasheets: LT3045 radiation tolerance, TPS54331 lead time, LT3042 noise (sister-part trap), LT8609 reflow temperature, TPS7A47 dropout at 3 A (beyond the device's rating). To be added to the test set with group "refuse".
- **Answer-key fixes**: T08's 1.26 A is a typical value and there is no maximum; T09 should be p.5; T13 should be p.3; the LT3045 part of T17 should be p.3. These are factual errors in the key itself, so fixing them isn't tuning on the test set.
- **The default build was re-run on 6 documents** for both dev and test; the summary sheet's test tab was replaced.

**Summary sheet**: "Default-build scoring summary (dev 11 + test 20)". One tab per experiment; the summary tab has one column per experiment and one conclusion line per experiment at the bottom; the "refuse5" tab shows every version's refusal test side by side.

**Plan sync**

- The extension checklist was added to the 11/17–11/21 runbooks and synced to the year-end plan: 11/24 adds LLM-based auto-grading, the cheap-tier comparison moves to 11/25; 11/27 preprocessing automation; 12/19 monthly usage report; 12/26 incremental sync and Telegram; January: web fallback, WhatsApp, scheduled push.
- The 11/20 handoff checklist now includes a "knowledge-base check": before delivery and after moving to the client's workspace, verify the document count, status and chunk counts.

## 15. Process lessons and next steps

**Process lessons**

1. **Check the document count after building a knowledge base.** The missing TPS7A47 meant four experiments ran on 5 documents, and I only noticed by reading the retrieval sources question by question. When grading, look at which document each source chunk comes from, not just the answer.
2. **Change one variable at a time and compare against the current best.** E4 was therefore run on top of E3, changing only the child size.
3. **Confirm the configuration before running.** E2 ran with Rerank off and the first v0 ran with medium reasoning; both were only discovered afterwards. The score scale reveals whether Rerank was on.
4. **Comparing only the top chunk's score isn't enough.** The threshold applies to every chunk; look at the score of the chunk the answer actually needs.
5. **Run the test set only after freezing, and only for reporting.** If you look at test results and then tune, the test set becomes a second dev set. E3's 13/17 is the official 11/18 result; if the test set is run again later, report both numbers and note that it's the second run.
6. **Don't add a rule for a single question.** D10 wasn't fixed by more prompt rules; it fixed itself after the corpus change.

**Schedule for advanced experiments E8–E17**

| Experiment | Plan |
| --- | --- |
| E8 Template node adds file names | Next |
| E11 Metadata filtering by part number | Second; check that comparison questions keep both parts and unknown parts become refusals |
| E9 Rewrite the question before retrieval | Third; check that part numbers and conditions aren't lost |
| E14 | Already included in E7+ |
| E16, E17 | Not for now; dev and refuse_5 show no measurable problem for them |
| E10, E12, E13, E15, E4b | Week 2 |

All run on the E3 configuration with dev and refuse_5; keep or drop based on those two only. If E8 or E9 is kept, app_tuned has to be rebuilt as a Chatflow.

**Next steps**

- [ ] E8 → E11 → E9, each with dev and refuse_5
- [ ] Fix the T08, T09, T13, T17 answer keys in the test set; add refuse_5
- [ ] After freezing, sync app_tuned to the final configuration (rebuild as Chatflow if needed)
- [ ] Record the Rerank provider, model and unit price in the cost log
- [ ] Lower the OpenAI spending limit
- [ ] Delete unused experiment knowledge bases (kb_e7_4096_500, etc.), keeping only kb_default and the final one
