# Engineering Notes — 2026-11-30

Project: a question-answering assistant for electronic component datasheets. It answers questions only from the manufacturers' PDFs, cites the page for every value, redraws typical-performance curves, and works out common power-IC design numbers. It uses retrieval-augmented generation (RAG).

## Summary

- **Morning:** collected the problems found in manual testing and regression runs, fixed them in one release, and shipped a small private beta to a few peers.
- **Afternoon:** prepared the next release. The mid tier gained design calculations. Several calculation and comparison issues were fixed. The customer setup guide was finished, and a list of popular parts still missing from the library was collected.

## Fixes from manual testing

| Problem | Cause | Fix |
|---|---|---|
| Asking for one figure drew a different figure from the same page | The requested figure could not be redrawn, and the service fell back to a neighbour | Never substitute another figure; show the original page instead |
| A nearly flat curve looked like a steep slope | Coarse data (one point per decade) on a zoomed linear axis | Re-extract from vector data; widen narrow axes to a sensible range |
| A follow-up calculation ("what if Vout = 3.3 V?") lost the part number | The calculation path read only the latest message, not the conversation | The calculation path now reads the rewritten follow-up question too |
| "How do I set the output voltage?" could not be answered | The key sentence was cut off when the corpus was condensed | Added a short, complete "how to set the output voltage" section per regulator |
| A bare "spec" request got a clarifying question back | No rule for it | Answer with a short table of headline specifications |
| Integrated noise comparisons used curve readings | Instruction not followed | Comparisons use the specification-table value |
| Package size answered only with "see page N" | The size table on the first page was not in sentence form | Added package-size sentences to about 100 datasheets |
| Chinese answers contained English boilerplate | Fixed phrases came from the calculation service | Translation table for fixed phrases |
| Some sources had no page number | Rewritten sentences kept only the section name | Added page tags to about 4,800 sentences |
| A correct part recommendation was flagged "low confidence" | Selection questions score low against any single datasheet | No low-confidence notice on selection questions |
| Only one application circuit was listed | No rule for it | List every application circuit with its figure number and page |

## Redrawn curves

- About 3,000 figures can now be redrawn, up from about 2,800.
- **Coarse data:** 62 early hand-digitized figures stored only one point per decade. 47 were re-extracted from vector data and checked point by point against the reviewed readings (distance to the new curve ≤ 2.5% of the axis span). The other 15 no longer match, so they are not redrawn and the original page is shown instead.
- **First version of the check:** comparing y at the same x rejected good data on steep curves, such as diode forward characteristics. Using distance to the curve instead recovered 6 more figures.
- **Two-person review:** about 600 figures were reviewed. 301 went live, where both reviewers approved and no whole curve was missing. Time-domain waveforms, spectra and figures with scale errors keep showing the original page.
- **Multi-sample plots:** figures that show many unit-to-unit sample curves must not have their same-name segments joined. Each sample stays its own line, and the legend lists the name once ("curve ×20").

## Corpus improvements

All additions went into a separate sync folder. No original text was deleted, and every change is logged.

- "How to set the output voltage" sections for adjustable regulators. Every equation and recommended resistor value was checked against the PDF.
- Package-size sentences from each datasheet's device-information table.
- Page tags on automatically rewritten sentences.
- Curve-reading sentences (at most three per curve) for the newly redrawn figures.

## Private beta

- The beta release went out in the morning to a few peers, with a short note asking for 👍/👎 and a one-line reason.
- A daily digest script combines the in-app feedback with the usage log.
- During the beta, only problems found in the beta get fixed; no new features are added.

**Regression run on the beta release (37 questions about parts in the library):** 31 fully correct, 3 partly correct, 3 wrong. One earlier failure was fixed and three questions regressed:

| Regression | Cause | Fix |
|---|---|---|
| Feedback-resistor question | Retrieval keeps only the top few passages; after a corpus update, the key passage dropped just below the cut-off | The new "how to set the output voltage" section, retested after the library update |
| Thermal question on a part outside the calculation table | The calculation path refused instead of falling back to the datasheet | Fall back to retrieval (fixed this afternoon) |
| Two-part comparison | One part's passages, including ordering information, filled every slot | Reserve a few slots per part; ordering and packaging lines do not compete with specification lines (next task) |

Out-of-library questions were all declined correctly. Selection questions improved.

## Calculations in the mid tier

- The top-tier and mid-tier app configurations were compared node by node. Apart from the calculation branch, they were identical. So the mid-tier app was built from the top-tier one rather than by moving the branch across.
- The mid tier gets calculations only. Interpolated readings, data export and plot editing stay in the top tier.
- The backend checks the tier from each customer's own access key, so editing the app settings cannot unlock features.
- Retest: junction temperature, resistor values and a follow-up question all correct.

## Calculation fixes

- A calculation request for a part outside the formula table now falls back to the datasheet instead of refusing.
- A narrow new answer rule allows two kinds of arithmetic, and nothing else:
  1. When the datasheet gives an equation and the question supplies the other inputs, substitute and solve.
  2. For a linear regulator's junction temperature, use P = (VIN − VOUT) × IOUT and TJ = TA + P × RθJA, then compare TJ with the rated maximum.
- These answers start with "Calculated:" and list the equation, every input with its page, and the substitution.
- Calculated answers no longer carry the low-confidence notice. Design questions naturally score low against datasheet text.
- When one sentence states two differences (for example typical and maximum), the automatic difference check now compares each one with its own column.
- **Retest: 9 of 11 correct.** An adjustable regulator's R2 (with adjust-pin current) and a regulator overheating check were both right. Plain specification questions did not trigger "Calculated:". The two remaining items wait for the library update and the backend release.

## Lessons learned

- **A corpus change can change retrieval ranking.** When only the top few passages are kept, a key passage that drops one place can no longer be used. Run the regression set after every corpus change. During the beta, watch for "used to answer, now says not found".
- **Generic import errors can hide the real cause.** An app package was rejected as invalid because the YAML writer emitted anchors and aliases (`&id001` / `*id001`) for a shared object. The application name in the error message had nothing to do with our package. The package writer now never emits aliases.
- **Release checks should compile every code node.** One build passed the consistency check even though a code node had a syntax error. Builds now compile each code node.
- **When two variants differ in one block, derive the smaller from the larger,** after checking node by node that only that block differs.
- **Opening up calculations needs a boundary:** a short list of allowed calculations, a fixed opening marker, and checks that ordinary lookups do not trigger them.
- **Documents under NDA stay out of a shared library.** The answers go to customers, not to the party who signed.
- **Matching by file name misses suffix variants** (for example -G1 vs -G1A, -Q1 vs Q). A few "missing" datasheets were already on disk.
- **Set pass marks from measured results.** With partly correct answers worth half a point, the measured score was about 88%. Full-credit-only scoring would have been about 84%. An 85% half-credit pass mark is realistic; 90% full-credit would not be.
- **Verify digitized data against reviewed readings,** and judge the redraw by its axes too: a linear or zoomed axis can turn a flat line into a slope.
- **Do not rebuild the figure index from the corpus.** That loses manual entries and disabled flags; patch it incrementally instead.

## Next steps

- Fix the two-part comparison retrieval (reserved slots per part).
- Finish the remaining "how to set the output voltage" sections.
- Release the new backend and app versions together, then rerun the held-out test sets before the release freeze.
- After the freeze: process the newly collected datasheets and update the library.
