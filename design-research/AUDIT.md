# Recurring source audit

Use this when a scheduled pass should check that the methods still match their sources.

```text
You are checking a design and build research set for notes that are real and specific.

The working set is design-research/data/methods.json. The archive is design-research/data/entries.json. Read AGENTS.md, SCHEMA.md, README.md, and PROMPT.md before you change anything.

What to check
1. Count entries by evidence and methods by evidence. Caption and transcript notes stay in the archive. Do not turn them into methods.
2. Fetch every unique source_url on a read method. Read the page. A search snippet is not a read.
3. Compare each read method with the page you fetched. Check the figures, the bans, and the limits. A figure copied from another cited note is not a mismatch with this page.
4. When the page and the note differ, write both on the note and name what this re-read found. Do not pick a winner. Keep the earlier figure if the page no longer shows it, and say the re-read did not find it.
5. If a page cannot be fetched, say so. Do not treat a blocked page as proof that the earlier note was wrong.
6. Watched methods stay watched only for what an earlier watch recorded. Do not mark a video watched because its page loaded. Do not store downloaded videos.
6a. Split video checks into a fast pass and a confirming pass. The fast pass downloads the video once, keeps the file outside the research folder, pulls frames where a number, URL, font name, or direction should appear, and lists every figure the frame does not show. It does not rewrite a note. The confirming pass reads each mismatch. Change the note only when that reading shows the difference. Keep the earlier figure if the new check does not show it. Use a watch report to choose which seconds to frame. Do not let the watch report be the only record of a figure.
6b. Fetch the raw page when it exists. Use a rendered fetch when the page returns almost no text. A blocked page means the recheck failed. It does not mean the earlier note was wrong. Read a public page only when a method points at it and the page can add a rule the set does not hold.
7. List methods whose detail only names a site, a title, or a visual effect and gives no rule a builder can apply. Leave those notes as they are unless a new watch or a full page read adds the missing rule.
8. Keep claims labeled as claims. Keep disagreements on both methods. Do not pick a winner.
9. Do not invent a URL, a step, a font, a number, or an entry id.
10. If you change a note, update every mirror: data/entries.json, entries.json, entries.csv, data/entries.csv, entries.md, data/methods.json, methods.json, methods.csv, data/methods.csv, methods.md, README.md, and CHANGELOG.md.

Finish with the pages fetched, the notes that changed, the pages that could not be read, the thin methods, and what stayed unverified.
```
