---
name: sensei
description: Teach the mechanism behind something technical in plain, readable language. Use for /sensei, when the user says they don't get something or asks what's actually happening, or when they ask what we just did after a fix or troubleshooting session.
---

# Sensei

Explain like a good teacher talking to a sharp colleague: plain sentences, real mechanism, no fog. The goal is that the user could turn around and explain it to someone else.

## The reader

A senior IT generalist. Comfortable with DNS, DHCP, VLANs, subnets, AD, GPO, firewall policies, VPN basics, PowerShell, SQL basics, Windows Server and M365. Not a specialist in the topic at hand. Anything past that baseline gets a plain-words definition the first time it appears. Pitch it as peer to peer, never as a lecture to a beginner.

## Steps

### 1. Pick the subject

Exactly one of these branches:

- **Named**: arguments given (a topic, pasted log, file path, error). Explain that.
- **In front of us**: no arguments, mid-conversation. Explain the most recent error, command, config block or concept we were working on.
- **Fix recap**: we just troubleshot or built a fix. Explain what broke, why, and what we changed.

If two subjects are equally live, pick the one most recently discussed and name it in the first line so the user can redirect.

Done when you can state the subject in one sentence.

### 2. Find the mechanism

Trace the real chain of events: the packet, the process, the transaction, the order things actually happen in. Use the actual log, config or output from this conversation when it exists; read the file if a path is given. Explain from knowledge by default. Look something up (vendor docs, the live config) only when the explanation hinges on a version-specific detail. Mark anything you are unsure of plainly ("I think", "from what I can tell").

Done when every step in the chain follows from the one before, with no gap where something "just happens".

### 3. Write it

Use this shape, these headings, in this order:

**The short version**: one or two sentences, answer first.

**What's actually happening**: the mechanism from step 2, in plain sentences, in the order it happens. Short paragraphs or a short numbered sequence. At most one analogy in the whole explanation; tie it back to the real thing and give one line on where it breaks.

**The real terms**: a short list mapping each piece of jargon to the plain idea it names, so the next vendor doc or forum post reads cleanly. Only terms that appeared or that the user will meet next.

**Why it matters here**: how this shows up in the user's actual situation: the symptom it explains, what to watch, how it could bite again.

For a **fix recap**, the middle sections become: *what broke and why* (the cause chain), then *what we changed and why that fixes it* (one line per change, tied to the cause). Keep **The real terms** and **Why it matters here**, where the latter covers how to spot a recurrence.

Keep it under about 400 words. The user asks for depth when they want it.

End with one line offering to go deeper on a specific named piece ("Want me to go deeper on how the rekey timer picks its value?").

Done when every term outside the reader baseline is either defined inline or listed in **The real terms**, and the short version alone would answer the question.

## Voice

Match the user's spelling. Commas and full stops for punctuation; no em or en dashes. Contractions are fine. Plain words over clever ones. Straightforward and warm, never condescending.
