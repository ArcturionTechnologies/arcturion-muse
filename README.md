# ArcturionMuse

A dream mode for AI agents. It writes idea prompts you can schedule nightly and pairs notes that are related but far apart, drawn from your own notes, and it learns from what you keep or toss. No LLM, no network.

**Get it:** [ArcturionMuse: Agent Dream Kit on Gumroad](https://arcturiontech.gumroad.com/l/agent-dream-kit) · $49 · commercial software from Arcturion Technologies. This page describes the product; the source ships with the kit.

## The problem

An agent that only answers the question in front of it keeps reaching for the same ten notes. The output is competent and samey. Nothing connects the thing you're making to the odd corner of your notes that would have made it interesting.

## What it does

ArcturionMuse reads a folder of your notes and finds pairs that are related but far apart: a design principle next to a note about tide pools, or a story premise next to a kitchen constraint. It writes them up as short "What if A met B?" prompts.

```text
$ muse dream writer --day 2026-01-15
.muse/dreams/writer/2026-01-15.md

# 🌙 Dream journal · writer · 2026-01-15
Dream prompts: ideas only; keep or toss with `muse keep|toss <id>`
```

- Keep or toss. You mark what you used, and it quietly shifts toward the folder pairings you keep. Outcomes record only what was kept or tossed, nothing self-assessed.
- **Hunches that know when to stay quiet.** A hunch comes from your own past outcomes. With too few close precedents it says so and gives no hunch:

  ```text
  🤷 no gut feeling here — 1 precedents with known outcomes (need 5), 0 above similarity 0.25 (need 3).
  ```
- Wander mode, for related-but-far pairs on demand around a brief.
- **Sealed profiles.** An agent whose notes must never mix with anyone else's gets its own folder and its own process.
- A privacy gate on output that holds back contact details, long IDs, tokens and restricted front matter before anything is written.
- Plain retrieval and counting. The agent's own model does the creative combining; ArcturionMuse only decides what to put in front of it.

## What's in the kit

- The full source and its test suite. The only dependency is numpy; meaning-aware embeddings are an optional extra.
- Two example profiles (writer, designer), one sealed profile, and 35 invented sample notes with the dream journal produced from them.
- A documented note-source interface, so you can point it at your own notes store instead of a folder.

## Limits, stated plainly

- The default embedder matches shared words, not meaning, so the pairings are prompts for a person or model to judge, not findings.
- The privacy gate is a set of generic heuristics. It will miss things, so read the output before you share it.
- Sealed profiles separate notes by file layout, not encryption.
- Hunches count; they don't predict. With a few dozen outcomes they're noisy and labelled uncalibrated.
- It's only been exercised on small folders, and English text is assumed. Python 3.11 or newer.

---
Arcturion Technologies
