# Dev Log — November 26, 2026

Datasheet Q&A assistant: a retrieval-augmented (RAG) system that answers engineering questions from electronic-component datasheets.

## Summary

- Ran a held-out acceptance test on the first batch of the curated datasheet library and froze that version.
- Iterated the automatically processed (non-curated) part of the library through four versions.
- Added a second batch of curated datasheets after an automated consistency check.
- Evening hands-on testing exposed weaknesses in category-wide comparison questions; these were fixed and added to the regression set.

## Acceptance testing

The acceptance test uses a sealed question set that the system was never tuned against. After reviewing the few wrong answers, three targeted fixes brought the result close to a full pass.

**Lesson:** some of those fixes were made while looking at the sealed questions, so the final score is optimistic. Future acceptance runs need a fresh sealed set.

## Automatically processed datasheets

The automatically processed datasheets went through four versions. Each version improved answer accuracy without introducing fabricated answers.

What we learned:

- Retrieval works best on self-contained sentences: part number, parameter, condition, value and unit together.
- Adding content is not free. New sentences compete for the limited retrieval slots and can push out useful ones.
- A note about a value must sit right next to that value. If it lands elsewhere, the model never sees it.
- A value is trusted only when two independent extraction paths agree. When they disagree, the system says the value is unconfirmed instead of guessing.

## A false alarm in quality checks

An external quality check flagged several datasheets as having many mismatched numbers. The real cause was a character-encoding difference between the PDF text and the processed text, not wrong data.

**Lesson:** re-verify another tool's quality flags against the source before reporting them as errors.

## What hands-on testing found

Free-form questions in the chat interface found problems that the test sets never covered. They fell into three groups:

1. **Follow-up questions lost context.** A follow-up such as "which one is fastest?" did not always stay within the parts from the previous answer.
2. **Category-wide comparisons were unreliable.** Questions like "which op amp has the highest CMRR?" sometimes compared only a few parts, or named a winner when most parts had no value on record.
3. **Some category names and comparison words were not recognized**, such as a bare "switch" or words like "lower" and "higher".

Lessons from the evening:

- **"Not found" is not the same as "the datasheet does not specify it."** Saying the latter when the value simply wasn't retrieved is the most misleading kind of error. Answers now say plainly when a value was not found in the processed data.
- **The root cause was in the data, not the prompt.** Patches stopped the wrong answers, but the real fix is filling in the parts catalog so comparisons do not depend on ad-hoc lookups.
- **Verify the whole pipeline, not just one component.** One fix passed local testing but had no effect in production, because a later step truncated the data before it reached the model.
- **Hands-on testing finds what test sets miss.** Every question from the session was added to the regression set.
- **Deploy fixes promptly.** Batching many fixes before deploying meant testers kept hitting problems that were already solved.

## Datasheet page images

When a user asks about a figure that has not been redrawn, the answer can now include the corresponding datasheet page. This was extended from a small pilot to every part in the library.

## Adding new manufacturers

A new batch of manufacturer datasheets added categories the library was missing, such as high-speed ADCs, high-speed op amps and analog front ends. Table layouts differ a lot between manufacturers, and one set of extraction rules does not fit all of them.

**Lesson:** when a new manufacturer or category comes in, run one short datasheet through the pipeline before processing the whole batch.

## Parts catalog

The catalog stores key parameters for each device category so that library-wide questions ("list", "filter", "rank") can be answered directly. Values are extracted automatically and accepted only when two independent sources agree; such values are marked as auto-checked. Values a datasheet does not state as a single number, such as efficiency or ripple shown only as curves, are marked "Not Specified" and are never estimated.