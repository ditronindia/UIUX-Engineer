# Changes from uxui-workflow 1.0

UIUX Engineer (`uiux-engineer`) is a renamed and modified copy of [AiTooltip/uxui-workflow](https://github.com/AiTooltip/uxui-workflow) (commit 2f507d7) by Jad, AI Tooltip, used under the MIT license. Problems found in 1.0, and what this copy does about them.

## Information lost between phases

| # | Problem in 1.0 | Fix |
|---|---|---|
| 1 | Phase 3 reads only `design-brief.md`, but the brief left out screen states, secondary actions, "obvious at a glance", roles, key scenarios, and voice and tone. Round 3 then asked whether states were designed. | A design brief template that carries all of them |
| 2 | Round 1 asked for "real content from the brief", but the brief had none. | A sample content section, with placeholders for unknown facts |
| 3 | Interview answers were saved only at the end of phase 1, and phase 2 work only at the end of phase 2. Stopping midway lost everything. | `uxui-progress.md` is updated after every round and stop; `ux-brief.md` is saved in stages |
| 4 | Only picks were recorded, not rejections, so a new conversation could repeat a rejected idea. | Rejections and reasons are logged |
| 5 | A change made late left the earlier files out of date. | A change process, plus versions and "built from" lines that show stale files |

## Decisions that slipped past the user

| # | Problem in 1.0 | Fix |
|---|---|---|
| 6 | The playback, interview rounds, coverage check and assumptions sign-off had no 🛑. | A 🛑 on each |
| 7 | `requirements.md`, `design-brief.md`, the hero screen choice and the UX principles were never approved. | A 🛑 on each |
| 8 | Round 4 built on "the approved screen", but nothing approved it after the fixes. The design system was locked without approval. | A 🛑 before and after the system |
| 9 | Supporting screens had no approval but ended up under "Approved screens". Drift in approved screens was fixed without asking. | Batch approval; drift in approved screens is listed and asked about |
| 10 | No rule for "you decide". | It covers one checkpoint and is logged as delegated |

## Finding the right place to start

| # | Problem in 1.0 | Fix |
|---|---|---|
| 11 | Any `requirements.md` counted as a finished phase 1, even one from another tool. | Files from elsewhere are used as interview input |
| 12 | A half-finished phase 2 (`ux-brief.md` only) wasn't recognized. | It resumes at the first missing part |
| 13 | A second feature in the same project collided with the first one's files, and rerunning a phase could overwrite them. | A folder per feature, and no silent overwrites |
| 14 | No finished state, so a completed project looked unfinished. | The progress file has a complete status |

## Quality and fit

| # | Problem in 1.0 | Fix |
|---|---|---|
| 15 | Rounds of 4–6 questions don't fit AskUserQuestion, which takes at most 4. | Up to 4 per round, recommended option first |
| 16 | A landing page got the same process as a large product. | Light, standard and full depth |
| 17 | Guesses about users read like research. | Facts and hypotheses are kept apart; the riskiest assumptions get a cheap check |
| 18 | Nothing tested the flows before the UI. | A scenario walkthrough and a must-have coverage table |
| 19 | Accessibility and breakpoints came up only in the round 3 critique, and nothing asked for the missing states to be designed. | A quality floor from round 1; round 3 completes states and breakpoints first |
| 20 | "Distinct" options had no test, and rejections could loop forever. | Distinctness checks; after two rejected rounds, look for the cause |

## Still open

These changes were checked by reading and with the skill validator. The full workflow has not been run end to end.
