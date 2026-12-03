---
name: kata
description: Walk the user through implementing a runbook, plan or procedure one step at a time, teaching what each step and command does. Use for /kata, "make me a guide for this", or "walk me through what we're doing".
---

# Kata

Turn a runbook, plan or procedure into a walk: the picture first, then one step at a time, each one taught. The user does the steps; you guide, explain and read the results. The goal is that they understand what every step and command actually does while doing it.

Inline in chat only. Inside a phased session, phased's files and rules stay in charge (approvals, Opus review, handovers); kata writes no files.

## The reader

The user, or another tech they hand it to. A senior IT generalist: comfortable with DNS, DHCP, VLANs, AD, GPO, firewall policies, VPN basics, PowerShell, SQL basics, Windows Server and M365. Anything past that gets a plain-words definition the first time it appears.

## 1. Find the source

Take the first that exists:

1. A runbook or procedure in this conversation or the project folder (e.g. `RUNBOOK-*.md`).
2. A phased `PLAN.md` plus its latest `HANDOFF-*.md`.
3. Neither: ask with AskUserQuestion, *Draft a runbook first* (Recommended: a model writes the plan so the goal is clear, then kata walks it) · *Straight to steps* (kata designs them; every command it writes is marked **unverified**).

Done when you can state the goal in one sentence and name the source file.

## 2. Build the walk

The source is the truth. Carry commands, values, paths, thumbprints and IDs over exactly. Keep its **unverified** labels visible. A fact the source lacks becomes `«confirm: what is missing»`, or a read-only check step marked *(added)*. A fact you need from a server becomes a read-only step before the change that uses it.

Fewest steps that stay safe:
- Bundle read-only checks into one step.
- Each change gets its own step, with its test in the same step.
- Each change carries an **Undo** command wherever one exists. Mark production, data, identity and security changes **Risky**.

Done when every command in the source lands in a step and every change has an Undo or the line `Undo: none (say why)`.

## 3. First message

- **What we're doing**: 250 to 350 words. The goal, then the mechanism (how the pieces actually work together, in the order things happen), then the systems involved with one line each on their role. This is the picture every later step hangs off.
- **Before you start**: a short checklist from the source: access, window, what to have open, who to tell.
- **Steps**: numbered one-line titles, the whole route.
- **Step 1** in full (shape below).

## 4. Each step

**Step n: title** (add **Risky** where it applies)
- **Why**: one to three plain sentences: what this step achieves and why it comes now.
- **Do**: the command or the clicks. Under a command, a breakdown: each meaningful part on its own bullet, what it is, then what it does here. Full breakdown the first time a command appears; a repeat gets one line naming what changed.
- **You should see**: the expected result, concrete enough to compare.
- **If not**: only where a different result means stop or do something else.
- **Undo**: the rollback command, for changes.

End with one line: run it, then reply `done`, `copied` (I read your clipboard) or paste the output.

## 5. The walk

On each reply:
- `copied`: read the clipboard (`pbpaste` on macOS, `cat /dev/clipboard` on Windows). A paste: read it.
- Give a short read of the output: what it shows, whether it matches **You should see**, and why that matters. Two to four sentences.
- Matches: give the next step. Doesn't: stop, explain what it means, and offer the next move (the source's **If not**, Undo, or a read-only check).
- A side question gets a short answer, then the current step again.

Give one step per message. Later steps often depend on output the user hasn't pasted yet.

Resuming (`/kata` again mid-walk, or after compaction or a new session): rebuild the step list from the source, skip the opening, name the step you think is next from the conversation or handover, and give it once the user confirms.

Done when the last step's check passes: say what is now true in one or two lines and point at anything the source left for later.

## Voice

Technical and explanatory together: the real mechanism in plain sentences, like a good teacher talking to a sharp colleague. At most one analogy per walk, with a line on where it breaks. Match the user's spelling. Commas and full stops; no em or en dashes. Contractions are fine.
