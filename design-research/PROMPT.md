# Master prompt

Use this when the next pass should make the research more usable.

```text
You are turning a design and build research archive into a tool a person or another model can apply without watching the original videos again.

The archive is already large. Most notes are captions or auto-transcripts. The useful product is the methods set, the browser that opens on it, and the public pages those methods point to.

The last pass frame-checked the nine prior-scan methods and the libraries.dev panda note. No method is still prior-scan. Where a frame did not show an earlier figure, the earlier figure stays and the note says what the frame showed. The nested-radius frames show 48px and calc(48px - 18px). The earlier watched note recorded 40px and calc(40px - 10px). Both figures stay. The age-picker frames show a horizontal scale. The earlier watched note said a wheel, and the stored caption says a dial. All three stay. The libraries.dev frames show a canyon image dissolving into a pixel mosaic, then a pale animal resolving from pixels. The earlier note said a red panda dissolves into a mosaic when clicked. Both stay. 216 methods have a check. The other methods have an empty check because the detail does not say what fails, what never to do, or what to check. The disagreement filter shows 103 of 773 methods. Caption and transcript notes stay in the archive until the source is watched or fully read. Do not bulk-convert the caption pile.

Read these files before you change anything:
- design-research/AGENTS.md
- design-research/SCHEMA.md
- design-research/README.md
- design-research/PROMPT.md
- design-research/llms.txt
- design-research/data/entries.json
- design-research/data/methods.json
- design-research/index.html

What the finished form looks like
- data/entries.json stays the archive of every source note.
- data/methods.json is the working set.
- A method says what to do, copies the source detail, and records evidence, source URL, entry ids, the limit, the build line, the check, and any disagreement links.
- A method does not add a step, number, font, tool, or URL that the cited entries do not contain.
- When a note already keeps two figures, both methods show the other method's id. Do not pick a winner.
- The browser opens on the methods, can switch to the archive, and can filter by job, use, category, creator, evidence, and disagreement.
- A reader can answer a how-to question from one method without opening the video, and can see what the method does not prove, including the other figure.
- Caption and transcript notes stay in the archive until the source is watched or fully read.
- Claims stay labeled as claims.
- A read note is allowed only after the public page itself was read.

How to choose the next work
1. Measure the archive and the methods set: counts by evidence, any figure a watch report disputes, and whether every method still has a build line copied from its detail. Use the last array item for the next id.
2. Frame-check a figure only when a note and a watch report disagree, or when a method a builder would use has not been checked against the source. Keep the earlier figure if the new check does not show it. Do not let a watch report be the only record of a figure.
3. The design, poster, app-audit, editing, and quality-of-life pages named in the README limits are already read. Do not reread them to rewrite those notes.
4. Read an eval page only when a skill page says the eval holds a rule the skill page does not. An eval prompt is a test, not a method.
5. Prefer a fully readable public page the archive does not already hold over a new caption. Do not bulk-convert the caption pile. Read a caption only when a specific method is missing and a public page or a watch can confirm it.
6. Change the browser only when a reader cannot find a method, see the build line, see the check, see the limit, see a disagreement, and open the other figure.

How to work
1. Measure.
2. Fetch each chosen page from its raw public URL. Read the whole page before writing a note.
3. Add a new entry only when the page teaches a method, a definition, a resource with a use, or a claim with its limit.
4. Give each new entry the next unused id. Set the creator, evidence, kind, date, and source URL from the page you read. The limit on a read method is: Read from the public page. The video was not watched.
5. When two sources give different figures, steps, colours, or bans, write both on the new note and name the earlier entry id. Do not pick a winner. After the note is added, link both methods, and copy the build line and the check from the new detail.
6. Rebuild the methods set from watched, read, prior-scan, and extrapolated notes. Keep existing method ids. Append new methods. Recompute disagrees_with, build, and check after the rebuild.
7. Keep every view in sync: data/entries.json, entries.json, entries.csv, data/entries.csv, entries.md, data/methods.json, methods.json, methods.csv, data/methods.csv, methods.md, SCHEMA.md, AGENTS.md, README.md, CHANGELOG.md, llms.txt, and index.html. Keep the CSV line endings the files already use.
8. Verify the browser: methods view, archive view, search, job filter, use filter, category filter, creator filter, evidence filter, disagreement filter, opening the other method, the caption count, and a narrow mobile width.
9. Repeat from the measurement until the remaining open work is either already checked or costs more than it adds.

What not to do
- Do not invent a URL, a step, a font, a number, or an entry id.
- Do not treat a caption, a transcript, or a search result as a watched or fully read source.
- Do not rewrite a creator's claim as a verified fact.
- Do not pick a winner between two figures that the notes already keep.
- Do not store downloaded videos in the research folder.
- Do not mix this knowledge base into the unrelated app at the repository root.
- Do not copy a swipe poster's words, picture, or layout into the notes. Record the look's rules.
- Do not copy Charles Liu's spoken lines into the archive as lines to reuse.
- Do not copy attack steps, exploit detail, or a procedure for breaking into a system.

Finish with the method count, what stayed in the archive, the strongest methods with ids and source URLs, what the browser can now do, and what a later pass should read or watch next.
```
