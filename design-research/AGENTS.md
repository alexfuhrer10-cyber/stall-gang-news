# Instructions for models

You are working on a research knowledge base extracted from public videos. It started with Charles Liu (`@charles.unemployed`) and now includes the creators linked in the later scan. Read this file before you answer from it or change it.

## Source of truth

- `data/entries.json` is the archive of source notes.
- `data/methods.json` is the practical working set. Answer a how-to question from methods first, then open the cited entry ids.
- `entries.json`, `entries.csv`, `data/entries.csv`, and `entries.md` must stay in sync with `data/entries.json`.
- `methods.json`, `methods.csv`, `data/methods.csv`, and `methods.md` must stay in sync with `data/methods.json`.
- `data/videos.json` is the Charles Liu TikTok catalog. Do not delete videos from it just because they are not design posts.
- `data/catalog.json` is the wider creator catalog. A video can be listed there without becoming an entry.
- `SCHEMA.md` defines the fields. Do not add a field without updating that file.

## How to answer from this knowledge base

- For a practical question, cite the method `id`, the method `name`, the `build` line, the `check` when it is not empty, the source entry ids, the `creator`, and `source_url`.
- Start with `data/methods.json`. The archive is for the source note behind a method.
- If `disagrees_with` is not empty, cite those method ids too and keep both figures. Do not pick a winner.
- If `records_disagreement` is true and `disagrees_with` is empty, keep both figures from that method. Do not invent a second method.
- Cite the entry `id`, the entry `name`, the `creator`, and `source_url` when the question is about the archive.
- Check `evidence` before you treat a note as watched. `caption`, `transcript`, and `read` entries were not frame-checked.
- Do not invent tools, numbers, fonts, or URLs that are not in an entry or in a catalog.
- If an entry says a figure is the creator's claim, repeat that limit.
- If `kind` is `extrapolation`, say that the note is drawn from the cited entries.
- If the user asks for something the scan did not capture, say it is missing. Do not fill the gap from memory.
- Prefer the written detail on the entry over a guessed reconstruction of the video.

## How to add or change an entry

1. Watch or read the source video. Record what the caption, transcript, or checked frames actually say.
2. Add one object to `entries` in `data/entries.json`.
3. Give it the next unused id, in the form `e3262`.
4. Use an existing `category` from `SCHEMA.md`.
5. Set `source_url` to the video you used.
6. Set `creator`, `evidence`, and `kind`.
7. Update `meta.entry_count`.
8. Regenerate `entries.json`, `entries.csv`, `data/entries.csv`, and `entries.md` from `data/entries.json`.
9. Rebuild `data/methods.json` from the entries, then regenerate `methods.json`, `methods.csv`, `data/methods.csv`, and `methods.md`.
10. Add a line to `CHANGELOG.md`.

## What not to do

- Do not store downloaded video files in this folder.
- Do not paste DM-only links unless the user supplies them and marks them as coming from outside the video.
- Do not rewrite the creator's claims as verified facts.
- Do not treat a caption-only, transcript-only, or read-only entry as a watched video.
- Do not mix this knowledge base into the unrelated app at the repository root.

## Quick file map

- Browser: `index.html`, which opens on the methods
- Methods: `data/methods.json`
- Model instructions: `AGENTS.md`
- Human overview: `README.md`
- Schema: `SCHEMA.md`
- Entries: `data/entries.json`
- Charles Liu catalog: `data/videos.json`
- Wider catalog: `data/catalog.json`
