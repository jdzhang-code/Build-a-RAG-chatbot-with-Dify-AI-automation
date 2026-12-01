# Learning Notes — November 28, 2026

*Datasheet Q&A assistant: daily development notes. Technical details, code and business information have been left out.*

## Summary

The theme of the day was making **redrawn performance curves** the flagship feature of the assistant. When a user asks about a curve in a datasheet (for example, how power-supply rejection changes with frequency), the assistant redraws the curve from real data, can show readings at any point, offers the data as a download, and lets the user edit the plot.

- **Curve extraction:** curves were taken directly from the vector graphics inside about 250 datasheets. Around 3,300 charts (roughly 10,000 curves) came out. When checked against earlier hand-verified readings, more than 98% of points were within 2% of the axis range.
- **Review of chart text:** curve shapes and values were reliable, but chart titles, axis labels, units and curve names were often garbled. Every chart went through two AI reviewers, in batches of 100. By the end of the day all ~3,300 charts had been reviewed. About 2,600 are ready to use; about 300 were put on hold because of data problems.
- **Plot editing:** users can now keep or remove curves, zoom into a range, and overlay the same kind of curve from two different parts. Most of the day went into making this reliable once the chart library became large.
- **Late evening:** all reviewed charts were merged into the plotting service (the library grew from about 1,200 to about 2,700 charts). The updated knowledge base was uploaded, and an embedding-model comparison was run.

## Chart extraction and review

**What worked**
- Most typical-performance pages are drawn as vector graphics, not images, so curves can be read exactly rather than estimated from pixels.
- A text-recognition pass filled in axis labels and legends where the PDF had drawn them as shapes instead of text.
- Automatic checks removed duplicate curves and legend samples, and flagged suspicious names and dual-axis charts.

**The review process**
- Each chart got a one-page review sheet: the original crop on the left, the redrawn version on the right, and the text fields below. Reviewers marked each chart *ok*, *fix* or *drop*.
- A second reviewer filled in gaps. Where the two disagreed, the decision was checked against the original figure; the first reviewer was right in every case examined.
- Even charts that passed every automatic check needed text corrections 78% of the time, so every chart was reviewed, not just the flagged ones.
- Charts whose data looked wrong were marked "data to check" and kept offline. Typical causes: a dashed line not extracted, a log axis read as linear, two outlines merged into one curve, or values shifted by a calibration error.

**Not included:** oscilloscope captures, time-domain waveforms, FFT spectra and stability-boundary plots.

## Plot editing: making it reliable

Once the library held several charts of the same kind for one part (one regulator alone has five different PSRR charts), the assistant started picking different charts for the same question. Fixes, in the order the problems appeared:

1. **The model could not see the previous plot.** The answering step has no conversation memory, so a follow-up like "show only the 100 mA curve" had to guess which chart was meant. The workflow now remembers the last plot and passes it along with follow-up edit requests.
2. **A "main chart" for each kind of curve.** For PSRR, efficiency and dropout, the assistant is told which chart is the main one: the one that varies the load. It no longer asks the user to choose.
3. **Rules in the plotting service instead of relying on the model.** The model still makes occasional mistakes, so the service now corrects them with fixed rules:
   - if no plot was requested explicitly but the question asks for one, draw the main chart;
   - if the first plot leaves out curves the user did not ask to remove, draw them all;
   - if the model picks a secondary chart on a first request, switch to the main chart and say so under the plot;
   - if the user asks to "add" another part's curve and the model forgets to overlay it, add it automatically;
   - when two parts are overlaid, switch to charts with the same x-axis.
4. **Overlay data as two columns.** The downloadable data for an overlay now has one column per curve, sharing the x values.
5. **No "corrections" on curve descriptions.** A number-checking step had "corrected" a curve label (14 V became 100 V). Sentences that describe curves are now skipped by that check.

**Testing approach:** each set of plot-editing questions is run twice, and only counts as passing when both runs pass. The basic 8-question set went from 5/8 to 8/8 on both runs. A wider 17-question set took four rounds of fixes before every question passed on both runs.

**Lesson:** a model will occasionally ignore even a clear instruction. Anything that can be decided by a fixed rule belongs in the service, not in the prompt. When the model gets it right, its choice is used as is. When it gets it wrong, the service corrects it and says so under the plot.

## Comparison with other AI assistants

Four assistants were asked to put the PSRR curves of two low-noise regulators on one plot. All gave broadly correct numbers. Ours was the most precise (traced from the datasheet's vector data, including high-frequency peaks), could be edited further, and gave downloadable data.

The others sometimes used a different chart from the datasheet's first page, with a different test condition. This made their peak values look about 5 dB higher than ours. The plan is to add those front-page charts, and to state the test conditions clearly in answers.

## Embedding model comparison

The knowledge base had always used OpenAI's small embedding model (`text-embedding-3-small`) and had never been compared with the large one (`text-embedding-3-large`) on our own data. An offline test was run: 250 datasheets, about 237,000 text chunks, and 153 questions with known answers.

| Retrieval | Correct passage ranked first | Correct passage in top 10 |
|---|---|---|
| Keyword only | 39% | 66% |
| Small embedding (current) | 66% | 87% |
| Large embedding | 72% | 90% |
| Large, reduced to the small model's size | 71% | 89% |

The large model is better at ranking the right passage first. Within the top 10, which is what the system passes to its re-ranking step, the gain is small (about 4 more questions out of 153). Switching would roughly double storage on a nearly full knowledge base and require re-indexing everything. **Decision:** keep the small model for now, and revisit once storage is no longer tight or the reduced-size large model can be confirmed to work on our platform.

## Decisions

- Redrawn curves are a flagship feature. Each processed datasheet should eventually have about ten redrawn charts, plus downloadable data and formulas.
- Plot editing starts with three operations: keep or remove curves, zoom into a range, and overlay two parts.
- Charts with data problems stay offline until they are fixed and reviewed again.
- Overlays show only the two curves being compared, with the second part drawn in bold red.
- To limit knowledge-base growth, each curve contributes three reading sentences: both ends plus the peak or turning point.
- Plot-editing tests are always run twice.
- The plotting service corrects the model's plot choices with fixed rules and states any change under the plot.
- Embedding model: keep the small one for now.

## Problems and lessons

| Problem | Cause | Fix |
|---|---|---|
| Follow-up edits went to the wrong chart | The answering step could not see the previous plot | The workflow remembers the last plot and passes it on |
| The same question picked different charts | Model randomness, plus only a few retrieved passages | A "main chart" hint, backed by fixed rules in the service |
| A correct value was "corrected" to a wrong one | The number check treated a curve label as a spec value | Curve descriptions are skipped by the check |
| "Add another part's curve" did nothing | The request was not recognized as a follow-up, and only one part was searched | The service adds the overlay itself |
| Some chart titles lost the part number or picked up other text | Two reviewers wrote fields differently, and the merge step misread them | The merge rules were fixed and all batches merged again |
| Long jobs were cut off | Background processes do not survive between steps | Jobs were split into short steps that can resume |
| Tests occasionally failed with "conversation not found" | The second message was sent before the platform had saved the new conversation | The test script waits briefly and retries |

**Lessons**
- Before relying on information in a prompt, check that the model can actually see it.
- Put critical behavior in fixed rules rather than in the prompt, and run important tests twice.
- When reviewers disagree, check the original figure.
- When a review finds a "data error", first check whether our own processing (cropping, de-duplication, merging) caused it.

## Next steps

- Run regression tests on the expanded chart library (about 2,700 charts).
- Fix the extraction problems behind the ~300 held charts, then review them again.
- Support right-hand y-axes in redrawn plots.
- Add the typical-performance charts shown on datasheet front pages.
- Move the plotting service to a fixed custom domain before launch.
- Add more plot-editing tests: more parts, plus efficiency and dropout overlays.
