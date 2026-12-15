# CLAUDE.md — Video style library

This repo is my editing brain. It holds how I edit, not the footage itself.
Video files never go in git (see `.gitignore`); this repo stores text that points to them.

## Layout

| Path | What it is | Who writes it |
|---|---|---|
| `style/rules.md` | Approved style rules. The source of truth for every edit. | Claude, **only after I approve** |
| `style/candidates.md` | Proposed rules waiting for my yes/no | Claude |
| `moves/` | Reusable edit moves (caption pop, punch-in zoom…), one file each | Claude, after I approve a move |
| `broll/index.md` | Catalog of my B-roll: where it lives, what's in it, tags | Claude or me |
| `decisions/` | One log per finished video: every edit decision and why | Claude, after each video |

## Before editing any video

1. Read `style/rules.md` in full. Follow every rule unless I override it for this video.
2. Check `moves/` for a move that fits before inventing a new one.
3. Check `broll/index.md` before asking me for B-roll.
4. If a rule conflicts with what I'm asking for now, say so once, then do what I asked and log it.

## After each video

Run `/log-edit` (or do what it describes): write `decisions/YYYY-MM-DD-<slug>.md` from
`decisions/_template.md`. Record decisions, not narration: what was cut, what was kept,
pacing, captions, music, B-roll used, and **every place I overrode you or a rule**. My
overrides are the most valuable data in this repo.

## How a note becomes a rule

This is the core loop. Do not shortcut it.

1. A pattern appears in **2 or more** decision logs (or I state it outright) → add it to
   `style/candidates.md` with the evidence (which logs, what happened).
2. A single occurrence is *not* a pattern. Leave it in the log.
3. I review candidates with `/review-rules`. For each one I say approve, reject, or edit.
4. **Approved** → move into `style/rules.md` with its ID, the rule, and the logs that
   justify it. **Rejected** → move to the "Rejected" section of `candidates.md` with my
   reason, so it is never proposed again without new evidence.
5. Never write to `style/rules.md` without my explicit approval in this conversation.

Rules must be concrete and checkable: "captions max 3 words on screen", not "keep captions
punchy". If a candidate can't be checked against a finished video, rewrite it until it can.

## Keeping it honest

- If a decision log shows I broke an approved rule twice, propose revising or retiring it.
- Keep `rules.md` short. If it passes ~30 rules, propose merging or cutting the weakest.
- Date everything. Use the date I give you; otherwise today's date.
