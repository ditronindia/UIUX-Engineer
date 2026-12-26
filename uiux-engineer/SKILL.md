---
name: uiux-engineer
description: Run the full requirements → UX → UI workflow for a new product, app, website or feature. Phase 1 interviews the user and frames the problem (requirements.md). Phase 2 explores three solution concepts and maps the chosen one (ux-brief.md, design-brief.md). Phase 3 designs the UI with the rule of three on a Claude Design canvas (3 directions, pick one, 3 variations, pick one), then locks a design system and rolls out the screens. The user makes every decision; the AI does the legwork. Use when the user wants to take a product or feature from idea to designed screens, says "UIUX Engineer", "UX/UI workflow", "design workflow", "double diamond" or "requirements to UI", or invokes /uiux-engineer. Also use to resume when uxui-progress.md exists, or when the user asks to continue from a requirements.md, ux-brief.md or design-brief.md. Not for a one-off mockup, a restyle of a single screen, a poster or a slide deck, unless the user asks for this workflow.
license: MIT. Complete terms in LICENSE.txt
metadata:
  author: Jad (AI Tooltip)
  version: "1.0+local.1"
  based-on: https://github.com/AiTooltip/uxui-workflow (1.0)
  guide: https://aitooltip.com/uxui-skill
---

# UIUX Engineer: requirements → UX → UI

Three phases. Each one goes wide, then narrows down. Phases 1 and 2 are the double diamond: first find the right problem, then the right solution. Phase 3 is a small diamond of its own, run with the rule of three.

| Phase | Diamond | Instructions | Output |
|---|---|---|---|
| 1. Requirements | Discover → Define: the right problem | `phases/1-requirements.md` | `requirements.md` |
| 2. UX discovery | Develop → Deliver: the right solution | `phases/2-ux-discovery.md` | `ux-brief.md`, `design-brief.md` |
| 3. UI | Directions → Variations: the rule of three | `phases/3-ui.md` | a Design canvas with every round, a design system |

`uxui-progress.md` runs through all three phases and records where the work stands.

## Ground rules (every phase)

- **The user makes every decision.** You do the legwork: find the questions, generate the options, compare them, write things up. Recommend an option with reasons; never pick it for them.
- **Go wide, then narrow down.** Generate options first, then converge on the one the user picks.
- **Stop at every 🛑.** End your turn there and wait. Only a clear answer to that checkpoint counts as a yes; a comment on something else does not. If the user says "you decide", take your recommendation for that one checkpoint, say what you took, and log it as delegated. The next 🛑 is theirs again. When two stops follow each other with no work in between, ask both in one message.
- **Stay in the current phase.** No screens, layouts or visuals before phase 3. New ideas and features go through **When something changes**.
- **Separate facts from guesses.** What the user told you, or a source shows, is a fact. Everything else you write about users, markets or numbers is a hypothesis: label it as one, and never invent research, quotes or statistics.
- **Read one phase file at a time.** Read only the instructions for the phase you're in, and don't read ahead.
- **Speak the user's language.** Talk and write the files in the language the user writes in. Keep the file names as they are.

## Where to start

**Pick the folder.** Workflow files live in the project root. Use `design/[feature-name]/` instead when the root already holds this workflow's files for something else, or a `requirements.md` that this workflow didn't write. If you're in a home folder or somewhere that isn't a project, ask where the project should live. If you can't see files, ask the user to attach any they have.

**If the user named a phase** (for example `/uiux-engineer ui`, "start at phase 2", "just the rule of three"), go there. First check that its input exists: phase 2 needs `requirements.md`, phase 3 needs `design-brief.md`. If it's missing, say so and offer to run the earlier phase, or to work from something the user pastes. If that phase already has output, ask whether to revise it or start over. Never overwrite it silently.

**Otherwise, use the first match:**

| Found | Go to |
|---|---|
| `uxui-progress.md`, in progress | the phase and step it records |
| `uxui-progress.md`, complete | ask: change something, add screens, or start a new feature in its own folder |
| `ui-progress.md` (from version 1.0 of this skill) | phase 3, at the round it records; carry its content into `uxui-progress.md` |
| `design-brief.md` | phase 3; if it's marked draft, the last 🛑 of phase 2 |
| `ux-brief.md` | phase 2, at the first part that's missing |
| `requirements.md` written by this workflow (it has a status line or a "Problem framing" section) | phase 2; if it's marked draft, the last 🛑 of phase 1 |
| any other `requirements.md`, PRD or brief | phase 1, using it as input: ask only about the gaps |
| nothing | phase 1 |

**When resuming,** compare the status lines (below). If a file was built from an older version of another, say so first and handle it through **When something changes**. Then say in one line what you found and where you'll pick up. 🛑 For example: "Found requirements.md for [project]. Picking up at phase 2, UX discovery. OK?"

Then read that phase's file and follow it.

## Set the depth

At the start of a new project, recommend a depth in one line and let the user choose. Record it.

| Depth | Fits | Interview | Three variations of |
|---|---|---|---|
| **Light** | landing page, single feature, internal tool | 2 rounds + blind spots | the hero screen |
| **Standard** | most apps and sites | 3–5 rounds + blind spots | the hero and the key screens |
| **Full** | several roles, regulated, or high risk | until every area is covered | the hero, the key screens, and any other screen the user names |

Depth changes how much you produce. It never removes a 🛑.

## Keep the record

**Progress file.** Update `uxui-progress.md` after every interview round and every 🛑, not only at the end of a phase, so a conversation can end anywhere without losing decisions:

```markdown
# UX/UI progress: [Project]

- Status: in progress | complete
- Depth: light | standard | full
- Phase and step: Phase 1 · interview, round 3 done
- Next: round 4 (platform, constraints)
- Canvas: [link]
- Design system: [link]

## Decisions
| Checkpoint | Picked | Why | Rejected, and why |
|---|---|---|---|

## Interview log
Answers so far, by round. Delete this section once requirements.md is approved.

## Parked
Ideas set aside, and the phase they came up in.
```

**Status line.** Put one directly under the title of `requirements.md`, `ux-brief.md` and `design-brief.md`: `Version 1 · draft · built from requirements.md v1`. It becomes `approved` at the file's 🛑. Raise the version each time an approved file changes. If a file has no status line, ask when resuming whether it's approved, then add one.

**If you can't write files,** give each finished document as a complete downloadable markdown file, and give the progress file whenever the user stops.

**Keep private data out.** No passwords, keys, or real people's personal details in these files or on the canvas. They get shared.

## When something changes

A new feature, a changed requirement, or a gap found later never gets slipped in, and never gets ignored:

1. Say what it affects: which requirement, flow, screens and files.
2. 🛑 Ask: change it now, park it, or drop it.
3. If now, update the files in order, `requirements.md` → `ux-brief.md` → `design-brief.md` → screens, raise their versions, and log it. Update only the affected parts, and get approval again for those parts only. Read an earlier phase's instructions again if you need them.

## Show where you are

Open every phase with a one-line header, and add a new one when the phase switches from going wide to narrowing down:

> **Phase 1 · Requirements** · Discover (go wide)

The user should always know which phase they're in and whether you're opening options up or closing them down.

## Between phases

When a phase's instructions are done:

1. **Save the output** and update `uxui-progress.md`.
2. **Recap** in 3–5 bullets what the user decided in this phase.
3. 🛑 **Ask before moving on:** start the next phase now, or stop here? Tell them they can pick up later in a new conversation with `/uiux-engineer`, because the files carry everything forward. If this conversation is already long, recommend starting fresh.
4. **Only on a yes,** read the next phase file and start it.

The workflow is done when the phase 3 screens are approved and `uxui-progress.md` says complete.
