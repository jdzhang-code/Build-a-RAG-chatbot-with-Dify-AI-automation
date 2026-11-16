# 11/15 Study Notes: Advanced Experiments, Freezing the Final Config, and Delivery Prep

Today I finished the six remaining advanced experiments from the 11/18 runbook. None beat E3, so the final configuration is E3 and is now frozen. Re-running it reproduced 11/14 exactly: dev 8/11, and on test 13 of 17 answerable questions correct, 3 of 3 out-of-scope questions refused, 0 fabrications.

In the evening I started making the assistant deliverable (11/19 runbook): public settings, web app, a Google Sites embed, logs and annotation replies, and the first of two document-update drills.

All data is from public vendor datasheets (6 TI / ADI power ICs). Contact details in the demo are fictional.

| Time | What | Result |
| --- | --- | --- |
| Morning–afternoon | Advanced experiments E8, E11, E9 / E9b, E17, E16, E10 | None adopted; final = E3, frozen |
| Afternoon | Re-ran final on dev and test; synced the chat app | Identical to 11/14; fixed the app's empty USER message |
| Afternoon | Tier, acceptance, plan and subset-tuning decisions; self-hosting dropped | Written into the tiering doc and plan |
| Afternoon | Packaged the toolbox; wrote `inventory.py` and `bulk_upload.py` | Tested on a mock server only |
| Evening | Delivery prep sections 1–2; update drill A | Web app, embed, 10 annotations; drill A passed |

## 1. Advanced experiments: none adopted

All ran on the E3 configuration, each on dev (11 questions) and refuse_5, compared only against E3.

| Exp. | Change | Result | Verdict |
| --- | --- | --- | --- |
| E8 | Template node that labels each chunk in the Context | Same correct count; more chunks cited; cost +8% | Not adopted |
| E11 | Dify automatic metadata filter by part number | gpt-5-nano generated no filter conditions. gpt-4.1-mini filtered single-part questions (D07 input tokens −63%) but returned empty retrieval for the comparison question D08, which then failed. The built-in `document_name` field with auto mode also generated no conditions. A manual condition filtered correctly. | Not adopted. Later design: parameter extractor + manual condition, with comparison questions bypassing the filter |
| E9 | LLM rewrites the question before retrieval | Examples in the rewrite prompt (PSRR, part numbers) leaked into the rewrites | Invalid run; redone as E9b |
| E9b | Rewrite with gpt-4.1-mini, no examples | Clean rewrites, but D08 still wrong; about +2 s per question | Not adopted |
| E17 | Two few-shot Q&A examples in the prompt (fictional part EX100) | No leakage; R5 is still a refusal carrying a Source line | No significant difference |
| E16 | gpt-5-nano self-check node after the answer | Stripped the Source line from 5 of 11 answers, wrongly blocked D07 and D09, cost +22% | Not adopted. Better design: self-check outputs only PASS / FAIL, then an IF/ELSE branch |
| E10 | Retrieve 20 candidates, Rerank keeps 5 | The platform can't set candidate and final counts separately | Recorded as "platform unsupported" |

The first E16 run was invalid: the self-check prompt contained `{{answer_LLM.text}}` typed as plain text instead of inserted as a variable, so the model never saw the answer.

The official test result stays the 11/14 E3 run; today's run is reproduction evidence. The 4 test misses: T14–T16 are figure questions (all refused, naming the figure) and T06 missed the Absolute Maximum Ratings table. T15's refusal carried a Source line.

The figure-reading prototype (E18) moves to 2027-01-02.

## 2. Final configuration (E3)

Used for the Plus / Standard tiers and Project B. The Starter tier uses the same prompt with a different corpus, chunking and retrieval.

| Item | Final (Plus / Standard) | Starter preset |
| --- | --- | --- |
| Corpus | 6 cleaned .md files (E7 cleanup + dense `[p.N]` markers + E14 spec sentences) | Raw PDFs, no cleanup |
| Knowledge base | kb_e7_4096 | kb_starter (built today) |
| Chunking | Parent-child: parent `###` 4096, child `###` 300 | Parent `###` 2048, child `###` 300 |
| Indexing | High quality, text-embedding-3-small; collapse extra spaces on, remove URLs/emails off | Same |
| Retrieval | Hybrid + Rerank (Qwen3), Top K 5, score threshold off | Hybrid (weighted), no Rerank, Top K 5, threshold off |
| Model | gpt-5-mini, reasoning low | Same |
| Prompt | v3 + E6 | Same |
| Results | dev 8/11, pages 8/8; test 13/17, refusals 3/3, fabrication 0; about $0.0018 per question | dev 7/11 (≈ E6); never run on test |

Starter keeps 2048 because 4096 was only tested on the cleaned corpus. Starter's retrieval mode (hybrid vs pure vector) is still an open decision.

Rules 1–6 below were copied from the app's LLM node. The first line and the `Material:` line follow the 11/14 notes and haven't been re-checked against Dify yet.

```text
You are a Q&A assistant for analog power IC datasheets. Answer only from the content in the "Material" section below.

Rules:
1. Use only the content in the material. Do not fill in from your own general knowledge.
2. For any numerical value, give the value, unit, and test conditions exactly as written (e.g., input voltage, load current, temperature).
3. End every answer with a line "Source:" giving the page number and the section or table name. Do not write the file name; the system shows it automatically. The page number is the [p.N] marker nearest before the text you used, not the page of the section heading or of another passage.
4. If the material does not answer the question, begin your reply with "Not found in the material", then add one sentence saying what is missing. If the material describes something related (for example, a different way to do what was asked), you may add one sentence about it. If the material answers part of the question, answer that part instead of replying Not found. When you reply Not found, do not add a Source line.
5. If two passages give different values for the same parameter, list both with their sources. Specification sections are: Electrical Characteristics, Recommended Operating Conditions, Absolute Maximum Ratings, and Power Supply Recommendations. The Features list on page 1 is a summary, not a specification. Give the specification value first.Design examples (Typical Application, Application and Implementation, Design Requirements) describe one example circuit, not device specifications. Do not report their values as specifications.
6.You cannot see figures. The material contains only figure titles and axis tick labels, not the curves. Never estimate a value from a figure. If the answer exists only in a figure, reply Not found and name the figure.

Material:
{Context}
```

- `{Context}` must be inserted in Dify as a Context block with `{x}`, not typed. Don't select-all and paste when replacing the prompt, or the block gets deleted.
- "first.Design" and "6.You" are missing a space; that is how it is in Dify. The scores were produced with this exact text, so it stays until the next regression run.
- The prompt is not a tier difference. Starter's lower page accuracy (3/7 vs 8/8) comes from raw-PDF chunks having no `[p.N]` markers.
- Rule 5's section names fit TI / ADI datasheets only; change them for other document types and re-check with acceptance questions.

## 3. Dify Chatflow notes

With memory on, a Chatflow's LLM node must have `sys.query` in its USER message, or the answering node never sees the question. I hit this when syncing the app today.

| Topic | Note |
| --- | --- |
| Public settings | Top-right Features: Conversation Opener (opener + suggested questions), Citations, Annotation Reply, Feedback. Rename the app by clicking its name at top left |
| USER message | With memory on, insert `sys.query` (shown as User Input / query) into USER; empty USER raises an error |
| Retrieval output | `result` holds only chunks (content, title, metadata), not the question |
| Variables | Insert with `/` or `{x}`; typed `{{...}}` is literal text |
| Publishing | The web app and batch runs use the published version: Publish → Update after every change |
| Access Point page | Web App URL, QR code, regenerate URL, Embed Into Site, Settings, Backend API, Access Control, MCP |
| Citations | Lists every retrieved chunk, not necessarily the ones the model used |
| Metadata filter | Auto mode relies on the model generating conditions and is unreliable; manual conditions are reliable but need the part number extracted first |
| Re-uploading | A file with the same name as an existing document didn't appear in the list; name new versions with a version suffix |

## 4. Delivery prep (11/19 runbook): sections 1–2 done, section 3 half done

### Public settings, web app, embed

- App name `Power IC Datasheet Q&A (Demo)`; English opener with a disclaimer; suggested questions are three stable dev questions (D04, D11, D02), never test or figure questions.
- Web app tested in a private window and on a phone; embedded in a Google Sites page with an iframe and published.
- The public link spends my API key, so the web app can be switched off after recording the demo.

### Logs and annotation replies

An annotation hit skips retrieval and the model: no citations, no tokens. Threshold 0.9; the free plan allows 10 annotations, now all used.

| # | Question | Answer |
| --- | --- | --- |
| 1 | What can this assistant answer? | The 6 parts, question types, page citations, "Not found" behavior, no graph reading |
| 2 | Which datasheet versions are you using? | Each datasheet's revision, downloaded 2026-11-14; confirm against the vendor's latest |
| 3 | What should I do if an answer is wrong? | Thumbs-down; urgent cases to a fictional support@example.com; disclaimer |
| 4–7 | Hi / hi / Hello / hello | Short welcome plus an example question with a part number |
| 8 | 你好 | Same |
| 9–10 | What can you help me with? / What can you do? | Same as #1 |

What testing showed:

1. **Greetings**: before annotations, "你好" got "你好" plus `Source: [p.1] DESCRIPTION`, and "hi" got "Not found in the material". The prompt requires a Source line on every answer but says nothing about small talk.
2. **Case**: "Hi" hit, "hi" didn't. Very short strings aren't similar enough at 0.9, so each casing needs its own annotation. Sentences are fine: a lowercase "what should I do if an answer is wrong" without a question mark still hit.
3. **Meta questions**: "what can you help me with?" missed the annotation and went to retrieval. The answer described the LM5164 datasheet's WEBENCH design tool, support resources and PCB layout tips as "what I can help with". Not fabricated, but off target.
4. **Parameter questions weren't intercepted**: "What is the TPS7A47 current limit I(CL), min to max?" was retrieved normally and answered 1 A min, 1.26 A typ at VO = 90% VO(nom), [p.6]. The datasheet gives no max, and the answer didn't say so.
5. **Feedback**: a thumbs-down can carry a short comment, visible in the logs.

### Document-update drills

The old raw-PDF knowledge base had already been deleted, so I built kb_starter: the 6 raw PDFs with the Starter preset. I'm keeping it to measure Starter on test later and to practice the paid feasibility assessment.

**Drill A (Starter, the client swaps a PDF): passed, about 30 minutes**

1. Re-uploading `ADI_ADP7118_LDO.pdf` under the same name didn't show up; as `ADI_ADP7118_LDO_v2.pdf` it worked (44.5k words, same as the old one).
2. Disabled the old document, then asked D05 in Retrieval Testing: all 4 chunks came from v2.
3. Deleted the old document and updated the corpus inventory. The version annotation didn't need changes.

It also shows the Starter vs Plus difference. 360 mA was retrieved only from an Applications Information sentence (score 0.51). The spec-table row (360 mA typ, 250–460 mA) didn't make the top 4. So Starter can probably answer 360 mA, but can't cite the spec table or give the range. Without Rerank, scores sit lower (0.46–0.74); that's a different scale, not worse retrieval.

**Drill B (Plus, I run the scripts): tomorrow**

I ran the pipeline in my workspace first: `e7_clean.py` plus `insert_block.py` took under a second, `verify.py` found all 132 numbers on their cited pages, and the output .md is byte-identical to the one in kb_e7_4096. Tomorrow: swap it into the knowledge base and check that D05 still answers 360 mA from the spec table.

## 5. Tier and business decisions

Starter uses raw PDFs and the client updates documents. Plus / Standard use the cleaned corpus, I update it with scripts, and both require a paid Dify plan.

**Dify Cloud plans (as of 11/15; re-check before each proposal)**

| Plan | Price | Documents | Storage | Tier |
| --- | --- | --- | --- | --- |
| Sandbox | Free | 50 | 50 MB | Practice only; 30-day logs, 10 annotations |
| Professional | $59/mo | 500 | 5 GB | Required for Plus; required for Starter above 50 docs, recommended otherwise |
| Team | $159/mo | 1,000 | 20 GB | Required for Standard |

- The document quota is shared across the workspace. Uploading a new version before deleting the old one, and tuning-subset knowledge bases, both count. So plan Plus for about 450 documents and Standard for about 900.
- Dify's license is Apache 2.0 plus two conditions: no multi-tenant operation without written permission, and no removing the logo or copyright. One instance per client is fine.
- **No self-hosted Dify for now.** Self-hosting needs ongoing operations, and I won't run servers for clients. Clients whose data must stay in their own cloud go to the future engineering version.

**Acceptance criteria (conservative)**

| | Starter | Plus | Standard |
| --- | --- | --- | --- |
| Fabrication | 0 (hard gate) | 0 | 0 |
| Out-of-scope refusals | ≥ 4/5 | ≥ 4/5 | ≥ 4/5 |
| Answerable, contract minimum | ~6/10 | ~7.5/10 | ~7.5/10 |
| Answerable, internal target | ~7/10 | ~8.5/10 | ~8.5/10 |
| Page correct | Citations only | ~8/10 | ~8/10 |

- Thresholds are agreed after the paid feasibility assessment and can only go down, never up.
- If not met: fix once, then re-test with a new question set.

**Who supplies documents and questions**

- The client supplies all documents and real questions. I pick the tuning subset and write refusal and trap questions. The client signs off the question list and answer key before work starts. AI-generated questions only fill coverage gaps.
- For Plus / Standard, ask for about 40 questions: 10 for dev tuning, 30 held out for acceptance and run once after the config is final.

**Tuning with hundreds of documents**

- Tune on a subset, validate on the full corpus. Sample by document family: 3–5 per family plus same-series neighbors; about 30–50 docs for Plus and 50–80 for Standard.
- Upload and index overnight with `bulk_upload.py`. Average indexing seconds per document will be measured on real Dify on 11/21 and used for quoting.

## 6. Toolbox (rag-tools)

Packaged with a README. Five scripts are new today; the two that call the Dify API have only been tested against a mock server.

| Folder | Scripts | Purpose | Status |
| --- | --- | --- | --- |
| `00_定稿配置` (final config) | README.md, final_E3_rules.txt | Final config checklist and verbatim prompt | Archived today |
| `01_语料清理` (corpus cleanup) | e7_clean.py, run_all.sh | PDF → cleaned .md with `[p.N]` markers | run_all.sh now takes a folder argument |
| `02_规格表句子` (spec sentences) | cols.py, verify.py, insert_block.py | Write spec sentences against the table, verify every number, insert the block | insert_block.py new |
| `03_评测对比` (eval compare) | compare_runs.py | Side-by-side diff of two batch runs; flags empty retrieval, refusals with a Source line, etc. | New; tested on E3 vs E11 |
| `04_Dify管理` (Dify admin) | dify_tag_metadata.py | Bulk-write document metadata | New; mock server only |
| | bulk_upload.py | Bulk upload with resume, upload-new-then-delete-old, quota guard, report | New; mock server only |
| `05_读图_E18` (figure reading) | check_vector.py, read_plots.py, to_sentences.py | For the E18 prototype | read_plots.py not run yet |
| `06_基线评测` (baseline eval) | eval_baselines.py | Page-level hit@5 and MRR | From 11/13 |
| `07_语料清单` (corpus inventory) | build_corpus.py, inventory.py | Corpus list; inventory a client's PDFs and draw a stratified tuning subset | inventory.py new |

- Flow: inventory → e7_clean → spec sentences, verify, insert_block → bulk_upload → batch run → compare_runs.
- API keys live only in terminal environment variables, never in scripts or the repo.

## 7. Projects A and B

Project B (analog IC knowledge base) reuses the final config and prompt unchanged. Project A (PostgreSQL DBA support assistant, built on the official PostgreSQL docs) is not datasheets: the prompt must be rewritten and corpus prep and parent size re-tuned.

**Project A prompt changes**

| | Rule |
| --- | --- |
| Keep | Material only; fixed "Not found" opening; fixed Source line; no fabrication |
| Change | Cite section number, section title and version (the docs have no pages) |
| Change | "Spec value first" becomes: defaults, units and ranges come from the configuration-parameters chapter |
| Change | "Design examples aren't specs" becomes: example commands and configs aren't recommendations |
| Drop | The figure rule (almost no plots in this corpus) |
| Add | State the version; warn to back up before destructive operations (DROP, VACUUM FULL, pg_resetwal, deleting WAL); treat cloud-vendor and third-party-tool questions as out of scope |
| Add (from today's testing) | Greetings and small talk get a short reply with no Source line; questions about the assistant get a fixed description; say explicitly when a value tier (e.g. a max) isn't specified |

**Project A tuning**

- Keep: hybrid + Rerank, Top K 5, threshold off, gpt-5-mini low. Exact names like `max_wal_size` make hybrid search even more important here.
- Re-tune 1, corpus prep (like E7): strip navigation and boilerplate, add `[§x.y]` markers before each section, split with `###` by section, and one parameter per chunk in the configuration chapter.
- Re-tune 2, parent 4096 vs 2048 on dev (like E3): 4096 may pack a dozen neighboring parameters together and mix them up, while backup and replication questions need several consecutive sections. Child stays at 300.
- Only if dev shows misses (like E14): rewrite the `pg_stat_*` column tables as sentences.
- Decide before building: one major version only; split the 30 questions into 10 dev and 20 test, and never tune on test.

**How many annotations**

- At delivery, 10–20: greetings 4–6, questions about the assistant 3–5, scope and versions 1–2, feedback and contact 1–2, business boundaries (pricing, lead times, ordering) 2–4.
- After launch, add from the logs; usually under 30–50. Over 100 means the knowledge base or prompt has a gap.
- Only stable, frequent questions whose answers don't change with the documents. Never parameters or specs. Re-test a few parameter questions after each batch.

## 8. Lessons

1. **Fix the corpus before adding nodes.** Six workflow-node experiments added no correct answers over E3 and each cost money, latency or side effects. The big wins are still corpus cleanup and parent size.
2. **Prompt examples leak.** E9's PSRR and part-number examples showed up in the rewrites. Use fictional parts in examples (E17's EX100 didn't leak).
3. **Confirm automation actually ran.** E11's auto filter produced no conditions on nano; the first E16 run had no variable inserted. Input tokens and node outputs reveal this faster than final answers.
4. **A self-check node shouldn't rewrite answers.** E16 stripped 5 Source lines. Have it output PASS / FAIL and branch with IF/ELSE.
5. **Annotate short greetings in each casing; sentences don't need it.** Meta questions like "what can you do?" need annotations or retrieval will drag them off course. The free plan's 10 annotations aren't enough for real delivery.
6. **Swap documents in order, with versioned names**: upload new → disable old → retrieval test → delete old. Same-name uploads didn't go in, and versioned names prevent disabling the wrong file.
7. **Don't casually edit frozen things.** The two missing spaces and the greeting behavior are noted for the next regression run; changing one word means re-running dev and refuse_5.
8. **Archive the exact prompt the day you freeze.** The notes kept only the gist of two E6 sentences, and recovering the exact wording took a detour.

## 9. Next

- [ ] Drill B: swap `ADI_ADP7118_LDO_v2.md` into kb_e7_4096, confirm D05 = 360 mA, time each step
- [ ] Monthly cost estimate (section 4)
- [ ] English user guide (section 5): drill A steps, versioned file names, add a comment when giving a thumbs-down
- [ ] Feedback loop and branding check (section 7); demo video (section 6) last
- [ ] Check the prompt's first line and `Material:` line in Dify against the archive
- [ ] 11/21: test the toolbox on real Dify, especially average indexing seconds per document

Open decisions: Starter retrieval mode (hybrid vs pure vector), linked price increases, D11's page number.
