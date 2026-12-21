# Practical methods

773 methods drawn from the research notes. Caption and transcript notes stay in the archive.

Each job is listed once. The build line and the check are copied from the method detail.

## Lay out a page

### m001 Sidebar alignment lines, watched

Align everything onto as few invisible lines as possible.

Source sentence: Charles Liu's watched TikTok says to align everything onto as few invisible lines as possible.

The sidebar starts with 6 alignment lines: dropdown arrows, the C logo, menu icons, section headers, menu text, and right-side counts. Moving the arrows onto the logo line makes 5. Lining the headers up with the words below makes 4. Moving the icons onto the logo line makes 3. He says the eye then has fewer things to follow. This matches the earlier prior-scan note and adds the three moves shown on screen. This upgrades e002.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2590, e002
- Supersedes: e002
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720718569318714642

### m002 Proximity gaps, watched

Never space everything evenly, because the law of proximity says things that stay close look like they belong together.

Source sentence: Charles Liu says never space everything evenly, because the law of proximity says things that stay close look like they belong together.

On a Two Pianos poster, every line starts with the same gap, shown as 58. He pulls related lines into tight groups and shrinks the gap inside a group to 18. Then he pushes the groups apart so the gap between groups is at least double the gap inside. The demo shows a between-group gap of 249. The groups are performers, date and time, and place and price. This upgrades e004.

- Check: Charles Liu says never space everything evenly, because the law of proximity says things that stay close look like they belong together.
- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2624, e004
- Supersedes: e004
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7719221052055801108

### m003 Negative space, watched

Isolate the one thing you want people to see first.

Source sentence: Charles Liu says isolate the one thing you want people to see first.

The poster demo deletes the badges, cuts the second headline, removes the second picture, moves the small print to the edge, and swaps the busy pattern for empty space. The after poster leaves the chair, one headline, and the small print. He then shows an Apple product page with one phone and empty space. This upgrades e003.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2653, e003
- Supersedes: e003
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357016950017301

### m004 Optical alignment, watched

Align items by eye, not just by pixels. A download icon can be mathematically centered and still look low because it is bottom-heavy.

Source sentence: Charles Liu says align items by eye, not just by pixels.

A download icon can be mathematically centered and still look low because it is bottom-heavy. The demo changes top padding from 12 px to 10 px and bottom padding from 12 px to 14 px. A Share button looks off-center because the arrow icon has blank space built in. Left padding stays 12 px, and right padding drops from 12 px to 9 px, so the visual gaps both read as 12. This upgrades e005.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2654, e005
- Supersedes: e005
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718903640580263189

### m005 Dark mode elevation, watched

In dark mode, what is in front should be lighter.

Source sentence: Charles Liu says in dark mode, what is in front should be lighter.

Backgrounds are darkest, cards are lighter, and pop-ups are lightest. He says elements that are above are closer to the metaphorical light source, so they should be brighter. The demo uses a dark Settings screen and a Software Update pop-up. This upgrades e006.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2655, e006
- Supersedes: e006
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718903613917056257

### m006 Nav hit gaps, watched

Mind the gap between nav links. In the demo, four 4 px gaps make 16 of 216 px dead zones, and the hover blinks off between Home, Inbox, Reports, Team, and Settings.

Source sentence: Charles Liu says mind the gap between nav links.

In the demo, four 4 px gaps make 16 of 216 px dead zones, and the hover blinks off between Home, Inbox, Reports, Team, and Settings. He assigns each gap to the link below it, and the dead zones drop to 0 of 216 px. This upgrades e007. The earlier note credits Diego Haz; that credit was not shown in this watch.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2656, e007
- Supersedes: e007
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718436140138777857

### m007 Concentric radius, watched

Nested rounded corners should share a center. A card and button both at radius 12, with 4 px padding, leave a corner gap of about 5.7.

Source sentence: Charles Liu says nested rounded corners should share a center.

A card and button both at radius 12, with 4 px padding, leave a corner gap of about 5.7. Inner radius equals card radius minus padding: 12 - 4 = 8. If the card has a 1 px border, subtract that too: 12 - 1 - 4 = 7. With a lot of padding the formula can reach 0 and the corner goes square, so he says never let the button radius drop below half the card radius. In the demo, 12 divided by 2 is 6. This upgrades e008.

- Check: With a lot of padding the formula can reach 0 and the corner goes square, so he says never let the button radius drop below half the card radius.
- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2657, e008
- Supersedes: e008
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715492884732071189

### m008 Image aspect ratio, watched

Images can shift the layout as they load, so give the image an aspect ratio to reserve space.

Source sentence: The video says images can shift the layout as they load, so give the image an aspect ratio to reserve space.

The after CSS is img { width: 100%; aspect-ratio: 2 / 1; }. This upgrades e011.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2661, e011
- Supersedes: e011
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m009 Sticky header offset, watched

Anchor links can hide a heading under a sticky header.

Source sentence: The video says anchor links can hide a heading under a sticky header.

The after CSS is h2 { scroll-margin-top: 96px; }. This upgrades e012.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2663, e012
- Supersedes: e012
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m010 Nested corners, watched

The inner radius should equal the outer radius minus the padding.

Source sentence: The watched UI rules video says the inner radius should equal the outer radius minus the padding.

This rewatch shows the before demo at .inner { border-radius: 48px }, with 25px and 18px marked on the corner. The after demo shows inner = 48 - 18 = 30 and .inner { border-radius: calc(48px - 18px) }. The earlier watched note recorded .inner border-radius from 40px to calc(40px - 10px). This rewatch frame does not show 40px or 10px. Both figures stay. This upgrades the radius part of e009.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2690, e009
- Disagrees with: m581
- Limit: Checked against the video. This rewatch frame shows 48px and calc(48px - 18px). The earlier watched note recorded 40px and calc(40px - 10px). Both figures stay.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m011 Alpha borders, watched

Solid hex borders can clash, and alpha borders blend into the background.

Source sentence: The same video says solid hex borders can clash, and alpha borders blend into the background.

The demo changes border-color from #e5e5e5 to rgb(0 0 0 / 0.12). This upgrades the border part of e009.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2691, e009
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m012 Carousel edge fade, watched

Fade carousel edges with a mask. The after CSS is mask: linear-gradient(90deg, #0000, #000 15% 85%, #0000).

Source sentence: The video says fade carousel edges with a mask.

The after CSS is mask: linear-gradient(90deg, #0000, #000 15% 85%, #0000). This upgrades e015.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2695, e015
- Supersedes: e015
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m013 Dark elevation without shadow, watched

Shadows barely show in dark mode, so use lighter surfaces for depth.

Source sentence: The video says shadows barely show in dark mode, so use lighter surfaces for depth.

The menu background changes from #141417 to #262626. This upgrades e017.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2697, e017
- Supersedes: e017
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m014 100dvh, watched

100vh can hide content under the Safari toolbar. Use dvh.

Source sentence: The video says 100vh can hide content under the Safari toolbar.

Use dvh. The hero changes from height: 100vh to height: 100dvh. This upgrades e013.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2698, e013
- Supersedes: e013
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m015 Multiply blend, watched

Product shots on white can use multiply so the white disappears.

Source sentence: The video says product shots on white can use multiply so the white disappears.

The after CSS is img { mix-blend-mode: multiply }. This upgrades e014.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2699, e014
- Supersedes: e014
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m016 Fewer containers, watched

The redesign expands the map and removes the extra boxes around the stats.

This upgrades e016.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2800, e016
- Supersedes: e016
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706565502264413461

### m017 Dark elevation, watched

In dark mode the demo swaps shadows for a white hairline and a top highlight.

This upgrades e017.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2801, e017
- Supersedes: e017
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706565502264413461

### m018 Reddit visual design checklist

A Reddit post on r/UXDesign lists practice rules from u/Designer_Economy_559. Use a 4 or 8 point grid 95 percent of the time.

Source sentence: A Reddit post on r/UXDesign lists practice rules from u/Designer_Economy_559.

Use a 4 or 8 point grid 95 percent of the time. Keep paragraph line height around 130 percent and header line height around 100 percent. Tighten kerning by 1 to 3 percent, then adjust for the font. Use a 12 column grid. Design mostly in black, grey, and white, and use other colors sparingly. Study working products on Mobbin, and check live sites with a CSS viewer and WhatFont. Font sources named include Fontshare, Uncut, Free Faces, Velvetyne, and Pangram Pangram for personal use. The post says these are practice tips, not measured laws.

- Check: Study working products on Mobbin, and check live sites with a CSS viewer and WhatFont.
- Use: apply
- Category: Layout
- Evidence: read
- Creator: designer-economy-559
- Entries: e2506
- Limit: Read from the public page. The video was not watched.
- Source: https://www.reddit.com/r/UXDesign/comments/1j1itp0/tips_for_getting_better_a_visualui_design/

### m019 Reddit website tips

They are personal tips, not rules. Use no more than two or three typefaces.

Source sentence: A Reddit post on r/Indiewebdev lists website tips and says they are personal tips, not rules.

Use no more than two or three typefaces. Body line height 125 to 150 percent. The post says to keep lines under 100 characters, which is looser than the 45 to 75 character range taught in typography courses. Skip a weight and roughly double the size between a header and body, such as 32 pixel bold over 16 pixel regular. Avoid centering more than one line. Use a 12 column grid, at least 12 to 16 pixels of padding, and 4 pixel spacing increments. Color resources named include Coolors, Colormind, Color Hunt, Adobe Color, and the WebAIM contrast checker.

- Check: Use no more than two or three typefaces.
- Use: apply
- Category: Layout
- Evidence: read
- Creator: indiewebdev-tips
- Entries: e2557
- Disagrees with: the other figure is on this method, and no second method holds it.
- Limit: Read from the public page. The video was not watched.
- Source: https://www.reddit.com/r/Indiewebdev/comments/lakhft/18_tips_to_make_websites_look_better_and_a/

### m020 Alphabet test for line length

Aim for 45 to 90 characters, including spaces, and to measure characters rather than inches.

Source sentence: Butterick's line-length page says to aim for 45 to 90 characters, including spaces, and to measure characters rather than inches.

The alphabet test is to fit two to three lowercase alphabets on a line. He says many responsive layouts fail because the text is allowed to run to the edges of the window.

- Check: He says many responsive layouts fail because the text is allowed to run to the edges of the window.
- Use: apply
- Category: Layout
- Evidence: read
- Creator: matthew-butterick
- Entries: e2594
- Limit: Read from the public page. The video was not watched.
- Source: https://practicaltypography.com/line-length.html

### m021 Fewer borders

Wathan and Schoger say a border is not the only way to separate two elements.

They offer a box shadow, two slightly different background colors, or extra space. They also say shadows look more natural with a vertical offset, as if light comes from above, including inset shadows on inputs.

- Use: apply
- Category: Layout
- Evidence: read
- Creator: refactoring-ui
- Entries: e2599
- Limit: Read from the public page. The video was not watched.
- Source: https://medium.com/refactoring-ui/7-practical-tips-for-cheating-at-design-40c736799886

### m022 Heading order for screen readers

Screen readers follow the HTML order, not the visual layout.

Source sentence: Material's designing page says screen readers follow the HTML order, not the visual layout.

Headings should follow the content hierarchy and should not skip a level. A single H1 is recommended. The page lists eight landmark roles: navigation, search, main, banner, complementary, contentinfo, region, and form.

- Use: apply
- Category: Layout
- Evidence: read
- Creator: material-design
- Entries: e2605
- Limit: Read from the public page. The video was not watched.
- Source: https://m3.material.io/foundations/designing/structure

### m023 Swiss grid recipe

A Swiss grid is three numbers: margin, gutter, and column count.

Source sentence: Gradiently says a Swiss grid is three numbers: margin, gutter, and column count.

Six columns suit posts and posters. Twelve suit slides and wide pages. Worked examples: an Instagram post at 1080 by 1350 uses 6 columns, a 72 margin, and a 24 gutter, for 136 px columns. Slides at 1920 by 1080 use 12 columns, a 96 margin, and a 24 gutter, for 122 px columns. An A3 poster at 300 dpi uses 6 columns, a 238 margin, and a 64 gutter, for 452 px columns. Line heights and vertical spacing use an 8 px baseline on the 1080 post. The sample headline is 112 px with line height 104 px and letter-spacing -0.02em.

- Use: apply
- Category: Layout
- Evidence: read
- Creator: gradiently
- Entries: e2642
- Limit: Read from the public page. The video was not watched.
- Source: https://gradiently.design/guide/swiss-design

### m024 Container query columns

A media query knows the viewport and the browser's initial font size, not the root font size set in CSS.

Source sentence: Kevin Powell says a media query knows the viewport and the browser's initial font size, not the root font size set in CSS.

A container query can size a layout from the container. Set container-type: inline-size on a parent, because an element cannot query itself. For three columns that each need at least 30 characters, use @container (width > calc(30ch * 3)). With repeat(auto-fit, minmax(min(30ch, 100%), 1fr)), the grid itself can be the container, and later queries can use calc(30ch * 2 + 1rem) and calc(30ch * 3 + 2rem). He says the same flexbox version breaks when the items have padding, because flexbox does not include padding in that calculation.

- Check: For three columns that each need at least 30 characters, use @container (width > calc(30ch * 3)).
- Use: apply
- Category: Layout
- Evidence: read
- Creator: kevin-powell
- Entries: e2651
- Limit: Read from the public page. The video was not watched.
- Source: https://css-tricks.com/smart-layouts-with-container-queries/

### m025 Nested corners, CSS form

Make the inner radius the outer radius minus the padding.

Solid hex borders can clash; alpha borders such as rgb(0 0 0 / 0.12) blend into any background. This frame recheck shows the before demo at .inner { border-radius: 48px }, with 25px and 18px marked on the corner and the caption shouldn't match. The after demo shows inner = 48 - 18 = 30 and .inner { border-radius: calc(48px - 18px) }, with the captions outer radius and minus padding. The before border demo shows border-color: #e6e4e7 and the caption Solid hex borders. The after border demo shows border-color: rgb(0 0 0 / 0.12) and the line Blends into every surface. The earlier note says the alpha borders blend into any background. Both wordings stay. This recheck does not show 40px or 10px. e2690 already keeps the earlier watched figures of 40px and calc(40px - 10px) beside the 48px figures.

- Check: Solid hex borders can clash
- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e009, e2690
- Disagrees with: m581
- Limit: Checked against the video. This frame recheck shows 48px, calc(48px - 18px), #e6e4e7, and rgb(0 0 0 / 0.12). It does not show 40px or 10px. The earlier border wording stays beside the frame wording.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m026 Separate structure from the finished surface

A useful build order is structure first, then the surface.

Source sentence: Extrapolation from the watched set.

OWL Patch loads a song map as empty clips so the producer supplies the sounds. Ken Van Vorhis builds a page skeleton and schema before the copy. Artemis's game list separates lighting, physics, terrain, and navigation from the look of a cheap demo. A useful build order is structure first, then the surface. Sources: e327, e352, e332.

- Use: apply
- Category: Layout
- Evidence: extrapolated
- Creator: multiple
- Entries: e363, e327, e352, e332
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://www.instagram.com/p/DflelmzA92B/

### m495 Middle truncation, watched

Truncate long file names in the middle, not the end.

Source sentence: Charles Liu says to truncate long file names in the middle, not the end.

Cutting at the end hides the extension or the version. The demo turns four names that all end the same way into names that keep final-v3.pdf, final-v4.pdf, v4-notes.pdf, and v5-legal.pdf. The earlier note e010 also said the same cut works for paths, links, and ids, and that titles and descriptions can still cut at the end. It credited Michael Filipiuk. Those extra cases and the credit were not shown. e010 stays unchecked.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2983, e010
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7719582648036756756

### m497 Concentric corners on a login card, watched

Charles Liu redesigns a login screen. He cuts it to one title and one call to action, adds a sky background, makes the corners concentric, and says inner radius equals outer radius minus padding.

Source sentence: Charles Liu redesigns a login screen.

He cuts it to one title and one call to action, adds a sky background, makes the corners concentric, and says inner radius equals outer radius minus padding. He layers shadows in the sky colors, adds a plane-window logo and motion, and ends with a fly-in animation. On-screen tags name visual hierarchy, elevation, skeuomorphism, microinteraction, shared element transition, and the peak-end rule. The earlier nested-corners note e009 also covers alpha borders. This video did not show the border rule.

- Use: apply
- Category: Layout
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2985, e009
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7705480372376980754

### m578 Layout reference, read

The design-principles layout page names five ways to align: edge, spine, baseline, mathematical, and optical.

Use as few invisible lines as possible, aim for 2 to 3 dominant verticals per column, and prefer balanced spacing to equal spacing. A button icon side gets about 3px less padding than the text side. Trim about 4px above a title. An icon sits 6 to 10px from its label, 8px by default. Spacing comes from a 4px scale. The gap inside a group is at most half the gap between groups. Reading text stops at 45 to 75 characters. Nothing scrolls sideways at 375px. One primary action per view. Delete before arranging.

- Use: apply
- Category: Layout
- Evidence: read
- Creator: lemonface0309
- Entries: e3066
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-design-principles/references/layout.md

### m590 Unslop tokens, read

Keep a project's good system and fix only how the values are used.

Source sentence: The unslop tokens page gives starting values, and says keep a project's good system and fix only how the values are used.

The spacing scale is 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128. Touch rows are 44 or more. A sidebar is 240 to 280 wide. Neutral ramps are built in OKLCH. Surface chroma stays at or under 0.02. Muted text keeps 4.6:1 or more on every surface in the table. Status hues stay in success 140 to 160, warning 70 to 90, and error 20 to 35. A screen uses at most five sizes. Body is 14 to 15 with line height 20 to 22. Nothing below 28px is tracked. From 28 to 47px tracking is -0.01em. From 48px it is -0.022em. Capitals track +0.08em. Hover and colour run 150ms, and only where a real pointer hovers. Press scales to 0.97 over 150ms, never below 0.95. Exits are 20 to 30 percent shorter. The page credits Damir Sokolovsky. The type reference e3067 said reading text is at least 16px and body line height is 1.5. This page sets body at 14 to 15 with line height 20 to 22. Those figures disagree.

- Check: Press scales to 0.97 over 150ms, never below 0.95.
- Use: apply
- Category: Layout
- Evidence: read
- Creator: lemonface0309
- Entries: e3078, e3067
- Disagrees with: m579
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unslop/references/tokens.md

### m593 Unslop right to left, read

Most right-to-left slop is a left-to-right screen with the words swapped.

Source sentence: The unslop right-to-left page says most right-to-left slop is a left-to-right screen with the words swapped.

The root carries dir rtl and the right lang. Use logical properties, never a hard left or right. Mirror the whole screen. Never flip a container with scaleX -1, because that mirrors the text too. Mirror icons that show direction, and leave play, pause, a clock, a checkmark, a search glass, and logos as they are. Isolate Latin words, numbers, code, emails, and links with bdi. Use one digit system for the whole screen. Letter spacing on Arabic is always 0. Arabic has no capitals and no italic. Body is 15 to 17, captions no smaller than 13. Line height is 1.6 to 1.8 for body and 1.3 to 1.4 for headings. No justified interface text. Where this page differs from the unslop skill, this page wins. The page credits Damir Sokolovsky. The type reference e3067 said body line height 1.5 for Latin reading text. This page's Arabic body line height is 1.6 to 1.8. Those figures are for different scripts, and both stay.

- Check: Use logical properties, never a hard left or right.
- Use: apply
- Category: Layout
- Evidence: read
- Creator: lemonface0309
- Entries: e3081, e3067
- Disagrees with: m579
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unslop/references/rtl.md

### m727 Explainer slots, read

The editor picks the slot, and the frame's own numbers are read from the reel spec, never from memory.

Source sentence: The slots page says the editor picks the slot, and the frame's own numbers are read from the reel spec, never from memory.

Since 10 Dec 2026 the usable area is x 40 to 1040 and y 250 to 1640, and left of x 910 below y 840. The card the moment is about sits whole inside it where it fits and may go up to 40 px past a line. The hack-reel card is a 1080 by 960 panel, and the code block has to land by y 1640. The playful term card is 870 by 350, with words 40 px inside its edges. A complementary graphic may go well into the unsafe area. Render at twice the design size. On a phone, 26 px is about 9 pt. The clean ground is #e6e9ee in the hack-reel card and white in the term card.

- Check: The slots page says the editor picks the slot, and the frame's own numbers are read from the reel spec, never from memory.
- Use: apply
- Category: Layout
- Evidence: read
- Creator: lemonface0309
- Entries: e3215
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/slots.md

## Set type

### m027 Labels that name the instrument

Where labels are readable, they name the panel rather than explain a product.

Examples from the watched slides include HYPE V.2.1.0, ANOTHER DAY IN PARADISE, ALGORITHM GATE, COUNT IS NOT AREA, MAGNETIC FIELD, LUNAR TIME, NEURAL NETWORK, TARGET ACQUIRED, and TERRAIN PROFILE. Most other text is tiny simulated data.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: praystation
- Entries: e2586
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/Dg9j-pUFs1w/

### m028 Type scale demo, watched

Pick one base font size and derive the rest. He calls this a type scale.

Source sentence: Charles Liu says pick one base font size and derive the rest.

He calls this a type scale. The demo starts body text at 16. To go up a size, multiply by 1.5. To go down a size, divide by 1.2. The recipe card moves from nearly equal sizes, 20, 18, 16, 15, and 14, to 36, 24, 16, 13, and 11. This upgrades e020. The video watched here is about size. It does not show the line-height percentages stored in e021.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2625, e020, e021
- Supersedes: e020
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720002173085420820

### m029 Reserved bold tab width, watched

In the tab row Overview, Analytics, Customers, Settings, making Settings bold makes the whole row jump.

The fix reserves the bold width. The after CSS shown is .tab { display: inline-grid }, with the label and a hidden bold copy both in grid-area 1 / 1, and .tab::after { content: attr(data-text); font-weight: 700; visibility: hidden }. This upgrades e029.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2631, e029
- Supersedes: e029
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m030 Text box trim, watched

A Book a table button sits too high because the font leaves room for descenders.

The before measures 66 above the center and 84 below. The after is 75 and 75. The CSS shown is text-box-trim: trim-both and text-box-edge: cap alphabetic. This upgrades e030.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2632, e030
- Supersedes: e030
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m031 Underline offset, watched

A default underline cuts through the g and y in Typography guide.

The after sets text-underline-offset: 0.2em, and the demo says the underline then clears every letter. This upgrades e031.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2633, e031
- Supersedes: e031
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m032 Superscript line height, watched

Superscripts in a pricing sentence make some lines 63 pixels tall and others 56.

The after CSS is sup { line-height: 0; position: relative; vertical-align: baseline; top: -0.5em }. All four lines then measure 56. This upgrades e032.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2634, e032
- Supersedes: e032
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m033 Fluid headline clamp, watched

A headline set at 40px snaps when the box is resized.

The after CSS is font-size: clamp(2rem, 1rem + 5vw, 4rem), so the headline scales with the screen instead of jumping at breakpoints. This upgrades e033.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2635, e033
- Supersedes: e033
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m034 Small caps acronyms, watched

Full capitals for CRM, REST, API, CSV, and PDF shout inside a sentence.

The after CSS is abbr { font-variant-caps: all-small-caps }, and the demo says the acronyms then sit on the x-height. This upgrades e034.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2636, e034
- Supersedes: e034
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m035 Curly quotes, watched

A testimonial uses straight quotes and a straight apostrophe.

The after changes the characters to curly quotes and a curly apostrophe. The video marks this as a text change, not a CSS property. This upgrades e035.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2637, e035
- Supersedes: e035
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m036 Middle truncation, watched

File names cut at the end hide the extension, so two files both look unfinished.

The after keeps the extension visible by cutting the name in the middle. The CSS shown makes .file a flex row, keeps ellipsis on .name, and sets .ext { flex-shrink: 0 }. This upgrades e010.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2638, e010
- Supersedes: e010
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m037 Auto hyphenation, watched

A narrow justified column without hyphens shows rivers of white.

The biggest gap counter reaches 205px. With hyphens: auto and lang set on html, the biggest gap drops to 29px. This upgrades e036.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2639, e036
- Supersedes: e036
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m038 Line clamp, watched

Card titles of different lengths make a ragged grid.

The after CSS uses display: -webkit-box, overflow: hidden, and -webkit-line-clamp: 3, so titles stop at three lines and the cards line up. This upgrades e037. The earlier note says to clamp at two lines. The watched video shows three.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2640, e037
- Supersedes: e037
- Disagrees with: m398
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m039 Widow line, watched

Never leave one word alone on a line. He calls that isolated word an orphan.

Source sentence: Charles Liu says never leave one word alone on a line.

He calls that isolated word an orphan. In the demo, text-wrap Pretty pulls the paragraph ending counter back onto the previous line, and text-wrap Balance evens the headline so repair is not alone. The settings panel also shows Auto. This upgrades e022.

- Check: Charles Liu says never leave one word alone on a line.
- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2668, e022
- Supersedes: e022
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7719582660070411538

### m040 Left-align long text, watched

Do not center long paragraphs. Left-align them.

Source sentence: The watched tips video says do not center long paragraphs.

Left-align them. The CSS changes from text-align: center to text-align: left. This upgrades e023. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Check: The watched tips video says do not center long paragraphs.
- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2669, e023
- Supersedes: e023
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m041 Button label size, watched

Make button text about half the button height. The demo changes button padding from 24px 22px to 10px 20px.

Source sentence: The video says make button text about half the button height.

The demo changes button padding from 24px 22px to 10px 20px. This upgrades e024. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2670, e024
- Supersedes: e024
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m042 Regular body weight, watched

Keep body text regular. If everything is bold, nothing stands out.

Source sentence: The video says keep body text regular.

If everything is bold, nothing stands out. The CSS changes font-weight from 600 to 400. This upgrades e025. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2671, e025
- Supersedes: e025
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m043 Headline line height, watched

Headlines need a tighter line height than body text.

Source sentence: The video says headlines need a tighter line height than body text.

The demo changes h1 line-height from 1.5 to 1.1. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2674
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m044 Baseline alignment, watched

Align mixed text sizes on the baseline, not the center.

Source sentence: The video says align mixed text sizes on the baseline, not the center.

The price row changes from align-items: center to align-items: baseline. This upgrades e026. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2678, e026
- Supersedes: e026
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m045 Heading spacing, watched

Give headings more space above than below. The demo changes h2 margin from 24px 0 to 48px 0 8px.

Source sentence: The video says give headings more space above than below.

The demo changes h2 margin from 24px 0 to 48px 0 8px. This upgrades e027. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2683, e027
- Supersedes: e027
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m046 Stack gap by small text, watched

When you stack text, space it by the smaller text height.

Source sentence: The video says when you stack text, space it by the smaller text height.

The demo changes the label margin-top from 0 to 17px. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2686
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m047 Tabular numbers, watched

The run summary uses tabular figures so 10.24 km, 5:21 per km, and 54:48 stay lined up.

This upgrades e028.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2799, e028
- Supersedes: e028
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706565502264413461

### m048 Tabular numbers, watched

The reel defines tabular numbers as every digit being the same width.

Changing prices stay in straight columns.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2817
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m049 Dan Liu text layout tips

Laying out text is most of what makes a design look clean.

Source sentence: Dan Liu's X thread says laying out text is most of what makes a design look clean.

Title line height 1.1 to 1.3 times, body 1.3 to 1.5 times, with larger text using the smaller multiplier. Text boxes usually need more horizontal padding than vertical padding. Left-align when unsure, and do not center more than a few lines. Keep lines under about 20 words. Use regular 400 weight for main content, because bold everywhere removes contrast. Space related blocks by their relationship, and give section titles more space above than below. For marketing pages, try text above 100 pixels and spacing above 200 pixels. These are the author's rules of thumb.

- Check: Left-align when unsure, and do not center more than a few lines.
- Use: apply
- Category: Type
- Evidence: read
- Creator: danliu
- Entries: e2507
- Limit: Read from the public page. The video was not watched.
- Source: https://threadreaderapp.com/thread/1576997489529344001.html

### m050 Letter spacing by role

An X thread from ridd_design gives three letter-spacing rules: decrease spacing on headings, increase it on labels, and leave paragraphs at the default.

The thread says this will not work for every type system, especially unusual fonts, and presents it as a starting point.

- Use: apply
- Category: Type
- Evidence: read
- Creator: ridd-design
- Entries: e2510
- Limit: Read from the public page. The video was not watched.
- Source: https://threadreaderapp.com/thread/1427660935498403841.html

### m051 Butterick body text rules

The four main body-text choices are point size, line spacing, line length, and font.

Source sentence: Matthew Butterick's summary says the four main body-text choices are point size, line spacing, line length, and font.

He gives 10 to 12 points for print and 15 to 25 pixels for the web. Line spacing should be 120 to 145 percent of the point size. Average line length should be 45 to 90 characters, including spaces.

- Use: apply
- Category: Type
- Evidence: read
- Creator: matthew-butterick
- Entries: e2591
- Disagrees with: m417
- Limit: Read from the public page. The video was not watched.
- Source: https://practicaltypography.com/summary-of-key-rules.html

### m052 Butterick caps and spacing

All caps are fine for less than one line, and all caps or small caps need 5 to 12 percent extra letterspacing.

Source sentence: The same summary says all caps are fine for less than one line, and all caps or small caps need 5 to 12 percent extra letterspacing.

Kerning should stay on. Use a first-line indent of one to four times the point size, or 4 to 10 points between paragraphs, and do not use both. He also says to center text sparingly and to use one space between sentences.

- Check: Use a first-line indent of one to four times the point size, or 4 to 10 points between paragraphs, and do not use both.
- Use: apply
- Category: Type
- Evidence: read
- Creator: matthew-butterick
- Entries: e2592
- Limit: Read from the public page. The video was not watched.
- Source: https://practicaltypography.com/summary-of-key-rules.html

### m053 Baymard line length

The optimal body line length is 50 to 75 characters.

Source sentence: Baymard's May 2022 article says the optimal body line length is 50 to 75 characters.

It cites Emil Ruder for 50 to 60 characters and says other sources allow up to 75. Lines that are too long make readers skip the text. Lines that are too short break the reading rhythm. The article says WCAG asks for 80 or fewer characters, or 40 or fewer for Chinese, Japanese, or Korean. It suggests a CSS max-width around 70ch or 34em, adjusted for the font.

- Use: apply
- Category: Type
- Evidence: read
- Creator: baymard
- Entries: e2595
- Disagrees with: m417
- Limit: Read from the public page. The video was not watched.
- Source: https://baymard.com/research-articles/line-length-readability

### m054 Hierarchy from weight and color

Adam Wathan and Steve Schoger say UI hierarchy should not depend on font size alone. Make important text bolder, and make secondary text a lighter color.

Source sentence: Adam Wathan and Steve Schoger say UI hierarchy should not depend on font size alone.

Make important text bolder, and make secondary text a lighter color. They suggest two or three text colors: a dark color that is not black for primary text, grey for secondary text, and a lighter grey for minor text. Two weights are usually enough: 400 or 500 for most text, and 600 or 700 for emphasis. They say to avoid weights under 400 in small UI text.

- Use: apply
- Category: Type
- Evidence: read
- Creator: refactoring-ui
- Entries: e2597
- Limit: Read from the public page. The video was not watched.
- Source: https://medium.com/refactoring-ui/7-practical-tips-for-cheating-at-design-40c736799886

### m055 Line height by role

Once sizes are set, give bigger text tighter line height: headlines 110%, subheadings 130%, body 160%.

The stored public caption gives the same percentages. This frame recheck shows the type-scale sizes, including a base of 16, nearly equal sizes 20, 18, 16, 15, and 14, multiply by 1.5 to 36 and 24, and divide by 1.2 to 13 and 11. The frames do not show 110, 130, or 160. The earlier percentages stay.

- Use: apply
- Category: Type
- Evidence: watched
- Creator: charles.unemployed
- Entries: e021
- Disagrees with: m570, m579, m596
- Limit: Checked against the video. This frame recheck shows the type-scale sizes and does not show 110, 130, or 160. The earlier percentages stay.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720002173085420820

### m570 Design tips skill, read

The charles-design-tips skill lists 20 tips for building or reviewing a screen. Left-align text that runs past two lines.

Source sentence: The charles-design-tips skill lists 20 tips for building or reviewing a screen.

Left-align text that runs past two lines. Body text is weight 400. Headings and display text take a line height of 1.1 to 1.3. Body text and small labels take 1.4 to 1.5. Text inside buttons and fields takes 1.4. Align mixed text sizes on the baseline. The skill says the tips come from Charles Liu's design-tips reel, with twelve from Dan Liu and eight from Emil Kowalski. The earlier line-height note e021 said headlines 110 percent, subheadings 130 percent, and body 160 percent. Those figures disagree with this skill page.

- Use: apply
- Category: Type
- Evidence: read
- Creator: lemonface0309
- Entries: e3058, e021
- Disagrees with: m055
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-design-tips/SKILL.md

### m579 Type reference, read

Use one family, or two that clearly differ, and never two similar sans faces.

Source sentence: The design-principles type page says use one family, or two that clearly differ, and never two similar sans faces.

Three is the ceiling. Reading lines run 45 to 75 characters. Line height is unitless and falls as size rises: display 1.05 to 1.15, subheads 1.25 to 1.3, body 1.5, body 1.4 in tight interface text, and 1.6 in long reading. At most 5 sizes. Reading text and phone inputs are at least 16px. Nothing people must read is under 12px. Capitals track +0.06 to +0.08em. Below 28px tracking is 0. From 28 to 47px it is -0.01em. At 48px and up it is -0.022em. Changing numbers use tabular figures. Headings use text-wrap balance. Body uses text-wrap pretty. File names truncate in the middle. The page says IDs are never cut. The earlier line-height note e021 said body 160 percent. This page says 1.5, or 1.6 for long reading. Those figures disagree.

- Check: The design-principles type page says use one family, or two that clearly differ, and never two similar sans faces.
- Use: apply
- Category: Type
- Evidence: read
- Creator: lemonface0309
- Entries: e3067, e021
- Disagrees with: m055, m590, m593
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-design-principles/references/type.md

### m725 Explainer words, read

Every word on screen adds something the voice does not say.

Source sentence: The words page says every word on screen adds something the voice does not say.

A definition tab is a black tab, white Helvetica Neue bold at 30 px, and its words are plain ones a 14-year-old knows, sentence case, with no full stop. Never the name itself, never a guess at what something is great for, and never a clipped slogan. A Before or After tag is 24 px, quieter than the tab. A principle tag on a Day N card names the principle in 4 words or fewer and never repeats what he is saying. The page says white on the Day N blue #0d99ff is only 3.0 to 1, under the 4.5 to 1 rule in the explainer note e3198, and that the blue stays because every posted Day N reel uses it. A darker blue is his call. A code block is the full working recipe, at most 4 lines, and only the changing token moves. The block is exactly the code the demo runs.

- Check: Never the name itself, never a guess at what something is great for, and never a clipped slogan.
- Use: apply
- Category: Type
- Evidence: read
- Creator: lemonface0309
- Entries: e3213, e3198
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/text.md

## Choose color

### m056 Shared dashboard look

Across the watched slides, the frame is a near-black grid of instrument panels.

The main accents are cyan and orange-red, with white and grey for type and inactive lines. Type is small, uppercase, and monospaced. Large changing numbers carry the hierarchy, and tiny labels fill the gaps. The same palette and type treatment repeat from slide to slide.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: praystation
- Entries: e2583
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/Dg9j-pUFs1w/

### m057 OKLCH shade formula, watched

Not to mix similar but different hues of the same color.

Source sentence: Charles Liu says not to mix similar but different hues of the same color.

The Gmail demo marks a light blue Compose button beside a pale purple Inbox as wrong, and a Compose button with a lighter shade of the same hue as right. The shade panel is labeled OKLCH. Hue stays at 235 degrees. Lightness steps down by 0.103, from 0.930 to 0.827, 0.724, 0.621, and 0.518. Chroma rises by 0.02 with each darker shade. This upgrades e044.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2627, e044
- Supersedes: e044
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7719582645637745940

### m058 Tinted grey, watched

Pure grey can look dull, so tint it slightly blue.

Source sentence: The video says pure grey can look dull, so tint it slightly blue.

The demo changes --gray-100 from #f4f4f4 to #e8eef9. This upgrades e046. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2672, e046
- Supersedes: e046
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m059 Tinted text on color, watched

On colored backgrounds, tint the text instead of using black.

Source sentence: The video says on colored backgrounds, tint the text instead of using black.

The warning text changes from #000000 to #92400e. This upgrades e047. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2677, e047
- Supersedes: e047
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m060 One hue per color, watched

Keep the same hue across every shade of a color, and adds that this is not a hard rule.

Source sentence: The video says keep the same hue across every shade of a color, and adds that this is not a hard rule.

The demo changes two blues from hues 196 and 252 to hue 222. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2680
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m061 Dark mode brand color, watched

In dark mode, tone down brand colors. The demo changes --brand from #0080ff to #8ab4f8.

Source sentence: The video says in dark mode, tone down brand colors.

The demo changes --brand from #0080ff to #8ab4f8. This upgrades e048. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2684, e048
- Supersedes: e048
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m062 OKLCH palettes, watched

HSL is not optimal because the eye does not read HSL lightness as equal brightness. Use OKLCH.

Source sentence: The video says HSL is not optimal because the eye does not read HSL lightness as equal brightness.

Use OKLCH. The before chart is all 50 percent in HSL. The after chart is all 70 percent in OKLCH, using oklch(70% var(--c) var(--h)). This upgrades e045.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2692, e045
- Supersedes: e045
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m063 OKLCH gradients, watched

If a gradient goes grey in the middle, add in oklch.

Source sentence: The video says if a gradient goes grey in the middle, add in oklch.

The after CSS is linear-gradient(90deg in oklch, #2563eb, #f59e0b). This upgrades the gradient part of e045.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2693, e045
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m064 Sixty thirty ten, watched

The color video shows four rules. Squint: if more than one thing stands out, too much color is competing.

Source sentence: The color video shows four rules.

Squint: if more than one thing stands out, too much color is competing. Your 10 is the brand color, used on what you want tapped. Your 30 is a shade of your 60, used for cards and depth. Your 60 is the background. App samples show measured shares, including Spotify at 80, 19, and 1 percent, and a dark running app at 59 percent #101114, 34 percent #1E2026, and 7 percent #FF6A2B. A bad 30 uses a purple #5847FF that is not a shade of the dark background. The video credits a 60-30-10 post by Ozan Öztaskiran. It ends by asking viewers to comment COLOR. The four rules are on screen. This upgrades e049.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2700, e049
- Supersedes: e049
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428163355577621

### m065 OKLCH, watched

The reel defines OKLCH as colour where equal lightness looks equal.

The demo switches HSL swatches to OKLCH so the grey versions match.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2820
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m066 Grey text on colored backgrounds

Grey text works on white because it lowers contrast, and it looks wrong on a colored background.

Source sentence: The same article says grey text works on white because it lowers contrast, and it looks wrong on a colored background.

On a colored background, use white text at lower opacity, or pick a color with the same hue as the background and adjust saturation and lightness.

- Use: apply
- Category: Color
- Evidence: read
- Creator: refactoring-ui
- Entries: e2598
- Limit: Read from the public page. The video was not watched.
- Source: https://medium.com/refactoring-ui/7-practical-tips-for-cheating-at-design-40c736799886

### m067 Build a shade scale

Five hex codes are not enough. It asks for 8 to 10 greys, starting from a dark grey rather than true black, plus 5 to 10 shades for each primary and accent color.

Source sentence: Refactoring UI's palette preview says five hex codes are not enough.

It asks for 8 to 10 greys, starting from a dark grey rather than true black, plus 5 to 10 shades for each primary and accent color. Define the shades up front instead of lightening or darkening on the fly. Pick a base that could work as a button, pick the darkest and lightest shades from their uses, then fill the gaps. Nine shades are suggested, numbered 100 to 900. The page says to trust the eye and to avoid adding new shades casually.

- Use: apply
- Category: Color
- Evidence: read
- Creator: refactoring-ui
- Entries: e2602
- Limit: Read from the public page. The video was not watched.
- Source: https://refactoringui.com/previews/building-your-color-palette

### m068 WCAG text contrast

Text and images of text need a contrast ratio of at least 4.5:1.

Source sentence: WCAG 2.2 success criterion 1.4.3 says text and images of text need a contrast ratio of at least 4.5:1.

Large text needs at least 3:1. The understanding document defines large text as at least 18 point, or 14 point if bold. The ratios are thresholds and should not be rounded, so 4.499:1 does not pass 4.5:1. Inactive controls, pure decoration, and logos have no contrast requirement under this criterion. Level AAA, in 1.4.6, raises the ratios to 7:1 and 4.5:1.

- Check: WCAG 2.2 success criterion 1.4.3 says text and images of text need a contrast ratio of at least 4.5:1.
- Use: apply
- Category: Color
- Evidence: read
- Creator: w3c
- Entries: e2647
- Limit: Read from the public page. The video was not watched.
- Source: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html

### m462 Accent pairings, watched

Charles Liu shows three sleepy palettes and one accent.

Peach plaster #DCC9B9 and terracotta #713F2E get ultramarine #2B38D3. Blue snow #344B7C and frost white #D9E3F1 get amber light #FAB34B. Blood orange #D83A12 and cream #F1EEDB get aqua #29E7CD. The earlier accent-rules note e050 listed a longer set of rules, including using the accent once and taking it from the product. Those rules were not spoken in this video. e050 stays unchecked.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2950, e050
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714388271790394625

### m463 Lower chroma, watched

If two colours are fighting for attention, lower the chroma on one so the other can stand out.

Source sentence: Charles Liu says if two colours are fighting for attention, lower the chroma on one so the other can stand out.

Examples: purple #9D00D7 becomes night blue #151B2C beside cyan #04F4F3. Blue #123595 becomes navy #262A42 so a sun at #FB9139 pops. Orange #FF5900 becomes peach #FFCCAD so the ice cream is seen first. This upgrades e051.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2951, e051
- Supersedes: e051
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709208047117241607

### m464 Color terms, watched

Charles Liu lists 20 color terms. Simultaneous contrast: judge colors on their real background.

Source sentence: Charles Liu lists 20 color terms.

Simultaneous contrast: judge colors on their real background. Tint: a color plus white. Chromostereopsis: red on blue vibrates, and the note says never set red text on blue. Increase contrast mode. Analogous colors: hues about 30 degrees apart. Shade: a color plus black. Gamut: the range of colors, shown as what eyes see, Display P3, and sRGB. Tone: a color plus gray. Abney effect: white shifts the hue. Chroma: how colorful it is. Hue: which color it is. Irradiation illusion: bright looks bigger, with a dark-mode note to use font-weight 500 rather than 600. Stevens power law: brightness is not linear. Hunt effect: more light, more color, and dark mode can use lower chroma. Additive color: mixing colored light. Sequential scale: one hue, low to high. Helmholtz-Kohlrausch: vivid looks brighter. Opacity: how see-through it is. Diverging scale: two hues and a gray middle. Relative luminance: how much light, from 0 to 1. The earlier note named irradiation illusion, Abney, Hunt, Bezold-Brucke, and Stevens, and it credited Nate Baldwin and Josh Puckett. Bezold-Brucke and those credits were not shown. This upgrades e052.

- Check: Chromostereopsis: red on blue vibrates, and the note says never set red text on blue.
- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2952, e052
- Supersedes: e052
- Disagrees with: m611, m615, m631
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710286369423232308

### m496 Accent rules, watched

Charles Liu's accent videos each state one rule.

Decide what people should look at first, then pick the accent. Use the accent once and make it big. Make the accent the brightest color on the page. On a dark page go bright, and on a bright page go deep. Warm page, cool accent. Cool page, warm accent. Put all of the color on one thing and keep everything else neutral. Take the accent from the product itself: the paint, the fabric, or the light. To make something stand out, go straight across the color wheel. The headline makes a promise, and the accent keeps it. Do not just add the color you like. Add the one the page is missing. Pick two colors that get along and then one that does not. The accent emphasizes what the other two cannot. Two colors get it right, and the third gets it noticed. The earlier accent-rules note e050 also said that if two colors fight, lower the chroma of one. That chroma rule was checked in a separate video, not in this accent series. This upgrades e050.

- Check: Do not just add the color you like.
- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2984, e050
- Supersedes: e050
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713302436877782293

### m521 Textured gradients, watched

Charles Liu shows 20 textured gradients and their hex values.

Midnight Tangerine: #0A0A0A, #1A2849, #F5551A, #F58D1A, #FFFFFF. Lemon Olive: #1E2911, #D2DE34, #DEE950, #EAF188, #F1F4D3. Oxblood Rose: #0D0505, #5A1616, #C54141, #DE8181, #F1E5E5. Turquoise Navy: #001A24, #004555, #009CA6, #5CE1E6, #D9F7F8. Cocoa Amber: #221204, #5C320A, #B46414, #EBA253, #F7E7D5. Cotton Candy: #0E071D, #412A68, #8666C5, #C6AEF2, #E6DCFA. Forest Wheat: #09150B, #1B3F21, #3D8C4A, #75BA7E, #D2E7D5. Coral Terracotta: #1A0804, #661D0F, #C3482A, #F28C71, #F9D9D1. Seafoam Teal: #071717, #134645, #358B89, #7DC8C6, #D4EDEC. Black Cherry: #130004, #590014, #C6002C, #F44971, #FCD9E1. Blush Denim: #1A1F2E, #3D4A6E, #8C9CC1, #C7CFE1, #F5F1EE. Sky Fern: #0B2107, #216315, #4CE330, #96F184, #DEFBDA. Indigo Apricot: #110E26, #2E2568, #6B56C7, #B5A6E8, #EFEDFA. Mint Emerald: #032115, #0B633E, #20CD85, #79E7B8, #D8F8EB. Espresso Oat: #12100E, #36302B, #7C6F63, #BFB4A9, #EBE9E6. Mist Vermilion: #1C0A06, #541E11, #B64125, #E5826A, #F7D8D1. Cornflower Meadow: #0A1121, #1A3163, #3B6FD5, #88ABEC, #DEE8FA. Persimmon Plum: #1C0611, #551134, #B72670, #E66CA6, #F7D3E5. Sage Pine: #0B1710, #183324, #367250, #7DBB9A, #D6EAE0. Cobalt Lilac: #0F0A28, #2B1C74, #6643E1, #AF9AEE, #EBE5FA. He says Midnight Tangerine is his favorite because blue and orange contrast, and he shows Blade Runner 2049, Avatar, and Doctor Strange posters.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3009
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717355776007851285

### m524 Use the accent once and make it big, watched

Use your accent once, and make it big. Dawn blue #86B4D9 and navy #091E3B take tangerine #F88A23.

Source sentence: Use your accent once, and make it big.

Dawn blue #86B4D9 and navy #091E3B take tangerine #F88A23. Charcoal #121212 and cream #EBE8E0 take violet #9B3FDD. Sand #DDC4A9 and rust #8B4125 take Mediterranean blue #1389CB.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3012
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713631056867544328

### m525 Decide the first look, then the accent, watched

Before you pick an accent, decide what people should look at first.

Pink plaster #D4AFA4 and oxblood #6B1F20 take Majorelle blue #4C2ED1. Cloud grey #B6C2C9 and navy #162844 take alpenglow pink #FF7565. Aubergine #521E36 and cream #F1EAE1 take optic yellow #DCE117.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3013
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713302436877782293

### m526 Dark page bright accent, watched

On a dark page go bright, and on a bright page go deep.

Night black #0A0A12 and moon white #F7F7F6 take bioluminescent blue #14AEFA. Dusty rose #C49A92 and oxblood #471114 take leaf green #1B4E17. Storm grey #A2ABAC and deep navy #01112C take cherry red #A6092A.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3014
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927216576908565

### m527 Brightest color is the accent, watched

Make the accent the brightest color on the page so nothing competes with it.

Velvet black #0B0708 and champagne #F4E2CD take fuchsia #C2059F. Travertine #E2D2B2 and terracotta #8F4936 take turquoise #1B9B9A. Cutting-mat green #24331A and cream #F1EAC0 take vermilion #D8461B.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3015
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140213845331221

### m528 Color on one thing, watched

Put all of your color on one thing and keep everything else neutral.

Raw linen #E2D7CF and bottle green #152E1A take crimson #A61626. Dark brick #3F110D and bone white #E1DFD4 take Miami blue #3C9FBC. Dove grey #C9CDCC and carbon black #121210 take electric violet #6C00FF.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3016
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711779653249223957

### m529 Accent from the product, watched

Take your accent from the product itself. It could be the paint, the fabric, or the light.

Source sentence: Take your accent from the product itself.

It could be the paint, the fabric, or the light. Stone grey #B4B3AD and deep indigo #1A2B4C take vermilion #E63810. Black basalt #201A1D and bone #E9E5DE take glacier blue #1DA9CE. Lilac #D8CAE4 and deep plum #291523 take velvet green #2C832D.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3017
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030809443994881

### m530 Across the color wheel, watched

If you want something to stand out, go straight across the color wheel.

Deep sea blue #01243B and foam white #D2D6CC take sunset orange #FF5B1B. Rose marble #C9A697 and oxblood #421319 take jade green #029E65. Lemon yellow #FEDA25 and charcoal #29272E take electric lavender #6840F5.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3018
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711427956593184021

### m531 Warm page cool accent, watched

Warm page, cool accent. Cool page, warm accent.

Source sentence: Warm page, cool accent.

Cool page, warm accent. Bottle green #1D3120 and bone #E1D7CA take vermilion #D91915. Sand #D2B792 and terracotta #64250B take cobalt #1C3480. Indigo #081125 and celadon #85C299 take gold #D69E3A.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3019
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791593809104149

### m532 Two colors that agree, one that does not, watched

Pick two colors that get along and then one that does not.

Blush #E6CDD1 and deep wine #4A1F24 take Kelly green #168F19. Navy #20294C and cream #E9DFD0 take amber #CE8427. Pistachio #C2CF9F and ink #1A1A1A take raspberry pink #C61159.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3020
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708437849615453446

### m533 Add the color the page is missing, watched

Do not just add the color you like. Add the one the page is missing.

Source sentence: Do not just add the color you like.

Add the one the page is missing. Mauve taupe #5D4247 and pale lavender #CDB4DC take lavender chrome #C6A6C3. Cobalt #2244E7 and studio white #F5F5F5 take sun orange #FF7F11. Black #0F1014 and white #F5F5F5 take acid lime #B9F218.

- Check: Do not just add the color you like.
- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3021
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7707328470711422214

### m534 Headline promise, accent keeps it, watched

Your headline makes a promise. The accent keeps it.

Source sentence: Your headline makes a promise.

The accent keeps it. Orange #FF5A1C and cream #F4E9CD take lime #C9F224. Deep teal #0D4540 and bone white #F3F2F0 take fuchsia #FF2A85. Warm umber #2F180D and cream #FDF8EE take galaxy cyan #20E5F5.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3022
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706949024766561557

### m535 Accent emphasizes what two colors cannot, watched

The accent is for emphasizing what the other two cannot.

Black #000000 and cyan #12F6FC take magenta #FC005B. Dune ochre #AD7447 and deep umber #2F1810 take turquoise #14C7C7. Indigo black #040728 and bone #F7F7F6 take amber #FFB300.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3023
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706562938173295892

### m536 Third color gets noticed, watched

Two colors get it right. The third gets it noticed.

Source sentence: Two colors get it right.

The third gets it noticed. Brown #402B1E and pale gold #E7CBA0 take glowing gold #FFC342. Lime #C0E722 and black #111111 take hot pink #FF2A85. Black #000012 and ice white #F8F9FA take aurora green #00F05A.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3024
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706223795203263751

### m537 Accent examples with no spoken rule, watched

Charles Liu adds one accent to three plain palettes and states no rule in this video.

Whitewash #EBE7E2 and olive green #373B27 take bougainvillea pink #D20B8C. Deep plum #472228 and rice white #D7D6D1 take matcha green #5BCA17. Butter yellow #FDE69A and chocolate #401E06 take cobalt #1D31C6.

- Use: apply
- Category: Color
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3025
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712529107266915605

### m564 Colour analysis skill, read

The charles-color-analysis skill critiques colour with measurements.

Route the visual first: graphic, landing page, app, or palette. The same colour can be right in one route and wrong in another. Measure value, the loudest thing, a 60/30/10 split, hue gaps, chroma, temperature, neutrals, and contrast. Change one channel per fix. Never fix by adding a colour, and never fix contrast by raising chroma. In an app, take colour away before adding any. The skill says a near-black field with one acid-green or vermilion accent, and a cream field with a terracotta accent, were among the commonest AI page looks as of November 2026. That sentence is the skill's claim.

- Check: Never fix by adding a colour, and never fix contrast by raising chroma.
- Use: apply
- Category: Color
- Evidence: read
- Creator: lemonface0309
- Entries: e3052
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-color-analysis/SKILL.md

### m573 Simultaneous contrast, read

Color and Contrast defines simultaneous contrast as an illusion where nearby colours change how a hue, chroma, or lightness appears.

The page says not to rely on it to distinguish UI elements, because some people with colour vision deficiencies or low contrast sensitivity may not see it.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3061
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/simultaneous-contrast/

### m574 Lightness, read

Color and Contrast defines lightness, also called value or brightness, as a colour's proximity to white or black.

A change in lightness makes a tint or a shade. Basic colour scales use one colour at several lightnesses.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3062
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/lightness/

### m575 Opacity, read

Color and Contrast defines opacity as how much you can see through a colour.

Opaque cannot be seen through. Translucent can be seen through and still perceived. Transparent is fully seen through. The page says translucent colours adapt across surfaces, and dark mode often needs higher opacity.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3063
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/opacity/

### m576 Gamut, read

Color and Contrast defines gamut as all colours available in a colour space.

A wide-gamut space has a higher range. Display-P3 is named as a wide-gamut space gaining browser support. Out-of-gamut colours can be mapped to a supported colour.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3064
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/gamut/

### m577 Relative luminance, read

Color and Contrast defines relative luminance as the Y value in XYZ, used by WCAG for lightness contrast.

The page says this contrast measure performs poorly in dark themes, and that APCA is in development for WCAG 3.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3065
- Disagrees with: m595
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/relative-luminance/

### m580 Colour reference, read

Write new colours in OKLCH. Use one neutral temperature and about three neutrals, chroma around 0.003 to 0.02.

Source sentence: The design-principles colour page says write new colours in OKLCH.

Use one neutral temperature and about three neutrals, chroma around 0.003 to 0.02. Neutral fills on other surfaces use the text colour at 6 to 12 percent opacity. Same-rank colours share OKLCH lightness. Gradients interpolate in OKLCH, at most one per screen, and never gradient text in a heading. Ease a dark overlay with about 15 stops. Body text is at least 4.5:1 and large text at least 3:1. Fix contrast by moving lightness only. Dark mode is designed, not inverted, and accents desaturate 20 to 30 percent. Never make a disabled state with opacity 0.4.

- Check: Gradients interpolate in OKLCH, at most one per screen, and never gradient text in a heading.
- Use: apply
- Category: Color
- Evidence: read
- Creator: lemonface0309
- Entries: e3068
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-design-principles/references/color.md

### m595 Colour principles, read

Judge the greyscale version first, because the eye reads lightness before hue.

Source sentence: The colour principles page says judge the greyscale version first, because the eye reads lightness before hue.

Designed colours span at least 0.3 in OKLCH lightness, and a graphic's two regular colours are at least 0.4 apart. Each view has one loudest element. The split is 60, 30, and 10, within 50 to 70, 20 to 35, and 5 to 15. Two colours 90 degrees or more apart that touch also differ by at least 0.2 in lightness, or the weaker has at most 60 percent of the stronger's vividness. Harmony keeps the strongest hue at or under 1.5 times the next family's chroma. Pop uses one outlier at 1.8 times or more, at 80 percent or more of its ceiling. A ratio between 1.5 and 1.8 reads undecided. Neutrals lean toward the palette, come from one family, and number three at most. APCA floors are 75 for body text, 60 at least, and 60 for large text, 45 at least. WCAG 2 applies when a contract names it: 4.5:1 for body, 3:1 for large text and UI. The page says the two can disagree, and to report both. Interpolate gradients in OKLCH. Ease every scrim. Add 1 to 2 percent noise to large dark gradients so they do not band. The relative luminance note e3065 records the WCAG measure and the page's limit that it performs poorly in dark themes. This page adds APCA and says the two measures can disagree.

- Check: Designed colours span at least 0.3 in OKLCH lightness, and a graphic's two regular colours are at least 0.4 apart.
- Use: apply
- Category: Color
- Evidence: read
- Creator: lemonface0309
- Entries: e3083, e3065
- Disagrees with: m577
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-color-analysis/references/principles.md

### m611 Analogous colors, read

Color and Contrast defines analogous colors as colors in close proximity on a color wheel, with similar hue.

The page says they can make dynamic color scales, combat the Abney effect, or simulate the Bezold-Brucke shift. They can support a UI palette for harmony and unity. Choosing analogous colors farther apart on the wheel can add interest. Hue is treated differently between color spaces, which can change which colors count as analogous. The watched color-terms note e2952 said analogous colors are hues about 30 degrees apart. This page says close proximity and does not give 30 degrees. Both stay.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3099, e2952
- Disagrees with: m464
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/analogous-colors/

### m612 Additive color, read

Color and Contrast defines additive color as color created by mixing lights of various color.

The page says most digital color pickers and tools use additive spaces such as sRGB. CSS color-mix can approximate mixing for various color spaces, including those modeled on additive light. Not all browsers support color-mix.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3100
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/additive/

### m613 Sequential scale, read

Color and Contrast defines a sequential scale as a sequence of colors for numeric data from low to high.

Sequential color scales are quantitative. Interpolating in different color spaces changes the colors. Use a color appearance model when the scale should be perceptually balanced. Do not rely on color alone to make a data visualization accessible.

- Check: Do not rely on color alone to make a data visualization accessible.
- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3101
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/sequential-scale/

### m614 Diverging scale, read

Color and Contrast defines a diverging scale as a data scale like a sequential scale, with a neutral midpoint to show polarity.

Diverging color scales are quantitative. Interpolating in different color spaces changes the colors. Use a color appearance model for a perceptually balanced scale. Do not rely on color alone for accessibility. The page says diverging scales may be more prone to color conflicts for people with a color vision deficiency.

- Check: Do not rely on color alone for accessibility.
- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3102
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/diverging-scale/

### m615 Irradiation illusion, read

Color and Contrast defines the irradiation illusion as a light area perceived as larger than a dark area of the same size.

Light scattering in the eye spreads light areas across the retina, and the visual system blurs light edges more than dark edges. The effect is most noticeable for light objects on a dark background. The page says irradiation is often mistakenly called halation, which is a photography term. Light text on a dark background can appear bolder and larger, so a dark mode can use a lighter font weight to match light mode. Light icons and borders on dark backgrounds can appear thicker, and thin dark gaps between light elements can appear narrower. The watched color-terms note e2952 said to use font-weight 500 rather than 600 in dark mode. This page says a lighter font weight and does not give 500 or 600. Both stay.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3103, e2952
- Disagrees with: m464
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/irradiation-illusion/

### m616 Abney effect, read

Color and Contrast defines the Abney effect as colors appearing to change in hue as white light is added.

The page's example says adding white to blue makes the new color appear to shift toward purple. When creating color scales or tints, artificially shifting the hue helps combat the Abney effect. The page says the effect comes from additive color mixing, and that the Bezold-Brucke shift can inform tints with a natural hue appearance.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3104
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/abney-effect/

### m617 Hunt effect, read

Color and Contrast defines the Hunt effect as chroma increasing as light intensity increases.

The page says decreasing chroma in dark mode may give colors a more natural appearance. People viewing a design on a low-lit display will see lower chromatic colors.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3105
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/hunt-effect/

### m618 Bezold-Brucke shift, read

Color and Contrast defines the Bezold-Brucke shift as a color's temperature or hue changing as light intensity changes.

The page says hues look relatively warmer for lighter values and cooler for darker values of an object of uniform color. The page spells cooler as coolor. When creating a color scale or tints, cool colors should shift toward warmer hues as they get lighter if the colors should emulate physical light.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3106
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/bezold-brucke-shift/

### m619 Stevens power law, read

Color and Contrast defines Stevens' power law as the perceived rate of change in a stimulus differing from the actual rate, progressing by a multiplying factor against the actual intensity.

The page calls it a successor to the Weber-Fechner law. When creating a color scale, the law can inform how tints and shades progress so they appear perceptually balanced. Always keep colors in the scale that meet or exceed WCAG 1.4.3, regardless of how they appear on the scale.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3107
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/stevens-power-law/

### m631 Chromostereopsis, read

Color and Contrast defines chromostereopsis as an illusion of depth or vibration when certain colours sit next to one another.

The page attributes it generally to chromatic aberration. Do not juxtapose high-chroma colours, especially spectral colours. The illusion can be hard to focus on and could cause eye strain, and corrective lenses for myopia or hyperopia may exaggerate it. Text should never use a combination of colours that creates this illusion, because it affects legibility. The illusion can affect dark mode. The watched color-terms note e2952 said red on blue vibrates, and never set red text on blue. This page does not name red on blue. It says high-chroma colours, especially spectral colours. Both stay.

- Check: Do not juxtapose high-chroma colours, especially spectral colours.
- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3119, e2952
- Disagrees with: m464
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/chromostereopsis/

### m632 Increase contrast mode, read

Color and Contrast defines increase contrast mode as a device-specific colour mode, named for iOS.

It affects interface colours at the operating system level and displays colours with higher contrast for most applications. In web applications, unique styling can use the prefers-contrast media query. The page says people with low vision rely on this mode for better visibility. The watched color-terms note e2952 named increase contrast mode and did not define it.

- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3120, e2952
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/increase-contrast-mode/

### m633 Helmholtz-Kohlrausch effect, read

Color and Contrast defines the Helmholtz-Kohlrausch effect as the illusion that increased saturation or chroma is perceived as an increase in lightness. Do not match colours by their apparent lightness, because that can produce a false alignment.

Source sentence: Color and Contrast defines the Helmholtz-Kohlrausch effect as the illusion that increased saturation or chroma is perceived as an increase in lightness.

Do not match colours by their apparent lightness, because that can produce a false alignment. People with a colour vision deficiency will not experience the illusion to the same degree, if at all. Use accurate lightness measurements, and check contrast with a tool. The page says WCAG 1.4.3 provides a general threshold for text and components. The watched color-terms note e2952 said vivid looks brighter.

- Check: Do not match colours by their apparent lightness, because that can produce a false alignment.
- Use: apply
- Category: Color
- Evidence: read
- Creator: nate-baldwin
- Entries: e3121, e2952
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/helmholtz-kohlrausch-effect/

## Set motion

### m069 Many motions at once

Each watched slide keeps many small motions running together: radar sweeps, scrolling waveforms, rotating wireframes, pulsing bars, and counters that change every moment.

No single panel holds still long enough to become the only focus. The slides loop, and several are built from a short loop repeated across the minute.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: praystation
- Entries: e2584
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/Dg9j-pUFs1w/

### m070 Blur on icon swap, watched

When swapping icons, add a little blur. The after CSS sets the outgoing icon to opacity 0 and filter: blur(4px).

Source sentence: The video says when swapping icons, add a little blur.

The after CSS sets the outgoing icon to opacity 0 and filter: blur(4px). This upgrades e064.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2696, e064
- Supersedes: e064
- Disagrees with: m084
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m071 Touch hover, watched

Hover styles can stick after a tap, so put them inside a hover media query.

Source sentence: The video says hover styles can stick after a tap, so put them inside a hover media query.

The after CSS starts with @media (hover: hover). This upgrades e062. The earlier note also requires pointer: fine. That second condition was not shown in this watch.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2704, e062
- Supersedes: e062
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m072 Press scale, watched

Buttons scale to 0.97 on press. The CSS is :active { scale: 0.97 }.

Source sentence: Buttons scale to 0.97 on press.

The CSS is :active { scale: 0.97 }. This upgrades the press part of e056. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown. This upgrades e056.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2762, e056
- Supersedes: e056
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m073 Do not enter from scale 0, watched

A menu should not animate from scale 0. The after state starts at scale 0.95 with opacity 0.

Source sentence: A menu should not animate from scale 0.

The after state starts at scale 0.95 with opacity 0. This upgrades the entrance part of e056. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown. This upgrades e056.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2763, e056
- Supersedes: e056
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m074 Tooltip skip delay, watched

After the first tooltip, the next one should not wait.

The video shows the later tooltip updating at once. This upgrades e058. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2764, e058
- Supersedes: e058
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m075 Origin-aware popover, watched

A popover should grow from the control that opened it.

The demo changes transform-origin from center to top left. This upgrades e059. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2765, e059
- Supersedes: e059
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m076 Keep animations under 300ms, watched

Aim for under 300 ms. The demo changes a 400 ms expand to 100 ms.

Source sentence: The video says aim for under 300 ms.

The demo changes a 400 ms expand to 100 ms. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2766
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m077 No animation on keyboard moves, watched

Keyboard moves should not animate. The demo changes transition 0.2s to transition none.

Source sentence: Keyboard moves should not animate.

The demo changes transition 0.2s to transition none. This upgrades e060. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2767, e060
- Supersedes: e060
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m078 No hover animation on frequent UI, watched

Frequent hover changes should be instant. The demo removes the slow hover fade.

Source sentence: Frequent hover changes should be instant.

The demo removes the slow hover fade. This upgrades the frequent-UI part of e060. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2768, e060
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m079 Hover flicker, watched

On hover, move a child, not the hovered element.

The after selector is .box:hover .box-inner. This upgrades e061. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2769, e061
- Supersedes: e061
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m080 Ease-out to enter, watched

Use ease-out to enter and exit. The demo changes a 300 ms ease-in popover to ease-out.

Source sentence: The video says use ease-out to enter and exit.

The demo changes a 300 ms ease-in popover to ease-out. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2771
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m081 Ease-in-out for moving UI, watched

A tab indicator that moves should use ease-in-out rather than linear.

The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2772
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m082 Hover only on hover devices, watched

Hover styles should sit inside @media (hover: hover), so a tap does not leave the hover state stuck.

The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2773
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m083 Custom easing, watched

A custom ease feels more energetic. The demo switches from ease-in-out to var(--ease-in-out-cubic).

Source sentence: The video says a custom ease feels more energetic.

The demo switches from ease-in-out to var(--ease-in-out-cubic). This upgrades e063. The curve values from the earlier note were not shown in this watch. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2774, e063
- Supersedes: e063
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m084 Blur between icons, watched

When swapping icons, add a little blur. The after CSS is filter: blur(2px).

Source sentence: When swapping icons, add a little blur.

The after CSS is filter: blur(2px). A separate watched UI video showed blur(4px). This upgrades e064, and the two watched values disagree. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2775, e064
- Supersedes: e064
- Disagrees with: m070
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m085 Stagger, watched

Chained items can enter with a stagger. The demo uses delay: stagger(0.07).

Source sentence: Chained items can enter with a stagger.

The demo uses delay: stagger(0.07). The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2776
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m086 Swap in place, watched

Swap an icon in place so it does not jump. The demo changes mode from sync to popLayout.

Source sentence: Swap an icon in place so it does not jump.

The demo changes mode from sync to popLayout. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2777
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m087 Move along arcs, watched

Things that travel should move on an arc. The demo compares a straight diagonal with a curved path.

Source sentence: Things that travel should move on an arc.

The demo compares a straight diagonal with a curved path. This upgrades the path part of e066. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown. This upgrades e066.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2778, e066
- Supersedes: e066
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m088 Scale and shadow mid-air, watched

At the peak of a move, scale up and grow the shadow.

The demo uses scale values 1, 1.3, and 1. This upgrades the scale part of e066. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown. This upgrades e066.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2779, e066
- Supersedes: e066
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m089 Odometer numbers, watched

Roll a number instead of swapping it. The demo rolls 1x to 4x.

Source sentence: Roll a number instead of swapping it.

The demo rolls 1x to 4x. This upgrades e067. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2780, e067
- Supersedes: e067
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m090 will-change, watched

A shaky animation can come from the browser swapping CPU and GPU work.

The after CSS is will-change: transform. This upgrades e068. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2781, e068
- Supersedes: e068
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m091 Dialog scale from 0.97, watched

Do not scale a dialog from 0. Scale from 0.97.

Source sentence: Do not scale a dialog from 0.

Scale from 0.97. The after animation is enter 250ms cubic-bezier(0.32, 0.72, 0, 1), starting from opacity 0 and scale 0.97.

- Check: Do not scale a dialog from 0.
- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2783
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m092 Press feedback timing, watched

Scale a pressed button to 0.97. The CSS is transition: scale 150ms ease-out and button:active { scale: 0.97 }.

Source sentence: Scale a pressed button to 0.97.

The CSS is transition: scale 150ms ease-out and button:active { scale: 0.97 }.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2784
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m093 Wrong password shake, watched

When a password is wrong, shake the field as well as turning it red.

The offsets are 0, -10, 10, -6, 6, -3, 3, 0 over 0.36 seconds. This upgrades e070.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2785, e070
- Supersedes: e070
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m094 Directional steppers, watched

Do not fade between steps. Slide in the direction of travel.

Source sentence: Do not fade between steps.

Slide in the direction of travel. The after transition is translate 350ms cubic-bezier(0.77, 0, 0.175, 1). This upgrades e071.

- Check: Do not fade between steps.
- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2786, e071
- Supersedes: e071
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m095 Accordion height, watched

height: auto cannot animate unless interpolate-size allows keywords.

The after CSS is :root { interpolate-size: allow-keywords } and a 250 ms height transition. This upgrades e072.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2787, e072
- Supersedes: e072
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m096 Animate transform, watched

Animate transform, not left. The toast demo changes transition: left to transition: transform, over 300 ms.

Source sentence: Animate transform, not left.

The toast demo changes transition: left to transition: transform, over 300 ms. This upgrades e069.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2788, e069
- Supersedes: e069
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m097 Theme switch, watched

Turn transitions off while the theme changes. The after CSS is .theme-switching * { transition: none !important }.

Source sentence: Turn transitions off while the theme changes.

The after CSS is .theme-switching * { transition: none !important }. This upgrades e073.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2789, e073
- Supersedes: e073
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m098 Tooltip provider delay, watched

Delay only the first tooltip. The after provider uses delayDuration 600 and skipDelayDuration 300.

Source sentence: Delay only the first tooltip.

The after provider uses delayDuration 600 and skipDelayDuration 300. This upgrades e058.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2790, e058
- Supersedes: e058
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m099 Spring after a flick, watched

On release, use a spring that keeps the release velocity.

The after call is type spring, duration 0.5, bounce 0, velocity from the drag. This upgrades e074.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2791, e074
- Supersedes: e074
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m100 Carousel resistance, watched

Past the end of a carousel, add resistance and spring back.

The after formula is over = max(0, pull - 12) and offset = 64 * (over / (over + 150)). This upgrades e075.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2792, e075
- Supersedes: e075
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709207277240159494

### m101 Spatial continuity, watched

Dark mode spreads from the toggle, and the city lights appear in a stagger.

Dragging the toggle scrubs the transition. This upgrades e079.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2802, e079
- Supersedes: e079
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706565502264413461

### m102 Direct manipulation, watched

The portfolio-effects video ends by saying all ten examples use direct manipulation: the page moves when you move.

This upgrades e080.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2843, e080
- Supersedes: e080
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m103 Ease out to enter or leave, watched

Anything entering or leaving should use ease-out.

Source sentence: The animation quiz says anything entering or leaving should use ease-out.

The winning button change uses ease-out. The losing one uses ease-in. This upgrades e053.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2904, e053
- Supersedes: e053
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714388318728867080

### m104 Do not animate both panel and links, watched

If a panel already slides in, do not also animate the links inside it.

Source sentence: The quiz says if a panel already slides in, do not also animate the links inside it.

This upgrades e054.

- Check: The quiz says if a panel already slides in, do not also animate the links inside it.
- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2905, e054
- Supersedes: e054
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714388318728867080

### m105 Hover scale, watched

A hover that grows 5 percent over 300 ms is usually too much.

Source sentence: The quiz says a hover that grows 5 percent over 300 ms is usually too much.

The winning card uses scale 1.02 over 150 ms. The losing card uses scale 1.05 over 300 ms. This upgrades e055.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2906, e055
- Supersedes: e055
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714388318728867080

### m106 Six Claude animation commands

Jake shows six slash commands in the Claude desktop app.

/ZachDFilms makes a 3D explainer. /minimalgraphics uses shapes and moving dots. /stickfigure makes a cartoon explainer. /breakdown pulls a product apart and labels the pieces. /maproute draws a 3D route, shown as New York to Boston, about 215 miles and 3 hours 45 minutes by car. /graph builds a chart from numbers, shown as grocery spending falling from 420 to 310. A summary PDF repeats the same six commands. The full list is also offered by commenting EXPLAINER.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: studyingwithjake
- Entries: e335
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dg0TFPVSLxh/

### m107 Animation duration

Most interface animations should last about 100 to 500 milliseconds.

Source sentence: Nielsen Norman Group says most interface animations should last about 100 to 500 milliseconds.

Simple feedback such as a checkbox or toggle should be about 100 milliseconds. A modal entering the screen can take 200 to 300 milliseconds. At 500 milliseconds the motion starts to feel slow. Entering motion can be a little longer than exiting motion, such as 300 milliseconds in and 200 to 250 milliseconds out. The article says animations are more often too long than too short, and that frequent animations should be shorter and quieter.

- Use: apply
- Category: Motion
- Evidence: read
- Creator: nngroup
- Entries: e2517
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/animation-duration/

### m108 Easing and reduced motion

Linear motion looks unnatural. Ease-out is the usual choice for something entering, because it starts quickly and slows as it stops.

Source sentence: The same NN/g article says linear motion looks unnatural.

Ease-out is the usual choice for something entering, because it starts quickly and slows as it stops. Ease-in can suit something leaving. The article warns that flashing, parallax, and scroll-jacking can cause seizures, dizziness, or migraines, and says to respect a reduced-motion setting. It also says to specify duration in milliseconds, plus the trigger, the properties that change, and the easing curve, rather than handing developers a video to trace.

- Use: apply
- Category: Motion
- Evidence: read
- Creator: nngroup
- Entries: e2518
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/animation-duration/

### m109 Material motion pairs

Material Design 3 suggests these easing and duration pairs.

Emphasized easing at 500 ms for a transition that begins and ends on screen. Emphasized decelerate at 400 ms for something entering. Emphasized accelerate at 200 ms for something leaving for good. Standard easing at 300 ms, standard decelerate at 250 ms, and standard accelerate at 200 ms for smaller utility moves. Exit moves are shorter than enter moves. The page says this easing system is no longer maintained, and that M3 Expressive uses springs instead.

- Use: apply
- Category: Motion
- Evidence: read
- Creator: material-design
- Entries: e2649
- Limit: Read from the public page. The video was not watched.
- Source: https://m3.material.io/styles/motion/easing-and-duration/applying-easing-duration

### m110 Material duration tokens

The Material token page lists short durations from 50 to 200 ms, medium from 250 to 400 ms, long from 450 to 600 ms, and extra-long from 700 to 1000 ms.

A selection control example uses 200 ms. A card expanding to full screen uses 500 ms. An ambient carousel uses 1000 ms. Standard easing in CSS is cubic-bezier(0.2, 0, 0, 1). Emphasized decelerate is cubic-bezier(0.05, 0.7, 0.1, 1). Emphasized accelerate is cubic-bezier(0.3, 0, 0.8, 0.15). Full emphasized easing has no CSS equivalent, and the page says to use standard easing as the web fallback.

- Use: apply
- Category: Motion
- Evidence: read
- Creator: material-design
- Entries: e2650
- Limit: Read from the public page. The video was not watched.
- Source: https://m3.material.io/styles/motion/easing-and-duration/tokens-specs

### m111 UI animation speed

Keep UI animations under 300ms. A 180ms select feels faster than a 400ms one.

Source sentence: Keep UI animations under 300ms.

A 180ms select feels faster than a 400ms one. Dropdowns in another video: 150 to 250ms. Exits about 20% shorter than entrances. This frame recheck of this video shows the end list with Dropdowns at 150-250ms and Make exits 20% shorter. The dropdown demo shows Before 600ms and After 200ms. The exit demo shows 250ms in / 250ms out against 250ms in / 200ms out. The move demo shows linear 300ms against ease-in-out 300ms. That 300ms is the shown move timing. The frames do not show the rule to keep animations under 300ms, and they do not show 180ms or 400ms. The earlier note says the dropdown range came from another video. This video shows that range. Both stay. The earlier under-300ms, 180ms, and 400ms figures stay.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e057, e2945
- Disagrees with: m563, m587, m602
- Limit: Checked against the video. This frame recheck shows dropdowns at 150-250ms, exits 20% shorter, and a 300ms move. It does not show under 300ms, 180ms, or 400ms. Those earlier figures stay.
- Source: https://www.tiktok.com/@charles.unemployed/video/7704685504305876242

### m112 Stagger

Stagger groups instead of animating them as one.

One example uses Motion stagger(0.07). Another uses 30ms between list rows. This frame recheck shows the stagger demo at Before 200ms between rows and After 30ms, and the end list says Stagger list rows by 30ms. The frames do not show Motion stagger(0.07). The earlier figure stays.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e065, e2945
- Disagrees with: m563, m587, m594, m599
- Limit: Checked against the video. This frame recheck shows 30ms between rows. It does not show Motion stagger(0.07). The earlier figure stays.
- Source: https://www.tiktok.com/@charles.unemployed/video/7704685504305876242

### m457 UI animation timings, watched

Charles Liu shows 20 UI animation rules with before and after timings.

Ease-out for entrances, shown as ease-out at 250 ms against ease-in at 250 ms. Dropdowns at 150 to 250 ms, shown as 200 ms against 600 ms. Stagger list rows by 30 ms, against 200 ms. Scale to 0.97 on press over 150 ms. Stretch a moving knob 12 percent. A badge trails by 50 ms. Move on a 32 px arc. Pulse once to confirm success. Ease-in-out for moves, shown at 300 ms. Start popovers at scale 0.95. Enter from the trigger, shown as transform-origin top right. Exit toward the trigger. No bounce on everyday UI. Do not tween while held. Make exits 20 percent shorter, shown as 250 ms in and 200 ms out. Overlap old and new states. Use masks for reveals. Crossfade icons with scale, opacity, and blur. Rubber-band past the bounds. Reuse the same layout id so one object expands. The earlier speed note e057 also said keep animations under 300 ms and that 180 ms feels faster than 400 ms. Those two figures were not shown in this watch. The earlier stagger note e065 also named Motion stagger(0.07). That value was not shown. A later frame recheck shows the same dropdown, stagger, exit, and 300ms move figures. It does not show under 300ms, 180ms against 400ms, or Motion stagger(0.07). Those earlier figures stay.

- Check: Do not tween while held.
- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2945, e057, e065
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7704685504305876242

### m458 Overlapping action, watched

Charles Liu replaces a generic thank-you receipt with a written letter, then puts the letter in an envelope.

He says to use overlapping action, where each move starts before the last one ends. On-screen tags also name specificity, anticipation, follow-through, stick-slip on a tear-off coupon, color temperature, line drawing, 3D tilt, and compound motion. This upgrades e078.

- Use: apply
- Category: Motion
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2946, e078
- Supersedes: e078
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706223830523546900

### m563 UX animation skill, read

The charles-ux-animation skill decides how an interface moves. Do not animate keyboard actions or controls used many times a day.

Source sentence: The charles-ux-animation skill decides how an interface moves.

Do not animate keyboard actions or controls used many times a day. Menus, modals, and similar openings animate. Keep openings and closings under 300ms. The skill says the same select feels instant at 180ms and sluggish at 400ms. Dropdowns, popovers, and selects take 150 to 250ms. Exits are 20 to 30 percent shorter than their entrance. Stagger list rows 40 to 70ms apart, use the longer gap when there are only 3 or 4, and offset only the first 6. Press scales a button to 0.97 over 150ms. The earlier animation-speed note e057 said exits about 20 percent shorter. The earlier stagger note e065 said 30ms between rows and Motion stagger(0.07). Those figures disagree with this skill page.

- Check: Do not animate keyboard actions or controls used many times a day.
- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3051, e057, e065
- Disagrees with: m111, m112
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-ux-animation/SKILL.md

### m583 Animation techniques, read

The animation techniques page gives ease-out curves for entering and leaving, and ease-in-out curves for moving on screen.

A transition can turn around mid-flight. Keyframes restart. A popover grows from its trigger. Something that pops out of a dot starts at scale 0.95, never scale 0. Delay only the first tooltip. Hover only inside a hover media query. If it feels slow, cut the duration before touching the curve. A sequence of three or more stages gets a storyboard.

- Check: Something that pops out of a dot starts at scale 0.95, never scale 0.
- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3071
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-ux-animation/references/techniques.md

### m587 Motion reference, read

Answer a changing value with one clamped mapping instead of hand-tuned special cases.

Source sentence: The design-principles motion page says answer a changing value with one clamped mapping instead of hand-tuned special cases.

Clamp the fraction, never the output. Write per-frame values straight onto the element, never through framework state. Hover, press, and colour run 100 to 150ms on ease. Menus, popovers, and tooltips run 150 to 250ms on cubic-bezier 0.32, 0.72, 0, 1. Modals, drawers, sheets, and toasts run 200 to 300ms on that ease-out. Moving or resizing in place runs 200 to 300ms on cubic-bezier 0.77, 0, 0.175, 1. Something flying to a new place runs 300 to 400ms on an arc. Exits run 20 to 30 percent shorter than entrances. Copies of one element chain 40 to 70ms apart. Never ease-in in product UI. Animate transform and opacity. Respect prefers-reduced-motion with fades instead of movement. A phase offset of 0.05 to 0.1 of a cycle reads like breathing. The earlier stagger note e065 said 30ms between list rows and stagger 0.07. The earlier exit note e057 said exits about 20 percent shorter. Those figures disagree with this page.

- Check: Clamp the fraction, never the output.
- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3075, e065, e057
- Disagrees with: m111, m112
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-design-principles/references/motion.md

### m594 Animation recipes, read

The UX animation recipes page gives component timings that follow the skill page.

A modal runs 220ms in and 160ms out, scale 0.97 to 1. A drawer runs 280ms in and 200ms out. A popover runs 160ms in and 120ms out, from scale 0.95 and a 4px drift. A tooltip runs 125ms in and 90ms out. A toast runs 240ms in and 170ms out, rising 16px, and a toast with Undo or Retry stays at least 5 seconds. A section's heading, copy, and actions start 90ms apart. Copies of one element start 40 to 70ms apart, the first 6 only. An exit is a fade with about 8px of nudge in about 150ms. An expander runs 250ms open and 190ms closed. An icon swap scales from 0.3 to 1. Press scales to 0.97 over 150ms, and dense toolbars skip the scale. A progress bar grows from its last value with scaleX, never width, over 300ms. Switch transitions off for the frame a theme changes. The polish storyboard page says section pieces start 80 to 100ms apart. This page says 90ms. Those figures sit inside each other. The earlier stagger note e065 said 30ms between list rows. That figure disagrees with 40 to 70ms.

- Check: A toast runs 240ms in and 170ms out, rising 16px, and a toast with Undo or Retry stays at least 5 seconds.
- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3082, e065
- Disagrees with: m112
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-ux-animation/references/recipes.md

### m599 Polish storyboard, read

Write motion with three or more stages before the animation code, top to bottom in time order.

Source sentence: The polish storyboard page says write motion with three or more stages before the animation code, top to bottom in time order.

Timings are milliseconds after the trigger, never after the stage before. Distinct pieces of one section start 80 to 100ms apart. Copies of one element start 40 to 70ms apart, the longer gap when there are only 3 or 4, with only the first 6 offset. Start times go in one object, AT. Springs are written as duration and bounce, starting at 0.5s with no bounce. One step number drives every element, compared with greater-than-or-equal, and timers are cleared on unmount. Tune every value on a live control, then write the chosen values back and delete the panel. Clamp the fraction, not the output. Give each item in a row the same wave with its own offset, index times 0.08 of a cycle, instead of a delay. The recipes page says section pieces start 90ms apart. This page says 80 to 100ms. 90 sits inside that range. The earlier stagger note e065 said 30ms between list rows. That figure disagrees with 40 to 70ms.

- Check: Timings are milliseconds after the trigger, never after the stage before.
- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3087, e065
- Disagrees with: m112
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-polish/references/storyboard.md

### m602 Craft motion, read

Name a purpose before animating: feedback, origin, state, continuity, explanation, or delight.

Source sentence: The unreasonable craft motion page says name a purpose before animating: feedback, origin, state, continuity, explanation, or delight.

An action used 100 or more times a day, or from a keyboard shortcut, does not animate. Occasional motion stays under 300ms. A rare signature moment may run up to about 2.5 seconds. Animate transform and opacity, and clip-path. Enter from scale 0.95 and opacity 0, never scale 0. Entering or leaving uses cubic-bezier 0.32, 0.72, 0, 1. Moving in place uses cubic-bezier 0.77, 0, 0.175, 1. Hover or colour uses ease, about 150ms. Press, hover, and colour run 100 to 150ms. Tooltips run 125ms. Dropdowns run 150 to 250ms. Modals run 200 to 300ms. A page transition runs 300 to 400ms. Exits are 20 to 30 percent shorter. Ease-in alone is never used in product UI. Default springs have no bounce. Add bounce only when the person put speed into the gesture. Under reduced motion, fades and colour changes stay, and slides, springs, parallax, and overshoot go. The earlier exit note e057 said exits about 20 percent shorter. This page says 20 to 30 percent. Those figures disagree.

- Check: Enter from scale 0.95 and opacity 0, never scale 0.
- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3090, e057
- Disagrees with: m111
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unreasonable-craft/references/motion.md

### m708 Cinematic launch film, read

The default launch film rebuilds the product's real interface and films it with a camera that moves in three dimensions. Write three concrete words for the character, never sleek or modern, then the world, the concept and the signature.

Source sentence: The cinematic film page says the default launch film rebuilds the product's real interface and films it with a camera that moves in three dimensions.

Write three concrete words for the character, never sleek or modern, then the world, the concept and the signature. The signature is one small thing of the product's own, lit on the first downbeat and carried to the end card. Words fill 10 to 35 percent of the running time, and each line holds for 0.3 seconds plus 0.2 seconds a word, never under 0.8 seconds. Never film the interface flat-on. Every cut changes the angle by at least 20 degrees or the scale by at least 2 times. The hardest hit gets the biggest physical event. A film where every shot drifts at the same slow speed is the AI tell. Any paused frame could be a poster.

- Check: Write three concrete words for the character, never sleek or modern, then the world, the concept and the signature.
- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3196
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/references/cinematic.md

### m720 Launch motion, read

Every move comes from one small set of curves, so the film moves like one thing.

Source sentence: The launch motion page says every move comes from one small set of curves, so the film moves like one thing.

Choreography starts early and lands on the beat. An answer to a click starts on the click and lands on the next eighth. Words arrive one by one where they will rest, and a claim lands on its beat with the first word already legible on the cut frame. Never fade a claim slowly. The cursor is the protagonist: it arrives a beat early, hovers, and clicks on the beat, and the interface answers on that frame. The default transition is a hard cut on the beat. Never bounce or rotate text, never scale text up from zero, and never leave the camera still moving on a hit's frame.

- Check: Never fade a claim slowly.
- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3208
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/references/motion.md

### m735 3D pacing, read

Plan one event per 0.7 to 1.2 seconds of voice, tied to a word, and never let 2.0 seconds pass without one.

Source sentence: The 3D pacing page says plan one event per 0.7 to 1.2 seconds of voice, tied to a word, and never let 2.0 seconds pass without one.

Two events are never closer than 0.2 to 0.25 seconds, and a cut never lands with a hero number. The same page's checklist says no two events are closer than 0.25 seconds. Both stay. A scale number is the exception: it lands during the pull-back that reveals it. About two of every three events happen in the world, and about one in three is type. Every 3 to 5 seconds comes a bigger beat. Captions run on their own clock, a new chunk every 0.8 to 1.4 seconds, and they are not counted as events. A camera setup lasts 1.5 to 4 seconds. A continuous move may run 10 to 30 seconds only while something new lands at least every 2 seconds inside it. The camera never locks off, except while a number or equation is being read, and then it still drifts. Keep at least the kit's drift, 0.4 to 0.6, on every shot. One move per setup, and every move eases in and out. A slow push-in runs 2 to 6 percent a second for 2 to 5 seconds. A pull-back reveal runs 5 to 20 percent a second for 1 to 3 seconds. Pick the transition from the story: zoom for a change of scale, light for energy, a dip for time, a match cut for an analogy, and a follow for travel. The visible part of a transition lasts 0.1 to 0.6 seconds. A whip is never used between two framings that differ by less than 1.5 times in size or 35 degrees. Section 6 says the running example comes back at least every 30 to 40 seconds and is on screen in the final 5 seconds. The same page's checklist says it appears in the hook, at least every 40 seconds, and in the last 5 seconds. The 3D skill note e3201 says it returns at least every 40 seconds and is on screen in the last 5 seconds. All three stay. A hero number lands within 0.2 seconds of its word. Frame 0 is a finished beauty shot, and the camera dives between 1.0 and 2.0 seconds. The measured tables are the page's measurements of the reference reels.

- Check: The 3D pacing page says plan one event per 0.7 to 1.2 seconds of voice, tied to a word, and never let 2.0 seconds pass without one.
- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3223, e3201
- Disagrees with: m713, m752
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/references/pacing.md

### m742 Arcade motion, read

A beat cuts in complete and stays locked. The camera moves only for a reason: a cut-in to a closer framing, a push onto content as it fills, a pull-back that reveals the whole app, a zoom-through, or a shake on a hit.

Source sentence: The arcade motion page says a beat cuts in complete and stays locked.

The camera moves only for a reason: a cut-in to a closer framing, a push onto content as it fills, a pull-back that reveals the whole app, a zoom-through, or a shake on a hit. A push onto content is about 1.45 times in 0.25 seconds. A pull-back is about 0.2 seconds, with the cast outside the camera so it stays full size. Every helper is safe to seek, and positions are measured once when the scene builds.

- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3230
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/references/motion.md

### m753 Hook dive example, read

Frame 0 is a finished beauty shot, an event lands on the hero by 1 second, and the camera then dives in three stages.

Source sentence: The hook-dive example says frame 0 is a finished beauty shot, an event lands on the hero by 1 second, and the camera then dives in three stages.

The example's own numbers are a hero at 42 percent of the width, a title on two lines at about 140 px, and no fade-in. The camera moves on frame 0. The title leaves as the dive starts. Each stage lasts 0.78 seconds, and the caption band stays dark in every stage. The page says the final hook score was 5.4, against a bar of 4. That score is the page's claim. A smooth clear hero reads as a glass bead, so the example uses frost. Frame 0 is judged at phone size.

- Use: apply
- Category: Motion
- Evidence: read
- Creator: lemonface0309
- Entries: e3241
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/examples/hook-dive/README.md

## Build a control

### m113 Disable submit, watched

A button you can click twice can submit a form twice, so disable it while it is sending.

Source sentence: The watched rules video says a button you can click twice can submit a form twice, so disable it while it is sending.

The after button says Sending and uses disabled={sending}. This upgrades e081.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2658, e081
- Supersedes: e081
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m114 Hit area, watched

Small icons can be hard to tap, so enlarge the hit area.

Source sentence: The same video says small icons can be hard to tap, so enlarge the hit area.

The demo grows a 24 by 24 close control to 44 by 44 with .remove::before { content: ""; position: absolute; inset: -10px; }. This upgrades e019.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2659, e019
- Supersedes: e019
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m115 Theme before paint, watched

If dark mode flashes white on refresh, set the theme before the page paints.

Source sentence: The video says if dark mode flashes white on refresh, set the theme before the page paints.

The after markup is <head><script>setTheme()</script></head>.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2660
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m116 Enter submits the form, watched

Pressing Enter should submit the form. If it does not, wrap the inputs in a form tag.

Source sentence: The video says pressing Enter should submit the form.

If it does not, wrap the inputs in a form tag. The after markup is <form onSubmit={signIn}>. This upgrades e082.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2662, e082
- Supersedes: e082
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m117 Validate on blur, watched

Do not show errors while people are still typing.

Source sentence: The video says do not show errors while people are still typing.

Validate after they leave the field. The before input uses onChange={validate}. The after input uses onBlur={validate}. This upgrades e083.

- Check: The video says do not show errors while people are still typing.
- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2664, e083
- Supersedes: e083
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m118 Failed request state, watched

When a request fails, a spinner can spin forever. Add an error state with a retry button.

Source sentence: The video says when a request fails, a spinner can spin forever.

Add an error state with a retry button. The after screen says Couldn't load and Try again. This upgrades e084.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2665, e084
- Supersedes: e084
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m119 Toast pause on hover, watched

Toasts can disappear while you are still reading them, so pause the timer while hovering.

Source sentence: The video says toasts can disappear while you are still reading them, so pause the timer while hovering.

The after markup is <Toast pauseOnHover />. This upgrades e085. The earlier note also says to pause while the tab is hidden. That second case was not shown in this watch.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2666, e085
- Supersedes: e085
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m120 Open Graph image, watched

Before you share the link, add an Open Graph image so it shows a preview.

Source sentence: The video says before you share the link, add an Open Graph image so it shows a preview.

The after markup is <meta property="og:image" content="https://northwind.coffee/og.png" />. This upgrades e086. The earlier note gives a 1200 by 630 size. That size was not shown in this watch.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2667, e086
- Supersedes: e086
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927545070505237

### m121 Separate delete from save, watched

Keep delete far away from save. The demo moves Delete to the left with margin-right: auto.

Source sentence: The video says keep delete far away from save.

The demo moves Delete to the left with margin-right: auto. This upgrades e089. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2673, e089
- Supersedes: e089
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m122 Layered shadows, watched

One big shadow can look fake, so layer a few small ones.

Source sentence: The video says one big shadow can look fake, so layer a few small ones.

The demo replaces one diffuse shadow with a tighter layered shadow. No CSS is shown. This upgrades e090. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2675, e090
- Supersedes: e090
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m123 Sentence case, watched

Write labels in sentence case, not title case. The settings labels change from Title Case to sentence case.

Source sentence: The video says write labels in sentence case, not title case.

The settings labels change from Title Case to sentence case. This upgrades the sentence-case part of e088. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2676, e088
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m124 Labels above fields, watched

Placeholders disappear when you type, so put labels above the fields.

Source sentence: The video says placeholders disappear when you type, so put labels above the fields.

This upgrades e087. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2679, e087
- Supersedes: e087
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m125 Toast padding, watched

Use more padding on the sides than on the top. The toast padding changes from 12px to 12px 24px.

Source sentence: The video says use more padding on the sides than on the top.

The toast padding changes from 12px to 12px 24px. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2681
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m126 Specific button labels, watched

Do not label a button Submit. Say what it does.

Source sentence: The video says do not label a button Submit.

Say what it does. The demo changes Submit to Pay $48.00. This upgrades e088. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Check: The video says do not label a button Submit.
- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2682, e088
- Supersedes: e088
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m127 Right-align numbers, watched

In tables, right-align numbers so the digits line up.

Source sentence: The video says in tables, right-align numbers so the digits line up.

The amount cells change from text-align: left to text-align: right. This upgrades e093. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2685, e093
- Supersedes: e093
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m128 Empty state action, watched

Add a call to action to every empty state. The demo changes No projects found into a screen with a New project button.

Source sentence: The video says add a call to action to every empty state.

The demo changes No projects found into a screen with a New project button. This upgrades e091. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2687, e091
- Supersedes: e091
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m129 Landing CTA size, watched

On landing pages, make the call to action bigger than feels normal.

Source sentence: The video says on landing pages, make the call to action bigger than feels normal.

The demo changes the button font size from 20px to 34px. This upgrades e092. The video ends by asking viewers to comment TIPS for a Claude skill. The tips themselves are shown on screen.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2688, e092
- Supersedes: e092
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m130 Icon stroke, watched

Match an icon stroke to the text weight. The demo changes stroke-width from 1 to 2.5.

Source sentence: The video says match an icon stroke to the text weight.

The demo changes stroke-width from 1 to 2.5. The labels show 1.5px before and 2.5px after, beside text marked 5.7px. This upgrades e103.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2694, e103
- Supersedes: e103
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708439548958723348

### m131 Mobile input zoom, watched

IPhones zoom when an input is under 16 px. The demo changes input font-size from 12px to 16px, and the page zoom stays at 100 percent.

Source sentence: The mobile video says iPhones zoom when an input is under 16 px.

The demo changes input font-size from 12px to 16px, and the page zoom stays at 100 percent. This upgrades e094.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2701, e094
- Supersedes: e094
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m132 Tap highlight, watched

Links and buttons flash grey on tap. The after CSS is -webkit-tap-highlight-color: transparent.

Source sentence: The video says links and buttons flash grey on tap.

The after CSS is -webkit-tap-highlight-color: transparent. This upgrades e095. The earlier note also says to give controls their own active state. That active state was not shown in this watch.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2702, e095
- Supersedes: e095
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m133 Numeric keypad, watched

Number fields should use inputmode="numeric" so the number pad opens.

Source sentence: The video says number fields should use inputmode="numeric" so the number pad opens.

This upgrades e096.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2703, e096
- Supersedes: e096
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m134 One-time code, watched

Autocomplete="one-time-code" lets a texted code autofill.

Source sentence: The video says autocomplete="one-time-code" lets a texted code autofill.

The demo fills 482913 in one tap. This upgrades e097.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2705, e097
- Supersedes: e097
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m135 Sheet overscroll, watched

If scrolling a pop-up scrolls the page behind it, set overscroll-behavior: contain.

Source sentence: The video says if scrolling a pop-up scrolls the page behind it, set overscroll-behavior: contain.

This upgrades e098.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2706, e098
- Supersedes: e098
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m136 Email keyboard, watched

Type="email" starts the keyboard in lowercase and shows @.

Source sentence: The video says type="email" starts the keyboard in lowercase and shows @.

This upgrades e099.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2707, e099
- Supersedes: e099
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m137 Touch action, watched

Touch-action: manipulation stops a quick double tap from zooming the page.

Source sentence: The video says touch-action: manipulation stops a quick double tap from zooming the page.

This upgrades e100.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2708, e100
- Supersedes: e100
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m138 Send key, watched

Enterkeyhint="send" makes the return key say send in a chat input.

Source sentence: The video says enterkeyhint="send" makes the return key say send in a chat input.

This upgrades e101.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2709, e101
- Supersedes: e101
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m139 Scroll snap, watched

Scroll-snap-type: x mandatory makes a swipe land on a card.

Source sentence: The video says scroll-snap-type: x mandatory makes a swipe land on a card.

This upgrades e102. The earlier note also sets scroll-snap-align: start on each card. That card rule was not shown in this watch.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2710, e102
- Supersedes: e102
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709562331440745749

### m140 44px tap targets, watched

Small controls need a 44 px tap area. The demo changes width 24px to min-width 44px.

Source sentence: Small controls need a 44 px tap area.

The demo changes width 24px to min-width 44px. The video asks viewers to comment ANIMATIONS for a skill. The rules themselves are shown.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2770
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m141 Citations in the coach demo, watched

The same demo cites claims. A footnote opens the source, such as the person's run history or a guide that says to raise weekly distance by about 10 percent.

Source sentence: The same demo cites claims.

A footnote opens the source, such as the person's run history or a guide that says to raise weekly distance by about 10 percent.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2794
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7705820001038601480

### m142 Layout stability, watched

The demo lays out each paragraph before the text streams, so the page does not jump.

This upgrades e107.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2795, e107
- Supersedes: e107
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7705820001038601480

### m143 Brushing and linking, watched

Hovering a phrase in the plan highlights the matching part of the chart.

This upgrades e109.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2796, e109
- Supersedes: e109
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7705820001038601480

### m144 Optimistic update, watched

The demo adds 36 runs to the calendar and switches to an Undo state before the action finishes.

This upgrades e106.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2797, e106
- Supersedes: e106
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7705820001038601480

### m145 Human in the loop, watched

The demo asks Add 36 runs to your calendar?

and offers Not now or Add, so the plan is not applied without a choice. This upgrades e108.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2798, e108
- Supersedes: e108
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7705820001038601480

### m146 Skeleton and layout shift, watched

The reel defines layout shift as content jumping as things load.

A late block pushes the page and the cursor misses Continue. The earlier skeleton-screen note for this reel, e110, was not defined on screen in this watch. A later frame recheck of the end card also does not list skeleton screen. The earlier definition stays.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2815, e110
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m147 Touch target, watched

The reel defines a touch target as the tappable area, not just the icon.

The close control on a Draft saved toast has a larger hit area than the x.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2818
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m148 Optimistic update, watched

The reel defines an optimistic update as showing the result before the server confirms.

A heart count goes from 41 to 42 while the save is still pending.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2823
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m149 Button hierarchy over button color

Most pages have one primary action, a few secondary actions, and some tertiary actions.

Source sentence: The same article says most pages have one primary action, a few secondary actions, and some tertiary actions.

Primary actions should be solid and high contrast. Secondary actions can be outlined or lower contrast. Tertiary actions can look like links. A destructive action does not need to be a large red button unless that action is the primary one, as in a confirmation dialog.

- Use: apply
- Category: Components
- Evidence: read
- Creator: refactoring-ui
- Entries: e2600
- Limit: Read from the public page. The video was not watched.
- Source: https://medium.com/refactoring-ui/7-practical-tips-for-cheating-at-design-40c736799886

### m150 Do not enlarge small icons

Icons drawn for 16 to 24 pixels look chunky when enlarged three or four times.

Source sentence: The article says icons drawn for 16 to 24 pixels look chunky when enlarged three or four times.

If a small icon is all you have, place it inside a larger shape with a background color. It names Heroicons and Iconic as sets drawn for larger sizes.

- Use: apply
- Category: Components
- Evidence: read
- Creator: refactoring-ui
- Entries: e2601
- Limit: Read from the public page. The video was not watched.
- Source: https://medium.com/refactoring-ui/7-practical-tips-for-cheating-at-design-40c736799886

### m151 Material button styles

Material Design 3 lists five button color styles: elevated, filled, tonal, outlined, and text.

Filled is the default. Labels should be concise and in sentence case. Extra small and small icon buttons need a target of at least 48 by 48 dp. Enabled buttons need 3 to 1 contrast, measured from the container for filled, elevated, and tonal buttons, and from the label for outlined and text buttons.

- Check: Extra small and small icon buttons need a target of at least 48 by 48 dp.
- Use: apply
- Category: Components
- Evidence: read
- Creator: material-design
- Entries: e2603
- Limit: Read from the public page. The video was not watched.
- Source: https://m3.material.io/components/buttons/specs

### m152 Touch target sizes disagree

A 24 dp icon can sit inside a 48 by 48 dp touch target, about 9 mm, and that targets should usually be separated by at least 8 dp.

Source sentence: Material's accessibility page says a 24 dp icon can sit inside a 48 by 48 dp touch target, about 9 mm, and that targets should usually be separated by at least 8 dp.

The same page notes that iOS recommends 44 by 44. An InsideUX Design article says WCAG 2.2 level AA asks for at least 24 by 24 CSS pixels, Apple recommends 44 by 44 points, and Android recommends 48 by 48 dp. The minimums differ by source.

- Check: Material's accessibility page says a 24 dp icon can sit inside a 48 by 48 dp touch target, about 9 mm, and that targets should usually be separated by at least 8 dp.
- Use: apply
- Category: Components
- Evidence: read
- Creator: material-design
- Entries: e2604
- Disagrees with: the other figure is on this method, and no second method holds it.
- Limit: Read from the public page. The video was not watched.
- Source: https://m3.material.io/foundations/designing/structure

### m153 WCAG non-text contrast

Visual information needed to identify a control, its state, or a meaningful graphic needs at least 3:1 contrast against adjacent colors.

Source sentence: WCAG 2.2 success criterion 1.4.11 says visual information needed to identify a control, its state, or a meaningful graphic needs at least 3:1 contrast against adjacent colors.

Inactive controls are exempt. The threshold is not rounded, so 2.999:1 does not pass. A control does not have to show a boundary around its hit area if its text or icon already identifies it. Thin lines can look fainter than the CSS color, so the page encourages contrast above the minimum for thin shapes.

- Check: WCAG 2.2 success criterion 1.4.11 says visual information needed to identify a control, its state, or a meaningful graphic needs at least 3:1 contrast against adjacent colors.
- Use: apply
- Category: Components
- Evidence: read
- Creator: w3c
- Entries: e2648
- Limit: Read from the public page. The video was not watched.
- Source: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html

### m154 Skeleton screen

A rough outline of the page that shows before the real content.

Also defined in the Instagram caption for the design-words reel. This frame recheck of the design-words end card lists Kerning, Optical centre, Tabular numbers, Layout shift, Tracking, Optimistic update, x-height, Touch target, Leading, Origin-aware animation, OKLCH, Widow, Safe area, Stagger, Line length, Affordance, Combobox, Interruptible animation, Progressive disclosure, and Shared element transition. Skeleton screen is not on that list. The earlier definition and the caption citation stay.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e110, e2815
- Limit: Checked against the video. This frame recheck of the design-words end card does not list skeleton screen. The earlier definition and the caption citation stay.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m459 Reward early, punish late, watched

Charles Liu redesigns a password screen. He cuts the red rules and the confirm field, and the on-screen tag says reward early, punish late.

Source sentence: Charles Liu redesigns a password screen.

He cuts the red rules and the confirm field, and the on-screen tag says reward early, punish late. He then shows inline validation for a common password, a suggested password, chunking with dashes, a strength meter on the outline, dots that morph into letters, sound, and a privacy blur when a character looks away. This upgrades e104.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2947, e104
- Supersedes: e104
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706949052109212949

### m460 Chunking a suggested password, watched

On the same password redesign, Charles Liu groups the suggested password with dashes, shown as 4tdp-a3cV-Uqr2.

The on-screen tag says chunking. The earlier note compared this to dashes in a phone number. That comparison was not spoken in this watch. This upgrades e105.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2948, e105
- Supersedes: e105
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706949052109212949

### m461 Component names, watched

Charles Liu names 20 components and a short use for each.

Bottom sheet: panel from the bottom. Drawer: panel from the side. Modal dialog: window over a dim page. Toast: message that goes away. Mega menu: big panel of links. Popover: small panel on click. Tooltip: label on hover. Hamburger menu: three-line menu icon. Accordion: click to show or hide. Stepper: plus and minus, or steps in a sign-up flow. Segmented control: joined option buttons. Toggle switch: flips a setting. Carousel: slides sideways. Range slider: pick a min and a max. Chips: pills that filter. Breadcrumbs: path back up the site. Skeleton screen: loading shapes should match the actual content to prevent layout shifts. Pagination: numbered pages. Badges: count on an icon. Empty state: when there is nothing. The earlier note credited Shohei Ohtaki. That credit was not shown. This upgrades e114.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2949, e114
- Supersedes: e114
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229806278429958

### m522 Invite modal redesign, watched

Charles Liu redesigns an invite dialog in four steps.

Fix the padding and spacing, and make the button bigger so it is easier to click. Darken the background and fade the gradient more gradually. Add two more mascots because an invite is social. Make them float and blink so the screen feels alive.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3010
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717355501230771477

### m543 OTP screen redesign, watched

Charles Liu redesigns an OTP screen. Clean up the purple gradients and auto-submit.

Source sentence: Charles Liu redesigns an OTP screen.

Clean up the purple gradients and auto-submit. Cut the extra words and lose the borders. Add an iridescent background and more tile contrast. Animate typing and show checking, wrong code, and verified. Autofill the code from the text message.

- Use: apply
- Category: Components
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3031
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7704297380790799634

### m581 Style reference, read

Draw borders translucent, black or white at 6 to 10 percent, never solid grey.

Source sentence: The design-principles style page says draw borders translucent, black or white at 6 to 10 percent, never solid grey.

Every image gets a 1px edge at 10 percent. Use one depth cue per surface. Nested corners are concentric: inner radius equals outer radius minus border minus padding, and never below half the outer radius. One icon library, one stroke, one corner style. Never use emoji as interface icons. The earlier nested-corners note e009 said inner radius equals outer radius minus padding, and did not subtract the border. Those formulas disagree.

- Check: The design-principles style page says draw borders translucent, black or white at 6 to 10 percent, never solid grey.
- Use: apply
- Category: Components
- Evidence: read
- Creator: lemonface0309
- Entries: e3069, e009
- Disagrees with: m010, m025
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-design-principles/references/style.md

### m586 Layers reference, read

List a component's layers from the bottom before styling it: shadow, surface, media, scrim, content, hairline. Put isolation isolate on a root that uses mix-blend-mode, so the blend stays inside the component.

Source sentence: The design-principles layers page says list a component's layers from the bottom before styling it: shadow, surface, media, scrim, content, hairline.

Put isolation isolate on a root that uses mix-blend-mode, so the blend stays inside the component. Fade overlapping siblings on the parent, or give each item an opaque backing when each one fades by its own amount. Give each shared translucent edge to exactly one cell. A cross-fade keeps 100 percent coverage: fade only the top over an opaque bottom, or put both layers alone in an isolated wrapper with plus-lighter. Glass is blur 16px and saturate 1.8 on a surface fill at 40 to 70 percent opacity, and only where something moves behind it. Text on glass is tested at 4.5:1 against the darkest or lightest thing that can scroll under it. Shadows stack black layers at 5 percent, offset equal to blur, doubling. On dark surfaces, show depth with lighter raised surfaces and a hairline. Fade a scroller with a mask, not a colour overlay. A wipe goes from inset 0 100 percent 0 0 to inset 0.

- Use: apply
- Category: Components
- Evidence: read
- Creator: lemonface0309
- Entries: e3074
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-design-principles/references/layers.md

### m589 States reference, read

Write down every state a component can be in before drawing it, plus the events and the modifiers that cut across states.

Source sentence: The design-principles states page says write down every state a component can be in before drawing it, plus the events and the modifiers that cut across states.

Separate states from modifiers. Review combinations in a playground, not only in static frames. A working control answers at once, blocks a second submit, and keeps its size. Success says what happened and what comes next. Error says what failed and how to fix it, and keeps what the person typed. Empty names what will appear and offers the one action that adds it. Buttons name their outcome, never Submit or OK. Show a spinner only after 300ms, and then for at least 500ms. Past 1 second, show a skeleton the size and shape of the result. Optimistic writes are for actions that almost always succeed and can be put back. Payments, sends, and irreversible actions wait. A delete can leave at once if Undo stays at least 5 seconds. Validate a form when someone leaves a field or submits, never on every keystroke. Disable submit only while it is working. The earlier skeleton note e110 defines a skeleton as a rough outline before the real content. This page adds the 1 second threshold.

- Check: Buttons name their outcome, never Submit or OK.
- Use: apply
- Category: Components
- Evidence: read
- Creator: lemonface0309
- Entries: e3077, e110
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-design-principles/references/states.md

### m746 Arcade Claude interface, read

The Claude apps are rebuilt at about twice desktop scale, and markup is copied from the blueprints.

Source sentence: The Claude interface page says the Claude apps are rebuilt at about twice desktop scale, and markup is copied from the blueprints.

A real logo or avatar goes in its slot from a captured file. An answer streams in word by word. A terminal's lines appear in order, and the status ticks seconds and tokens while it works. A permission dialog is answered on the word, and the result takes its place. The page is a component catalog for those rebuilt screens.

- Use: apply
- Category: Components
- Evidence: read
- Creator: lemonface0309
- Entries: e3234
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/references/ui-claude.md

### m747 Arcade web interface, read

Real products are rebuilt at about twice desktop scale for the card: a browser, a repo page, a phone, a store page, a profile, a table, and the phone's own alerts, sign-up wall and paywall.

Source sentence: The web interface page says real products are rebuilt at about twice desktop scale for the card: a browser, a repo page, a phone, a store page, a profile, a table, and the phone's own alerts, sign-up wall and paywall.

Image slots are filled with real images. Placeholders are for drafts, and the finished beat shows the real thing. A phone in a wide card is framed as a strip, and a tall card frames the whole phone and then pushes onto the alert. Small text that the viewer must read gets a push-in. An iOS alert uses the system's own wording.

- Check: Small text that the viewer must read gets a push-in.
- Use: apply
- Category: Components
- Evidence: read
- Creator: lemonface0309
- Entries: e3235
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/references/ui-web.md

### m768 Lesson demo rules, read

A cue sets state through the control, so the switch on screen matches the picture. Draw each label in the canvas, next to the part it names.

Source sentence: The demo page says a cue sets state through the control, so the switch on screen matches the picture.

Draw each label in the canvas, next to the part it names. Use a fixed palette: white paper, near-black ink and one accent, #2F55F4, whatever the page theme. No libraries and no network, so the page works from disk. Keep a redraw under about 16 ms. Draw the real thing, simplified, never a metaphor of it.

- Check: Draw the real thing, simplified, never a metaphor of it.
- Use: apply
- Category: Components
- Evidence: read
- Creator: lemonface0309
- Entries: e3256
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-learn-anything/references/widgets.md

## Name the term

### m155 Progressive disclosure, watched

Show the basics first and the rest when asked. The event form starts with date and time, and hides the rest behind More options.

Source sentence: The video says show the basics first and the rest when asked.

The event form starts with date and time, and hides the rest behind More options. This upgrades e113. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2728, e113
- Supersedes: e113
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m156 Kerning, watched

The watched reel defines kerning as spacing between a pair of letters.

The demo tightens the gap between T and o in Today. This upgrades e039.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2804, e039
- Supersedes: e039
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m157 Tracking, watched

The reel defines tracking as even spacing across every letter.

The demo opens the spacing in SETTINGS. This upgrades e040.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2805, e040
- Supersedes: e040
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m158 Leading, watched

The reel defines leading as the space between lines of text.

This upgrades e041.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2806, e041
- Supersedes: e041
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m159 x-height, watched

The reel defines x-height as how tall the lowercase letters are.

This upgrades e042.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2807, e042
- Supersedes: e042
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m160 Widow, watched

The reel defines a widow as one word alone on the last line.

This upgrades e043.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2808, e043
- Supersedes: e043
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m161 Safe area, watched

The reel defines the safe area as the screen area clear of the notch and home bar.

The demo keeps a Place order button inside that area. This upgrades e018.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2809, e018
- Supersedes: e018
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m162 Line length, watched

About 65 characters per line reads best. The demo narrows a block from 91 characters to 70, then 64.

Source sentence: The reel says about 65 characters per line reads best.

The demo narrows a block from 91 characters to 70, then 64. This upgrades e038.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2810, e038
- Supersedes: e038
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m163 Interruptible animation, watched

An interruptible animation can change course mid-animation.

Source sentence: The reel says an interruptible animation can change course mid-animation.

The demo redirects a Day to Month highlight toward Week. This upgrades e076.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2811, e076
- Supersedes: e076
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m164 Shared element transition, watched

A shared element transition is one element growing into the next view.

Source sentence: The reel says a shared element transition is one element growing into the next view.

This upgrades e077.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2812, e077
- Supersedes: e077
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m165 Combobox, watched

The reel defines a combobox as a text field that filters a list.

Typing Po leaves Porto. This upgrades e111.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2813, e111
- Supersedes: e111
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m166 Affordance, watched

The reel defines an affordance as a visual cue for how to use something.

The demo turns the word Continue into a button. This upgrades e112.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2814, e112
- Supersedes: e112
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m167 Optical centre, watched

The reel defines optical centre as centred by eye, not by math.

The play triangle shifts right inside its button.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2816
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m168 Origin-aware animation, watched

An origin-aware animation animates out of what you clicked.

Source sentence: The reel says an origin-aware animation animates out of what you clicked.

A menu grows from the plus button.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2819
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m169 Stagger, watched

The reel defines stagger as items animating one after another.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2821
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m170 Progressive disclosure, watched

The reel defines progressive disclosure as showing more only when it is needed.

More options reveals Background and Compress.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2822
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgvHJZ9Budk/

### m171 X-height

Nielsen Norman Group defines x-height as the height of a lowercase x.

It describes how large a typeface looks compared with another face at the same font size. The glossary also defines baseline, cap height, ascender, and descender.

- Use: define
- Category: Terms
- Evidence: read
- Creator: nngroup
- Entries: e2606
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/typography-terms-ux/

### m172 Aperture and legibility

An aperture is the partly enclosed space in letters such as C, S, and e.

Source sentence: The NN/g glossary says an aperture is the partly enclosed space in letters such as C, S, and e.

Typefaces with large apertures tend to be more legible than faces with tight apertures.

- Use: define
- Category: Terms
- Evidence: read
- Creator: nngroup
- Entries: e2607
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/typography-terms-ux/

### m173 Kerning and tracking

Kerning is the space between specific consecutive characters, while letter spacing, or tracking, is the space across a word, line, or paragraph.

Source sentence: NN/g says kerning is the space between specific consecutive characters, while letter spacing, or tracking, is the space across a word, line, or paragraph.

Leading is the baseline-to-baseline space between lines. The glossary's wording mixes these in one sentence, so the safer reading is the separate definitions: kerning is selective, tracking is uniform.

- Use: define
- Category: Terms
- Evidence: read
- Creator: nngroup
- Entries: e2608
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/typography-terms-ux/

### m174 Orphans

NN/g defines an orphan as a very short last line, often one word.

The glossary says to break the line earlier so the last line has more than two words when possible.

- Use: define
- Category: Terms
- Evidence: read
- Creator: nngroup
- Entries: e2609
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/typography-terms-ux/

### m542 Design terms, second list, watched

Charles Liu lists 20 design terms with a short definition.

Kerning: spacing between a pair of letters. Optical centre: centred by eye, not by math. Tabular numbers: every digit is the same width. Layout shift: content jumping as things load. Tracking: even spacing across every letter. Optimistic update: show the result before the server confirms. x-height: how tall the lowercase letters are. Touch target: the tappable area, not just the icon. Leading: the space between lines of text. Origin-aware animation: animates out of what you clicked. OKLCH: colour where equal lightness looks equal. Widow: one word alone on the last line. Safe area: screen area clear of the notch and home bar. Stagger: items animate one after another. Line length: about 65 characters per line reads best. Affordance: a visual cue for how to use something. Combobox: a text field that filters a list. Interruptible animation: can change course mid-animation. Progressive disclosure: show more only when it is needed. Shared element transition: one element grows into the next view. The caption also defines an orphan and a tinted neutral. Those two terms were not in this watch.

- Use: define
- Category: Terms
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3030
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706223781462674740

## Spot a generated look

### m175 Specific prompts for AI prototypes

AI prototyping tools follow a clear goal but miss tradeoffs.

Source sentence: Nielsen Norman Group's October 2025 evaluation says AI prototyping tools follow a clear goal but miss tradeoffs.

Detailed prompts produced outputs closer to the human design. A Figma frame produced the closest translation. A broad prompt produced widely different results and sometimes the wrong pattern, such as a social profile when the page was a course attendee profile. Even close outputs missed grouping, contrast, and consistent margins.

- Use: apply
- Category: AI tells
- Evidence: read
- Creator: nngroup
- Entries: e2618
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/ai-prototyping/

### m176 AI prototype default look

Without visual specifications, the tools default to a similar sans-serif, minimal look, often using libraries such as Shadcn and Tailwind.

Source sentence: The same NN/g article says that without visual specifications, the tools default to a similar sans-serif, minimal look, often using libraries such as Shadcn and Tailwind.

The screens look flat and interchangeable. The article says these tools fit ideation and early testing better than a finished product.

- Use: apply
- Category: AI tells
- Evidence: read
- Creator: nngroup
- Entries: e2619
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/ai-prototyping/

### m177 Five-minute AI design audit

Sami Hedhli lists checks for an AI-looking page: whether one color is the accent or five neons compete; whether a purple-to-blue gradient or glow is present; whether anything sits outside a card; whether colored dots and side tabs carry meaning; whether the headline and calls to action could belong to another product; and whether the section order is badge, hero, three features, testimonial, pricing.

The article says one tell alone is not the whole diagnosis.

- Use: apply
- Category: AI tells
- Evidence: read
- Creator: sami-hedhli
- Entries: e2620
- Limit: Read from the public page. The video was not watched.
- Source: https://samihedhli.com/articles/ai-generated-design-tells/

### m178 Eyebrow labels, Contra Labs research page

A small spaced-out capital label above a heading is an AI slop pattern.

Source sentence: The Contra Labs research page, read on 20 Dec 2026, says a small spaced-out capital label above a heading is an AI slop pattern.

In the Slop Detector training set, 93 percent of AI pages do this on at least half of their sections, against 11 percent of human pages. In the benchmark, Gemini 4 Argon does it on 92 percent of its pages and GPT-6.1 Sol on 89 percent. These figures are the page's findings.

- Check: In the Slop Detector training set, 93 percent of AI pages do this on at least half of their sections, against 11 percent of human pages.
- Use: apply
- Category: AI tells
- Evidence: read
- Creator: contra-labs
- Entries: e2825
- Limit: Read from the public page. The video was not watched.
- Source: https://contralabs.com/research/frontier-design-benchmark

### m179 Italic headline word, read

An italic word in the headline is an AI slop pattern.

Source sentence: The Contra Labs research page says an italic word in the headline is an AI slop pattern.

Kimi K3.1 Pro does it on 51 percent of its pages and GPT-6 Astra ultra on 43 percent. None of the human golden designs do. The blog page says Kimi does it on 60 percent, GPT-6 Astra on 53 percent, and one of 19 human golden designs does. The two pages disagree.

- Use: apply
- Category: AI tells
- Evidence: read
- Creator: contra-labs
- Entries: e2827
- Disagrees with: the other figure is on this method, and no second method holds it.
- Limit: Read from the public page. The video was not watched.
- Source: https://contralabs.com/research/frontier-design-benchmark

### m180 Numbered sections, read

Numbered sections, 01, 02, 03, appear on 17 percent of AI pages in the training set.

Source sentence: The Contra Labs research page says numbered sections, 01, 02, 03, appear on 17 percent of AI pages in the training set.

No human page in that set and no human golden design does this. Kimi K3.1 Pro and GPT-6 Astra ultra number sections on 29 percent of their pages. The blog page says Gemini 4 Argon does it on 42 percent, and Kimi and Gemini 4 Carbon on 40 percent.

- Use: apply
- Category: AI tells
- Evidence: read
- Creator: contra-labs
- Entries: e2828
- Limit: Read from the public page. The video was not watched.
- Source: https://contralabs.com/research/frontier-design-benchmark

### m181 Everything in a card, read

Putting most content in its own box is a Gemini and Muse signature: Gemini 4 Argon on 97 percent of pages, Gemini 4 Carbon on 94 percent, and Muse Spark 1.3 on 86 percent.

Source sentence: The Contra Labs research page says putting most content in its own box is a Gemini and Muse signature: Gemini 4 Argon on 97 percent of pages, Gemini 4 Carbon on 94 percent, and Muse Spark 1.3 on 86 percent.

The blog page says Argon and Carbon do it on 92 percent and Muse on 88 percent. The two pages disagree on the rates.

- Use: apply
- Category: AI tells
- Evidence: read
- Creator: contra-labs
- Entries: e2829
- Disagrees with: the other figure is on this method, and no second method holds it.
- Limit: Read from the public page. The video was not watched.
- Source: https://contralabs.com/research/frontier-design-benchmark

### m182 Model arrow habits, read

Claude models put a horizontal arrow on links and buttons: Fable 5.2 on 96 percent of pages, Opus 5.5 on 91 percent, and Sonnet 5.5 on 81 percent, against 46 percent for other labs.

Source sentence: The Contra Labs research page says Claude models put a horizontal arrow on links and buttons: Fable 5.2 on 96 percent of pages, Opus 5.5 on 91 percent, and Sonnet 5.5 on 81 percent, against 46 percent for other labs.

GPT models use a diagonal arrow: GPT-6 Astra on 94 percent and GPT-6.1 Sol on 87 percent, against 12 percent elsewhere. The blog page gives lower Claude and GPT rates, including Fable at 88 percent and Astra at 84 percent. The two pages disagree.

- Use: apply
- Category: AI tells
- Evidence: read
- Creator: contra-labs
- Entries: e2830
- Disagrees with: the other figure is on this method, and no second method holds it.
- Limit: Read from the public page. The video was not watched.
- Source: https://contralabs.com/research/frontier-design-benchmark

### m183 One default replaced by another

Replacing one default look with the next default look does not make the page specific to the product.

Source sentence: Extrapolation from the AI-tells sources.

Deonna Hodges, the Impeccable catalog, and the AI UI video all treat a stacked set of defaults as the problem. The catalog lists both purple gradients and a cream palette with an italic serif. Replacing one default look with the next default look does not make the page specific to the product.

- Use: apply
- Category: AI tells
- Evidence: extrapolated
- Creator: multiple
- Entries: e2559
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://impeccable.style/slop

### m420 First unslop list, watched

Charles Liu lists 20 AI design tells: tags and pills, excessive italics, Instrument Serif, negative kerning, over-the-top detailed UI, overusing dividers, multiple color shades and opacities, containers with borders, overly detailed diagrams, verbose or redundant text, code breadcrumbs, section numbering, eyebrows, dithering, ASCII images, squircles, excessive mono fonts, all-caps subtitles, gradient backgrounds, and periods in titles.

The title says 20 indicators in under 30 seconds. The earlier note also said to show a model a reference screenshot, turn the critique into a skill, and choose fonts and colors. Those fix steps were not spoken in this watch. This upgrades e135.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2908, e135
- Supersedes: e135
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7703999846109318408

### m421 Trend list he still likes, watched

Charles Liu lists 20 AI design trends: dithering, ASCII over video, infinite canvases, disco logos, Renaissance branding, Monet backgrounds, dark gradient heroes, pixel loaders, Instrument Serif, one italic word, cream backgrounds, all-caps eyebrows, pulsing live dots, sparkle icons, liquid glass, three icon cards, decorative flowcharts, endless marquees, squircles, and Pretext text wrapping.

The earlier note named sparkles and text wrapping around shapes, and it did not name squircles or Pretext. This upgrades e136.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2909, e136
- Supersedes: e136
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7705095150845824257

### m422 Landing page cleanup, watched

Charles Liu shows 10 cleanup steps on a Sunlog hero.

Delete an eyebrow that repeats the headline. Remove hairline borders and a circle around the page. Remove pulsing green dots. Enlarge the main call to action and add a play icon to the secondary link. Open the spacing. The watch showed gaps of 36, 14, 36, and 64. Swap a generic glow for a sunset gradient. Add grain. Animate dashboard numbers. Stagger the entrance and hold on the headline. Add cursor-following 3D parallax. He says each detail alone is small, and together they make the product feel complete. This upgrades e137.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2910, e137
- Supersedes: e137
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718903644493663509

### m423 Why AI sites went purple, watched

AI sites repeat purple buttons, purple gradients, and a soft purple glow.

Source sentence: Charles Liu says AI sites repeat purple buttons, purple gradients, and a soft purple glow.

He says GPT-5 likes purple. He shows Adam Wathan apologizing for making every Tailwind UI button bg-indigo-500, and dates Tailwind UI to 2020. He shows Material Design baseline purple as #6200ee. He shows OpenAI text that says avoid purple-on-white defaults, while he says no purple bias. He shows Anthropic text that says avoid purple gradients. He says the newer cluster is a cream background, a serif headline, and terracotta. On-screen text shows cream near #F4F1EA and terracotta near #D97757. He says people still read purple online as AI slop. The earlier note credited Winnie. That credit was not shown. This upgrades e138.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2911, e138
- Supersedes: e138
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718112201424325908

### m424 How to unslop with a model, watched

Charles Liu gives five steps for designing with Claude without AI slop. Disable anti-patterns in a design.md file.

Source sentence: Charles Liu gives five steps for designing with Claude without AI slop.

Disable anti-patterns in a design.md file. The file shown says stop using purple gradient, gradient text, glow, glossy blob, emoji in the nav, pill above headline, hype words, centred everything, fake reviews, pill corners, stat banner, tiny all caps, icon boxes, and bouncing. Preferences shown: brief clear wording, no redundant text, no Inter, no Instrument Serif, grainy gradients, use OKLCH, snappy animations. Give context with screenshots. Inspiration sites shown: Construct Design, Mobbin, ScreensDesign, Spotted in Prod, Awwwards, and Cosmos. Use familiar layouts, which he ties to Jakob's law. Start with wireframes before fonts and colors. Ask for 10 variations, then take layout, type, and colors from different ones. The earlier note also listed One Page Love, Taste, and Recent. Those three sites were not shown. This upgrades e139.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2912, e139
- Supersedes: e139
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712529370555927816

### m425 AI writing tells, watched

Charles Liu lists 34 writing tells and shows a rate beside each one.

The rates are on-screen claims, not rechecked here. This matters 116x, dependable 23x, quietly 11x, genuinely 7.3x, steady 11x, practical 11x, why X matters 92x, thoughtful 9.2x, meaningful 7.7x, well beyond 25x, clearer 14x, builds trust 83x, modest 10x, reflects 10x, broader 8.9x, polished 7.2x, crowded 6.2x, manageable 9x, signals 6.8x, at its core 7.3x, often called 58x, no single 24x, the result is 19x, looking ahead 24x, together these 56x, what comes next 24x, in plain terms 146x, a real difference 45x, the good news is 12x, just as important 13x, rather than simply 32x, especially valuable 136x, adds another layer 27x, and more than X it's Y 98x. The earlier note credited graphite.io and simplifyingai.co. Those credits were not shown. This upgrades e140.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2913, e140
- Supersedes: e140
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713631558564842760

### m475 Arrows on every button, watched

Arrows on every button. The example marks arrows on buttons and links such as Deploy your first agent and Explore the SDK.

Source sentence: Arrows on every button.

The example marks arrows on buttons and links such as Deploy your first agent and Explore the SDK. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e115.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2963, e115
- Supersedes: e115
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m476 Dots between words, watched

Little dots between words. The on-screen caption calls them interpuncts.

Source sentence: Little dots between words.

The on-screen caption calls them interpuncts. The example is macOS, Linux, Windows, MIT licensed, separated by dots. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e116.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2964, e116
- Supersedes: e116
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m477 Overusing eyebrows, watched

Overusing eyebrows. The on-screen caption says this is on 93% of AI pages.

Source sentence: Overusing eyebrows.

The on-screen caption says this is on 93% of AI pages. That percentage is an on-screen claim, not rechecked here. The example eyebrow is THE GAP. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e117.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2965, e117
- Supersedes: e117
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m478 Cream backgrounds, watched

Cream backgrounds. The on-screen caption says often #F4F1EA.

Source sentence: Cream backgrounds.

The on-screen caption says often #F4F1EA. That hex is an on-screen claim. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e118.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2966, e118
- Supersedes: e118
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m479 One italic word in the headline, watched

One italic word in the headline. The on-screen caption says this is on half of AI sites.

Source sentence: One italic word in the headline.

The on-screen caption says this is on half of AI sites. That share is an on-screen claim. The example italicizes the word the. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e119.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2967, e119
- Supersedes: e119
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m480 Sparkle icons, watched

Sparkle icons. The on-screen caption says they appear on non-AI buttons too.

Source sentence: Sparkle icons.

The on-screen caption says they appear on non-AI buttons too. The example puts a sparkle on Start for free. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e120.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2968, e120
- Supersedes: e120
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m481 Everything in a card, watched

Everything in a card. The on-screen caption says Gemini's favourite.

Source sentence: Everything in a card.

The on-screen caption says Gemini's favourite. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e121.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2969, e121
- Supersedes: e121
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m482 The word quiet, watched

The word quiet. The on-screen caption says Claude loves it.

Source sentence: The word quiet.

The on-screen caption says Claude loves it. The example headline is Four quiet rules. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e122.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2970, e122
- Supersedes: e122
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m483 Numbered sections, watched

Numbered sections. The on-screen caption says this is on 17% of AI pages.

Source sentence: Numbered sections.

The on-screen caption says this is on 17% of AI pages. That percentage is an on-screen claim. The example uses 01 and 02. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e123.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2971, e123
- Supersedes: e123
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m484 Pulsing green dots, watched

Pulsing green dots. The on-screen caption says every page is live.

Source sentence: Pulsing green dots.

The on-screen caption says every page is live. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e124.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2972, e124
- Supersedes: e124
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m485 Blurry glows behind the hero, watched

Blurry glows behind the hero. The on-screen caption says light with no source.

Source sentence: Blurry glows behind the hero.

The on-screen caption says light with no source. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e125.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2973, e125
- Supersedes: e125
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m486 Instrument Serif, watched

Instrument Serif. The on-screen caption calls it AI's go-to serif.

Source sentence: Instrument Serif.

The on-screen caption calls it AI's go-to serif. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e126.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2974, e126
- Supersedes: e126
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m487 Colored left borders, watched

Colored left borders. The on-screen caption calls it Claude's callout look.

Source sentence: Colored left borders.

The on-screen caption calls it Claude's callout look. The example is an orange left border on a quote. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e127.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2975, e127
- Supersedes: e127
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m488 Three icon cards in a row, watched

Three icon cards in a row. The on-screen caption calls it the most common tell.

Source sentence: Three icon cards in a row.

The on-screen caption calls it the most common tell. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e128.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2976, e128
- Supersedes: e128
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m489 Pills above the headline, watched

Pills above the headline. The on-screen caption says the pill says New or v2.4.

Source sentence: Pills above the headline.

The on-screen caption says the pill says New or v2.4. The example pill says v2.4. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e129.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2977, e129
- Supersedes: e129
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m490 The word real, watched

The word real. The on-screen caption says every model.

Source sentence: The word real.

The on-screen caption says every model. The example headline says for people who do the real work. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e130.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2978, e130
- Supersedes: e130
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m491 Made-up stats, watched

Made up stats. The on-screen caption says never measured.

Source sentence: Made up stats.

The on-screen caption says never measured. The example counts up to 99.99% and 12B+. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e131.

- Check: The on-screen caption says never measured.
- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2979, e131
- Supersedes: e131
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m492 Two-word sentences, watched

Two word sentences. The on-screen caption says GPT's favourite.

Source sentence: Two word sentences.

The on-screen caption says GPT's favourite. The example is One gateway. Every agent. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e132.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2980, e132
- Supersedes: e132
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m493 Sections fading on scroll, watched

Sections fading on a scroll. The on-screen caption says slide up, fade in, repeat.

Source sentence: Sections fading on a scroll.

The on-screen caption says slide up, fade in, repeat. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e133.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2981, e133
- Supersedes: e133
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m494 Dithering, watched

Dithering. The on-screen caption says dots only.

Source sentence: Dithering.

The on-screen caption says dots only. The caption says one of these alone is fine and a page stacking ten gives it away, and it cites Contra Labs, Build to Launch, and 74 generated pages. Those caption lines were not spoken or shown in this watch. This upgrades e134.

- Use: apply
- Category: AI tells
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2982, e134
- Supersedes: e134
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m582 Unslop signs, read

The unslop signs page lists generated-screen signs and a fix for each.

One sign alone can be a choice. A stack reads as generated. The page says it was checked on 24 Nov 2026, and that a list more than three months old should be compared with a fresh generated screen. Current defaults it names include cream paper around #F4F1EA with a serif headline and a clay accent around #D97757, and near-black with one acid-green or vermilion accent. It says those are signs only when the brief left the choice free. The page credits Damir Sokolovsky's unslop, CC BY 4.0.

- Use: apply
- Category: AI tells
- Evidence: read
- Creator: lemonface0309
- Entries: e3070
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unslop/references/signs.md

### m627 Poster tells, read

Four tells made up nearly all of 88 reasons critics gave for picking copies out.

Source sentence: The create-graphics tells page says four tells made up nearly all of 88 reasons critics gave for picking copies out.

Too even was 73 percent: one grain over everything, light with no source, equal gaps. Type apart from the picture, or slipped, was 50 percent. Rigid or repeated was 48 percent: centred, symmetric, or one device repeated. Empty was 20 percent. The page says that across 85 rounds, ranking critics called 89 percent of the copies generated or templated, against 29 percent of the originals. Those figures are the page's own study. Walk the render whole, then crop where the headline meets the picture, the darkest area, and the lightest. A fresh critic who has never seen the piece looks for it among the look's originals. Fix what it named once. With no way to start a fresh agent, say the check did not run, and never answer its questions yourself. Where a look's page decides otherwise, the look's page wins.

- Check: A fresh critic who has never seen the piece looks for it among the look's originals.
- Use: apply
- Category: AI tells
- Evidence: read
- Creator: lemonface0309
- Entries: e3115
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/tells.md

## Add an effect

### m184 Nine demonstrated website effects

David Feldman's reel is titled on screen as 10 niche website effects that Claude can set up.

Nine effects are demonstrated: exploded view, before and after hero, liquid distortion, particle portrait, dither explosion, magnetic type, spotlight reveal, gravity headline, and split-flap headline. The tenth slot asks viewers to comment a tip. The caption lists infinite zoom as item 9 and split-flap as item 10, and says Claw rather than Claude. The watched video is the source for what was shown. Several of these effects were already in this dataset from Charles Liu; this reel shows them as demos Claude is asked to build.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2560
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m185 Exploded view demo

In the watched reel, scrolling separates a phone into labeled layers: glass front, OLED display, titanium frame, battery, logic board, and ceramic back.

The layers then sit as a vertical exploded stack.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2561
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m186 Before and after hero demo

In the watched reel, a divider is dragged across the hero.

One side says Slow mornings on a light design. The other side says FAST NIGHTS on a dark design.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2562
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m187 Liquid distortion demo

In the watched reel, a blue section labeled Drift, with a white sphere, ripples and melts downward into an orange section labeled Melt.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2563
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m188 Particle portrait demo

In the watched reel, a head made of glowing points scatters toward the cursor and springs back into the portrait.

The on-screen line is I design in 3D.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2564
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m189 Dither explosion demo

In the watched reel, a dithered dotted sphere bursts into radial streaks of light as the page scrolls.

The on-screen line is Signal and noise.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2565
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m190 Magnetic type demo

In the watched reel, large letters move away from the cursor and spring back.

The on-screen line is Type that reacts.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2566
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m191 Spotlight reveal demo

In the watched reel, the cursor acts as a circular spotlight.

The default view shows an orange bottle and the line What you see. The spotlight reveals a blue grid, a wireframe bottle, and the line What it's made of.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2567
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m192 Gravity headline demo

In the watched reel, the letters of GRAVITY fall, bounce along the bottom, and can be flicked with the cursor.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2568
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m193 Split-flap headline demo

In the watched reel, the last word of a headline flips like a departure board, cycling through BRANDS, WEBSITES, and MOTION.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: theecommguy
- Entries: e2569
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgq1SwyiTUR/

### m194 Wireframes beside charts

The watched slides mix 3D wireframes with flat charts.

Seen examples include a wireframe drone, an icosahedron, a globe, a terrain mesh, a molecule, a Rubik's cube, and a point cloud that changes from a grid to rings to the word SWARM to a sphere. The flat panels beside them are line charts, donut gauges, heatmaps, and node maps.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: praystation
- Entries: e2585
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/Dg9j-pUFs1w/

### m195 Point cloud states

One watched slide centers on a point cloud. The label changes with the shape: GRID for a flat plane, RINGS for concentric circles, SWARM when the points spell SWARM, and SPHERE for a globe.

Source sentence: One watched slide centers on a point cloud.

The label changes with the shape: GRID for a flat plane, RINGS for concentric circles, SWARM when the points spell SWARM, and SPHERE for a globe. Nearby panels show a maze, a vibrating line web, and small turbines.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: praystation
- Entries: e2588
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/Dg9j-pUFs1w/

### m196 Eased scrim, watched

Never let a gradient end on a hard line. White text on a bright photo is hard to read, so people put a dark layer behind it.

Source sentence: Charles Liu says never let a gradient end on a hard line.

White text on a bright photo is hard to read, so people put a dark layer behind it. He calls that layer a scrim. A straight scrim fades evenly and then stops, and the demo marks the hard line with an orange guide. An eased scrim fades slower toward the end, so the text stays readable and the edge of the scrim is hard to see. The demo toggles Gradient from None to Straight to Eased. This upgrades e001. The earlier note credits Josh Puckett; that credit was not spoken in this watch.

- Check: Charles Liu says never let a gradient end on a hard line.
- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2623, e001
- Supersedes: e001
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721463454661348628

### m197 Dot matrix reveal, watched

The hero starts as a grid of glowing dots and sharpens into the product.

This upgrades e181.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2844, e181
- Supersedes: e181
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m198 Particle morph, watched

Each project is a particle sculpture that bursts apart and reforms on scroll.

The demo moves from TALLY to MERCER. This upgrades e182.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2845, e182
- Supersedes: e182
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m199 Record wall, watched

Hover lifts a record, and a click slides the vinyl out of the cover.

This upgrades e183.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2846, e183
- Supersedes: e183
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m200 Rift transition, watched

Scrolling collapses a section into pixel cracks that tear open into the next page.

This upgrades e184.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2847, e184
- Supersedes: e184
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m201 Floral scramble, watched

Flowers sit in front of and behind the headline and scatter away from the cursor.

The demo site is Fable. This upgrades e185.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2848, e185
- Supersedes: e185
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m202 Grid collage, watched

A portrait is cut into tiles that keep flipping to other designs.

This upgrades e186.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2849, e186
- Supersedes: e186
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m203 Book flip, watched

Hover pulls a book off the shelf, and a click flips it open to a full page.

This upgrades e187.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2850, e187
- Supersedes: e187
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m204 Warped grid, watched

A wireframe grid bends into a gravity well and pulses behind the hero.

This upgrades e188.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2851, e188
- Supersedes: e188
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m205 Walkthrough zoom, watched

The camera flies through a window, and each button walks into the next room.

The demo site is Lastlight. This upgrades e189.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2852, e189
- Supersedes: e189
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714821438770875668

### m206 Liquid cursor reveal, watched

The cursor stirs a fluid and reveals a second image.

The demo shows Lando Norris. This upgrades e141.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2853, e141
- Supersedes: e141
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m207 3D page flythrough, watched

The page tilts back into a 3D view as you scroll.

The demo is Shopify Editions. This upgrades e142.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2854, e142
- Supersedes: e142
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m208 Object click momentum, watched

Objects have physics. The cursor knocks them around, and a click changes their color.

Source sentence: Objects have physics.

The cursor knocks them around, and a click changes their color. The demo is LUSION. This upgrades e143.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2855, e143
- Supersedes: e143
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m209 Particle disintegration, watched

A 3D model scatters into particles as the cursor passes through it, then reforms.

The demo is IGLOO. The earlier note says 150,000 particles. That count was not shown in this watch. This upgrades e144.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2856, e144
- Supersedes: e144
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m210 Genie scroll, watched

Cards pinch while scrolling and snap back when scrolling stops.

A still frame shows Synchronized Digital Studio. This upgrades e145.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2857, e145
- Supersedes: e145
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m211 3D product flip, watched

Scrolling spins a 3D product and swaps its label mid-turn.

The earlier note names MANA. This watch did not confirm the brand name in a still frame. This upgrades e146.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2858, e146
- Supersedes: e146
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m212 Hyperspace tunnel, watched

Scrolling flies through a tunnel of media, and the walls stretch at speed.

No site name was readable. This upgrades e147.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2859, e147
- Supersedes: e147
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m213 Clip-path reveal, watched

A mask grows from a thin line to the full screen.

The demo shows Metalab. This upgrades e148.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2860, e148
- Supersedes: e148
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m214 Cylinder carousel, watched

Cards bend around a tilted 3D cylinder. A still frame shows Outpace Studios, which matches the earlier note.

Source sentence: Cards bend around a tilted 3D cylinder.

A still frame shows Outpace Studios, which matches the earlier note. This upgrades e149.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2861, e149
- Supersedes: e149
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m215 Agentic build, watched

A swarm of cursors builds the page as you scroll.

The demo says Hello, I'm SAHIR. This upgrades e150.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2862, e150
- Supersedes: e150
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m216 Video text mask, watched

Hover plays a video inside each letter of the headline.

This upgrades e151.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2864, e151
- Supersedes: e151
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m217 3D scroll character, watched

A 3D character in the hero turns as you scroll.

This upgrades e152.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2865, e152
- Supersedes: e152
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m218 Image stack intro, watched

On load, photos stack in the middle, then fly out across the screen.

This upgrades e153.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2866, e153
- Supersedes: e153
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m219 Elastic text, watched

Letters stretch as an object passes, then snap back.

This upgrades e154.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2867, e154
- Supersedes: e154
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m220 Particle dispersion, watched

A logo made of particles scatters where the cursor goes.

This upgrades e155.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2868, e155
- Supersedes: e155
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m221 Hover index, watched

Hovering a service fills the row black, and a photo follows the cursor.

This upgrades e156.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2869, e156
- Supersedes: e156
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m222 3D object trail, watched

3D objects pop up behind the cursor and shrink away.

This upgrades e157.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2870, e157
- Supersedes: e157
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m223 X-ray hover, watched

The cursor becomes a scope that shows what is inside a photo.

This upgrades e158.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2871, e158
- Supersedes: e158
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m224 Rolodex carousel, watched

Project cards fan out in 3D and turn as the mouse moves.

This upgrades e159.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2872, e159
- Supersedes: e159
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m225 Pixel storm, watched

A particle sphere bursts on scroll, then pulls back together.

This upgrades e160.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2873, e160
- Supersedes: e160
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357065637645574

### m226 Exploded view, watched

Scrolling breaks a dish into labeled ingredients, then puts it back together.

This upgrades e161.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2874, e161
- Supersedes: e161
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m227 Before and after hero, watched

A divider drags between a sketch and the finished building.

This upgrades e162.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2875, e162
- Supersedes: e162
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m228 Liquid distortion, watched

A photo ripples and melts into the next section on scroll.

This upgrades e163.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2876, e163
- Supersedes: e163
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m229 Venom button, watched

A Get tickets button grows tendrils that follow the cursor.

This upgrades e164.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2877, e164
- Supersedes: e164
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m230 Spiral gallery, watched

Project images orbit the headline instead of sitting in a grid.

This upgrades e165.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2878, e165
- Supersedes: e165
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m231 Particle portrait, watched

A portrait becomes a cloud of points that moves in 3D.

This upgrades e166.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2879, e166
- Supersedes: e166
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m232 Image accordion, watched

Hover stretches one photo open and squeezes the rest.

This upgrades e167.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2880, e167
- Supersedes: e167
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m233 ASCII animation, watched

A horse-and-rider video is redrawn in text characters.

This upgrades e168.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2881, e168
- Supersedes: e168
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m234 Depth-map parallax, watched

A flat photo shifts in layers as the cursor moves.

This upgrades e169.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2882, e169
- Supersedes: e169
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m235 Dither explosion, watched

A dotted circle bursts into streaks of light on scroll.

This upgrades e170.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2883, e170
- Supersedes: e170
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229329457450247

### m236 Galaxy hover reveal, watched

A lens follows the cursor and shows a galaxy inside a statue.

This upgrades e171.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2884, e171
- Supersedes: e171
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m237 Sky tear, watched

The cursor tears the sky like paper and shows a painting behind it.

This upgrades e172.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2885, e172
- Supersedes: e172
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m238 Heat map hover, watched

Dots heat up under the cursor like a thermal camera.

This upgrades e173.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2886, e173
- Supersedes: e173
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m239 ASCII reveal, watched

Background text comes into focus only around the cursor.

This upgrades e174.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2887, e174
- Supersedes: e174
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m240 Eyes that follow, watched

Illustrated eyes track the cursor.

This upgrades e175.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2888, e175
- Supersedes: e175
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m241 Video ribbon, watched

A video plays along a ribbon that twists through the page.

This upgrades e176.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2889, e176
- Supersedes: e176
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m242 Halftone hover, watched

Halftone dots are pushed aside by the cursor. The demo is on bencho.dev, with Reach 80px and Force 60 shown.

Source sentence: Halftone dots are pushed aside by the cursor.

The demo is on bencho.dev, with Reach 80px and Force 60 shown. This upgrades e177.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2890, e177
- Supersedes: e177
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m243 Pixel animals, watched

Pixel animals swim behind the page.

This upgrades e178.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2891, e178
- Supersedes: e178
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m244 Season swap, watched

A tap changes the season: snow, leaves, or flowers.

This upgrades e179.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2892, e179
- Supersedes: e179
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m245 Zoom into the screen, watched

Clicking a television screen flies in until it becomes the site.

This upgrades e180.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2893, e180
- Supersedes: e180
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715896033460489473

### m246 Layered image reveal, watched

Each image opens inside the last one. The demo is Heat Bureau.

Source sentence: Each image opens inside the last one.

The demo is Heat Bureau. This upgrades e190.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2894, e190
- Supersedes: e190
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m247 Pixelate on move, watched

A photo breaks into pixels as the mouse crosses it, then sharpens.

The demo is Barbiana Liu. This upgrades e191.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2895, e191
- Supersedes: e191
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m248 Draggable stickers, watched

Footer illustrations can be dragged like stickers.

This upgrades e192.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2896, e192
- Supersedes: e192
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m249 Hero hover reveal, watched

Hover cracks the hero image open.

This upgrades e193.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2897, e193
- Supersedes: e193
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m250 Endless panels, watched

The camera flies forward while new panels keep appearing.

This upgrades e194.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2898, e194
- Supersedes: e194
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m251 Moving sky 404, watched

A 404 page shows clouds drifting across the scene.

This upgrades e195.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2899, e195
- Supersedes: e195
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m252 Cursor glow, watched

A glow follows the cursor behind frosted glass and lights the tiles.

This upgrades e196.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2900, e196
- Supersedes: e196
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m253 Live design file, watched

The site looks like a design canvas, with selection boxes on the portrait and text.

This upgrades e197.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2901, e197
- Supersedes: e197
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m254 Image trail, watched

The cursor leaves a trail of photos.

This upgrades e198.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2902, e198
- Supersedes: e198
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m255 Hand behind glass, watched

On scroll, a hand behind the glass appears to drag the page.

This upgrades e199.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2903, e199
- Supersedes: e199
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035241336048948

### m450 Liquid glass looks, watched

Charles Liu shows four liquid glass looks. Prism warp splits light at the edges into a rainbow.

Source sentence: Charles Liu shows four liquid glass looks.

Prism warp splits light at the edges into a rainbow. Deep dome blurs what is under it, and the edges still bend like a thick lens. Clear crystal bends the edges hard and keeps the middle clear so text stays readable. Frost veil only slightly blurs what is behind it. He says frost veil is the direction Apple took with iOS 27, and it is his favorite because text stays easier to read. He calls prism warp the most dramatic. The earlier note credited Divan Raj. That credit was not shown. This upgrades e200.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2938, e200
- Supersedes: e200
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715150040813079829

### m451 Hero effect stack, watched

Charles Liu shows three heroes that still look unfinished after the first effects.

A grainy gradient and a prism look flat until 3D parallax is added. Background text and a 3D bend look empty until a brush stroke is added. Clouds and 3D parallax look dark until god rays are added. He says the trick is to make the page feel like a real object. The earlier note credited shaders.paper.design and canvasui.dev. Those credits were not shown. This upgrades e201.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2939, e201
- Supersedes: e201
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716230347414981908

### m452 Day and night wipe, watched

A capsule slider wipes a pixel room from night to day and back.

The night state shows a sleeping character and floating Zs. The day state shows the character standing and a bright window. On-screen text says Fable 5.2, 8 minutes, and $6.42. Small text says generated and unverified. The earlier note credited vib3coded. That credit was not shown. This upgrades e202.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2940, e202
- Supersedes: e202
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7706572725887765761

### m453 Motion vocabulary part 2, watched

Charles Liu lists 20 motion effects: shatter, exploded view, text scramble, pixelate, page curl, wave text, cube transition, kaleidoscope, text mask, push transition, variable font animation, motion path, blinds transition, repeater, text on a path, stop-motion style, wiggle, ping-pong loop, line boil, and split screen.

Stop-motion style is labeled as moving at about 8 frames a second. The earlier note credited Shohei Ohtaki. That credit was not shown. This upgrades e203.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2941, e203
- Supersedes: e203
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714820075357785350

### m454 Motion vocabulary part 1, watched

Charles Liu lists 20 motion effects: zoom through, pop-in, liquid transition, count-up, particles, mask transition, kinetic typography, shape morph, parallax, glitch, burst, shape transition, typewriter, motion trail, flip, liquid motion, line draw, overshoot, light sweep, and impact shake.

The earlier note credited Shohei Ohtaki. That credit was not shown. This upgrades e204.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2942, e204
- Supersedes: e204
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714060062284647681

### m455 Named scroll and hover patterns, watched

Charles Liu lists 19 patterns: holographic card, image trail, text roll on hover, stacking cards, liquid metal, scrollytelling, magnetic button, image sequence on scroll, split-flap display, scroll text reveal, Cover Flow, dock magnification, pinning, hover image reveal, FLIP animation, reveal footer, CRT effect, horizontal scroll, and curved wipe transition.

The earlier note said scroll retelling, cover image reveal, and flip animation, and it credited Shohei Ohtaki and GSAP. Those names and credits were not shown. This upgrades e205.

- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2943, e205
- Supersedes: e205
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715897304170941702

### m456 Microinteraction set, watched

Charles Liu shows 20 microinteractions: 3D tilt with glare under the cursor, staggered number pop-in, text state swaps with a soft blur, confetti that lands on the button, a gooey plus reveal, icon swap with scale and blur, a success check that starts blurred, avatar hover that lifts neighbors, card stack hover with spring overshoot, error shake with a smaller last shake, input clear with dissolve, skeleton reveal with a blurred cross-fade, text reveal with the second line trailing, shimmer text, organic edge shimmer, dropdown that grows from the button, toast that leaves faster than it arrives, like button with particles, learn-more hover that opens the arrow, and a checkbox whose check draws itself.

The earlier note credited Jakub Antalik. That credit was not shown. This upgrades e206.

- Check: Charles Liu shows 20 microinteractions: 3D tilt with glare under the cursor, staggered number pop-in, text state swaps with a soft blur, confetti that lands on the button, a gooey plus reveal, icon swap with scale and blur, a success check that starts blurred, avatar hover that lifts neighbors, card stack hover with spring overshoot, error shake with a smaller last shake, input clear with dissolve, skeleton reveal with a blurred cross-fade, text reveal with the second line trailing, shimmer text, organic edge shimmer, dropdown that grows from the button, toast that leaves faster than it arrives, like button with particles, learn-more hover that opens the arrow, and a checkbox whose check draws itself.
- Use: apply
- Category: Effects
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2944, e206
- Supersedes: e206
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718112158705274132

### m571 Hero effects skill, read

The charles-hero-effects skill adds live hero effects one at a time.

State 0 is already a finished page. Each effect fills something the page lacks. Effects stack, and the biggest change goes last. An effect must be visible at 390px within one second. Name the effect for what you see. One idea per step. The skill says prism lost its blind tests in every form, so it is offered only when glass belongs to the brand. Reduced motion opens on the final state.

- Check: An effect must be visible at 390px within one second.
- Use: apply
- Category: Effects
- Evidence: read
- Creator: lemonface0309
- Entries: e3059
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-hero-effects/SKILL.md

### m572 Liquid glass skill, read

The charles-liquid-glass skill puts a draggable glass tile on a hero in four looks: prism warp, deep dome, clear crystal, and frost veil. Use frost when text or controls sit on the glass.

Source sentence: The charles-liquid-glass skill puts a draggable glass tile on a hero in four looks: prism warp, deep dome, clear crystal, and frost veil.

Use frost when text or controls sit on the glass. Use crystal when something must stay readable through it. Use prism over big type on flat or dark ground. Use dome only when the type strokes are at least 11 percent of the tile. Over live UI, use CSS frost. The skill says never to retune a look by eye, because the numbers were measured from the reference clips.

- Check: Use crystal when something must stay readable through it.
- Use: apply
- Category: Effects
- Evidence: read
- Creator: lemonface0309
- Entries: e3060
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-liquid-glass/SKILL.md

### m591 Unslop visuals, read

Decide whether a screen needs a visual before generating one.

Source sentence: The unslop visuals page says decide whether a screen needs a visual before generating one.

Dashboards, settings, and most app screens do not. Landing heroes and empty states usually do. Write the scene as one sentence before generating. Avoid glossy blobs, orbs, nebulas, chrome liquid, floating cubes, neon circuits, holograms, glowing brains, robots, rockets, and crystal shapes, unless the product is about them. Prompts that ask for film grain or paper grain bake a checker pattern into the image, so add texture in code. Show the user the prompt, the model, and the size, and ask before a generation that can cost money. Run once, then change the prompt rather than rerolling the same one. Export WebP or AVIF at twice the display size, with real alt text. Match the image edges to the page, or fade them with a mask. The page credits Damir Sokolovsky.

- Check: Dashboards, settings, and most app screens do not.
- Use: apply
- Category: Effects
- Evidence: read
- Creator: lemonface0309
- Entries: e3079
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unslop/references/visuals.md

### m592 Unslop effects reference, read

Use a code treatment only when it fits the direction, on the main visual only, and never as decoration on other elements.

Source sentence: The unslop effects page says use a code treatment only when it fits the direction, on the main visual only, and never as decoration on other elements.

Glyphs draw the image as a grid of characters, with the cell between 6 and 10px. Halftone dots follow brightness on a grid. Dither once when the image loads, into two or three colours. Duotone maps brightness onto the darkest surface and the accent or the primary text. Read pixels once when the image loads. Never call getImageData inside the animation loop. Animate at 8 to 12 steps per second, pause when the canvas is off screen, and cap device pixel ratio at 2. The page credits Damir Sokolovsky and says the glyphs' default font was changed.

- Check: The unslop effects page says use a code treatment only when it fits the direction, on the main visual only, and never as decoration on other elements.
- Use: apply
- Category: Effects
- Evidence: read
- Creator: lemonface0309
- Entries: e3080
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unslop/references/effects.md

### m610 Cinematic grade skill, read

The charles-cinematic-grade skill grades a photo in five moves, in order: prism, grain, halation and bloom, exposure, then darker slightly blue shadows.

Skin stays as it was. Grain is sized for the width people will see: 1080 for a phone, 1920 for a desktop wallpaper or a slide, and a print's width in inches times 150. Never let the spectrum cross a face or eyes. Do not raise spectrum past 0.9 to force a rainbow over a dark area. Halation threshold never goes under 0.7. Grade every photo in a set with the same grain, halation, bloom, exposure, shadows, and cool settings, and place the prism per photo. A move that still fails after two fixes stays at its gentler setting. Never drop a move on your own. Hand back the graded photo, a before and after, the steps, and five lines, one per move.

- Check: Never let the spectrum cross a face or eyes.
- Use: apply
- Category: Effects
- Evidence: read
- Creator: lemonface0309
- Entries: e3098
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-cinematic-grade/SKILL.md

### m625 Hero effects recipes, read

An effect's apply function must be idempotent, and state comes from the progress value alone.

Source sentence: The hero effects recipes page says an effect's apply function must be idempotent, and state comes from the progress value alone.

A grainy gradient stays still, with speed 0. On an open sky, noise above 0.4 shows as speckle. Never use it as a grade over the photograph. Prism lost its blind tests in every form tried, so use it only where glass belongs to the brand, beside the subject, never over a face or the type. Parallax shift defaults to 6 percent of the hero width. 2 percent read as nothing on a phone. The type never moves. A straight crop of the subject stays past the hero edge, never in open sky. Background text is one line of real words. Never a wall of repeated words, and never a brush font for calligraphy. A 3D bend is never the last step. A brush stroke runs 0.95 seconds. Never droplets, glossy highlights, or a stroke cut straight at one end. Clouds stay thin, high, and cool. God rays need a named source and fade before the edges. Halftone a backdrop shape, never the photograph of the subject. Dither cells of 4 pixels read as a flat colour on a phone. The page says browsers were checked on 2 Dec 2026, and the kit was not checked on a phone. The earlier grainy-gradient note e2628 is a watched poster recipe. This page is a hero effect. Both stay.

- Check: The hero effects recipes page says an effect's apply function must be idempotent, and state comes from the progress value alone.
- Use: apply
- Category: Effects
- Evidence: read
- Creator: lemonface0309
- Entries: e3113, e2628
- Disagrees with: m258
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-hero-effects/references/effects.md

### m626 Hero effects assets, read

A depth map is a greyscale picture where white is near.

Source sentence: The hero effects assets page says a depth map is a greyscale picture where white is near.

The model is Depth Anything V2 Small. Never pass the base or large weights for a page anyone sells from, because those weights are non-commercial. A raw browser map tore a cab's wing mirror, so the map goes through depth prep before a page uses it. A cut-out is needed when text, clouds, or rays sit between the backdrop and the subject. Open the cut check at full size: one model dropped a head, and the other cut a cast shadow off with the subject. Brush strokes are keyed from black ink on white paper. Photos are the person's own, or ones they hold a licence for. Never another company's product, logo, or a real person they have no release for. Fonts come from Google Fonts. The page says depth timings were measured on 2 Dec 2026.

- Check: Never pass the base or large weights for a page anyone sells from, because those weights are non-commercial.
- Use: apply
- Category: Effects
- Evidence: read
- Creator: lemonface0309
- Entries: e3114
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-hero-effects/references/assets.md

### m636 Finishes, read

A finish is a material laid through shapes the piece already has.

Source sentence: The finishes page says a finish is a material laid through shapes the piece already has.

One finish a piece. The finish replaces ink and never decorates it. Mark the finish in black, even where the look prints it light, or the mask comes out empty. Leave the small type in plain ink. Foil needs line work. Chrome reads as metal only when it reflects a world. Glass covers about half of a sharp picture, with no type on the pane, and never goes on a soft focus sheet. A prism is one band 20 to 30 percent of the picture's height. Blind emboss raises one thing a hand would feel. Supergraphics takes only a blind emboss. Soft focus takes nothing more. On the phone copy the finish must still read as a material.

- Check: The finish replaces ink and never decorates it.
- Use: apply
- Category: Effects
- Evidence: read
- Creator: lemonface0309
- Entries: e3124
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/finishes.md

## Build a look

### m256 HYPE dashboard carousel

Joshua Davis posted a 10-slide carousel for HYPE V2.1.0.

The caption says the only external asset is a TTF typeface, the rest is plain vector processing and HYPE drawables, and the work is code-driven and dynamic. The variation count in the caption is the creator's claim. All ten slides were watched. Nine slides show a dense animated dashboard and do not show code. One slide shows the label HYPE V.2.1.0.

- Check: Nine slides show a dense animated dashboard and do not show code.
- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: praystation
- Entries: e2582
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/Dg9j-pUFs1w/

### m257 Slide one diagnostic board

The first watched slide shows a diagnostic board: a fluctuating two-digit notice, a radar dial, a wireframe drone, a contour map with a red grid, an area chart, a scrolling waveform, and the phrase ANOTHER DAY IN PARADISE glitching into other characters.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: praystation
- Entries: e2587
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/Dg9j-pUFs1w/

### m258 Grainy gradient steps, watched

The watched poster starts with a black shape, then a Gaussian blur.

A giant numeral 08 is added, type is set vertically, and a gradient map turns the greys into red and orange. More type goes under the glow. The zero is sunk into a darker color, and small print is added. The video names the look grainy gradient. The watched steps do not show a separate grain control. e212, from the earlier scan, says the recipe also adds grain. That grain step was not visible in this watch. A later frame recheck shows the caption Add a and does not show the rest of that caption or a separate grain step. The earlier grain sentence in e212 stays.

- Check: The watched steps do not show a separate grain control.
- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2628, e212
- Disagrees with: m625, m630, m264
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357025774947636

### m259 Botanical foil steps, watched

The watched botanical poster starts with a colored etching.

Leaves are stripped of color, then the bells, then the anemone. Serif type is added, including Anemone and the italic word turning. Cross-hatching is deepened. The design is then foiled on black with a shimmering multicolor line. The credit block reads BAPTISTE, PINXIT & FECIT, C. 1688-93. No software or opacity values are shown. This is a later version of the botanical look stored in e207.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2629, e207
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068193090948358

### m260 Neo-Swiss poster steps, watched

The watched neo-Swiss poster starts with Pantone Warm Red, then overprints black on a diagonal.

Katakana for design is added, then a monospace list, then a grotesk headline. A colophon is added and the poster is numbered 02. The hard edge is dissolved and grain is added. A star and two offset circles are drawn. The colophon says printed by Sudden Press, Leeds, on 120gsm uncoated. This is a watched recipe for the neo-Swiss look stored in e209.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2630, e209
- Disagrees with: m629
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7719582621197454613

### m261 Swiss type and color recipe

Use one grotesque family in two or three weights, set text flush left and ragged right, and separate content with space rather than boxes.

Source sentence: The same Gradiently guide says to use one grotesque family in two or three weights, set text flush left and ragged right, and separate content with space rather than boxes.

It names Akzidenz-Grotesk, Helvetica, and Univers as the historical faces. Its sample palette is paper #f4f1ea, print black #111111, signal red #d52b1e, and warm grey #8a8a85. It says a Swiss layout can sit on a gradient if the type block stays over the calmest part and uses one text color.

- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: gradiently
- Entries: e2643
- Disagrees with: m418
- Limit: Read from the public page. The video was not watched.
- Source: https://gradiently.design/guide/swiss-design

### m262 UIStyle Swiss website recipe

UIStyle's Swiss kit uses a 12-column grid, 24 px gutters, margins from 16 to 48 px, and an 8 px baseline.

Vertical spacing is a multiple of 8. Display type is 80 to 140 px, weight 800, letter-spacing -0.045em, line-height 0.88. Body is 15 to 17 px at line-height 1.5. Labels are 11 to 12 px, weight 700, uppercase, tracking 0.08em. The palette is paper #FFFFFF, ink #111111, and signal red #E30613, used once per screen. Radius is 0 and there are no shadows. The page says red on white is for large text, 24 px or larger, and focus is a 3 px red outline with 3 px offset.

- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: uistyle
- Entries: e2644
- Disagrees with: m418
- Limit: Read from the public page. The video was not watched.
- Source: https://uistyle.org/styles/swiss

### m263 Brutalist website recipe

UIStyle's brutalism kit uses black #000000 on white #FFFFFF, one alarm color #FF2E00, and default link blue #0000EE.

Type is JetBrains Mono or a system mono. The H1 is 120 to 200 px, weight 800, uppercase, letter-spacing -0.06em, line-height 0.85. Body is 15 px at line-height 1.5. Grid cells and buttons use a 2 px black border, radius 0, and no shadow. Links stay underlined. Hover inverts the row or button to white on black. State changes snap, with no transition. The page says alarm red needs black text at small sizes, and that the style is a poor fit for checkout flows and for audiences who may read it as broken.

- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: uistyle
- Entries: e2646
- Limit: Read from the public page. The video was not watched.
- Source: https://uistyle.org/styles/brutalism

### m264 Grainy gradient

One black shape, Gaussian blur, grain, then a gradient map from grey into a sunset.

He also says to add grain on top of gradients so they do not band. The stored public caption says to blur the black shape, add grain, then gradient map the greys into a sunset. This frame recheck shows the captions the black shape, Gaussian blur, Add a, giant numeral, type vertically, and grainy gradient. The numeral shown is 08. The frames do not show the rest of the caption after Add a, a separate grain step, or the sentence about banding. The earlier grain sentences and the caption stay. e2628 already records that the watched steps did not show a separate grain control.

- Check: He also says to add grain on top of gradients so they do not band.
- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e212, e2628
- Disagrees with: m258
- Limit: Checked against the video. This frame recheck shows the black shape, Gaussian blur, Add a, the giant numeral, vertical type, and the name grainy gradient. It does not show a separate grain step or the banding sentence. The earlier grain sentences stay.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720357025774947636

### m265 One light source

A night poster trick: one light in the whole picture, and nothing else is lit.

Credit: Namdu Pangdhak Limbu. The stored public caption says the trick is one light in the whole picture, and nothing else is lit, and credits Namdu Pangdhak Limbu. This frame recheck shows the night photo, the caption light it up, and the poster date 6 DECEMBER 2026 and NO. 07. The frames read do not show the one-light line, the credit Namdu Pangdhak Limbu, or EDDIEBENNETT.COM. The earlier rule and credit stay. e2937 records the credit EDDIEBENNETT.COM from an earlier watch. This recheck did not find that credit on the frames read. Both credits stay.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e231, e2937
- Disagrees with: m449
- Limit: Checked against the video. This frame recheck shows the night photo, light it up, and the poster date. It does not show the one-light line or either credit. The earlier rule and credit stay.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717355372385733906

### m426 Botanical poster, watched

Charles Liu builds a botanical poster in six steps. Make the flowers bigger and let them run off the page.

Source sentence: Charles Liu builds a botanical poster in six steps.

Make the flowers bigger and let them run off the page. Swap to a classic serif with the Latin name in italics. Add an old paper texture. Put a pale blue panel behind the plant and let the flowers break out. Label it like a field guide. Add line drawings of its parts. The example is foxglove, Digitalis purpurea L. He ties the look to 1700s plant books, when the whole plant and its cut parts were drawn because there were no cameras. The earlier note also described a later Jean-Baptiste Monnoyer etching version. That later version was not in this video. This upgrades e207.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2914, e207
- Supersedes: e207
- Disagrees with: m584, m642, m684
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035293794241798

### m427 Japanese Swiss poster, watched

Charles Liu builds a Japanese Swiss poster in six steps. Crop in on the mountain and make it black and white.

Source sentence: Charles Liu builds a Japanese Swiss poster in six steps.

Crop in on the mountain and make it black and white. Put a huge red sun behind the peak. Write the title in Japanese top to bottom. Add sunrise times as a timeline along the bottom. Move the English title to the corner. Print it on bone paper with grain. He ties the mix to Japanese designers in the 1960s and the red sun on the 1964 Tokyo Olympics poster. The redesigned poster shows 1 January 2024, while the first poster shows 1 January 2026. This upgrades e208.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2915, e208
- Supersedes: e208
- Disagrees with: m585
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716229687046999348

### m428 Neo-Swiss poster, watched

Charles Liu builds a neo-Swiss poster in six steps. Make the photo black and white.

Source sentence: Charles Liu builds a neo-Swiss poster in six steps.

Make the photo black and white. Make it fill the whole poster. Swap the sky for a grainy gradient. Make the title huge and tuck it behind the building. Add crosshairs and coordinates. Add a title in Japanese. He says Swiss design from the 1950s uses strict grids and sans-serif type such as Helvetica, then the remix adds Japanese type, grainy gradients, and black-and-white photos. The earlier note also named monospace tags, an X-ray flower, and credits Alex Socoloff, Alena, and produx.design. Those were not shown in this video. This upgrades e209.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2916, e209
- Supersedes: e209
- Disagrees with: m629
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714820887647620358

### m429 Space age poster, watched

Charles Liu builds a space age poster in five steps. Make the photo fill the whole poster.

Source sentence: Charles Liu builds a space age poster in five steps.

Make the photo fill the whole poster. Set the title in a wide heavy font. Stack it in two lines and make it huge. Make the cord gold. Put the facts in a typewriter font. The facts shown are Gemini IV, 3 June 1965, Edward H. White II, 23 minutes outside, and 6,500 miles. He dates the look from Sputnik in 1957 to the moon landing in 1969, and names NASA logos, mission patches, and space photos. The earlier note said wide rounded type and gold coordinates. This watch showed a wide heavy font and a gold cord. This upgrades e210.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2917, e210
- Supersedes: e210
- Disagrees with: m643, m683
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715492503759162625

### m430 Editorial brutalism poster, watched

Charles Liu builds an editorial brutalism poster. Start with the grid.

Source sentence: Charles Liu builds an editorial brutalism poster.

Start with the grid. Drop the photo in one cell. Repeat it 3 times. Invert one of them. Add a giant headline. Bring the photo to the front. Color grade it, shown here as a purple field. Add ornaments, shown as event details and a barcode. The earlier note credited Hannah del Herrera and Studio Flux. Those credits were not shown. This upgrades e211.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2918, e211
- Supersedes: e211
- Disagrees with: m650
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718112138161605906

### m431 Ethereal poster, watched

Charles Liu builds an ethereal poster. Start with the night photo.

Source sentence: Charles Liu builds an ethereal poster.

Start with the night photo. Drop the exposure. Layer some rain. Add a giant faded word. Add tiny white captions. Put a script typeface at the top. Regrade and light it up. The example word is DOWNPOUR. After the regrade, the figure is bright and the grass and large word glow cyan. The earlier note also named a Bodoni-like face, dust and scratches, an inverted hair version, and Namdu Pangdhak Limbu. Those were not shown. This upgrades e213.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2919, e213
- Supersedes: e213
- Disagrees with: m649
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718112130007846165

### m432 Tech spec poster, watched

Charles Liu builds a tech spec poster. Start with the nebula.

Source sentence: Charles Liu builds a tech spec poster.

Start with the nebula. Mask it on black. Add the serial. Add fine print. Set the giant display type. Add the coordinates. Light it from below and add hatch marks. The example uses Cassiopeia, 3C 461, and the title THE REMNANT. A red-orange glow rises from the bottom. Four white diamonds sit in the top left. This upgrades e214.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2920, e214
- Supersedes: e214
- Disagrees with: m646
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720718544203418901

### m433 Magic hour poster, watched

Charles Liu builds a magic hour photo in five steps.

Select the sky and darken everything else. Put a sun low on the horizon and add haze. Put motion blur on the grass. Add a huge title and write it again in Japanese down the figure. Finish with a gradient map from black to red to gold. He says magic hour is the light just before sunset. The earlier note credited Alena and produx.design. Those credits were not shown. This upgrades e215.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2921, e215
- Supersedes: e215
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721463434268675348

### m434 Halftone poem poster, watched

Charles Liu builds a halftone poem poster. Start with paper on top.

Source sentence: Charles Liu builds a halftone poem poster.

Start with paper on top. Crop in tight. Add a halftone fade. Type a poem. Add the headline behind the subjects. Add the original photo in the corner. Then reposition the subjects at golden hour. The example headline is CLOSE, set in a large serif. The poem is set in a small typewriter face. The earlier note credited Easya and Goodmanprotocol. Those credits were not shown. This upgrades e216.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2922, e216
- Supersedes: e216
- Disagrees with: m640
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721463487188274484

### m435 Sports poster formula, watched

Charles Liu gives five steps for sports graphics. Use a strong angle.

Source sentence: Charles Liu gives five steps for sports graphics.

Use a strong angle. Add motion blur. Use one colour grade. Add micrographics in the negative space, such as barcodes and coordinates. Add a giant title. He says the trick is contrast: a loose blurry photo with sharp typography and ornaments. The examples are a swimmer, a track cyclist, and a fencer, each in one color. The earlier note credited produx.design and Fox Rockett Studio. Those credits were not shown. This upgrades e217.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2923, e217
- Supersedes: e217
- Disagrees with: m641
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716646308865510662

### m436 Poster before-and-after fixes, watched

Charles Liu shows four poster fixes. If the poster looks flat, put the subject in front of the title.

Source sentence: Charles Liu shows four poster fixes.

If the poster looks flat, put the subject in front of the title. If there are too many colors, pick one color and drop the rest. If everything is the same size, make the thing that matters huge. If there is too much going on, crop in on the best part. He says one fix can be enough. The earlier note credited Alena, niki.aroca, and produx.design. Those credits were not shown. This upgrades e218.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2924, e218
- Supersedes: e218
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715149678567836949

### m437 Combine two styles, watched

Find one thing both styles already share and build a poster around it.

Source sentence: Charles Liu says to find one thing both styles already share and build a poster around it.

Examples shown: space age with Dutch Golden Age, Japanese prints with Swiss design, vintage type with botanical prints, and sports photos with HUD graphics. The milk poster credits NASA/ESA/CSA/STScI and the Rijksmuseum. The waterfall poster credits Hokusai and the Metropolitan Museum. The earlier note also described a second reel about taking a shape from one aesthetic and a material from another. That second reel was not this video. This upgrades e219.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2925, e219
- Supersedes: e219
- Disagrees with: m647
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035490083441926

### m438 Incongruity resolution, watched

A design feels clever when two things do not belong together at first, and then the poster shows why they do.

Source sentence: Charles Liu says a design feels clever when two things do not belong together at first, and then the poster shows why they do.

He calls this incongruity resolution and compares it to a joke. Examples: Pac-Man and pizza, Crocs and an alligator, Google and a dinosaur, Pokemon and a fishing bobber. The earlier note said Chrome and a dinosaur, and it cited Toru Iwatani and Satoshi Tajiri. This watch showed Google, and those origin credits were not spoken. A portrait appeared when he mentioned psychologists, and the person was not named. This upgrades e220.

- Check: Charles Liu says a design feels clever when two things do not belong together at first, and then the poster shows why they do.
- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2926, e220
- Supersedes: e220
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712529272782556437

### m439 Brand poster combinations, watched

Start with the brand name, its logo, or its history.

Source sentence: Charles Liu says to start with the brand name, its logo, or its history.

Examples: Microsoft and stained glass, Toblerone and the Matterhorn, Mastercard and citrus, SpaceX and chopsticks. He cites James Webb Young and A Technique for Producing Ideas, 1940: a new idea is a combination of old ideas. The earlier note credited A.Song Studio. That credit was not shown. This upgrades e221.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2927, e221
- Supersedes: e221
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711779736443260180

### m440 Gradient pairings, watched

Charles Liu shows four three-color gradients. Japanese Swiss: butter #F7D37B, raspberry #CF386D, eggplant #301C4F.

Source sentence: Charles Liu shows four three-color gradients.

Japanese Swiss: butter #F7D37B, raspberry #CF386D, eggplant #301C4F. Space age: aqua #BCEAEF, ultramarine #2EA4D1, black #090D18. Neo-Swiss: lime #CFF367, fuchsia #D72F92, forest green #04321E. Ethereal: ice blue #CBEAFB, violet #783DC6, midnight #16112B. The earlier note also said the darkest color anchors the blend, the lightest fades out, grain stops banding, and photos were credited to NASA, NOAA, and a CC0 sky. Those extra rules and credits were not spoken in this watch. This upgrades e222.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2928, e222
- Supersedes: e222
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720002151321324852

### m441 Named looks to search, watched

Charles Liu names six looks to search: torn paper poster, ethereal poster, brutalist graphic design, duotone anime poster, magazine covers, and NASA poster.

The earlier note said these were Pinterest searches and named Emre Unayli, Namduhang Limbu, Alex Socoloff, Kirill Luc, and Muse Designer, plus other aesthetic names. Pinterest and those names were not shown. This upgrades e223.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2929, e223
- Supersedes: e223
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720002133298384149

### m442 Futurisms, watched

Charles Liu names eight futurisms and a short description for each.

Retrofuturism: the 1950s future. Cassette futurism: chunky keys and green screens. Y2K futurism: clear candy-colored blobs. Neo-futurism: white flowing buildings. Italian Futurism: speed and motion, 1909. Afrofuturism: space, gold, ancient Egypt. Sinofuturism: China's future, already here. Gulf futurism: desert towers and man-made islands. He says cassette futurism and Y2K futurism are trendy in tech, and he likes cassette futurism because it is what people in the 1970s and 1980s pictured. The earlier note left out Sinofuturism and Gulf futurism and credited Ben. The end card shows Charles Liu. This upgrades e224.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2930, e224
- Supersedes: e224
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715897179545554194

### m443 Design isms, watched

Charles Liu names ten isms and a short description for each.

Minimalism: less, but better. Maximalism: more is more. Brutalism: raw concrete, left bare. Skeuomorphism: apps dressed as objects. Glassmorphism: frosted glass over colour. Neubrutalism: thick outlines, loud colour. Neumorphism: soft, pressed-out buttons. Claymorphism: puffy pastel 3D. Postmodernism: less is a bore. Constructivism: red, black, diagonal. He says brutalism comes from beton brut, French for raw concrete. The earlier note credited bendoescareer. That credit was not shown. This upgrades e225.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2931, e225
- Supersedes: e225
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7714388309505854741

### m444 Footer treatments, watched

Charles Liu shows eight footers. Line and wash: shades of blue and the sea feel calm.

Source sentence: Charles Liu shows eight footers.

Line and wash: shades of blue and the sea feel calm. Long exposure: light trails circle a tree so it is the focal point. Mega footer: camels carrying luggage stand for the weight of the footer links. Accent color: a red glow is the only color, so that is where you look. Pen and ink: the symmetry of the mountain makes the page feel balanced. Blue hour: he says it reminds him of Lord of the Rings. Engraving: similar to pen and ink. Film grain: a lion mid-stride in the mist. Some footers say designed by Sam or designed with love by Sam Yoon. The earlier note also listed sky swap, high key, speed lines, golden hour, duotone, oil painting, starfield, and hatching from other reels. Those treatments were not in this video. This upgrades e226.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2932, e226
- Supersedes: e226
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7719221025543654677

### m445 Background textures, watched

Charles Liu lists 22 backgrounds to make designs less flat: felt texture, fluted glass, thermal gradients, water ripples, speckled graphite, single-hue landscapes, blueprint grids, halftone, grainy gradients, grass texture, dithered images, paper texture, contour lines, cloud sky, pixel mosaics, lens distortion, stippled gradients, square dot grids, blurred photos, iridescent shapes, impressionist paintings, and ASCII and pixels.

The earlier note did not include dithered images. This upgrades e227.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2933, e227
- Supersedes: e227
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7705822155262414086

### m446 Decade references, watched

Charles Liu lists 20 references: Y2K Sony ads, Mexico 68 optical art, Patrick Nagel, NASA's graphic manual, Googie signs, psychedelic pop ads, Dieter Rams Braun, VHS tape covers, Dark Deco, jet-age airline posters, Koichi Sato gradients, Y2K clear plastic, French Open posters, vintage matchbooks, mission control rooms, one-colour perfume ads, Italian Futurism ads, annual report covers, 50s Fortune covers, and moody corporate futurism.

The earlier note credited lusso and left out Y2K clear plastic, French Open posters, annual report covers, and moody corporate futurism. The lusso credit was not shown. This upgrades e228.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2934, e228
- Supersedes: e228
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709936084309839110

### m447 Recent UI history, watched

Charles Liu walks through 20 years of design labels.

2007 iPhone and Aero glass. 2008 the App Store opens. 2009 Angry Birds and Minecraft. 2010 skeuomorphism takes over. 2011 Bootstrap is born. 2012 Windows 8 and flat design. 2013 iOS 7 kills skeuomorphism. 2014 Google Material Design. 2015 Google logo and Apple Watch. 2016 Instagram and Figma. 2017 Corporate Memphis. 2018 dark mode. 2019 Cybertruck and Slack logo. 2020 neumorphism. 2021 glassmorphism and NFTs. 2022 Midjourney and ChatGPT. 2023 bento grids. 2024 purple AI gradients. 2025 Liquid Glass and vibe coding. 2026 AI slop. A screenshot credits Andrej Karpathy with the phrase vibe coding. The earlier note credited Damir Sokolovsky. That credit was not shown. This upgrades e229.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2935, e229
- Supersedes: e229
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710680329173929237

### m448 Blur and motion photo terms, watched

Charles Liu defines eight blur terms on one astronaut photo.

Foreground blur: something close to the lens loses focus. Background blur: the subject stays sharp and everything behind it goes soft. Full-frame defocus: nothing is in focus, so you see shapes and colour. Bokeh: out-of-focus lights turn into soft discs. Tilt-shift: one thin strip stays in focus, so the scene can look like a miniature set. Directional motion blur: the camera moves and details stretch in one direction. Rotational motion blur: the camera twists, so the streaks curve. Zoom blur: streaks run out from one point. This upgrades e230.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2936, e230
- Supersedes: e230
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720718537924316417

### m449 One light source video, watched

The video stored as the one-light-source note shows the ethereal poster steps: night photo, drop the exposure, rain, a giant faded word, tiny white captions, a script typeface, then regrade and light it up.

He calls the result ethereal. A small credit on the poster reads EDDIEBENNETT.COM. This watch did not hear the line that the picture has one light and nothing else is lit. A later frame recheck does not show the one-light line, the credit Namdu Pangdhak Limbu, or EDDIEBENNETT.COM on the frames read. The earlier e231 rule and credit stay. This note's EDDIEBENNETT.COM credit stays.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2937, e231
- Disagrees with: m265
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717355372385733906

### m513 Footer treatments, second reel, watched

Charles Liu shows eight high-craft footers: sky swap, high key, speed lines, golden hour, duotone, oil painting, starfield, and hatching.

Several screens say designed with love by Yujo Yoon or designed by Yujo. The caption credits Yasir Noori. That name was not shown.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3001
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068183817375028

### m514 Ethereal inverted hair, watched

Charles Liu builds an ethereal portrait. Start with an inverted backdrop.

Source sentence: Charles Liu builds an ethereal portrait.

Start with an inverted backdrop. Add a violet gradient map. Blend colors into a floor. Add a Bodoni typeface. Invert her hair. Spill light on her face. Regrade teal and add dust and scratches. The poster title is STILL AWAKE.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3002
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720002133243989268

### m515 Named looks, second list, watched

Charles Liu shows poster examples for ten looks: hard tech, naive design, polka dots, cross-stitch, Y2K chrome, supergraphics, soft focus, airbrush, magazine cover, and American dynamism.

The video names the looks and does not give a build recipe.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3003
- Disagrees with: m649
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7719220973182012690

### m516 Halftone photo fade, watched

Charles Liu builds a photo poster in five steps. Make the photo way bigger.

Source sentence: Charles Liu builds a photo poster in five steps.

Make the photo way bigger. Make the title huge in a heavy serif. Reuse colors from the photo. Tuck the title behind the subject and put the original photo in the corner. Add a halftone effect so the photo fades into the paper. The example title is HUSH.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3004
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7719221007319452980

### m517 Ten niche aesthetics, watched

Charles Liu names 10 niche aesthetics and shows examples, with no build rule: cybersigilism, neo-Y2K, hard tech, webcore, space age, tech spec, cyber angel, Heisei retro, ethereal, and Shibuya punk.

The caption also names Alex Socoloff for hard tech and Alx.x for cybersigilism. Those credits were not shown in this watch.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3005
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718903617465404690

### m518 Neo-Swiss X-ray flower, watched

Charles Liu builds a neo-Swiss poster. Start with a raw photo.

Source sentence: Charles Liu builds a neo-Swiss poster.

Start with a raw photo. Mask out the background. Add a grotesk headline. Put a monospace tagline in a box. Add vertical kanji. Add hairline rules and an index number. X-ray the flower and add every ornament. The example headline is CULTURE CREATES CONTEXT. A second video of the same recipe was also watched.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3006
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717706950615567636

### m519 Neo-Swiss flower poster, second video, watched

A second Charles Liu video shows the same neo-Swiss flower recipe: raw photo, mask the background, grotesk headline, boxed monospace tagline, vertical kanji, hairline rules and an index number, then an X-ray flower and ornaments.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3007
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7718436154814582022

### m520 Five poster treatments, watched

Charles Liu restyles one Apollo 11 poster five ways.

To make it pop: contrast in colors, adjust the scale, and add ornaments. To make it trendy: grain, a grainy gradient, and a frosted glass card. To make it cinematic: moody lighting and a title in one bright color. To make it Y2K: chrome, sparkles, and a bubbly font. To make it brutalist: black-and-white photo, one bold headline color, and bold shapes.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3008
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717706937583799573

### m523 Shape from one aesthetic, material from another, watched

Take the shape from one aesthetic and the material from another.

Source sentence: Charles Liu says to take the shape from one aesthetic and the material from another.

Examples: botanical prints with holographic foil, NASA photos with liquid chrome, medieval paintings with gold leaf, and Japanese ink paintings with frosted glass. Credits shown: Basilius Besler, NASA and Suni Williams, Simone Martini, Hasegawa Tohaku and the Tokyo National Museum.

- Use: apply
- Category: Aesthetics
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3011
- Disagrees with: m647
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7716646311944080661

### m566 Create graphics skill, read

The charles-create-graphics skill makes one poster or stamp in one look, or two looks fused.

It says a look is a decision about picture, palette, and type, and that reading three looks averages them. It makes posters and stamps only. For a logo, a screen, or a one-idea brand poster, it says to stop. The person's size decides the sheet. With no size named, the default poster sheet is 1214 by 2048, or 1080 by 1440 for Instagram.

- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3054
- Disagrees with: m621, m628
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/SKILL.md

### m567 Extract aesthetic skill, read

The charles-extract-aesthetic skill extracts a look from real examples, names the look and each effect, and writes a guide for making new pieces.

A breakdown for someone who only wants the name stops at a page with zoomed crops. The skill says a description nobody has tested is an opinion, and a copy made without understanding is a costume.

- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3055
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-extract-aesthetic/SKILL.md

### m584 Botanical plate reference, read

Learn the subject, then say one true thing about it.

Source sentence: The botanical reference says learn the subject, then say one true thing about it.

A fact that cannot be traced stays off the piece. Crop hard so the plate fills the sheet. Never leave the plate at its natural size. Never add a colour the plate does not have. Never invent an attribution. Paper is #F3EAD9 to #EFE5D2. Ink is oklch(0.21 0.025 70). A found plate is credited. A generated plate is said to be generated. The watched botanical video used a different six-step recipe. Both stay. The watched botanical poster is e2914.

- Check: Never leave the plate at its natural size.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3072, e2914
- Disagrees with: m426
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/botanical.md

### m585 Japanese Swiss reference, read

The look is bone paper, black ink, and one red sun behind a monochrome picture.

Source sentence: The Japanese Swiss reference says the look is bone paper, black ink, and one red sun behind a monochrome picture.

The sun must mean something about the subject. Every word is a fact a stranger can check. Japanese is never a translated slogan. Never invent Japanese. Never centre both the sun and the subject. Never stack the cliches of sun, Fuji, seal, cherry blossom, and a brush font. Paper is oklch(0.925 0.014 85), ink oklch(0.19 0.006 80), and the one red is oklch(0.585 0.21 29). The watched Japanese Swiss video used a six-step recipe without these ink values. Both stay. The watched Japanese Swiss poster is e2915.

- Check: The sun must mean something about the subject.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3073, e2915
- Disagrees with: m427
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/japanese-swiss.md

### m597 Screenshot swipe, read

Take one move from a reference, never its layout wholesale, and never copy its people, logos, or words.

Source sentence: The store screenshots swipe page says take one move from a reference, never its layout wholesale, and never copy its people, logos, or words.

The images are other designers' work: link to them, and never commit or publish copies. Flooz runs a meadow through every frame, with inflatable 3D letters. Daimon uses a glossy 3D mascot as the hero. Peer lets a robot mascot break out of the phone. TripBFF runs a giant headline across frames 1 and 2. Claude uses one cinematic portrait across frames 1 and 2, then serif headlines on alternating terracotta and black. Perplexity takes one italic word per headline. Cosmos takes one off-colour frame and grids that bleed. VSCO uses full-bleed film photos as backgrounds. The page calls these Charles' picks.

- Check: The store screenshots swipe page says take one move from a reference, never its layout wholesale, and never copy its people, logos, or words.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3085
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-store-screenshots/references/swipe.md

### m605 Naming the look, read

Name a look by what you can see, not from a mood.

Source sentence: The extract-aesthetic looks page says name a look by what you can see, not from a mood.

Look first at the picture's kind, the ground, the headline's face, how many colours besides black, white, and paper, and the one device that repeats. The page lists neo-Swiss, Japanese Swiss, space photography, agitprop, botanical plates, old masters, ukiyo-e, techwear label, sports campaign, 80s synthwave, art-history glitch, Y2K chrome, supergraphics, and magazine cover. Japanese set vertically, a red sun or seal, and bone paper make it Japanese Swiss. A grotesk headline on a photograph with no Japanese makes it neo-Swiss. The where-it-comes-from notes are leads, not citations: check each against a source you open before it goes on a page. A set that fits no row is named by what it does, and the page says it has no established name.

- Check: The where-it-comes-from notes are leads, not citations: check each against a source you open before it goes on a page.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3093
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-extract-aesthetic/references/looks.md

### m607 Naming effects, read

Decide inside a confusable group by the test, never by the overall impression.

Source sentence: The extract-aesthetic effects page says decide inside a confusable group by the test, never by the overall impression.

The kit vocabulary holds 55 effects. Crop grain, dither, and screens at 6x to 8x, ink and paper at 3x to 4x, type spacing at 2x, and grades at the whole piece. The seen sentence describes what the eye sees, and never just repeats the name. Dots with a grid are halftone or screentone. Without a grid, two or three tones are dither or threshold. Smooth tone under speck is film grain. A generated picture's stair-stepped edges, crunchy sharpening, and typos go in notes, never as effects. Probe a box of plain tone, and use the verdict only after looking at the zoom. Probe the file at its own resolution, because a downscaled copy loses the screen and the grain first.

- Check: The extract-aesthetic effects page says decide inside a confusable group by the test, never by the overall impression.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3095
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-extract-aesthetic/references/effects.md

### m608 Create posters skill, read

A poster is one idea that could only be this subject, with almost no type.

Source sentence: The charles-create-posters skill says a poster is one idea that could only be this subject, with almost no type.

By default the poster is the picture and the subject's logo. Event details go on only when the user asks for an event poster. Cover the logo and swap in a competitor's: if the poster still works, the idea is generic. The idea comes from the subject's own world, never from finance clip art. Use the brand's real colours, at most three. Never put Quartr's name, wordmark, or tagline on a poster. Never generate a real person's face or body. Never let an image model draw a logo or any words. Never mock a tragedy. Write at least 20 ideas, keep three, pick one, then subtract. The skill says a poster takes 8 to 16 images, 1 to 3 dollars, and to tell the user before spending more than 5 dollars. Anything under 8 gets fixed. Three picture rounds at most. The skill says to read swipe, ideas, pictures, and system before the first idea. Those four reference pages were not read in this pass.

- Check: The idea comes from the subject's own world, never from finance clip art.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3096
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-create-posters/SKILL.md

### m609 Hero mockups skill, read

A hero mockup is a picture of a website's first screen, with one poster subject and one bold accent.

Source sentence: The charles-hero-mockups skill says a hero mockup is a picture of a website's first screen, with one poster subject and one bold accent.

A stranger can name the offer from the picture, the wordmark, and the button. The subject is big enough to leave the frame. The accent is the most vivid colour, 120 to 180 degrees from the other two colours, 75 degrees at the least, covering 15 to 30 percent of the frame. The field keeps at most 55 percent of its chroma. The headline is tied to the subject. Type runs behind the subject, evenly spaced, and never opens a gap in a word. The field is a material, not a flat colour. The page is photographed under a named light. Three small captions at most. Never use another company's name, logo, or product, or a real person. Each page is a close variation of one reference. Never copy a reference's people, logos, or text. The skill names GPT Image 2.6 Sunburst at quality high, and says to check the models list for a newer GPT Image model. It says to read the craft reference before writing pages. That craft page was not read in this pass.

- Check: Type runs behind the subject, evenly spaced, and never opens a gap in a word.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3097
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-hero-mockups/SKILL.md

### m620 Poster ideas, read

The picture is the poster, and the image is only as good as the idea behind it.

Source sentence: The poster ideas page says the picture is the poster, and the image is only as good as the idea behind it.

Collect the subject's world from real sources: the name, the logo, the founder's signature object, the product, the words, the material, the heritage, the story right now, and the culture around it. Write at least 20 one-line ideas, covering at least six moves. The good idea is usually past the first ten. Every idea needs a second step: the first step finds the company's thing, and the second step makes it say something. Score each idea 1 to 5 on instant, only them, surprise, story, makeable, and beautiful. Keep the three with the highest lowest score. An idea with a 1 anywhere is out. Then subtract every object, colour, and effect the idea survives without. Finance clip art always loses. Never mock a tragedy. When the company's world is thin, go to the material and the words.

- Check: Write at least 20 one-line ideas, covering at least six moves.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3108
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-create-posters/references/ideas.md

### m621 Poster system, read

The poster system page sets the canvas at 2520 by 3360 pixels, 3:4 portrait.

Type is one face, one size, and one weight: Inter Display, weight 580, 24 CSS pixels, line height 30 pixels, tracking -0.018em. There is no headline unless the words are the art or the user asked for a title. The logo stays at 3:1 or more against the ground, and 4.5:1 for a badge with fine lettering. Logos are real files, never drawn. Brand colours come from the subject's own site or brand page. Words the user gave are set exactly, three lines a block at most, each line under 24 characters. Event posters use a lockup and two short sentences, and only when asked. Each line stays under 24 characters. A quarter and its year stay on one line. Film grain is for photographs and dark grounds, paper grain for flat colour, and no grain for clean CGI on pure black. The page says the numbers were measured from Quartr's 2026 poster files. The create-graphics skill e3054 said the default poster sheet is 1214 by 2048. This page's canvas is 2520 by 3360. Those sizes disagree.

- Check: Logos are real files, never drawn.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3109, e3054
- Disagrees with: m566, m628
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-create-posters/references/system.md

### m622 Poster swipe file, read

The poster swipe page lists 22 Quartr posters, picked 19 Nov 2026. Study them, never copy one, never give one to an image model, and never redistribute them.

Source sentence: The poster swipe page lists 22 Quartr posters, picked 19 Nov 2026.

Study them, never copy one, never give one to an image model, and never redistribute them. Each poster is one move from the company's own world, never from finance. The NVIDIA poster kept only the jacket on a coat rack, after about 25 versions. The page says the story picks the subject, a quiet metaphor beats a literal joke, effects are not ideas, and the picture is subtracted until it asks a question. The run uses one subject or one pattern, the brand's own colours, almost no type, and a print finish. A wink, never a sneer.

- Check: Study them, never copy one, never give one to an image model, and never redistribute them.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3110
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-create-posters/references/swipe.md

### m623 Poster pictures, read

The poster pictures page names five media: photograph, print or painting, pixels or halftone or dither, type as image, and collage.

The page says gen defaults to GPT Image 2.6, and that a side-by-side gave it the most photographic results. Run at least four at draft size. Image models ignore sizes in the prompt, so ask for the composition in words. Zoom out before grading the colour, and grade last. Write the prompt like a photographer's shot list: kind of picture, subject, set, named light, camera and film, composition with room for the logo, and mood in three words at most. Light the ground, never fill it. Never generate a real person's face or body. Use their signature object, an anonymous figure, or a licensed photo treated as a print. Reject plastic surfaces, melted detail, text inside the picture, light that does not agree, and a subject too small to read at phone size. The one detail the idea depends on must read at 300 pixels wide.

- Check: Run at least four at draft size.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3111
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-create-posters/references/pictures.md

### m624 Hero mockup craft, read

The best heroes share one big subject, a light you could name, an accent that comes from the subject, and a material field. Choose the type system from what the brand sells.

Source sentence: The hero mockup craft page says the best heroes share one big subject, a light you could name, an accent that comes from the subject, and a material field.

Choose the type system from what the brand sells. The headline belongs to the subject. Type behind the subject is set first, then hidden, with even spacing and no gap opened for a head. The subject may hide one letter, never more. Layouts are left-headline, word-behind, split, centred, vertical, and macro. At most half a batch shares one layout. The two regular colours are one dark and one light, at least 0.4 apart in OKLCH lightness. The accent is at least 80 percent of the chroma its hue can reach, 120 to 180 degrees from the other two colours, 75 degrees at the minimum. The field stays at most 55 percent of the accent's chroma. The accent covers 15 to 30 percent of the frame. Name one light setup. Never leave a flat digital field. Small type reaches APCA Lc 60. A letter hidden by accident, a catalogue shot, and a field as loud as the accent are tells. The colour principles page e3083 gave the same 0.4 lightness gap and the 120 to 180 degree accent distance.

- Check: The subject may hide one letter, never more.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3112, e3083
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-hero-mockups/references/craft.md

### m628 Cover poster rules, read

The default sheet, when nothing is said, is 1080 by 1440.

Source sentence: The cover poster page says the default sheet, when nothing is said, is 1080 by 1440.

A tall poster is 1214 by 2048. The second-largest thing on the sheet is at most 60 percent of the peak's area. One calm field keeps at least 25 percent of the sheet. Picture and headline meet once, and one is clearly in front. A cut-out hides 10 to 25 percent of one word, and every letter still reads. Never a tangent: overlap by at least 8 percent of the headline's height, or clear by 3 percent of the width. Margins are 4 to 6.5 percent of the width, one value on all four sides. Two alignment lines, never three. A cover carries 15 to 35 words, and a tall sheet 45 at most. Every word is checkable. Never set the archive's caption as the headline. Facts and credits have a cap height of 1.3 to 2.2 percent, with a floor of 1.2 percent. The stock comes from what the picture is. The create-graphics skill e3054 said that with no size named, the default poster sheet is 1214 by 2048, or 1080 by 1440 for Instagram. This page makes 1080 by 1440 the default when nothing is said. Those defaults disagree. The poster system page says its canvas is 2520 by 3360. That size also disagrees.

- Check: One calm field keeps at least 25 percent of the sheet.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3116, e3054
- Disagrees with: m566, m621, m634
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/poster.md

### m629 Neo-Swiss look, read

The sheet is one photograph or a grainy gradient, one grotesk headline stating the fact the photograph proves, a few lines copied from the record, and one hot colour. Write ten facts or more, each with its source, never from memory.

Source sentence: The neo-Swiss look page says the sheet is one photograph or a grainy gradient, one grotesk headline stating the fact the photograph proves, a few lines copied from the record, and one hot colour.

Write ten facts or more, each with its source, never from memory. Keep the idea line that could only be this subject. Never a gradient with a slogan on it. One colour besides black and paper. Ink is oklch 0.17 to 0.19, paper is #E8E5DC, and bone is #EDE9DF. Never #000 or #fff. Black type needs a field of lightness 0.62 or more, and bone type 0.45 or less. Between the two, no type. Gradient grain stays between 0.08 and 0.1. One margin is 5.3 percent of the width. Small type is never under 2.4 percent of the width. A poster carries 20 to 45 words. Never translate Japanese yourself. Never add a mark without a job, and never the stock set of crosshair, rings, globe, and barcode. The watched neo-Swiss poster e2916 added crosshairs and coordinates. This page says never the stock crosshair. Those rules disagree. The watched steps e2630 numbered a poster 02. This page says never a serial 01 that counts nothing. Both stay. The pictures page neo-swiss-pictures.md was not read in this pass. The page also says never give a reference image to an image model.

- Check: Write ten facts or more, each with its source, never from memory.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3117, e2916, e2630
- Disagrees with: m260, m428, m635
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/neo-swiss.md

### m630 Grainy gradient look, read

The light is the whole picture, and one thing it does to the words says the subject.

Source sentence: The grainy gradient look page says the light is the whole picture, and one thing it does to the words says the subject.

The picture is only colour. One soft field covers 47 to 76 percent of the sheet, with no object, figure, photograph, icon, or hard shape. One core, once: a red-orange at hue 28 to 34, or a magenta at hue 357. The core sits at lightness 0.47 to 0.64. Never a white-hot centre. Never level stripes or a plain top-to-bottom ramp. A calm ground covers 15 to 23 percent of the sheet. The grain is faint and fine, sigma 3 to 5. The page says that grain range is a judgment from one file and those critics, not a measure of the set. The title is the name alone, at most about 16 characters. Never a mask, fade, blur, or smear on a letter. Never a display word whole between margins. The watched grainy-gradient steps e2628 started with a black shape and a Gaussian blur, and did not show a separate grain control. This page draws the field and puts grain on it. Those recipes disagree. The page cites words-sets-checks.md. That page was not read in this pass.

- Check: Never a white-hot centre.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3118, e2628
- Disagrees with: m258
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/grain-gradient.md

### m637 Stamp object, read

Decide the issue first: engraved, plate, gravure, diecut, or foil.

Source sentence: The stamp page says decide the issue first: engraved, plate, gravure, diecut, or foil.

Two stamps in one job never share an issue unless they are cells of one set. A single stamp covers 33 to 42 percent of the canvas. Teeth are 11 to 24 across the short side. Paper is never screen white. An edge clears the art by 5 percent of the frame's width or cuts through its mass. A tip is never cut. At most two corners carry type. Nothing on a single stamp is set under 12 pixels. A stamp carries 10 to 45 words. Never a real postal authority's name. A postmark has a date and runs off the stamp's side or over the picture's edge. The page says the numbers were measured on fifteen reference stamps and then corrected by blind judges. The botanical plate note e3072 said paper is #F3EAD9 to #EFE5D2. This page gives that same range to the plate issue.

- Check: Two stamps in one job never share an issue unless they are cells of one set.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3125, e3072
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/stamp.md

### m638 Stamp steps, read

Write three one-line ideas before touching a file.

Source sentence: The stamp steps page says write three one-line ideas before touching a file.

A picture with teeth and a slogan is a mockup. Read the look's reference for the picture, palette, faces, and words, then use these steps for the object. The picture covers 55 to 70 percent of its frame. On a single stamp in ink, make one move a tidy template would not. One finish a stamp. Never let an image model draw type, values, or perforations. Never put a real postal authority's name on a stamp. Never use pure black or pure white. If no agent is available, compare the stamps yourself and say the comparison was not blind. The words, sets, and checks page said never answer a blind check yourself. This page allows a comparison you made yourself, labelled as not blind. Both stay. The words, sets, and checks note is e3122.

- Check: Never let an image model draw type, values, or perforations.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3126, e3122
- Disagrees with: m634
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/stamp-steps.md

### m639 Neo-Swiss pictures, read

The image model makes this look's picture, and the person's own photograph comes first.

Source sentence: The neo-Swiss pictures page says the image model makes this look's picture, and the person's own photograph comes first.

The model makes the plain black-and-white photograph. The kit makes every treatment. Never ask the model for a photocopy, a cut-out, a grade, a tint, a halftone, or a heavy grain. Make three and keep one. A generated photograph has no record of its own, and no fact is read off the picture. The page says the request order is untested until a run uses it, and it reports 5 takes on 10 Dec. With no image model, search two sources, download three candidates, and keep one. A found photograph is public domain or CC0. Always pull three candidates. The page says about one in three survives a look at 100 percent. Where the record and the picture disagree, the picture wins. Where the record disagrees with itself, print no year.

- Check: Never ask the model for a photocopy, a cut-out, a grade, a tint, a halftone, or a heavy grain.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3127
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/neo-swiss-pictures.md

### m640 Halftone poem look, read

The halftone poem page calls this look a vintage editorial poster: a sunlit colour photograph that hazes into warm ivory paper, one giant serif word behind the subject, two typed couplets, and the original photo in the corner labelled ORIGINAL.

The word is 4 to 6 letters. The poem is two couplets, lower case. The sheet's photograph is the original made again closer, re-posed, and warmer. Never the original enlarged. The word is DM Serif Display, packed, 91 to 99 percent of the width. The poem is Courier Prime. Never a speckled word, and never a blue, yellow, ochre, or brown ink. Never flat noon light. The watched halftone poem poster e2922 said add a halftone fade. This page says the photograph hazes through soft specks, and never dots in rows or crisp dots on bare paper. Those recipes disagree. The pictures page halftone-poem-pictures.md was not read in this pass.

- Check: Never the original enlarged.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3128, e2922
- Disagrees with: m434, m681
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/halftone-poem.md

### m641 Sports poster look, read

The sports poster page calls this look a motion blur sports poster: one athlete mid-move, smeared by a slow shutter, graded like film, with small white paperwork printed into the photograph. Choose one layout: corners, foot, column, or form.

Source sentence: The sports poster page calls this look a motion blur sports poster: one athlete mid-move, smeared by a slow shutter, graded like film, with small white paperwork printed into the photograph.

Choose one layout: corners, foot, column, or form. Never mix two. 77 to 88 percent of the sheet stays bare photograph. Type and marks are white. Data uses Martian Mono at width 112.5 percent, cap 0.84 percent of the width. This page says its small-type sizes win over the shared small-type floors. Never a lit, readable face. Never a real brand, a real athlete, or a real person's face. Never give an image model a reference image. The watched sports formula e2923 said add sharp typography and a giant title. This page says never type laid crisp on the photograph, and some layouts have no giant numeral. Those recipes disagree. The pictures page sports-micrographics-pictures.md was not read in this pass.

- Check: Never mix two.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3129, e2923
- Disagrees with: m435
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/sports-micrographics.md

### m642 Botanical poster, read

A sheet shows the subject two to three times larger than a stamp.

Source sentence: The botanical poster page says a sheet shows the subject two to three times larger than a stamp.

Refuse a plate whose subject is under 1,400 pixels across. Compose as hung, break out, lines on dark, full bleed, or a wide subject. Never shrink a dense plate to make it fit. The plant hides 10 to 25 percent of one word of the title. Never type under a multiplied plate without the paper-coloured knock. Never foil on a colour plate. The title is one family, from the plate's date. The watched botanical poster e2914 put a pale blue panel behind the plant and let the flowers break out. This page's break-out branch uses a pale panel and a plant that crosses the panel's top edge. The page also adds hung, lines on dark, and full bleed. Both stay. The botanical pictures page was not read in this pass.

- Check: Never shrink a dense plate to make it fit.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3130, e2914
- Disagrees with: m426
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/botanical-poster.md

### m643 Space age look, read

Find the number before the picture. One photograph, one second ink taken from the subject, and the record's words.

Source sentence: The space age page says find the number before the picture.

One photograph, one second ink taken from the subject, and the record's words. A poster takes a dark sheet or paper and a box. Never cut a subject out and float it on a flat colour. The press is teletype, letterpress, or offset. Never flip or rotate the frame. Never a second hot colour, and never pure black or pure white: the sheet is #101114 and the light ink is bone. Never chrome lettering, rainbow stripes, a mission patch, a glow, a lens flare, or stars added to a frame that has none. Never NASA's insignia, logotype, or seal. Never a generated astronaut. 15 to 35 words. The watched space age poster e2917 made the photo fill the poster, set a wide heavy title, made the cord gold, and put the facts in a typewriter font. This page assigns a typewriter face only to the teletype press, and it allows other presses. Both stay. The pictures page space-age-pictures.md was not read in this pass.

- Check: Never cut a subject out and float it on a flat colour.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3131, e2917
- Disagrees with: m429
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/space-age.md

### m644 Magazine cover look, read

One person's polished studio portrait is run through one heavy treatment and shown again in clean, hard-edged boxes, with one deep colour on frames, tabs and marks.

Source sentence: The magazine cover page says one person's polished studio portrait is run through one heavy treatment and shown again in clean, hard-edged boxes, with one deep colour on frames, tabs and marks.

The title is the cover's theme, never a magazine's name: this look has no masthead. No issue number, price or date. Every cover takes one build: the window, the cut-up, the profile, the grid, or the cut-out. Never an outline across the head or the hair. The photograph never appears once, untouched. One added hue or none. The title's cap is 10 to 25 percent of the width, or 4 to 8 percent. Never a real person who did not agree, and never a newsstand cover.

- Check: The title is the cover's theme, never a magazine's name: this look has no masthead.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3132
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/magazine-cover.md

### m645 Supergraphics look, read

One device of flat stripes at wall scale, in a stepped warm spectrum, runs off the sheet as paint runs round a corner.

Source sentence: The supergraphics page says one device of flat stripes at wall scale, in a stepped warm spectrum, runs off the sheet as paint runs round a corner.

One device a sheet, and it is the picture. Every stripe leaves the sheet. A band is 24 to 40 percent of the sheet's width. Stripes neighbour each other in the table's order, and each is one flat ink. No cool ink. No type on the stripes. Never a gradient, a glow or a photograph. Never stripes in a box. The faces are of 1968 to 1985. Never a false date.

- Check: Never a gradient, a glow or a photograph.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3133
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/supergraphics.md

### m646 Tech spec look, read

The thing's name is stacked giant in a drawn face and its code set giant somewhere else.

Source sentence: The tech spec page says the thing's name is stacked giant in a drawn face and its code set giant somewhere else.

Flat panels of one saturated accent cross each other and the type. The fine print is capitals, units too, at capitals 0.5 to 0.9 percent of the width, under the shared small-type floors. The margin is 24 pixels. Never a masthead. Never the machine seen through: that is an X-ray poster. The watched tech spec poster e2920 added four white diamonds in the top left. This page's marks are dot clusters, triangles, corner brackets, a hatch bar, a plus, and hairlines on a dark sheet. Those marks disagree.

- Check: Never a masthead.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3134, e2920
- Disagrees with: m432
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/tech-spec.md

### m647 Fusion, read

Find the one thing that already belongs to both looks, and build the poster on it.

Source sentence: The fusion page says find the one thing that already belongs to both looks, and build the poster on it.

The hinge is drawn, never written. The hinge and what it joins take 50 percent of the sheet's height or more. Two sources share a sheet as inks on one paper, never as a scene. Never a photograph inside a painting's space. Design it at 320 pixels wide first. The watched combine-two-styles note e2925 said find one thing both styles already share. This page adds that a look and a material is the look's reference, then finishes.md, and is not a fusion. The watched shape-and-material note e3011 said to take the shape from one aesthetic and the material from another. Those recipes disagree about a material. Both stay.

- Check: The hinge is drawn, never written.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3135, e2925, e3011
- Disagrees with: m437, m523
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/fusion.md

### m648 Fusion looks, read

The fusion looks page gives a card for five looks a fusion borrows and that have no page of their own: old masters, colour woodblock prints, 19th-century display type, sports photographs, and the instrument layer.

A look that has since gained a reference of its own outranks its card. A colour woodblock print stays in its own colours, never as one ink. A sports photograph is full bleed, and the athlete is 45 percent of the sheet's height or more. An instrument mark starts from a line or a point the picture has, and measures it in a unit it names. Hairlines are 2 to 3 pixels. Labels have capitals 20 pixels or more.

- Check: A colour woodblock print stays in its own colours, never as one ink.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3136
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/fusion-looks.md

### m649 Ethereal look, read

A night photograph is built from several and graded to one hue, and one subject gives off the only light and falls on what is nearest it.

Source sentence: The ethereal page says a night photograph is built from several and graded to one hue, and one subject gives off the only light and falls on what is nearest it.

The picture is built, never one plain photograph. Never light from the scene. The small type is Helvetica, white at full strength, never Arial. Never a big typeset headline. A script sits across the ghost word or across detail, never alone in empty space. The watched ethereal poster e2919 put a script typeface at the top and a giant faded word. This page allows a ghost word only when it is broken or upside down and crossed by other things. The watched inverted-hair poster e3003 used Bodoni, dust and scratches. This page allows a small Bodoni block and one or two textures, each in one region. Both stay.

- Check: The picture is built, never one plain photograph.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3137, e2919, e3003
- Disagrees with: m431, m515
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/night-glow.md

### m650 Editorial brutalism look, read

The sheet is tiled edge to edge into hard rectangles.

Source sentence: The editorial brutalism page says the sheet is tiled edge to edge into hard rectangles.

Two or more black-and-white photographs butt blocks of flat black type in one grotesk on neutral white paper. One big move plays across the grid. The paper is #fefefe, never cream. Never a barcode, a ruler or a spec line. The watched editorial brutalism poster e2918 repeated the photo 3 times, inverted one, graded a purple field, and added event details and a barcode. This page allows a frame shown twice as a negative, and at most one clean accent, and it bans the barcode. Those recipes disagree.

- Check: The paper is #fefefe, never cream.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3138, e2918
- Disagrees with: m430
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/editorial-blocks.md

### m651 X-ray poster look, read

Show one mechanism doing one job, never a whole humanoid.

Source sentence: The X-ray poster page says show one mechanism doing one job, never a whole humanoid.

The sheet is #0a0a0b, never flat and never #000. The one colour is safety orange #ff5512. Find the one number, and light the joint that makes that figure. A NAME sheet fits the name to both margins. Orange marks where the eye should go, and nothing orange is decoration. Never a second colour. Never a person in the picture. Never a weapon, a soldier or a flag the person did not ask for.

- Check: The X-ray poster page says show one mechanism doing one job, never a whole humanoid.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3139
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/hard-tech.md

### m652 Utilitarian design look, read

The sheet is the paperwork of a works: cream grid paper, black and safety orange, one giant piece of type, squared mono rows, and one drawing made of bars or one line.

Source sentence: The utilitarian design page says the sheet is the paperwork of a works: cream grid paper, black and safety orange, one giant piece of type, squared mono rows, and one drawing made of bars or one line.

No picture. The grid is 24 cells across, with one cell of margin. Black is #161513, never #000. Cream #dccfad is the default ground. Never a photograph, a render, a generated image or a gradient. Never hazard stripes, chevrons, corner ticks or registration crosses. Never a flag, an eagle, a weapon in use or a uniform. The sheet states one fact, a state or a number, and never a mission statement.

- Check: Black is #161513, never #000.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3140
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/american-dynamism.md

### m653 Soft focus look, read

One photograph of nature is thrown out of focus until it becomes the sheet's colour.

Source sentence: The soft focus page says one photograph of nature is thrown out of focus until it becomes the sheet's colour.

This page is the screened way: a screen of small white squares and hairline contour lines, with a light grotesk set large. The bare way is soft-focus-bare.md. Defocus is 0.026 to 0.035 of the width. Dots are white squares, bigger where the photograph is brighter. Never a sharp photograph, two photographs, or a photograph of a person. Never a gradient a computer made. Glass only when the idea has one, and never smaller than 40 percent of the width.

- Check: Never a sharp photograph, two photographs, or a photograph of a person.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3141
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/soft-focus.md

### m654 Soft focus bare way, read

One photograph of nature is thrown out of focus, with film grain and one small white thing dead centre.

Source sentence: The bare way of soft focus says one photograph of nature is thrown out of focus, with film grain and one small white thing dead centre.

Nothing else lies over the photograph. Daylight is swept by a slow shutter or thrown out of focus. The dark ground is the last light after sunset, with one white line drawing and no words. Never a person, a building or a product. Never a dot screen, contour lines or glass: those are the screened way. A sweep keeps some edges sharp across its streaks.

- Check: Never a person, a building or a product.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3142
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/soft-focus-bare.md

### m655 Bitmap poster look, read

One photograph is printed as a grainy photograph in one pale tint's own dark ink, on cold white paper ruled edge to edge with pale hairlines.

Source sentence: The bitmap poster page says one photograph is printed as a grainy photograph in one pale tint's own dark ink, on cold white paper ruled edge to edge with pale hairlines.

A line never stops for type. Every sheet has a second layer beside the picture. The paper is #FDFDFC, never cream. Never a clean 45-degree dot lattice as the whole picture. Never a bare third of the sheet. Never wit, puns or wordplay.

- Check: A line never stops for type.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3143
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/bitmap-editorial.md

### m656 Visible grid look, read

The layout's own grid is drawn on the sheet, and every word and photograph is placed on its lines and cut by them.

Source sentence: The visible grid page says the layout's own grid is drawn on the sheet, and every word and photograph is placed on its lines and cut by them.

One ink, #151515, on white or pale grey paper. Never a second colour, not even one red square. Never a blueprint. The lines run through the giant type. Never a title kept on clear paper. No margin kept all round. A photograph, when there is one, is greyed back so black type reads across it.

- Check: Never a second colour, not even one red square.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3144
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/construction-grid.md

### m657 Experimental poster look, read

One photograph, most often a person shown only in part, is pushed through one hard treatment, on clean flat ground, with one short line of feeling said once.

Source sentence: The experimental poster page says one photograph, most often a person shown only in part, is pushed through one hard treatment, on clean flat ground, with one short line of feeling said once.

One treatment, two at most. The type or a flat part lies on the picture. Never #000. Never texture laid over the sheet. Never a night composite whose one subject is its only light: that is the ethereal look. Never hairlines ruled across the sheet: that is the bitmap poster.

- Check: Never #000.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3145
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/experimental-poster.md

### m658 Fragmented photography look, read

One calm daylight photograph of one thing alone breaks into small upright rectangles that thin out into its own sky.

Source sentence: The fragmented photography page says one calm daylight photograph of one thing alone breaks into small upright rectangles that thin out into its own sky.

Only the subject is cut, and it still reads whole. 25 to 35 upright rectangles. Never ask the image model for the fragments. The title is two words in high-contrast didone capitals. Never torn paper. Never a studio portrait with frames.

- Check: Never ask the image model for the fragments.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3146
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/fragment-photography.md

### m659 Industrial sci-fi look, read

The sheet is a machine's operating screen, printed.

Source sentence: The industrial sci-fi page says the sheet is a machine's operating screen, printed.

One giant code in Chakra Petch Bold, one light carrot orange #FF973E, and opaque neutral-grey panels. The ground is #161616. Dead flat: no grain, glow or gradient. Never the X-ray poster's safety orange #FF5512. Never tech spec's see-through panels. Codes sit under the shared furniture floor, and this page's numbers win.

- Check: Never the X-ray poster's safety orange #FF5512.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3147
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/industrial-tech.md

### m660 Duotone anime look, read

One drawn face of an original character is pushed through a hard cut into one hue and a charcoal, and its silhouette breaks into the series' name. Never a real series' name, characters or art.

Source sentence: The duotone anime page says one drawn face of an original character is pushed through a hard cut into one hue and a charcoal, and its silhouette breaks into the series' name.

Never a real series' name, characters or art. Never a plain grotesk title set crisp. One grain runs through every ink. No wear layer. Never neon or a glow.

- Check: Never a real series' name, characters or art.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3148
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/one-hue-anime.md

### m661 Line and spectrum look, read

One constructed object is built of ruled hairlines of one weight and flat hard-edged inks, with the spectrum laid down in printed steps round the printer's wheel.

Source sentence: The line and spectrum page says one constructed object is built of ruled hairlines of one weight and flat hard-edged inks, with the spectrum laid down in printed steps round the printer's wheel.

No photograph and no generated picture. Never a headline. The largest line is 0.027 to 0.075 of the width. Never the rainbow of screen hues. The black #141412 is never one value. Japanese gothic carries the title and the facts.

- Check: Never a headline.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3149
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/line-and-spectrum.md

### m662 Photo doodle look, read

A colour travel photograph stops at a clean cut along its own lowest row of things, and one tiny pen-drawn person uses something in it for a second job. Never a straight cut.

Source sentence: The photo doodle page says a colour travel photograph stops at a clean cut along its own lowest row of things, and one tiny pen-drawn person uses something in it for a second job.

Never a straight cut. The caption is the only type: one short handwritten sentence of 4 to 7 words. The person stands 7 to 11 percent of the short side. Nothing on the bare cream paper but the drawing and the caption.

- Check: Never a straight cut.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3150
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/second-world.md

### m663 Torn paper poster look, read

One face, large and close, is torn through the eyes and put back wrong.

Source sentence: The torn paper poster page says one face, large and close, is torn through the eyes and put back wrong.

Real torn paper shows a grey core on one edge and a contact shadow. One break, through the eyes. Never several framed photographs. Never a scrapbook. Never a real person's face or name. The title lies on the collage, not beside it.

- Check: Never several framed photographs.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3151
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/torn-portrait.md

### m664 Spectrum gradient look, read

One big light runs the whole spectrum from a hot edge through a pale, near-white core into blue and violet, cut by one steep edge.

Source sentence: The spectrum gradient page says one big light runs the whole spectrum from a hot edge through a pale, near-white core into blue and violet, cut by one steep edge.

No picture but the light, drawn by light.py. Never a picture from an image model. Never a light without yellow. The type is one dense block of real facts, or almost nothing. Never mono. These sizes win over the shared floors.

- Check: Never a picture from an image model.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3152
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/spectrum-glow.md

### m665 Brutalist typography look, read

A phrase of one to three words is built wall to wall, and a black-and-white photograph does what the words say, outside the phrase's own trade.

Source sentence: The brutalist typography page says a phrase of one to three words is built wall to wall, and a black-and-white photograph does what the words say, outside the phrase's own trade.

One saturated spot ink. A heavy kanji gloss and a ruled mono cell. Never a picture of type, a type case, a press or a printer's tool. Never letters that touch. Never clean or unworn letters.

- Check: Never a picture of type, a type case, a press or a printer's tool.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3153
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/type-collage.md

### m666 Magazine cover pictures, read

The image model makes a polished studio portrait in colour, and cover.py makes every treatment.

Source sentence: The magazine cover pictures page says the image model makes a polished studio portrait in colour, and cover.py makes every treatment.

Soft, large light, a plain seamless backdrop, retouched skin that keeps its pores, sharp, no grain. Never generate a real person, or anyone who looks like one. One photograph a cover. More frames of a generated person come from an edit of that photograph. Never run that edit on a real person's photograph.

- Check: Never generate a real person, or anyone who looks like one.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3154
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/magazine-cover-pictures.md

### m667 Tech spec pictures, read

The model makes the plain picture of one kind: a line drawing, a photograph of the subject's world, or the object on black.

Source sentence: The tech spec pictures page says the model makes the plain picture of one kind: a line drawing, a photograph of the subject's world, or the object on black.

The look's tools make the fade, the ghost, the window and the grain. Never ask the model for a fade, a grain, a glow, a blueprint's blue, a frame or a cut. The object is cropped, never whole in an upright frame. A real subject's parts may be wrong: print no count read off the picture.

- Check: Never ask the model for a fade, a grain, a glow, a blueprint's blue, a frame or a cut.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3155
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/tech-spec-pictures.md

### m668 X-ray poster pictures, read

The model makes one mechanism seen through, never a whole humanoid, and names the one or two joints the sheet is about.

Source sentence: The X-ray poster pictures page says the model makes one mechanism seen through, never a whole humanoid, and names the one or two joints the sheet is about.

xray.py turns every warm glow to the one orange and takes the colour out of everything else. For a set, ask once for the whole mechanism and crop each sheet's part from that one picture. The orange sheet's photograph is one part on a seamless safety-orange backdrop.

- Check: The X-ray poster pictures page says the model makes one mechanism seen through, never a whole humanoid, and names the one or two joints the sheet is about.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3156
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/hard-tech-pictures.md

### m669 Soft focus pictures, read

The model makes the plain photograph, sharp, and ground.py makes the defocus, the dots, the lines and the grain. Never ask the model for blur, bokeh, soft focus, haze, a glow, grain, dots or lines.

Source sentence: The soft focus pictures page says the model makes the plain photograph, sharp, and ground.py makes the defocus, the dots, the lines and the grain.

Never ask the model for blur, bokeh, soft focus, haze, a glow, grain, dots or lines. Never the look's own words in the request. One flower colour against what is behind it. Three to six big shapes, each a tenth of the sheet or more. Never a person, a building or a product.

- Check: Never ask the model for blur, bokeh, soft focus, haze, a glow, grain, dots or lines.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3157
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/soft-focus-pictures.md

### m670 Torn paper pictures, read

One photograph of one invented face is the picture, and tear.py makes every tear, print and softness. Never a neutral headshot on a plain wall.

Source sentence: The torn paper pictures page says one photograph of one invented face is the picture, and tear.py makes every tear, print and softness.

Never a neutral headshot on a plain wall. The face spans about two thirds of the frame's width. Never a real person by name or likeness. Never ask for a collage, tears or a poster. An engraved face is found, not made.

- Check: Never a neutral headshot on a plain wall.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3158
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/torn-portrait-pictures.md

### m671 Bitmap poster pictures, read

The model makes the plain photograph of the theme's most literal sign, and bitmap.py makes the print.

Source sentence: The bitmap poster pictures page says the model makes the plain photograph of the theme's most literal sign, and bitmap.py makes the print.

The model makes no treatment. The picture is the photograph's own tones in the tint's picture ink, never a clean dot lattice as the whole picture. Never error diffusion. Grain is always on. A second picture prints the same way, each cell its own crop.

- Check: The picture is the photograph's own tones in the tint's picture ink, never a clean dot lattice as the whole picture.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3159
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/bitmap-editorial-pictures.md

### m672 Editorial brutalism pictures, read

Every picture is a black-and-white photograph of people or things seen close, caught in the act.

Source sentence: The editorial brutalism pictures page says every picture is a black-and-white photograph of people or things seen close, caught in the act.

The model makes the plain photograph. editorial-blocks.js makes the ink, the tone, the grain and the negative. A photograph that meets a black block is light or mid-grey along that edge. A generated picture takes white 0.85 and black 0.02 from the start, because the model's lights stop short of paper.

- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3160
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/editorial-blocks-pictures.md

### m673 Experimental poster pictures, read

The model makes the plain photograph, and treat.py makes every treatment. Never ask the model for a burn, a tint, a cut-out or a blur.

Source sentence: The experimental poster pictures page says the model makes the plain photograph, and treat.py makes every treatment.

Never ask the model for a burn, a tint, a cut-out or a blur. The grain is the photograph's own, because this look lays none in code. Name a calm field with its own surface, never plain, smooth, even or empty by itself. Never a fall, a weapon, or a child in a bath, a bed or swimwear.

- Check: Never ask the model for a burn, a tint, a cut-out or a blur.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3161
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/experimental-poster-pictures.md

### m674 Visible grid pictures, read

One black-and-white photograph of the subject's own world is greyed back until black type reads across it.

Source sentence: The visible grid pictures page says one black-and-white photograph of the subject's own world is greyed back until black type reads across it.

Only a title on the lines carries one. Never a cut-out, and never geometry drawn on the picture. When the words name one real building, its photograph is the person's or the fallback's: a model's would pass for the real one. The model makes no treatment.

- Check: Never a cut-out, and never geometry drawn on the picture.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3162
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/construction-grid-pictures.md

### m675 Fragmented photography pictures, read

The model makes the plain daylight photograph, and frag.py fits it and cuts the subject. Never from the model: fragments, panes, glass, tiles, a mosaic, type, a border or a frame.

Source sentence: The fragmented photography pictures page says the model makes the plain daylight photograph, and frag.py fits it and cuts the subject.

Never from the model: fragments, panes, glass, tiles, a mosaic, type, a border or a frame. Never give it a picture to fragment. Nothing else is laid over the photograph.

- Check: Never from the model: fragments, panes, glass, tiles, a mosaic, type, a border or a frame.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3163
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/fragment-photography-pictures.md

### m676 Industrial sci-fi pictures, read

The model makes a plain line drawing or a clean render, and never type, numbers, callouts or a title block.

Source sentence: The industrial sci-fi pictures page says the model makes a plain line drawing or a clean render, and never type, numbers, callouts or a title block.

render.py brings a painted orange to the set's hue. lines.py redraws every line at one weight. Nothing else is laid over the picture: no grain, blur, grade, glow or tint.

- Check: The industrial sci-fi pictures page says the model makes a plain line drawing or a clean render, and never type, numbers, callouts or a title block.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3164
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/industrial-tech-pictures.md

### m677 Duotone anime pictures, read

The picture is drawn, never photographed: a manga panel, an anime still, or a pencil sketch of an original character.

Source sentence: The duotone anime pictures page says the picture is drawn, never photographed: a manga panel, an anime still, or a pencil sketch of an original character.

Cropped hard, one eye showing, one hard light from the side. Pushed through a hard cut into 2 to 4 flat tones. Never a whole figure standing in a scene.

- Check: The duotone anime pictures page says the picture is drawn, never photographed: a manga panel, an anime still, or a pencil sketch of an original character.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3165
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/one-hue-anime-pictures.md

### m678 Photo doodle pictures, read

The model makes the travel photograph, and its editor makes the page: the photograph cut along its own row, and the tiny pen person.

Source sentence: The photo doodle pictures page says the model makes the travel photograph, and its editor makes the page: the photograph cut along its own row, and the tiny pen person.

The person's own travel photograph comes first. A real place may be shown. Never a real person. The caption is live type, never in the picture.

- Check: Never a real person.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3166
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/second-world-pictures.md

### m679 Soft focus bare pictures, read

The photograph is nature in daylight, in colour, with mid-tones spread edge to edge and darks and lights kept. Never a person, a building or a product.

Source sentence: The bare way's pictures page says the photograph is nature in daylight, in colour, with mid-tones spread edge to edge and darks and lights kept.

Never a person, a building or a product. A lens only on sky, clouds or foliage. A field or flowers takes a sweep. The person's own photograph comes first. The model makes the plain photograph, and the blur and the grain are made afterwards.

- Check: Never a person, a building or a product.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3167
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/soft-focus-bare-pictures.md

### m680 Brutalist typography pictures, read

The model makes the plain photograph, and photo.py makes the grade, the grain, the ink on one coloured object, and the halftone. Never from the model: type, letters, numbers, signs, logos, a poster, a collage or a frame.

Source sentence: The brutalist typography pictures page says the model makes the plain photograph, and photo.py makes the grade, the grain, the ink on one coloured object, and the halftone.

Never from the model: type, letters, numbers, signs, logos, a poster, a collage or a frame. Never a white ring round a cut-out. The main photograph is 40 to 52 percent of the sheet, and a second crop of the same scene is not used.

- Check: Never from the model: type, letters, numbers, signs, logos, a poster, a collage or a frame.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3168
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/type-collage-pictures.md

### m681 Halftone poem pictures, read

Two pictures of one moment: the ORIGINAL in the corner, and the sheet's photograph made again a step closer and in warmer sun. Never the original enlarged.

Source sentence: The halftone poem pictures page says two pictures of one moment: the ORIGINAL in the corner, and the sheet's photograph made again a step closer and in warmer sun.

Never the original enlarged. The model makes the photographs. The tools make every treatment. Never a real person. The look page e3128 said the photograph hazes through soft specks, and never dots in rows. This page says the tools dissolve the top into the paper through the dots. Those recipes disagree.

- Check: Never the original enlarged.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3169, e3128
- Disagrees with: m640
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/halftone-poem-pictures.md

### m682 Sports poster pictures, read

The model makes the athlete in the move, already smeared by a slow shutter.

Source sentence: The sports poster pictures page says the model makes the athlete in the move, already smeared by a slow shutter.

film.py fits, repairs a crisp body, and grades. Never a lit face. Never a real person. The shutter smears the whole figure along one direction of travel. At most one small part reads firm. This look asks the model for the slow shutter itself, unlike the shared rule that asks for a sharp picture.

- Check: Never a lit face.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3170
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/sports-micrographics-pictures.md

### m683 Space age pictures, read

The model makes the plain photograph, and the tools make every treatment. Never ask the model for grain as a print, a dot screen, a duotone, a glow, stars or a border.

Source sentence: The space age pictures page says the model makes the plain photograph, and the tools make every treatment.

Never ask the model for grain as a print, a dot screen, a duotone, a glow, stars or a border. Never an astronaut. A generated photograph has no record: no frame number, and no date read off the picture. When NASA's pages disagree, print the figure most pages give and say so. The watched space age poster e2917 showed 23 minutes outside. This page says that spacewalk is 21 minutes in the photograph's record and 23 on three other pages. Both figures stay, and the page says to print the figure most pages give.

- Check: Never ask the model for grain as a print, a dot screen, a duotone, a glow, stars or a border.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3171, e2917
- Disagrees with: m429
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/space-age-pictures.md

### m684 Botanical pictures, read

The model makes the plate in its period's process, and the kit makes the crop, the lift and the foil. Never ask the model for aged, tinted or stained paper.

Source sentence: The botanical pictures page says the model makes the plate in its period's process, and the kit makes the crop, the lift and the foil.

Never ask the model for aged, tinted or stained paper. The paper is clean and even. A generated plate has no maker: never pinx., sculp., a maker or a plate number for the picture. The watched botanical poster e2914 added an old paper texture. This page says the paper is clean, and the kit lifts it. Those recipes disagree. Always pull three candidates from a collection. Where the record and the plate disagree, the plate wins.

- Check: Never ask the model for aged, tinted or stained paper.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3172, e2914
- Disagrees with: m426
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/botanical-pictures.md

### m685 Japanese Swiss pictures, read

The model makes the plain colour photograph or the ink painting, and the tools make black and white, the curve, the sky cut, the grain and the sun. Never ask the model for black and white, a sun, a glow or a seal.

Source sentence: The Japanese Swiss pictures page says the model makes the plain colour photograph or the ink painting, and the tools make black and white, the curve, the sky cut, the grain and the sun.

Never ask the model for black and white, a sun, a glow or a seal. A real work the idea is about stays found, never a generated stand-in. A woodblock print stays found. A generated picture has no maker on the piece. The watched Japanese Swiss poster e2915 cropped the mountain in black and white and put a red sun behind the peak. This page says the tools, not the model, make the black and white and the sun.

- Check: Never ask the model for black and white, a sun, a glow or a seal.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3173, e2915
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/japanese-swiss-pictures.md

### m686 Ethereal pictures, read

The model makes the night ground, the second scene and the subject, and glow.py makes every treatment.

Source sentence: The ethereal pictures page says the model makes the night ground, the second scene and the subject, and glow.py makes every treatment.

The ground is a night photograph with no light source in it. A cut-out subject is a photograph on seamless white, never a silhouette. Never a real person. Never a subject drawn in code. At most 4 generated pictures a poster.

- Check: A cut-out subject is a photograph on seamless white, never a silhouette.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3174
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/night-glow-pictures.md

### m711 Clean explainer look, read

The card is the real component and its code on one calm neutral ground, and nothing decorates the card.

Source sentence: The clean look page says the card is the real component and its code on one calm neutral ground, and nothing decorates the card.

The ground is #e6e9ee in the hack-reel card and white in the term card. Never cream, a gradient ground, grain or glow. What points at the change is the mark, the target and the agent cursor, never a colour or a material. When the line is about using software, the subject is that software's own interface, drawn from the real thing. The chrome stays the same on every card of the reel.

- Check: Never cream, a gradient ground, grain or glow.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3199
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/looks/clean.md

### m712 Playful explainer look, read

Every card still teaches its line in the second a phone viewer gets, and also looks like a design studio made it.

Source sentence: The playful look page says every card still teaches its line in the second a phone viewer gets, and also looks like a design studio made it.

Show the real thing first: a real page when the line is about what AI or a product makes, that software's own interface when the line is about using it, a moment people have felt in an app, or else a real-world object that is a pun on the line. Objects are photographed materials, never game icons, except inside a recreated game screen. Each card has one colour family, lit from the object's side, with a cast shadow and grain. No two cards in a row share a colour. A person on the card is Charles, never a stand-in name. One signature move lands by 0.6 seconds and then holds still.

- Check: Objects are photographed materials, never game icons, except inside a recreated game screen.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3200
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/looks/playful.md

### m719 Launch look, read

The kit's defaults are a floor, not a look. Before the style frames, write the ground system, the type voice, and the signature.

Source sentence: The launch look page says the kit's defaults are a floor, not a look.

Before the style frames, write the ground system, the type voice, and the signature. The film shows two grounds at most, plus one full-bleed moment on the accent. One accent marks one word per claim, the key moment in each proof, and the mark, and it stays under 10 percent of any frame. A light accent on a light card is a fill with dark ink, never text. One family is the film's voice, and a headline is never set all in mono. A claim is 10 to 16 percent of the frame's height, and anything the viewer must read is at least 3.5 percent. Rebuild the product's real screens with real copy, never lorem ipsum. Crop close to one control, one line, or one row. Pause anywhere: the frame has one focal point and could be printed.

- Check: A light accent on a light card is a fill with dark ink, never text.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3207
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/references/look.md

### m730 Playful craft, read

Each card is one object and one move, a pun on the principle, and someone could describe the card to a friend in one sentence. Never a UI widget in the After.

Source sentence: The playful craft page says each card is one object and one move, a pun on the principle, and someone could describe the card to a friend in one sentence.

Never a UI widget in the After. When the line is about apps, show the moment in an app people already use, in that app's look, with no logos or mascots. The After says its point in three words or fewer, and some of its words are on screen by 0.3 seconds. One colour family per card, and no two cards in a row share a colour. Two or three cards in 20 stand on cream, never black. Every must-read word passes 4.5 to 1. Each object is lit from its side, with a cast shadow and a contact shadow, and grain covers the card. Rigid things never squash. The move is done by 0.6 seconds, then holds still. The playful look note e3200 already holds the look's own rules, and this page adds the numbers and the reasons.

- Check: Never a UI widget in the After.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3218, e3200
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/playful-craft.md

### m731 Playful flips, read

On a card that flips in place, the interface stays and the object is the cause of the flaw.

Source sentence: The playful flips page says on a card that flips in place, the interface stays and the object is the cause of the flaw.

One key light comes from the upper right, and every shadow falls away from it. The move is the flaw and the fix, not an entrance, and the object stays on screen through the fix. On the change, go forward and pay off on the word. Open at rest. Keep the tag's corner clear. No two neighbours share a hue, a prop, or a product photo. A round uses two critics: a blind reader who sees only the phone sheet, and a craft critic who sees the frames around the change. The page says the first card whose object caused the flaw scored 9 for interest, where the sheet-only cards scored 4 to 5. That score is the page's claim.

- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3219
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/playful-flips.md

### m733 Playful objects, read

Each photographed object is a studio product photograph, never an icon.

Source sentence: The objects page says each photographed object is a studio product photograph, never an icon.

Name real materials and real wear, and keep the light the same across the set, a softbox from the upper right. Never ask for a premium game icon, toy-like, or candy. A second state of an object is made from the first image, so the two match. Look at every object on a mid-colour background, and reject garbled text, an extra part, an opaque background, or a light from another direction. The page says a generation takes about 15 to 35 seconds, and a full set of 20 to 35 objects took under 10 minutes. Those times are the page's claims. The page names the models it used on 22 Nov 2026, and says to pick the model fresh because lineups change.

- Check: The objects page says each photographed object is a studio product photograph, never an icon.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3221
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/playful-objects.md

### m734 3D look, read

Every rule comes with a number measured from twelve reference reels.

Source sentence: The 3D look page says every rule comes with a number measured from twelve reference reels.

A night world is dark, with one warm accent on the subject of the explanation and a cool secondary for time and the system. Captions are 3 to 5 words, median 4, and the fast story reels use 2 to 3 words. The measured caption size is 56 to 70 px, and the page's own checklist says 62 to 70 px. Both stay. The page's kit column sets captions at 66 px, at most 4 words and 24 characters. Those kit defaults stay beside the measured sizes. The Claude editing note e3193 says captions are 2 or 3 words each line. Both stay: the editing note is for his talking-head reels, and this page measured 3D explainers. At most one highlight a chunk, about one chunk in four. The highlight takes the colour that thing has in the world, and a pill uses near-black text. The hook title is on frame 0, 2 or 3 lines, and it stays 1.4 to 4.2 seconds, median 2.4. The title is not the first sentence of the voiceover, and it stays at 9 words or fewer. The measured longest title line is 810 to 960 px wide. The kit headline this page names is 2 to 6 words at 110 to 150 px. Both stay. A hero number holds 0.8 to 2.6 seconds. A long value fills 900 to 930 px of width, a short value goes big, and the cap height never goes below 75 px. The HUD stays in one corner, in the cool secondary, never the warm accent, and it never moves, resizes or changes colour between shots. A label is 44 to 60 px, 1 to 3 words, 30 to 150 px from its anchor, and text that must be read is 40 px or more. At most two labels at once, each on screen 1.5 to 4 seconds. A leader line is rare. Object shots keep only the subject sharp, and world shots stay sharp across the floor. A milky frame is a night world with YAVG above 50, SATAVG above 25, or YHIGH minus YLOW under 55. The page's measured figures are its own measurements of those reels.

- Check: A long value fills 900 to 930 px of width, a short value goes big, and the cap height never goes below 75 px.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3222, e3193
- Disagrees with: m705, m750
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/references/look.md

### m740 Arcade art, read

Every generated image starts from the same style block, so the whole video matches.

Source sentence: The art page says every generated image starts from the same style block, so the whole video matches.

Generated images never carry text that matters: words, numbers, logos and interface are drawn in code. A scene plate has no characters in the foreground and an empty floor for the cast. Screens in a plate are a flat green, and the live interface plays inside them. The Claude critter is drawn in code and needs no generated image. A real person or a real logo is never generated. A real person's photo keeps its credit line. App Store screenshots are references for a rebuild and never go on screen. Open every generated image, and make it again when it has text, a second copy, extra limbs, or mush instead of crisp pixels. A generated clip is for a hero moment only, at most one or two per 30 seconds. The page's costs are dated October 2026 and are its claims.

- Check: Generated images never carry text that matters: words, numbers, logos and interface are drawn in code.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3228
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/references/art.md

### m744 Arcade critter, read

The mascot is drawn in code: flat coral, square eyes, side nubs, four legs, no outline. Use it for every Claude or AI-tool video.

Source sentence: The critter page says the mascot is drawn in code: flat coral, square eyes, side nubs, four legs, no outline.

Use it for every Claude or AI-tool video. For any other topic the host is the pal, its neutral cousin, or a generated character. Every role comes from a prop it holds or wears. Claude's own sessions stay coral and differ by props. Another company's agent may be recoloured. The props library is the set the mascot uses, and a prop the library lacks is generated in the same pixel style, with any label left blank and the text put on in the scene.

- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3232
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/references/critter.md

### m751 3D kit light and props, read

The 3D kit prop rules say white plastic in a night world needs the product light, because the night rig alone makes it read mid-grey.

The product light adds to the rig and does not replace it. A generated model's textures carry baked-in light, so a kit material is preferred unless colour is the point. People are never toys: the hand wears skin, and the head and the ear stay clay because they are anatomical models. A thumb press puts the pad on the glass about 5 percent of the screen's width in from the edge, and the button sits where that press lands. Heroes in a molecule use the pearl style, and crowds use the matte style, because pinpoint highlights multiply into lattices out of focus. A range sphere keeps opacity at 0.2 or less. The circle where two range spheres cross is framed face-on. A scale journey is a chain of shots, because one layer holds detail for about one power of ten. A photo that must look as it does in its file uses the inverse tone map. Glass type reads only against something lit behind it. A mirror clearcoat of 0 makes pinpoint highlights that break into dot grids out of focus. Anything that counts uses tabular figures.

- Check: People are never toys: the hand wears skin, and the head and the ear stay clay because they are anatomical models.
- Use: apply
- Category: Aesthetics
- Evidence: read
- Creator: lemonface0309
- Entries: e3239
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/references/kit.md

## Choose a font

### m266 Vintage fonts, watched

The watched font video lists Editorial New, ABC Arizona, ABC Marist, Concrette, GT Super, and Blazeface for a vintage feel.

This upgrades e232. The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2711, e232
- Supersedes: e232
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7707739823477476614

### m267 Modern serif fonts, watched

The same video lists Tiempos Fine, Reckless, Signifier, Canela, Luperca, and Domaine Display for a modern serif.

This upgrades e233. The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2712, e233
- Supersedes: e233
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7707739823477476614

### m268 Soft serif fonts, watched

The same video lists EB Garamond, Exposure, GT Alpina, Mioya, Tiempos Text, and Lyon Text for a soft serif.

This upgrades e234. The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2713, e234
- Supersedes: e234
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7707739823477476614

### m269 Fun fonts, watched

The same video lists Gautreaux, Hobeaux, Obviously, Absans, GT Maru, and 5by7 for something fun.

This upgrades e235. The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2714, e235
- Supersedes: e235
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7707739823477476614

### m270 AI-looking fonts, part 1, watched

The same video crosses out Inter, Roboto, Arial, Instrument Serif, Fraunces, and Playfair Display as fonts that make a site look AI-generated.

The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2715
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7707739823477476614

### m271 Clean Swiss fonts, watched

The second font video lists ABC Diatype, TWK Lausanne, Switzer, Saans, Areal, and Strichpunkt Sans for a clean Swiss look.

This upgrades e236. The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2716, e236
- Supersedes: e236
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708051831678635265

### m272 Friendly fonts, watched

The same video lists Studio Feixen Sans, PP Mori, Aeonik, Degular, GT Walsheim, and Circular for something friendly.

This upgrades e237. The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2717, e237
- Supersedes: e237
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708051831678635265

### m273 Personality fonts, watched

The same video lists Apfel Grotezk, Aktiv Grotesk, ABC Favorit, Familjen Grotesk, ABC Monument Grotesk, and ABC Oracle for personality.

This upgrades e238. The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2718, e238
- Supersedes: e238
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708051831678635265

### m274 Techy mono fonts, watched

The same video lists ABC Diatype Mono, Söhne Mono, GT America Mono, IBM Plex Mono, Commit Mono, and Departure Mono for a techy feel.

This upgrades e239. The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2719, e239
- Supersedes: e239
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708051831678635265

### m275 AI-looking fonts, part 2, watched

The same video lists Geist, Space Grotesk, Bricolage Grotesque, Instrument Sans, JetBrains Mono, and Space Mono as fonts that make a site look AI-generated, then crosses them out.

It ends by asking viewers to comment fonts for the whole list. The names above are on screen. The video shows the font name and a sample. It does not show a license, size, or pairing.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2720
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708051831678635265

### m276 Butterick font advice

The easiest visible improvement is a professional font, and he advises avoiding goofy fonts, monospaced fonts, most free fonts, and system fonts, especially Times New Roman and Arial.

Source sentence: Butterick says the easiest visible improvement is a professional font, and he advises avoiding goofy fonts, monospaced fonts, most free fonts, and system fonts, especially Times New Roman and Arial.

His system-font page still ranks some system fonts as tolerable, including Charter, Gill Sans, Helvetica, and Palatino. This advice disagrees with later product-UI guides that recommend free fonts such as Inter.

- Use: apply
- Category: Fonts
- Evidence: read
- Creator: matthew-butterick
- Entries: e2593
- Disagrees with: the note names no other method.
- Limit: Read from the public page. The video was not watched.
- Source: https://practicaltypography.com/summary-of-key-rules.html

### m277 Inter for dense UI

FontAlternatives compares Inter, Geist, and Satoshi for product UI.

It recommends Inter for dense, multilingual, or numeric products. The page measures Inter's x-height at 0.546 of the em, Geist at 0.530, and Satoshi at 0.484. At 14 pixels, it says Inter's x is about 7.6 pixels and Satoshi's about 6.8. Inter has an optical-size axis from 14 to 32 and a slashed-zero feature. These measurements are the article's.

- Use: apply
- Category: Fonts
- Evidence: read
- Creator: fontalternatives
- Entries: e2610
- Limit: Read from the public page. The video was not watched.
- Source: https://fontalternatives.com/blog/geist-vs-inter-vs-satoshi-product-ui/

### m278 Tabular figures in tables

Inter, Geist, and Satoshi all have tabular figures, and none turns them on by default.

Source sentence: The same article says Inter, Geist, and Satoshi all have tabular figures, and none turns them on by default.

It recommends font-variant-numeric: tabular-nums wherever digits line up in columns, such as tables, metrics, and prices.

- Use: apply
- Category: Fonts
- Evidence: read
- Creator: fontalternatives
- Entries: e2611
- Limit: Read from the public page. The video was not watched.
- Source: https://fontalternatives.com/blog/geist-vs-inter-vs-satoshi-product-ui/

### m279 Satoshi licence limits

Satoshi is free for commercial use under the ITF Free Font License, and that the licence bars modifying, subsetting, or redistributing the files, including committing them to a public repository.

Source sentence: FontAlternatives says Satoshi is free for commercial use under the ITF Free Font License, and that the licence bars modifying, subsetting, or redistributing the files, including committing them to a public repository.

Inter and Geist are listed as SIL Open Font License. The article says Satoshi's small x-height makes it weaker for small UI text, and better for brand-led headings.

- Use: apply
- Category: Fonts
- Evidence: read
- Creator: fontalternatives
- Entries: e2612
- Limit: Read from the public page. The video was not watched.
- Source: https://fontalternatives.com/blog/geist-vs-inter-vs-satoshi-product-ui/

### m280 Match mono x-height

The article pairs Geist with Geist Mono at the same size, Inter with JetBrains Mono at about the same size, and Satoshi with Geist Mono at about 0.91em so the lowercase heights match.

It says to turn JetBrains Mono ligatures off in UI with font-variant-ligatures: none.

- Use: apply
- Category: Fonts
- Evidence: read
- Creator: fontalternatives
- Entries: e2613
- Limit: Read from the public page. The video was not watched.
- Source: https://fontalternatives.com/blog/geist-vs-inter-vs-satoshi-product-ui/

### m281 Inter font facts

The family is free and open source under the SIL Open Font License 1.1.

Source sentence: The Inter homepage says the family is free and open source under the SIL Open Font License 1.1.

Weights run from 100 to 900. Optical size runs from text to display. The page lists tabular numbers, a slashed zero, and a disambiguation set. For the web it gives a stylesheet at https://rsms.me/inter/inter.css, with Inter as the family and InterVariable when variable fonts are supported. The technical notes list opsz 14 to 32 and wght 100 to 900.

- Use: apply
- Category: Fonts
- Evidence: read
- Creator: rsms
- Entries: e2652
- Limit: Read from the public page. The video was not watched.
- Source: https://rsms.me/inter/

### m282 Skip if you want to avoid an AI look

Part 1: Inter, Roboto, Arial, Instrument Serif, Fraunces, Playfair Display. Part 2: Geist, Space Grotesk, Bricolage Grotesque, Instrument Sans, JetBrains Mono, Space Mono. This rewatch shows those names crossed out on the end card labeled AI slop fonts. The same video also shows Arial in the clean Swiss look row. Both stay.

Source sentence: Part 1: Inter, Roboto, Arial, Instrument Serif, Fraunces, Playfair Display.

Part 2: Geist, Space Grotesk, Bricolage Grotesque, Instrument Sans, JetBrains Mono, Space Mono. This rewatch shows those names crossed out on the end card labeled AI slop fonts. The same video also shows Arial in the clean Swiss look row. Both stay.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e240
- Disagrees with: m465
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708051831678635265

### m283 Small UI type needs a tall x-height

For small interface text, compare x-height before choosing a face from a headline specimen.

Source sentence: Extrapolation from the font comparison and the x-height definition.

NN/g says x-height explains why two faces at the same size look different. FontAlternatives uses that measure to prefer Inter or Geist over Satoshi at 12 to 14 pixels. For small interface text, compare x-height before choosing a face from a headline specimen. Sources: e2606, e2610.

- Use: apply
- Category: Fonts
- Evidence: extrapolated
- Creator: multiple
- Entries: e2622, e2606, e2610
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://fontalternatives.com/blog/geist-vs-inter-vs-satoshi-product-ui/

### m465 Fonts to skip for an AI look, watched

Charles Liu crosses out a row of fonts and says to use them if you want the site to look generated by AI: Geist, Space Grotesk, Bricolage Grotesque, Instrument Sans, JetBrains Mono, and Space Mono.

The same video also shows Arial in the row labeled fonts if you want a clean Swiss look. A later card titled Fonts that don't look AI-made shows a crossed row labeled AI slop fonts: Inter, Roboto, Arial, Instrument Serif, Fraunces, Playfair Display, Geist, Space Grotesk, Bricolage Grotesque, Instrument Sans, JetBrains Mono, and Space Mono. The earlier watch said the part 1 names were not on that card. This rewatch frame shows those names on the card. The earlier note e240 listed the same part 1 and part 2 names. Both the Swiss-look Arial and the crossed Arial stay.

- Use: apply
- Category: Fonts
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2953, e240
- Disagrees with: m282
- Limit: Checked against the video. This rewatch frame shows the end-card font list.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708051831678635265

## Use a tool

### m284 motionsites.ai, watched

The watched tools video shows motionsites.ai as a catalog of 3D and interactive site demos.

Hovering a card plays the animation. This upgrades e241.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2832, e241
- Supersedes: e241
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m285 horizonx.so, watched

The video shows horizonx.so, specifically a glass EXIF carousel whose cards tilt and rotate with the cursor.

This upgrades e242.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2833, e242
- Supersedes: e242
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m286 libraries.dev, watched

The video shows libraries.dev. An image of a red panda dissolves into a pixel mosaic when clicked.

Source sentence: The video shows libraries.dev.

An image of a red panda dissolves into a pixel mosaic when clicked. This upgrades e243. This frame recheck shows a sharp canyon image, then the canyon darkening and breaking into pixels, then a dark pixel mosaic. Later frames show coarse pixels resolving into a pale animal on a mossy branch, then the animal clear with a cursor on the image. The frames do not show the words red panda or a click label. The earlier note says the red panda dissolves into a mosaic when clicked. The frames show the canyon image dissolving into a mosaic, and the animal resolving from pixels into a clear image. Both stay.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2834, e243
- Supersedes: e243
- Disagrees with: the other figure is on this method, and no second method holds it.
- Limit: Checked against the video. This frame recheck shows a canyon image dissolving into a pixel mosaic, then a pale animal resolving from pixels into a clear image. The earlier note says a red panda dissolves into a mosaic when clicked. Both stay.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m287 bencho.dev, watched

The video shows bencho.dev. A heat-map hover lights dots under the cursor, with controls for shape, color, heat, area, softness, and volume.

Source sentence: The video shows bencho.dev.

A heat-map hover lights dots under the cursor, with controls for shape, color, heat, area, softness, and volume. This upgrades e244.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2835, e244
- Supersedes: e244
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m288 boardui.com, watched

The video shows a BoardUI earnings chart. Bars animate when the view switches among Weekly, Monthly, and Yearly.

Source sentence: The video shows a BoardUI earnings chart.

Bars animate when the view switches among Weekly, Monthly, and Yearly. A still frame did not show the address bar, so the domain in the earlier note was not rechecked. This upgrades e245.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2836, e245
- Supersedes: e245
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m289 beui.dev, watched

The video shows beui.dev/components/motion/bookshelf.

Hovering a book slides it out and turns it to show the cover. This upgrades e246.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2837, e246
- Supersedes: e246
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m290 transitions.dev, watched

The video shows transitions.dev. A weather card changes the day, the temperature, and the weather icon.

Source sentence: The video shows transitions.dev.

A weather card changes the day, the temperature, and the weather icon. This upgrades e247.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2838, e247
- Supersedes: e247
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m291 uiarc.dev, watched

The video shows uiarc.dev. A customer galaxy splits into region clusters when Region is selected.

Source sentence: The video shows uiarc.dev.

A customer galaxy splits into region clusters when Region is selected. This upgrades e248.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2839, e248
- Supersedes: e248
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m292 kobra.systems, watched

The video shows kobra.systems. Halftone dots rearrange into a rocket, servers, or a bridge, and the speaker says the components play sound.

Source sentence: The video shows kobra.systems.

Halftone dots rearrange into a rocket, servers, or a bridge, and the speaker says the components play sound. This upgrades e249.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2840, e249
- Supersedes: e249
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m293 evilcharts.com, watched

The video shows evilcharts.com. A radial chart draws itself in, and hovering a ring shows its value.

Source sentence: The video shows evilcharts.com.

A radial chart draws itself in, and hovering a ring shows its value. This upgrades e250.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2841, e250
- Supersedes: e250
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m294 OWL Patch arrangement stencil

Color With Live demos OWL Patch (Session Loader), a Max for Live device in Ableton.

It loads a song arrangement mapped from a real record as empty MIDI clips, not as audio. The caption on screen says there are over 250 soundless arrangements. Section flags shown are intro, breakdown, buildup, drop, mixout, and outro. Tracks are split by part, including kick, clap, hats, shakers, ride, crash, and lead. The user can load the whole song or only one section, such as the drop, then fill the empty clips with their own sounds.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: colorwithlive
- Entries: e327
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/DflelmzA92B/

### m295 Hand distance as a MIDI filter

Teodoro Verdossi shows a second midihand experiment.

A webcam and MediaPipe track both hands while he plays guitar. The script measures pixel distance between the strumming hand and the fretboard hand, then maps that distance to a MIDI CC value from 0 to 127. The CC opens a low-pass filter in the DAW's channel EQ, so lifting the strumming hand brightens the sound and returning it closes the filter. On-screen code uses OpenCV to draw distance, CC, and a Y value. The video does not publish the full script.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: teodoro.verdossi
- Entries: e329
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DhDJ8rLRvjJ/

### m296 Five Blender plugins with Claude

Tiarnan names five tools for 3D work with Claude.

Meta's MapAnything builds a 3D world from a few photos. Blender MCP lets Claude operate Blender for scenes, props, and animations. Tencent's Hunyuan 3D turns one photo into a detailed character. UniRig adds a skeleton so the character can be posed. Poly Haven supplies free textures and lighting. The video shows mock plugin windows and star counts, and asks viewers to comment ANIMATE for the links. The five names are on screen even though the links are offered by DM.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: tiarnan.ai
- Entries: e331
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dg-_O-mCUu8/

### m297 Ten repos for AI game visuals

Cheap-looking AI games come from missing real lighting, physics, and terrain, and names ten repos on screen.

Source sentence: Artem Novitckii says cheap-looking AI games come from missing real lighting, physics, and terrain, and names ten repos on screen.

Wicked Engine, turanszkij/WickedEngine, for ray tracing and lighting. Jolt Physics, jrouwe/JoltPhysics, which the video says is used by Horizon Forbidden West and Death Stranding 2. Effekseer for explosions and particles. Terrain3D, TokisanGames/Terrain3D, inside Godot. Voxel Tools, Zylann/godot_voxel, for destructible maps. Material Maker, RodZill4/material-maker, as a free material editor. Recast Navigation for NPC paths. ozz-animation for skeletal blending. meshoptimizer, shown reducing a model from 1,920 triangles to 420. FastNoise Lite, Auburn/FastNoiseLite, for procedural terrain. The closing claim that giving an AI all ten repos makes a full game studio is the speaker's claim. The comment keyword GAME is a DM offer, but the ten repo paths are visible.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: artem.novitckii
- Entries: e332
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dg-adBzuD8X/

### m298 Cinetic V3 motion skill

Justin Mendez shows a GitHub repo he calls Cinetic 3, with the on-screen product name Cinetic V3.

He says AI video often lands 99 percent right, and that asking the agent to fix the last 1 percent breaks the whole piece. The README shown says Cinetic V3 is a motion design skill for coding agents: give a brief for a launch, feature demo, or explainer, and Cinetic Studio helps write the script, animate the artwork, cut to music, and narrate, returning both the film and the code. He says the repo was number two on GitHub that morning. He had not finished testing it in this video.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: justinmendez.ai
- Entries: e333
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DhGQz4coM9v/

### m299 Five lesser-known Claude skills

Joshua shows five Claude skill commands. chief-of-staff takes one goal and runs background agents for research, writing, design, code, and review.

Source sentence: Joshua shows five Claude skill commands.

chief-of-staff takes one goal and runs background agents for research, writing, design, code, and review. anatomy answers a technical question with an interactive model instead of a paragraph; the demo is a rocket engine with throttle, pull-apart, and labels. teach writes lessons and cheat sheets and remembers where the learner stopped. marketing-psychology applies principles such as loss aversion, anchoring, social proof, and scarcity to copy and a sales page, including a before line 'Get 20% off' and an after line 'Don't lose your 20% off'. last30days searches a topic across Reddit, X, YouTube, and TikTok and returns what people said. The video does not show repository URLs.

- Check: marketing-psychology applies principles such as loss aversion, anchoring, social proof, and scarcity to copy and a sales page, including a before line 'Get 20% off' and an after line 'Don't lose your 20% off'.
- Use: resource
- Category: Tools
- Evidence: watched
- Creator: nocode.joshua
- Entries: e334
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgkhmSgq7RE/

### m300 Five newer Claude skills

Felix shows five skills. Antialgorithm, mankidev/antialgorithm, is described as skipping the first average idea; the demo asks for a music-festival poster and rejects six similar mountain posters.

Source sentence: Felix shows five skills.

Antialgorithm, mankidev/antialgorithm, is described as skipping the first average idea; the demo asks for a music-festival poster and rejects six similar mountain posters. Scrolltide AI Studio, scrolltide/ai-studio-skill, turns a website description into a scrolling page and is shown as free in Claude Code and the Claude app. Visualize, Aaryan1524/Visualize, builds a 3D cutaway with a voice guide from a line such as explaining a jet engine. Claude Shorts, fahniazz/claude-shorts-skills, animates a 3D cartoon short on the user's computer with voice and captions, using three.js and Remotion rather than an AI video generator. Sprite Stacking, danielwh2/sprite-stacking, stacks flat pixel drawings into a 3D sprite. Star counts and publish dates are the figures shown on screen.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: felix.about.ai
- Entries: e336
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DhHEF7AA1k0/

### m301 Thirteen Instagram agent skills

MavGPT shows github.com/maverickmaltin/instagram-agent-skill installed by pasting the link into Claude Code and saying install this skill.

The thirteen commands on screen are ig-reel, ig-viral, ig-caption, ig-carousel, ig-story, ig-profile, ig-plan, ig-human, ig-comment, ig-reply, ig-dm, ig-repurpose, and ig-audit. Reel scripts use hooks.json with 26 formulas and score the hook before filming. Claude in Chrome is connected so the agent can browse Instagram. The demo profile score goes from 67 to 82. Automated comment replies and DMs are shown as part of the demo. The full guide is offered by commenting Gram.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: mavgpt
- Entries: e340
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dg51xqnSXUx/

### m302 Four repos for agent coding

Jens Heitmann names four repos he calls the four horsemen.

garrytan/gstack is described as an agentic engineering team with review and QA. cursor/plugins pstack, credited on screen to Lauren Tan, is described as pushing less code and higher quality code. mattpocock/skills is a skill library based on engineering experience. Andrej Karpathy's LLM wiki is described as a pattern where the model keeps a persistent wiki. The video shows a combined star count of 1.02 million and says he uses all four together. The links are also offered by commenting HORSEMEN, and the four URLs are visible.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: jens.heitmann
- Entries: e343
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgvvi5Txj8U/

### m303 Lupa connector for 3D models

Anya Forda adds a custom Claude connector named Lupa with the MCP URL https://mcp.lupa.art/mcp.

She picks a red chair photo, uploads it, and asks Claude to create a 3D model of the chair using LUPA. The generation card says it is using Tripo H3.1 with a 4k texture, up to 1,000,000 faces, 115 credits, and 1 to 4 minutes. The finished model can be rotated in the chat and exported as GLB, USDZ, OBJ, STL, or SKP. The link is also offered by commenting 3D.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: anya_forda
- Entries: e345
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgwnFEqRNiw/

### m304 Delay Lama in an Ableton joke clip

Andromeda Colt's reel is a joke filmed off a laptop running Ableton Live.

The visible plugin is Delay Lama, an animated monk that sings a synthesized chant. The browser list also shows Little AlterBoy, MAutoPitch, Synplant, and MonkSynth. No editing steps or settings are demonstrated. The caption tags wxaudioplugins and calls the clip a joke. There is no design or production method to extract beyond the plugin names on screen.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: andromedacolt
- Entries: e351
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DcLkSWWxnck/

### m305 Three GitHub URL tricks on screen

Aria Codez demonstrates three tricks on github.com/browser-use/jev-ultrafast.

Replacing github.com with gitdiagram.com opens a flowchart of the codebase. Replacing it with gitingest.com turns the repo into text an AI can read. Pressing the period key opens the repo in github.dev, the browser version of VS Code, where search and extensions work. The caption also names deepwiki.com for projects with no docs and gitmcp.io so an agent can query the repo live. Those last two are in the caption and were not demonstrated in the watched video.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: ariacodez
- Entries: e353
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DdeoJI9KGtq/

### m306 VLC network playlist of public channels

Setupspawn shows VLC Media, Open Network Stream, and the playlist URL https://iptv-org.github.io/iptv/index.m3u.

After Play, the playlist button lists channels, and searching Italy filters the list. The video presents this as a computer trick for watching listed live channels. It does not explain licensing for every channel in that public playlist.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: setupspawn
- Entries: e355
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DczDUq6qvRd/

### m307 Impeccable slop catalog

The Impeccable slop page lists AI design tells and a fix for each.

The page heading says 69 AI design tells. The catalog sentence says the catalog includes 63 detector rules and 6 patterns for design review. Those counts sit on the same page. Groups include design-system drift, visual details, typography, color, layout, motion, copy, imagery, and general quality. Examples include a heading closer to the previous section than to its own text, line length past about 75 characters, nested cards, bounce easing, justified text, and skipped heading levels. The earlier read recorded text below 4.5 to 1 contrast. This re-read did not find 4.5 to 1 on the catalog page. The low-contrast example on the page is 1.6:1. Both stay. The page says a finding is a reason to look closer, and that an intentional choice can stay. Commands shown are npx impeccable detect src/ and npx impeccable detect with a local URL.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: paul-bakaus
- Entries: e2526
- Disagrees with: the other figure is on this method, and no second method holds it.
- Limit: Read from the public page. The video was not watched.
- Source: https://impeccable.style/slop

### m308 Open source design stack

Scott Riley's Piccalilli article recommends tldraw and Excalidraw for whiteboarding, HTML and CSS for designing things that will live in the browser, and Penpot as a design tool.

The Penpot points he names are margins in layout, tokens that match the design-token spec, JSON token export, token aliases and math, a CSS box model with grid and flex, and typography tokens. The article says the author is not affiliated with the products.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: scott-riley
- Entries: e2538
- Limit: Read from the public page. The video was not watched.
- Source: https://piccalil.li/blog/the-open-source-design-stack/

### m309 Public factory guide

The factory is a 3D room on his Mac where Claude Code makes his videos.

Source sentence: Ty Farrago's public guide at codetavern.world/factory says the factory is a 3D room on his Mac where Claude Code makes his videos.

Every video rides a belt through nine stations. His part is to record, leave notes, and approve. Nothing posts to Instagram until he approves a video and picks a time. The guide was updated December 10, 2026, and offers a source download plus a build prompt for Claude Code.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: ty.farrago
- Entries: e2573
- Limit: Read from the public page. The video was not watched.
- Source: https://codetavern.world/factory

### m310 HYPE release notes

Behaviors can be run by hand with run() and read with cur(), layouts share one interface, and chainable setters keep their own type.

Source sentence: The public GitHub release for HYPE_Processing v2.1.0, dated 11 Dec 2026, says behaviors can be run by hand with run() and read with cur(), layouts share one interface, and chainable setters keep their own type.

It lists seven layouts, including grid, hex, circle, polar, shape, sphere, and packing. It says 285 examples were rebuilt, and that HOscillator.run() now returns void. The project page says the library is tested with Processing 4.5.2 and points to hypeframework.io. These notes were read from the release page, not from the Instagram slides.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: hype
- Entries: e2589
- Limit: Read from the public page. The video was not watched.
- Source: https://github.com/hype/HYPE_Processing/releases

### m498 Spark, watched

Part 1 of the GitHub library videos shows SPARK as 3D scans that dissolve.

The screen calls it an advanced 3D Gaussian splatting renderer for three.js, and shows a Coit Tower splat by Vincent Nio. The earlier note said World Labs. This watch named Vincent Nio on the scene. This upgrades e253.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2986, e253
- Supersedes: e253
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709935864708664597

### m499 Canvas UI, watched

Part 1 shows Canvas UI as shaders on real HTML. The demo says to move the cursor over the photo to break it into floating glass shards.

Source sentence: Part 1 shows Canvas UI as shaders on real HTML.

The demo says to move the cursor over the photo to break it into floating glass shards. The earlier note also named flames, ASCII, and dithered 3D. Those effects were not shown in this watch. This upgrades e252.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2987, e252
- Supersedes: e252
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709935864708664597

### m500 Pretext, watched

Part 1 shows Pretext as text that wraps anything.

The screen shows chenglou.me/pretext and says it measures text without the DOM. Cheng Lou is named. This upgrades e254.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2988, e254
- Supersedes: e254
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709935864708664597

### m501 Pokemon Cards CSS, watched

Part 1 shows Pokemon Cards CSS as holographic foil in CSS, and shows poke-holo.simey.me.

This upgrades e255.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2989, e255
- Supersedes: e255
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709935864708664597

### m502 ShaderGradient, watched

Part 1 shows ShaderGradient as grainy moving gradients, with controls for three colors, grain, environment, and brightness.

This upgrades e256.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2990, e256
- Supersedes: e256
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709935864708664597

### m503 ThreeUI, watched

Part 2 shows ThreeUI as cinematic 3D landing pages, and shows threeui.com with an open-source community catalog.

This upgrades e257.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2991, e257
- Supersedes: e257
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710286289496526101

### m504 Shader Lab, watched

Part 2 shows Shader Lab as a layer stack for halftone, displacement, chromatic aberration, bloom, progressive blur, dithering, and video.

It can export a PNG, an MP4, or code. This upgrades e258.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2992, e258
- Supersedes: e258
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710286289496526101

### m505 Glisse, watched

Part 2 shows Glisse as liquid glass for the web.

The screen says iOS 26 liquid glass, and that moving the wallpaper under the glass, or holding tabs, a slider, or a switch, lifts them into lenses. He says his co-founder built it. This upgrades e259.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2993, e259
- Supersedes: e259
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710286289496526101

### m506 GL Transitions, watched

Part 2 shows GL Transitions as more than 100 GPU transitions.

This upgrades e260.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2994, e260
- Supersedes: e260
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710286289496526101

### m507 React Bits, watched

Part 2 shows React Bits as copy-paste backgrounds, and shows reactbits.dev.

The Silk example is installed with npx @shadcn/ui@latest add react-bits/silk-JS-CSS. The earlier note gave 63 backgrounds and about 51,000 stars. Those figures were not shown. This upgrades e261.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2995, e261
- Supersedes: e261
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710286289496526101

### m508 Liquid Logo, watched

Part 3 shows Liquid Logo as any logo turned into liquid chrome, from Paper Shaders, at liquid.paper.design.

The screen also shows npm i @paper-design/shaders-react. This upgrades e262.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2996, e262
- Supersedes: e262
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710680045035064596

### m509 three-geospatial, watched

Part 3 shows three-geospatial as live clouds over 3D maps.

This upgrades e263.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2997, e263
- Supersedes: e263
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710680045035064596

### m510 vgpu, watched

Part 3 shows vgpu as WebGPU for AI agents, and shows vgpu.sh.

The screen calls it a modular WebGPU library designed for agents. This upgrades e264.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2998, e264
- Supersedes: e264
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710680045035064596

### m511 WebGL Fluid Simulation, watched

Part 3 shows WebGL Fluid as fluid that follows the cursor, and shows paveldoignat.github.io.

The screen credits joshdance. This upgrades e265.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2999, e265
- Supersedes: e265
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710680045035064596

### m512 React Three Fiber, watched

Part 3 shows React Three Fiber as a React renderer for three.js, and shows docs.pmnd.rs/react-three-fiber.

This upgrades e266.

- Use: resource
- Category: Tools
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3000, e266
- Supersedes: e266
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710680045035064596

### m545 Paper Shaders, read

shaders.paper.design calls itself Paper Shaders: ultra-fast zero-dependency shaders for designs.

The page lists image filters including paper texture, fluted glass, water, image dithering, halftone dots, halftone CMYK, and lens distortion. Logo animations listed: heatmap, liquid metal, gem smoke. Effects listed include mesh gradient, grain gradient, god rays, warp, swirl, and others. The earlier note e251 only said the shaders are used for hero effects. This upgrades e251.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: paper-shaders
- Entries: e3033, e251
- Supersedes: e251
- Limit: Read from the public page. The video was not watched.
- Source: https://shaders.paper.design/

### m546 HTML-in-Canvas, read

The API draws live DOM subtrees into 2D, WebGL, or WebGPU canvas contexts, while the browser keeps interactivity and accessibility.

Source sentence: Chrome's HTML-in-Canvas overview says the API draws live DOM subtrees into 2D, WebGL, or WebGPU canvas contexts, while the browser keeps interactivity and accessibility.

The page was updated 23 Oct 2026. It points to direct APIs and to library support, and it names CanvasUI as an open source library of UI components that use HTML-in-Canvas. The earlier note e267 said the videos named the API and showed no URL. This upgrades e267.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: chrome
- Entries: e3034, e267
- Supersedes: e267
- Limit: Read from the public page. The video was not watched.
- Source: https://developer.chrome.com/docs/web-platform/html-in-canvas

### m547 Figma wrap style, read

Wrap style controls where lines break. Auto is the default and can leave an uneven last line.

Source sentence: Figma's text-properties page says wrap style controls where lines break.

Auto is the default and can leave an uneven last line. Balance distributes text evenly and is recommended for short text such as headlines, and not for blocks longer than six lines. Pretty keeps lines full and adjusts the last four lines to avoid an orphan, a single word alone on the last line. Wrap style has no effect on a single line or on auto-width text. Dev Mode shows text-wrap: balance or text-wrap: pretty. Browser line breaks may not match Figma. The earlier note e268 said Figma type settings include text wrap for orphans and balanced headlines. This upgrades e268.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: figma
- Entries: e3035, e268
- Supersedes: e268
- Limit: Read from the public page. The video was not watched.
- Source: https://help.figma.com/hc/en-us/articles/360039956634-Explore-text-properties

### m548 Color and Contrast, read

colorandcontrast.com is Nate Baldwin's interactive guide to color and contrast.

The introduction says it is for designers learning how color and contrast affect a user interface, with contextual notes and interactive examples. Pages read in this pass: tint is a lighter version of a color, generally adding white. Shade is a darker version, generally adding black. Tone is a less colorful version, generally adding gray or the complement. Chroma is colorfulness independent of lightness. Hue is the color name, measured in degrees in a color space. The earlier note e269 cited the site as the source of the 20 color terms. This pass did not read every term page. This upgrades e269.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: nate-baldwin
- Entries: e3036, e269
- Supersedes: e269
- Limit: Read from the public page. The video was not watched.
- Source: https://colorandcontrast.com/

### m549 Laws of UX site, read

lawsofux.com is Jon Yablonski's collection of practices for building interfaces.

The homepage defines Hick's Law as decision time increasing with the number and complexity of choices, Fitts's Law as the time to acquire a target depending on distance and size, and Jakob's Law as users preferring a site to work like the other sites they already know. The earlier note e270 cited the site with userinterface.wiki as a source of the 20 laws reel. This upgrades e270.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: jon-yablonski
- Entries: e3037, e270
- Supersedes: e270
- Limit: Read from the public page. The video was not watched.
- Source: https://lawsofux.com/

### m551 Interface Craft, read

interfacecraft.dev is Josh Puckett's Interface Craft, described as a working library for designing with uncommon care.

The page says the library has more than 40 articles, walkthroughs, videos, skill files, references, and tools. It says the library is closed for renovations and asks visitors to join a waitlist for 3 free lessons. The earlier note e271 said the videos name Josh Puckett and do not always show the URL. This upgrades e271.

- Check: The earlier note e271 said the videos name Josh Puckett and do not always show the URL.
- Use: resource
- Category: Tools
- Evidence: read
- Creator: josh-puckett
- Entries: e3039, e271
- Supersedes: e271
- Limit: Read from the public page. The video was not watched.
- Source: https://www.interfacecraft.dev/

### m552 Reference sites, read

Public pages read for the reference list. Construct Design offers hand-made components, heroes, and app screens; looking is free, and a free account can open all 464 designs and copy the code of 4.

Source sentence: Public pages read for the reference list.

Construct Design offers hand-made components, heroes, and app screens; looking is free, and a free account can open all 464 designs and copy the code of 4. Mobbin calls itself a design reference library with over 600,000 shipped screens. ScreensDesign says it records real iOS apps and shows onboarding, paywalls, and later flows; revenue figures on that page are estimates. Spotted in Prod's page title says the very best of iOS; the fetched page was mostly a leaderboard. Awwwards is a website-awards gallery with nominees and Sites of the Day. One Page Love collects one-page websites, sections, and templates, and says it has been hand-picked since 2008. Cosmos is a place to search by color, save inspiration, and hide images flagged as AI. Taste says it has 2,800+ app and web designs and can pass saved references to AI tools. Recent's fetched page showed the title and a jobs list, and did not describe the gallery. The watched unslop video showed Construct Design, Mobbin, ScreensDesign, Spotted in Prod, Awwwards, and Cosmos. One Page Love, Taste, and Recent were on the earlier note e272 and were not shown in that watch. This upgrades e272.

- Use: resource
- Category: Tools
- Evidence: read
- Creator: multiple
- Entries: e3040, e272
- Supersedes: e272
- Limit: Read from the public page. The video was not watched.
- Source: https://mobbin.com/

### m553 Charles skills repo, read

These are skills for Claude Code, Codex, and any agent that reads SKILL.md, and that every skill given away in the Instagram reels lives there.

Source sentence: The public README for LemonFace0309/charles-skills says these are skills for Claude Code, Codex, and any agent that reads SKILL.md, and that every skill given away in the Instagram reels lives there.

Install all skills with npx skills add LemonFace0309/charles-skills --skill '*'. One example is --skill charles-unslop. Design skills listed include charles-unslop, charles-design-principles, charles-polish, charles-ux-animation, charles-color-analysis, charles-store-screenshots, and charles-create-graphics. The README credits Interface Craft, Laws of UX, userinterface.wiki, and Paper Shaders on the matching skills. The videos ask viewers to comment for a skill and do not show this URL. The repo homepage field points at the Instagram profile. This upgrades e273.

- Check: The videos ask viewers to comment for a skill and do not show this URL.
- Use: resource
- Category: Tools
- Evidence: read
- Creator: lemonface0309
- Entries: e3041, e273
- Supersedes: e273
- Limit: Read from the public page. The video was not watched.
- Source: https://github.com/LemonFace0309/charles-skills

### m755 Arcade sprite library, read

The sprite library is not included, and 36 of the 57 starting scenes load its poses or props.

Source sentence: The arcade README says the sprite library is not included, and 36 of the 57 starting scenes load its poses or props.

Those scenes are made from a description or a photo, or they swap in the Claude critter and its neutral cousin, which are drawn in code. One cast and one look stay across every size of the same video.

- Use: apply
- Category: Tools
- Evidence: read
- Creator: lemonface0309
- Entries: e3243
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/README.md

## Match how people decide

### m311 Aesthetic-usability, watched

Pretty designs feel easier to use. The before card is a plain delivery notice.

Source sentence: The watched laws video says pretty designs feel easier to use.

The before card is a plain delivery notice. The after card adds clearer type, a shadow, and a primary button. This upgrades e274. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2721, e274
- Supersedes: e274
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m312 Law of proximity, watched

Things close together look like a group. The form demo groups related fields and adds space between groups.

Source sentence: The video says things close together look like a group.

The form demo groups related fields and adds space between groups. This upgrades e275. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2722, e275
- Supersedes: e275
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m313 Von Restorff, watched

The odd one stands out. The pricing demo highlights the middle Pro tier with a blue background.

Source sentence: The video says the odd one stands out.

The pricing demo highlights the middle Pro tier with a blue background. This upgrades e276. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2723, e276
- Supersedes: e276
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m314 Zeigarnik, watched

Unfinished tasks stay on your mind. The checklist demo adds a 3 of 5 progress mark and marks finished items.

Source sentence: The video says unfinished tasks stay on your mind.

The checklist demo adds a 3 of 5 progress mark and marks finished items. This upgrades e277. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2724, e277
- Supersedes: e277
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m315 Tesler, watched

Some work cannot be removed, so let the app do it.

Source sentence: The video says some work cannot be removed, so let the app do it.

The demo replaces a long time-zone list with a detected time zone, language, and currency. This upgrades e278. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2725, e278
- Supersedes: e278
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m316 Pragnanz, watched

Simple shapes are quicker to read. The demo replaces a 3D pie chart with a flat donut chart.

Source sentence: The video says simple shapes are quicker to read.

The demo replaces a 3D pie chart with a flat donut chart. This upgrades e279. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2726, e279
- Supersedes: e279
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m317 Serial position, watched

People remember the first and last items best. The nav demo moves Upgrade from the middle to the bottom.

Source sentence: The video says people remember the first and last items best.

The nav demo moves Upgrade from the middle to the bottom. This upgrades e280. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2727, e280
- Supersedes: e280
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m318 Common region, watched

Things in the same box look like a group. The toolbar demo puts related icons in shaded boxes.

Source sentence: The video says things in the same box look like a group.

The toolbar demo puts related icons in shaded boxes. This upgrades e281. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2729, e281
- Supersedes: e281
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m319 Goal gradient, watched

The closer the goal, the harder people push. The loyalty card shows 9 of 10 stamps and says 1 more for a free coffee.

Source sentence: The video says the closer the goal, the harder people push.

The loyalty card shows 9 of 10 stamps and says 1 more for a free coffee. This upgrades e282. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2730, e282
- Supersedes: e282
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m320 Similarity, watched

Things that look alike seem to work alike. The demo gives buttons that do the same kind of job the same style.

Source sentence: The video says things that look alike seem to work alike.

The demo gives buttons that do the same kind of job the same style. This upgrades e283. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2731, e283
- Supersedes: e283
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m321 Recognition over recall, watched

Picking from a list is easier than remembering. The search demo shows recent searches under the field.

Source sentence: The video says picking from a list is easier than remembering.

The search demo shows recent searches under the field. This upgrades e284. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2732, e284
- Supersedes: e284
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m322 Pareto, watched

20 percent of the features get 80 percent of the use.

Source sentence: The video says 20 percent of the features get 80 percent of the use.

The toolbar demo keeps the two most used tools, Crop and Filter. This upgrades e285. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2733, e285
- Supersedes: e285
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m323 Occam, watched

If both work, pick the one with fewer parts. The promo card demo removes extra tags and buttons and keeps one main button.

Source sentence: The video says if both work, pick the one with fewer parts.

The promo card demo removes extra tags and buttons and keeps one main button. This upgrades e286. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2734, e286
- Supersedes: e286
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m324 Parkinson, watched

Work fills the time you give it. The demo shows a 6-digit code with an SMS autofill suggestion, From Messages 526134.

Source sentence: The video says work fills the time you give it.

The demo shows a 6-digit code with an SMS autofill suggestion, From Messages 526134. This upgrades e287. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2735, e287
- Supersedes: e287
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m325 Uniform connectedness, watched

Things joined by a line look related. The order demo connects the status icons with a progress line.

Source sentence: The video says things joined by a line look related.

The order demo connects the status icons with a progress line. This upgrades e288. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2736, e288
- Supersedes: e288
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m326 Active user, watched

People skip the instructions and dive in. The demo replaces a multi-step tour with one tooltip on the main action.

Source sentence: The video says people skip the instructions and dive in.

The demo replaces a multi-step tour with one tooltip on the main action. This upgrades e289. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2737, e289
- Supersedes: e289
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m327 Cognitive load, watched

The brain can only juggle so much at once. The chart demo labels each line at its end instead of using a separate legend.

Source sentence: The video says the brain can only juggle so much at once.

The chart demo labels each line at its end instead of using a separate legend. This upgrades e290. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2738, e290
- Supersedes: e290
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m328 Default effect, watched

Most people keep what is already selected. The shipping demo preselects Standard.

Source sentence: The video says most people keep what is already selected.

The shipping demo preselects Standard. This upgrades e291. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2739, e291
- Supersedes: e291
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m329 Peak-end, watched

The big moment and the end decide how it felt. The demo replaces a plain payment confirmation with a success screen and a green check.

Source sentence: The video says the big moment and the end decide how it felt.

The demo replaces a plain payment confirmation with a success screen and a green check. This upgrades e292. The video ends by asking viewers to comment LAWS for a file. The laws themselves are shown.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2740, e292
- Supersedes: e292
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m330 Variable reward, watched

Surprise rewards keep people coming back. The demo is a daily spin that lands on 500 coins.

Source sentence: Surprise rewards keep people coming back.

The demo is a daily spin that lands on 500 coins. This upgrades e297.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2742, e297
- Supersedes: e297
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m331 Loss aversion, watched

Losing hurts about twice as much as winning. The demo is a 46 day streak that resets in about 3 hours.

Source sentence: Losing hurts about twice as much as winning.

The demo is a 46 day streak that resets in about 3 hours. This upgrades e298.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2743, e298
- Supersedes: e298
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m332 Price anchoring, watched

The first price you see sets what feels cheap. The demo crosses out $119.99 and shows $59.99 a year.

Source sentence: The first price you see sets what feels cheap.

The demo crosses out $119.99 and shows $59.99 a year. This upgrades e299.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2744, e299
- Supersedes: e299
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m333 Reciprocity, watched

Give first, and people feel they owe you. The demo opens a gift of 50 dice rolls.

Source sentence: Give first, and people feel they owe you.

The demo opens a gift of 50 dice rolls. This upgrades e300.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2745, e300
- Supersedes: e300
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m334 FOMO, watched

A ticking clock makes people act now. The demo is a weekend chest that ends in under a minute, priced at $4.99.

Source sentence: A ticking clock makes people act now.

The demo is a weekend chest that ends in under a minute, priced at $4.99. This upgrades e301.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2746, e301
- Supersedes: e301
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m335 IKEA effect, watched

People value what they helped build. The demo is an avatar the person customizes.

Source sentence: People value what they helped build.

The demo is an avatar the person customizes. This upgrades e302.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2747, e302
- Supersedes: e302
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m336 Decoy effect, watched

A worse option makes the best one look obvious. The plans are $14.99 for 1 month, $59.99 for 6 months, and $69.99 for 12 months, with the 12-month plan marked best value.

Source sentence: A worse option makes the best one look obvious.

The plans are $14.99 for 1 month, $59.99 for 6 months, and $69.99 for 12 months, with the 12-month plan marked best value. This upgrades e303.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2748, e303
- Supersedes: e303
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m337 Commitment, watched

People act to match what they already said. The demo is a hold-to-commit control for practicing 10 minutes a day.

Source sentence: People act to match what they already said.

The demo is a hold-to-commit control for practicing 10 minutes a day. This upgrades e304.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2749, e304
- Supersedes: e304
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m338 Sunk cost, watched

People keep going so what they put in is not wasted.

The demo is a game screen offering 5 more moves. This upgrades e305.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2750, e305
- Supersedes: e305
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m339 Endowed progress, watched

A head start makes people more likely to finish.

The rewards card jumps from 0 of 10 stars to 2 of 10 as a welcome gift. This upgrades e306.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2751, e306
- Supersedes: e306
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m340 Curiosity gap, watched

Hide part of the answer and people need to know.

The demo blurs the people behind 24 likes. This upgrades e307.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2752, e307
- Supersedes: e307
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m341 Framing, watched

The same price feels smaller per day than per year.

The demo switches $39.99 a year to $0.11 a day. This upgrades e308.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2753, e308
- Supersedes: e308
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m342 Loading the trigger, watched

Getting people to set their next visit brings them back.

The demo sets a reminder for 8:00 PM. This upgrades e309.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2754, e309
- Supersedes: e309
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m343 Fresh start, watched

Mondays and new months restart motivation. The calendar flips to Monday and says a new week starts today.

Source sentence: Mondays and new months restart motivation.

The calendar flips to Monday and says a new week starts today. This upgrades e310.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2755, e310
- Supersedes: e310
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m344 Tamagotchi, watched

People care for things that need them. The demo is a pet marked Hungry.

Source sentence: People care for things that need them.

The demo is a pet marked Hungry. This upgrades e311.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2756, e311
- Supersedes: e311
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m345 Scarcity, watched

Things that run out feel more valuable. The demo drops from 1 roll left to 0.

Source sentence: Things that run out feel more valuable.

The demo drops from 1 roll left to 0. This upgrades e312.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2757, e312
- Supersedes: e312
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m346 Status, watched

People work hard to rank higher than others. The demo moves the person from Gold to Diamond League.

Source sentence: People work hard to rank higher than others.

The demo moves the person from Gold to Diamond League. This upgrades e313.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2758, e313
- Supersedes: e313
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m347 Social proof, watched

People copy what people like them do. The demo shows a 4.8 rating from 2.1 million ratings.

Source sentence: People copy what people like them do.

The demo shows a 4.8 rating from 2.1 million ratings. This upgrades e314.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2759, e314
- Supersedes: e314
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m348 Social currency, watched

People share what makes them look good. The demo says the person was in the top 2 percent of listeners.

Source sentence: People share what makes them look good.

The demo says the person was in the top 2 percent of listeners. This upgrades e315.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2760, e315
- Supersedes: e315
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m349 Identity habits, watched

People keep habits that match who they are. The demo changes the word runner to You're a runner.

Source sentence: People keep habits that match who they are.

The demo changes the word runner to You're a runner. This upgrades e316.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2761, e316
- Supersedes: e316
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712140340655836417

### m350 Labor illusion, watched

The AI coach demo shows the work while the plan is made.

A Thinking state lists steps such as Read your last 24 runs and Checking your calendar. This upgrades e296.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2793, e296
- Supersedes: e296
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7705820001038601480

### m351 Fitts's law

Nielsen Norman Group defines Fitts's law as the time to hit a target as a function of the target's size and its distance.

The short video says the law helps size buttons, form controls, and list items. The public page summary is the source for this entry.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: nngroup
- Entries: e2541
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/videos/fittss-law/

### m352 Cognitive load

Reduce mental effort in three ways: avoid visual clutter, build on mental models people already have, and offload tasks the interface can do for them.

Source sentence: Nielsen Norman Group's cognitive-load video says to reduce mental effort in three ways: avoid visual clutter, build on mental models people already have, and offload tasks the interface can do for them.

The Designed.org listing dates the video to June 2024 and describes it as a four-minute introduction.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: nngroup
- Entries: e2542
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/topic/psychology-and-ux/?asset=videos

### m353 Gestalt grouping

NN/g's psychology study guide groups UX psychology into attention, Gestalt principles, memory, decision making, motor processes, motivation, biases, persuasion, and emotion.

Gestalt examples named there include common region, closure, similarity, proximity, and connectedness. The guide says people cannot attend to everything at once, and that interfaces should not strain short-term memory.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: nngroup
- Entries: e2543
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/psychology-study-guide/

### m354 Fitts target placement

Fitts's law means a bigger, closer target is faster to hit.

Source sentence: InsideUX Design says Fitts's law means a bigger, closer target is faster to hit.

In the ticket-app example, the Buy button moves from a small top-right link to a full-width button at the bottom, and Cancel is moved away from it. The article says not to make every button huge, and that a screen edge helps a mouse pointer more than a finger.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: insideuxdesign
- Entries: e2614
- Limit: Read from the public page. The video was not watched.
- Source: https://www.insideuxdesign.com/en/blog/ux-laws-explained-with-examples-fitts-hick-jakob-and-miller

### m355 Hick grouping

Hick's law is about decision time as options increase, and that the time grows more slowly than the count.

Source sentence: The same article says Hick's law is about decision time as options increase, and that the time grows more slowly than the count.

The fix shown is to organize choices, not only to delete them. The ticket app asks where the person is going, suggests one fare, shows two alternatives, and puts the rest under More tickets.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: insideuxdesign
- Entries: e2615
- Limit: Read from the public page. The video was not watched.
- Source: https://www.insideuxdesign.com/en/blog/ux-laws-explained-with-examples-fitts-hick-jakob-and-miller

### m356 Jakob familiar patterns

The article states Jakob's law as the expectation that a site works like the other sites people already know.

The example replaces a hidden swipe gesture with a labeled bottom bar: Buy ticket, My tickets, Timetable, and Account. It says a new pattern needs a reason and a test.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: insideuxdesign
- Entries: e2616
- Limit: Read from the public page. The video was not watched.
- Source: https://www.insideuxdesign.com/en/blog/ux-laws-explained-with-examples-fitts-hick-jakob-and-miller

### m357 Miller is not a menu limit

Miller's 1956 paper is about holding items in short-term memory, often summarized as seven plus or minus two, and that Nelson Cowan later put the limit nearer four.

Source sentence: The article says Miller's 1956 paper is about holding items in short-term memory, often summarized as seven plus or minus two, and that Nelson Cowan later put the limit nearer four.

It says the seven-item menu rule is a misunderstanding, because a visible menu does not have to be memorized. The useful move is to stop making people carry a zone, code, or price from one screen to the next. Show the information again, or compute it.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: insideuxdesign
- Entries: e2617
- Limit: Read from the public page. The video was not watched.
- Source: https://www.insideuxdesign.com/en/blog/ux-laws-explained-with-examples-fitts-hick-jakob-and-miller

### m466 Laws video still omits three laws

This watch of the laws video showed 20 design laws and did not name Hick's law, Fitts's law, or Jakob's law.

The earlier notes e293, e294, and e295 stay unchecked.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2954, e293, e294, e295
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m550 userinterface.wiki laws, read

Raphael Salaja's Laws of UX post, dated 16 Feb 2026, covers Fitts's law, Hick's law, Miller's law, the Doherty threshold, and Postel's law.

It says Fitts's law means bigger targets are easier to hit, and that hit area can be larger than the visible button. It says Hick's law is about more choices adding cognitive load, and that the answer is progressive disclosure rather than always removing choices. The post does not cover Jakob's law. It points readers to Jon Yablonski's Laws of UX for more.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: raphael-salaja
- Entries: e3038
- Limit: Read from the public page. The video was not watched.
- Source: https://www.userinterface.wiki/laws-of-ux

### m554 Hick's law, read

Laws of UX defines Hick's Law as the time it takes to make a decision increasing with the number and complexity of choices.

The page says to minimize choices when response time is critical, break complex tasks into smaller steps, highlight recommended options, and use progressive onboarding. It names William Edmund Hick and Ray Hyman, 1952. The laws video did not name Hick's law. This upgrades e293.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: jon-yablonski
- Entries: e3042, e293
- Supersedes: e293
- Limit: Read from the public page. The video was not watched.
- Source: https://lawsofux.com/hicks-law/

### m555 Fitts's law, read

Laws of UX defines Fitts's Law as the time to acquire a target being a function of the distance to and size of the target.

The page says touch targets should be large enough to select, spaced apart, and placed where they are easy to acquire. It names Paul Fitts, 1954. A separate Nielsen Norman Group note already defines the same law. The laws video did not name Fitts's law. This upgrades e294.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: jon-yablonski
- Entries: e3043, e294
- Supersedes: e294
- Limit: Read from the public page. The video was not watched.
- Source: https://lawsofux.com/fittss-law/

### m556 Jakob's law, read

Laws of UX defines Jakob's Law as users spending most of their time on other sites, so they prefer a site to work like the sites they already know.

The page says users transfer expectations from a familiar product, and that a familiar version can stay available for a limited time during a redesign. It names Jakob Nielsen. The laws video did not name Jakob's law. This upgrades e295.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: jon-yablonski
- Entries: e3044, e295
- Supersedes: e295
- Limit: Read from the public page. The video was not watched.
- Source: https://lawsofux.com/jakobs-law/

### m557 Hick's law named on the Duolingo remake, watched

In the Duolingo screenshot remake, Charles Liu shortens headlines to one idea and labels that Hick's law.

The laws video did not name the law. The definition used in the methods set is the one read from Laws of UX.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3045
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709561662524771590

### m558 Fitts's law named on the paywall, watched

In the paywall video, Charles Liu scores a huge repeated call to action as Fitts's law.

The laws video did not name the law. The age-picker video showed a wider drag target and did not name Fitts's law. The definition used in the methods set is the one read from Laws of UX.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3046
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035465089518869

### m559 Jakob's law named in the Claude unslop video, watched

Use familiar layouts and ties that to Jakob's law.

Source sentence: In the Claude unslop video, Charles Liu says to use familiar layouts and ties that to Jakob's law.

The laws video did not name the law. The definition used in the methods set is the one read from Laws of UX.

- Use: apply
- Category: Psychology
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3047
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712529370555927816

### m569 Design laws skill, read

The charles-design-laws skill walks 20 laws as one procedure: name the job, cut what does not help, arrange, point the eye, carry people to the end, then polish.

The skill says the laws are as Jon Yablonski's Laws of UX states them, plus progressive disclosure, recognition over recall, and the default effect. It says Fitts's law, Hick's law, Miller's law, Jakob's law, Postel's law, and the Doherty threshold are outside these 20 and belong to the animation skill. Check the rendered screen at 390 by 844 when the width is unknown.

- Check: Check the rendered screen at 390 by 844 when the width is unknown.
- Use: apply
- Category: Psychology
- Evidence: read
- Creator: lemonface0309
- Entries: e3057
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-design-laws/SKILL.md

### m766 Why the lesson works, read

Every lesson rule comes from the research it cites, checked on 18 Nov 2026.

Source sentence: The learning page says every lesson rule comes from the research it cites, checked on 18 Nov 2026.

It reports temporal contiguity at d 1.31, so a cue changes the picture on the word. Coherence is d 0.86, so the lesson leaves out decorative pictures and music. Spatial contiguity is d 0.82, so labels sit on the parts. Pre-training is d 0.78, so key terms come before step 1. Segmenting is d 0.67, so one idea sits on each screen. Quizzing with feedback is g 0.50, and a question before the lesson is g 0.54 for what it asks about. Working memory holds about 4 chunks, so a step gets 2 to 4 dot jots. The page says videos past 9 minutes were usually left before halfway, and narration stays at most about 900 words. Those effect sizes and the viewing figure are the page's claims.

- Use: apply
- Category: Psychology
- Evidence: read
- Creator: lemonface0309
- Entries: e3254
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-learn-anything/references/learning.md

## Check a method

### m358 Boris Cherny Claude Code masterclass

The engineer who created Claude Code released a free 28-minute video.

Source sentence: Evolving AI's two-slide post says the engineer who created Claude Code released a free 28-minute video.

The clip shows the speaker saying he is Boris, a member of technical staff at Anthropic, and that he created Claude Code. Slide 2 names him Boris Cherny and lists CLAUDE.md files, memory, shortcuts, parallel sessions, better prompts, and getting Claude to check its own work. The only setup line shown is npm install -g @anthropic-ai/claude-code. The post says to comment Claude for the link, so the masterclass itself is not in these slides. The claim that $300 courses cover less than the first 10 minutes is the post's claim.

- Check: Slide 2 names him Boris Cherny and lists CLAUDE.md files, memory, shortcuts, parallel sessions, better prompts, and getting Claude to check its own work.
- Use: apply
- Category: Research
- Evidence: watched
- Creator: evolving.ai
- Entries: e349
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/DgCsfMdAGiz/

### m359 Keyword map for search and AI answers

Ken Van Vorhis shows eight steps for an exotic car rental site, Prometheus Exotics.

Create a Google Ads account, find what clients search for, map the top searches, plan one page per keyword, structure the site with Webflow CMS, design templates with clear titles and FAQs, add custom code so AI systems can read the site, and use Claude to write the copy. He says Claude was given Keyword Planner access and tested about 100,000 keywords, and that Claude spent about 1.5 hours writing keyword-loaded copy. The Webflow page shown is a Nissan GT-R rental in San Diego, and the code block shows schema.org JSON-LD. He says the unfinished site already appears in ChatGPT, Gemini, Copilot, and Meta results for some searches. Those ranking claims are his.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: kenvanvorhis
- Entries: e352
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dd8jsuhtBmp/

### m360 Charles Instagram reels already catalogued

Four linked Instagram reels from Charles Liu match videos already extracted from his TikTok catalog: the ten-site comparison, the Yasir Noori footer reel, the UI library list including motionsites.ai and horizonx.so, and the five sports-poster rules.

The Instagram captions match those TikTok captions. No new design rule was added from the Instagram copies.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e358
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgS-GIaSB0z/

### m361 Inspiration libraries

Dribbble's inspiration roundup names Behance for full projects, Pinterest for boards, Typewolf and Fonts In Use for type in context, Mobbin and Mobile Patterns for product screens, and The Component Gallery for real design-system components.

A separate inspiration guide adds Muzli, Designspiration, Awwwards, Refero, and Savee, and says to write down the problem before collecting references. These are resource lists, not measured rankings.

- Use: apply
- Category: Research
- Evidence: read
- Creator: dribbble
- Entries: e2539
- Limit: Read from the public page. The video was not watched.
- Source: https://dribbble.com/resources/tips/inspiration-for-designers

### m362 Design education channels

Roundups of UI YouTube channels repeatedly name DesignCourse with Gary Simon for design plus frontend, Flux Academy with Ran Segall for freelance and process, Mizko for advanced Figma and design systems, and Jesse Showalter for design-to-development workflow.

Subscriber counts in those roundups vary by publish date and were not rechecked here.

- Use: apply
- Category: Research
- Evidence: read
- Creator: unicorn-club
- Entries: e2540
- Limit: Read from the public page. The video was not watched.
- Source: https://unicornclub.dev/articles/2024-11-01-best-youtube-channels-for-ui-designers-2025/

### m363 Instagram results on the card

The public guide pulls Instagram insights every hour for posts from the last 30 days: views, reach, likes, comments, saves, shares, interactions, and watch time.

If one metric fails, the request is retried without it. Posts made by hand are matched by media id, then by caption and time. Cards show when the numbers were last checked.

- Use: apply
- Category: Research
- Evidence: read
- Creator: ty.farrago
- Entries: e2580
- Limit: Read from the public page. The video was not watched.
- Source: https://codetavern.world/factory

### m364 App Store screenshot techniques

Across Headspace, Spotify, Strava, and Duolingo remakes he names: affect heuristic, halo effect, narrative transportation, visual hierarchy, anchoring, mere-exposure, equal lightness in OKLCH, cognitive load, social proof, Zeigarnik effect, breaking elements out of the phone, mental simulation, authority, goal-gradient, identity language, Hick's law, signature move, primacy effect.

He puts the hook, proof, and best feature in the first three screenshots because search often shows only those. The stored public caption names mere-exposure, Hick's law, signature move as word tiles, social proof as 4.7 from 5.6M ratings, and primacy as the first 3 screenshots. This frame recheck shows the Duolingo remake: purple screenshots before, green screenshots after, the Mere-exposure effect label, the Hick's law label, word tiles, the mascot breaking out of the first screenshot, and a rating shown as 4.7 · 5.6M ratings · Editors' Choice. The frames read do not show Headspace, Spotify, or Strava, and they do not show the first-three-screenshots rule. The earlier list and the caption stay.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e318, e2956
- Limit: Checked against the video. This frame recheck shows the Duolingo remake, the mere-exposure and Hick's law labels, word tiles, the mascot, and the 4.7 rating. It does not show Headspace, Spotify, Strava, or the first-three-screenshots rule. The earlier list stays.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709561662524771590

### m365 Age picker principles

Fitts's law, visual hierarchy, Von Restorff, object constancy, snapping, motion blur, natural mapping, tabular figures, animating only the digit that changed, inertia, multimodal feedback, hover glow, skeuomorphism.

The stored public caption names the same principles and says the age picker looks and moves like a real dial, and that older rolls up and younger rolls down. This frame recheck shows an opening card with a horizontal slider, 25 years old, and Step 3 of 7. Later frames show a dark card, How old are you?, an enlarged age, an orange marker, and a horizontal tick scale. One frame shows the digits blurred between 33 and 34 under the caption Animate the transition. The frames show a horizontal scale through the end card at 25. They do not show a circular wheel or a dial. They do not label snapping, and they do not print the principle names. e2957 says he turns the slider into a wheel and bends the line into a wheel. The caption says a real dial. The frames show a horizontal scale. All three stay. The earlier principle names stay.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e319, e2957
- Disagrees with: m469
- Limit: Checked against the video. This frame recheck shows a horizontal slider and a horizontal tick scale. It does not show a wheel or a dial, and it does not print the principle names. The earlier names stay.
- Source: https://www.tiktok.com/@charles.unemployed/video/7703604691388697863

### m366 Check one read against another

A single auto-caption or a single model summary is weaker evidence.

Source sentence: Extrapolation from the watched set.

Jens Heitmann asks for two reads of the same video, frames plus transcript, or Claude plus Gemini, and says the human only needs to inspect the conflicts. A single auto-caption or a single model summary is weaker evidence. Entries in this dataset mark whether they came from a watched video, a caption, or a transcript. Sources: e356, e342.

- Use: apply
- Category: Research
- Evidence: extrapolated
- Creator: multiple
- Entries: e362, e356, e342
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://www.instagram.com/reel/Db1USzsMNnZ/

### m467 Paywall ladder, watched

Charles Liu scores a paywall from 0 to 10. A feature list is 0.

Source sentence: Charles Liu scores a paywall from 0 to 10.

A feature list is 0. Outcome copy is 2. Price anchoring is 4, shown as $6.55 a day against a $5 coffee and a $100 trainer session. Social proof is 6. On-screen text says 270 percent more likely to sell and credits Spiegel Research Center. That figure is a claim, not rechecked here. Objection handling is 8. On-screen text says Blinkist gained 23 percent conversions with a reminder 2 days before the trial ends. That figure is a claim. Fitts's law is 10: a huge accent call to action is repeated after each section. The earlier note credited Blaze Smith. That credit was not shown. This upgrades e317.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2955, e317
- Supersedes: e317
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717035465089518869

### m468 Duolingo screenshot remake, watched

Charles Liu remakes language-app screenshots. He changes the color and labels the mere-exposure effect.

Source sentence: Charles Liu remakes language-app screenshots.

He changes the color and labels the mere-exposure effect. He shortens headlines to one idea and labels Hick's law. He puts headlines in word tiles. He lets a character break out of the first screenshot. He adds a rating, shown as 4.7 from 5.6M ratings, and a mascot. The earlier App Store note e318 listed a longer set of principles across Headspace, Spotify, Strava, and Duolingo, and said the first three screenshots should carry the hook, proof, and best feature. That longer list was not shown in this video. A later frame recheck of this video shows the Duolingo remake and the mere-exposure and Hick's law labels. It does not show the longer Headspace, Spotify, and Strava list or the first-three-screenshots rule. Those earlier figures stay.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2956, e318
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709561662524771590

### m469 Age picker steps, watched

Charles Liu turns an age slider into a wheel. He makes it draggable and enlarges the selected age.

Source sentence: Charles Liu turns an age slider into a wheel.

He makes it draggable and enlarges the selected age. He adds snapping. He adds motion blur and a monospace face so digits do not jitter. He adds momentum so the line keeps moving. He bends the line into a wheel. The earlier note e319 also named Fitts's law, Von Restorff, object constancy, natural mapping, tabular figures, animating only the changed digit, multimodal feedback, hover glow, and skeuomorphism. Those names were not shown. A later frame recheck shows a horizontal slider and a horizontal tick scale, including the end card at 25. It does not show a circular wheel. The stored public caption says the picker looks and moves like a real dial. The earlier wheel sentences, the caption, and the horizontal scale stay.

- Check: He adds motion blur and a monospace face so digits do not jitter.
- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2957, e319
- Disagrees with: m365
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7703604691388697863

### m470 Hamburger menu history, watched

The three-line menu was drawn for the Xerox Star in 1981, on a 16 by 16 pixel grid, to look like a small list.

Source sentence: Charles Liu says the three-line menu was drawn for the Xerox Star in 1981, on a 16 by 16 pixel grid, to look like a small list.

He names Norm Cox. The screen shows the Star priced at $16,500. Xerox's 15 April 1981 spec calls the menus repositories for less frequently used, miscellaneous commands. A quote attributed to David Canfield Smith says the menu was kept out of the way. The earlier note credited Winnie. That credit was not shown. This upgrades e320.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2958, e320
- Supersedes: e320
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717707823961885972

### m471 Why links are blue, watched

The first browser, in 1990, was grayscale and used underlines.

Source sentence: Charles Liu says the first browser, in 1990, was grayscale and used underlines.

A Mosaic release note dated 12 April 1993 says unvisited links became blue with a solid underline, and visited links became dark purple with a dashed underline. He quotes Tim Berners-Lee calling the color just a default. A later screen says the reason given in 2023 was that Marc Andreessen liked blue. The earlier note credited Winnie. That credit was not shown. This upgrades e321.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2959, e321
- Supersedes: e321
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7717356150504836404

### m472 Launch and privacy claims, watched

Charles Liu lists 10 ways a vibecoded app could be fined or billed, and shows a real-world source for each.

The figures are on-screen claims, not rechecked here. No privacy policy: $2,500 per download, citing a Delta app report. API key in the frontend: $15,400. Texts without consent: $500 per text, citing the TCPA. No row-level security: up to $799 per user. Kids data without a parent: a $150,000 FTC settlement. No SMS rate limit: $60 million a year, citing a Twitter claim. Google Fonts not self-hosted: 100 euros, citing a German court. No spending limit: a $104,500 hosting bill. Face scans without consent: $5,000 per person. A chatbot that invents a policy: $812, citing Air Canada. The earlier note said he called this not legal advice. That sentence was not in this watch report. This upgrades e322.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2960, e322
- Supersedes: e322
- Disagrees with: m688, m692, m694, m695, m696, m697
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713631639053536530

### m474 Marketing formulas, watched

Charles Liu lists 10 marketing frameworks. Health, wealth, and relationships: build for a need whose pain does not go away.

Source sentence: Charles Liu lists 10 marketing frameworks.

Health, wealth, and relationships: build for a need whose pain does not go away. Value equation: dream outcome times likelihood, divided by time delay and effort. He credits Alex Hormozi and shows $100M Offers. Reframing: people react to the story, not the price, with L'Oreal's because-I'm-worth-it campaign. Cost of inaction: doing nothing has a price. Aha moment: people stay once the use clicks. TOFU, MOFU, and BOFU: get seen, build trust, make the sale. Audience intent: a search is higher intent than a scroll. Market awareness: unaware, problem aware, solution aware, product aware, most aware. Market sophistication: a claim that has been heard stops working. Purple cow: make something worth noticing, with Liquid Death as the example and Seth Godin's book shown. The earlier note credited Gigi Yaps. That credit was not shown. This upgrades e323.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2962, e323
- Supersedes: e323
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715150657899990292

### m538 Headspace screenshots, watched

Charles Liu redesigns Headspace screenshots. Swap the purple for the branded yellow, tagged affect heuristic.

Source sentence: Charles Liu redesigns Headspace screenshots.

Swap the purple for the branded yellow, tagged affect heuristic. Put the Apple Design Award up front, tagged halo effect. Span the screenshots from sunrise to sunset, tagged narrative transportation. Merge the first two slides into one sun face. Emphasize the key actions, tagged visual hierarchy.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3026
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710680257346505992

### m539 Spotify screenshots, watched

Charles Liu redesigns Spotify screenshots. Swap the purple for the lyric colors, tagged mere-exposure effect.

Source sentence: Charles Liu redesigns Spotify screenshots.

Swap the purple for the lyric colors, tagged mere-exposure effect. Cut the text to a single headline, tagged cognitive load. Update the font. Add a vinyl record and social proof, shown as 4.8 from 43M ratings. Pull the covers across the gaps.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3027
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710286399181835572

### m540 Strava screenshots, watched

Charles Liu redesigns Strava screenshots. Swap the purple for a dusk coastline, tagged mental simulation.

Source sentence: Charles Liu redesigns Strava screenshots.

Swap the purple for a dusk coastline, tagged mental simulation. Swap the font and add Apple's award, tagged authority. Run the orange route across every frame, tagged goal-gradient effect. Split the hook across the first two slides. Adjust the lighting and add shadows.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3028
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7709936096452283669

### m541 App Store screenshot techniques, partial watch

The Headspace, Spotify, Strava, and earlier Duolingo remakes show some of the principles named in e318: affect heuristic, halo effect, narrative transportation, visual hierarchy, mere-exposure, cognitive load, social proof, mental simulation, authority, and goal-gradient.

This pass did not see anchoring, equal lightness in OKLCH, Zeigarnik, breaking elements out of the phone, identity language, Hick's law, signature move, or primacy named on these videos. A later frame recheck of the Duolingo video named on e318 shows Hick's law on that video. This note's own watch of the Headspace, Spotify, Strava, and earlier Duolingo remakes did not see Hick's law named on those videos. Both stay.

- Use: apply
- Category: Research
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3029, e318
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7710680257346505992

### m565 Store screenshots skill, read

The charles-store-screenshots skill builds store screenshot sets as one strip.

Frames 1 and 2 are one hook. Every seam is crossed. After the hook, one idea per frame and six words or fewer. Headlines are at least 40px on a 440px frame, or 46px for serifs. Show real UI, never redrawn UI. Name one signature move. Use up to three colours plus one accent, and two typefaces at most. Put real proof in the first frames, and never print a rating or award that is not real. On Google Play, leave ratings, ranks, awards, prices, and calls to action out of the frames. The skill says it checked Apple and Google size pages on 24 Nov 2026.

- Check: Headlines are at least 40px on a 440px frame, or 46px for serifs.
- Use: apply
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3053
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-store-screenshots/SKILL.md

### m596 Screenshot craft, read

The store screenshots craft page walks a lane tree once per set, then sets the defaults for that lane.

The lanes are Fun or gen z, Chaotic, Clean or editorial, Aesthetic, and Y2K. Pick one hook per set. A giant headline across the seam is at least 30 percent of the frame height, split between words, never inside a word. An object on a seam splits no more unevenly than 40/60. A phone on a seam tilts 12 degrees at most. A seam never crosses a face, and stays at least 10 percent of the photo's width away from it. Line height is 0.9 to 1.0 for caps and condensed faces, and 1.0 to 1.1 for sentence case. Keep at least 32px between the headline and the frame edge, and 24px to the UI below. Emphasis is at most one word per headline. Banned words include easy, powerful, seamless, all-in-one, ultimate, revolutionary, effortless, and AI-powered as a lead. Fail a frame with the default gradient, a centred phone, and a caption above, or with an indigo, violet, or purple gradient ground. The page says tells were checked 24 Nov 2026. The earlier line-height note e021 said headlines 110 percent. This page's store headline line heights are 0.9 to 1.1. Those figures disagree.

- Check: A giant headline across the seam is at least 30 percent of the frame height, split between words, never inside a word.
- Use: apply
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3084, e021
- Disagrees with: m055
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-store-screenshots/references/craft.md

### m604 Looking at a piece, read

Write the first thing the eye lands on, then the second, because that order is part of the look.

Source sentence: The extract-aesthetic looking page says write the first thing the eye lands on, then the second, because that order is part of the look.

Then read the grid, then each axis with its numbers: picture, camera, light, colour, type, layout, texture, marks, and idea. Zoom texture and small type to 3x to 8x, and look at the zoom before reading the probe. Usually missed: how hard the crop is, the lens, shadow depth, how small the accent is, the gap between the largest and smallest type, the empty ground, and where texture is absent. For websites, take the desktop at 1440 by 900, and the phone at 390 by 844 with a tool that emulates a phone, because Chrome's command line lays a live page out at 500px at least. For a set over 10 pieces, a tagger writes the tags and a fresh checker tries to disprove each tag from a crop and a probe. Keep confirmed tags, and take a correction that comes with a crop.

- Check: For websites, take the desktop at 1440 by 900, and the phone at 390 by 844 with a tool that emulates a phone, because Chrome's command line lays a live page out at 500px at least.
- Use: apply
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3092
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-extract-aesthetic/references/looking.md

### m687 Blind rounds, read

A round tests a frozen style page and pictures page with new makers, new subjects and new critics.

Source sentence: The blind rounds page says a round tests a frozen style page and pictures page with new makers, new subjects and new critics.

Three makers, then six critics. A same-hand critic whose control fails makes that judging VOID. Essence holds when the share of copies caught is no more than the share of real pieces accused. Quality holds when the copies' mean rank is at least as good as the real pieces'. A pass needs both. A tell two or more critics name is a fix. One critic's point on one piece is noise. Five rounds at most unless the person asks for more. Before spending more than 5 dollars on image generation in one round, tell the person and wait.

- Check: Essence holds when the share of copies caught is no more than the share of real pieces accused.
- Use: check
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3175
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-extract-aesthetic/references/blind-rounds.md

### m722 Launch critique, read

After the style frames, and after every build pass, look at the story sheet, the hit sheet, a strip through each transition, and the sheet at phone size, then score the rubric pass or fail.

Source sentence: The critique page says after the style frames, and after every build pass, look at the story sheet, the hit sheet, a strip through each transition, and the sheet at phone size, then score the rubric pass or fail.

A cinematic film runs the cinematic checks first. Every claim is followed by its proof, the first frame is already moving, and the end card does not sit finished past the ring. Everything the viewer must read is at least 3.5 percent of the height. One focal point, two grounds at most, and the accent under 10 percent of any frame. Every cut lands on a beat. Something lands at least every two beats. With the sound off, every idea is still on screen. Make at least two full passes, and stop when a pass finds nothing that would make the film better.

- Check: The critique page says after the style frames, and after every build pass, look at the story sheet, the hit sheet, a strip through each transition, and the sheet at phone size, then score the rubric pass or fail.
- Use: check
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3210
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/references/critique.md

### m723 Launch teardown, read

Learn a reference by looking at its frames, not by downloading it.

Source sentence: The teardown page says learn a reference by looking at its frames, not by downloading it.

Play it, pause it, and draw an overview of one frame a second, then closer readings through each text reveal, transition and landing. Write down the length, the ground, the accent, the type sizes, the shot list, how text arrives and leaves, the camera, the lens, the transitions, and where the music hits. Copy every claim word for word only to learn its rhythm and length, and never reuse a reference's words. Finish with what to borrow and what not to. Borrow the grammar, never the identity.

- Check: Copy every claim word for word only to learn its rhythm and length, and never reuse a reference's words.
- Use: check
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3211
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/references/teardown.md

### m732 Playful hill climb, read

Prototype three different directions on two or three lines before building all of them, varying the stage, the material and the move.

Source sentence: The hill-climb page says prototype three different directions on two or three lines before building all of them, varying the stage, the material and the move.

Fix a choice every card shares before fixing one card. His notes outrank the critics' path. Each round uses a fresh critic, who scores each version from 1 to 10 and lists problems biggest first. Fix the idea and the structure first, then the materials and the light, then collisions and type. Stop at the bar he named. Like this reference means a fresh critic scores it at least 8 for closeness, with nothing under 7 on the instant read. Stop sooner if three rounds in a row do not raise the score, and say what is holding it back.

- Check: Like this reference means a fresh critic scores it at least 8 for closeness, with nothing under 7 on the instant read.
- Use: check
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3220
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/playful-hill-climb.md

### m752 3D kit checks, read

A hook warns below a score of 4, or when the first event comes after 1.2 seconds.

Source sentence: The 3D kit check says a hook warns below a score of 4, or when the first event comes after 1.2 seconds.

The 3D skill note e3201 says the camera dives between 1.0 and 2.0 seconds. Both stay. The check lists lulls over 1.5 seconds and spans where nothing moves for more than 0.6 seconds. The 3D pacing note e3223 says never let 2.0 seconds pass without an event. Both stay. A static run is 3 or more seconds under 1.0 after the first second. A planned cut that changes too little should change the size by 1.5 times or the angle by 35 degrees, or keep one move. The pacing note e3223 says a whip is never used between framings that differ by less than 1.5 times or 35 degrees. Those two rules agree. A chunk on screen under 0.7 seconds is a flicker, and a chunk that ends on a leaning word must be empty. A final with audit lines exits 3. Night stills are judged at YAVG 30 to 50. The characters note e3224 says a character beat costs about $0.62 and 6 minutes. The kit tool page says the default video model is $0.157 a second and a typical generated object costs $0.53. Those prices are the pages' claims as of November 2026, and they stay as separate figures.

- Check: The 3D kit check says a hook warns below a score of 4, or when the first event comes after 1.2 seconds.
- Use: check
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3240, e3201, e3223, e3224
- Disagrees with: m713, m735, m736
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/references/kit.md

### m758 Analytics deep dive, read

The analysis stays read-only, and a change is a recommendation until the person asks for it. Choose one cut time in UTC before the first query, and bound every query by that cut.

Source sentence: The analytics deep dive skill says the analysis stays read-only, and a change is a recommendation until the person asks for it.

Choose one cut time in UTC before the first query, and bound every query by that cut. Extracts hold person ids, never names, emails or typed text. Money comes from server-side store events, never from app events. Read the code that sends a product event before trusting its name. Count per person unless the figure is labelled per showing. Compute trial to paid only on finished trials, and report billing retry as its own share. Split by platform first. Decide a price test on money per paywall viewer, never on trial starts alone. A finding that will lead gets a skeptic pass, and a finding that fails drops to directional or leaves the report. Numbers under 30 people are directional. The page says a deep dive that stops at the asked questions misses the biggest lever half the time. That share is the page's claim.

- Check: Extracts hold person ids, never names, emails or typed text.
- Use: check
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3246
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-analytics-deep-dive/SKILL.md

### m759 Analytics metrics, read

A trial is finished once the trial start is before the cut minus the trial length plus 2 hours.

Source sentence: The analytics metrics page says a trial is finished once the trial start is before the cut minus the trial length plus 2 hours.

Money per install and per viewer use cohorts whose install is older than the trial length plus 2 days. A cohort is mature for month 2 once its first renewal date plus 3 days has passed. Cancel means auto-renew turned off, and the trial or period still runs. Paywall to trial or purchase counts people who started a trial or bought within 1 hour of the first paywall view. The page says Apple and Google take 15 percent under their small-business programs and from the second year of a subscription, and 30 percent otherwise. That fee split is the page's claim. Prefer the proceeds the store reports over a computed fee. One more point on a lever is worth the people who reach it in a month, times 0.01, times the downstream conversion, times the value per payer.

- Use: check
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3247
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-analytics-deep-dive/references/metrics.md

### m761 Store billing traps, read

Check each billing setting against the live source before relying on it.

Source sentence: The stores page says check each billing setting against the live source before relying on it.

Apple's billing grace period is off by default. Removing a subscription from sale stops its renewals, trial conversions included, for everyone already on it. To stop selling a plan, stop showing it and leave it on sale. The page says Apple charges a trial conversion about 8 hours before the stated end, and Google refunds and revokes a purchase the app never acknowledges after 3 days. Those timings are the page's claims. Revenue comes from server events only. Leave the last day out of a trend, or mark it as still filling.

- Check: The stores page says check each billing setting against the live source before relying on it.
- Use: apply
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3249
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-analytics-deep-dive/references/stores.md

### m762 Analytics report, read

The first line states the sources, the exclusions and the cut.

Source sentence: The analytics report page says the first line states the sources, the exclusions and the cut.

Answer the person's questions in their own words, with the number, its denominator and the benchmark. Keep what matters most to at most six points. Every rate carries its denominator the first time. Every money figure says gross or after fees. Numbers under 30 people are directional or left out. Say correlation when it is one, and name the test that would prove the cause. Before delivery, every line of the coverage list is answered or marked not measurable, with the reason.

- Use: check
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3250
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-analytics-deep-dive/references/report.md

### m763 Analytics angles, read

The deep work uses six angles: activation, the paywall and pricing, trials and billing, acquisition and what customers say, trends and data quality, and benchmarks and competitors.

Source sentence: The analytics angles page says the deep work uses six angles: activation, the paywall and pricing, trials and billing, acquisition and what customers say, trends and data quality, and benchmarks and competitors.

Judge a content post at 48 hours. A finding that reverses in a large segment is a different finding. Competitor checks use public data only. Each subagent gets the cut, the read-only rule, the rigour bar and the output format, because a subagent knows only its brief.

- Use: apply
- Category: Research
- Evidence: read
- Creator: lemonface0309
- Entries: e3251
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-analytics-deep-dive/references/angles.md

## Run the work

### m367 Factory floor stations

Ty Farrago's watched reel shows a 3D content factory called Conveyor.

Two belts, short form and long form, carry video cards. The short-form stations shown are fresh idea, skeleton built, B-roll added, recorded, versions or to review, approved, scheduled, published, and results. A render zone sits after versions. The top navigation also shows Board, Forge, Bath, and Arena. Counts on screen were 28 short-form videos and 19 long-form videos at that moment.

- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: ty.farrago
- Entries: e2570
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgvw24gJddl/

### m368 Human role in the factory

The watched reel shows Ty speaking an idea, recording, and reviewing versions.

He leaves a timestamped note on a Gemini glasses video asking for his face to stay on screen longer under an AI Made Simple card. A robot then carries the card, and the label says Claude Code is answering the note. The Instagram caption is only Comment FACTORY. The full build prompt is not shown in the reel.

- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: ty.farrago
- Entries: e2571
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgvw24gJddl/

### m369 Factory review versions

In the watched reel, a versions panel compares v1, which had a white lower half, with v6, which uses full-screen B-roll below the speaker. Open notes and fixed notes are listed.

Source sentence: In the watched reel, a versions panel compares v1, which had a white lower half, with v6, which uses full-screen B-roll below the speaker.

Open notes and fixed notes are listed. One results card for a video posted to Instagram shows 2.7K views, 30 likes, and 0 comments. Those figures are what the screen showed for that video.

- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: ty.farrago
- Entries: e2572
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgvw24gJddl/

### m370 Wrong-guess feedback loop

Angus Sewell shows a feedback loop he calls a deliberate false statement.

PostHog flags stuck users from rage clicks, errors, repeats, or quitting a flow. Within an hour the app emails from the founder's inbox, says what it saw, and adds one guess that is wrong on purpose. Replies are saved to feedback-loop/corrections.md. When 3 or more people name the same cause, the loop opens a pull request and links the replies. After merge it emails those users one line that the issue is fixed. RULES.md on screen says never email anyone more than once a week, and never merge without the founder's OK. The demo app is Ledgerly. The CSV export dropped every row after 500. Four testers reported the missing rows. The repo shown is angussewell/ledgerly-feedback-demo. The speaker offers the prompt by commenting FBI, and the same six-step prompt is also visible on screen.

- Check: RULES.md on screen says never email anyone more than once a week, and never merge without the founder's OK.
- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: angus.sewell
- Entries: e324
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dg_DDDvy64b/

### m371 Claude Code reel edit system

Every video on his page is edited by Claude Code, and walks through seven steps.

Source sentence: Aiden Johnston says every video on his page is edited by Claude Code, and walks through seven steps.

A document of 255 hooks lets Claude pick one and compare it with his best videos. WhisperX timestamps every word so breaths, pauses, fillers, and repeated lines can be cut; the demo collapses a 3.264 second silence to 0.121 seconds when the gap is over 0.10 seconds. Captions show 2 or 3 words at a time. A pasted link is downloaded with yt-dlp and filed by feeling so music can be suggested. B-roll dropped in a folder is labeled and sorted, web screenshots come from an agent browser, and a Mac mini runs an iPhone simulator that Claude taps through and records. Transitions are hard cuts and occasional zooms, with a change about every 3 seconds. He says commenting reel does nothing, and tells viewers to paste the video into Claude.

- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: aidendjohnston
- Entries: e330
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DegOQG6Tydw/

### m372 Claude plus ElevenCreative ad team

MavGPT connects the ElevenLabs connector in Claude, then asks it to plan a Black Friday campaign and make the ads.

Claude returns three concepts: The Drop at 15 seconds, After Dark at 30 seconds, and One Weekend Only at 15 seconds. The screen shows four roles working together: scriptwriter, video producer, voiceover artist, and composer. A follow-up says one ad feels too much like an ad and asks for a phone-shot look. The same post promotes an ElevenLabs creator contest and a sale of up to 55 percent off select annual plans. Treat the ad results as a product demo, and the discount as a promotion shown in the video.

- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: mavgpt
- Entries: e337
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/DgIdW6KAxEP/

### m373 HyperFrames and reanimate editor

Jens Heitmann's video-editor setup uses heygen-com/hyperframes as a local editor that writes HTML and renders video, and NiazMorshed2007/reanimate to rebuild a move from a site, screen recording, mp4, gif, or Lottie and check the copy against the original.

The build order on screen is: cut one real take to a 1080 review MP4, turn liked motion into reusable B-roll blocks, optionally add a localhost timeline with word-snapped trims, then log decisions and make a lesson active only after approval. The note says pin both repos, with no HeyGen sign-in and no cloud render. The longer guide is offered by commenting VIDEO.

- Check: Jens Heitmann's video-editor setup uses heygen-com/hyperframes as a local editor that writes HTML and renders video, and NiazMorshed2007/reanimate to rebuild a move from a site, screen recording, mp4, gif, or Lottie and check the copy against the original.
- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: jens.heitmann
- Entries: e339
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dg6Mwjhx8v-/

### m374 Retro ad product swap

Angus Sewell calls the method copyright arbitrage.

He searches Internet Archive for old TV commercials, and the video shows a copyright table claiming that a work published from 1931 through 1963 with notice, whose copyright was not renewed, is in the public domain. That legal claim was not rechecked here. Claude breaks the chosen commercial into shots with timecodes and thumbnails. Higgsfield's Happy Wan model replaces the vintage product with the new product while the prompt says to keep camera jitter, studio lighting, film grain, and optical softness. Claude then cuts the shots together with quick dissolves. The caption marks the post as a paid partnership with Higgsfield and says Happy Wan is 2.5 times cheaper than Seedance 2.5. The full prompt is offered by commenting WORKFLOW, and a long swap prompt is also visible on screen.

- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: angus.sewell
- Entries: e341
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dg0LzIXSVIq/

### m375 YouTube channel to a cited skill

Jens Heitmann shows a three-part setup for teaching Claude Code a business skill from YouTube.

A repo shown as YOUTUBE TO AGENT reads videos, including settings on screen, and tags each rule with the video and minute. The caption names the repo JensHeitmann/youtube-to-agent. last30days, mvanhorn/last30days, searches Reddit, X, YouTube, TikTok, and other sources for who is being watched now. The prompt on screen says pull every long video, write down every step, setting, and rule with the video and minute, turn them into one playbook, add a check after every run, test it on one real task, then install it. The guide is offered by commenting EMPLOYEE.

- Check: The prompt on screen says pull every long video, write down every step, setting, and rule with the video and minute, turn them into one playbook, add a check after every run, test it on one real task, then install it.
- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: jens.heitmann
- Entries: e342
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dgqt7oks1p8/

### m376 Character sheet to a playable game

'rebuild this in Blender, detail by detail.' The demo rebuilds a ronin with a straw hat, red scarf, and katana.

Source sentence: MavGPT uploads a four-view character sheet and says 'rebuild this in Blender, detail by detail.' The demo rebuilds a ronin with a straw hat, red scarf, and katana.

A second prompt asks for a playable game with real controls. The shown game is White Road, with WASD to move, J to slash, K to parry, and Space to dash. The trick named on screen is connecting the Higgsfield MCP at https://mcp.higgsfield.ai/mcp and asking HappyWan for a gameplay clip. The video says HappyWan is 2.5 times cheaper than Seedance 2.5. The gameplay footage is presented as the generated result. The full setup is offered by commenting Game.

- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: mavgpt
- Entries: e346
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DgxMbGgyzeq/

### m377 Tastebook from reference edits

AI edits look generic when the model has no tastebook.

Source sentence: Angus Sewell says AI edits look generic when the model has no tastebook.

The style prompt downloads 3 to 5 reference videos, transcribes them with word timestamps, detects cuts with ffmpeg, logs average shot length, cuts in the first 10 seconds, and where zooms, captions, B-roll, and sound effects land, then writes TASTEBOOK.md with rules, examples, and timestamps. A demo analysis of reference videos reports 412 cuts and an average shot of 1.8 seconds, with rules such as cut every 1.8 seconds, zoom on the punchline, and caption the key words. The prompt then asks a Premiere Pro MCP to cut raw footage to that tastebook and to report every rule it could not follow. A second prompt sends each script line to a small fast model, named Jev in the prompt, for a KEEP, DELETE, or MOVE verdict, then applies those verdicts in Premiere. He also says 15 versions can be rendered if one edit is not trusted. He says AI editing can beat an average Fiverr editor and still lacks taste. The prompts are also offered by commenting taste.

- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: angus.sewell
- Entries: e350
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dfr-53Pt5Bm/

### m378 ChatGPT edit through DaVinci Resolve MCP

ChatGPT edited the video in DaVinci Resolve and that he did not touch Resolve.

Source sentence: Oren says ChatGPT edited the video in DaVinci Resolve and that he did not touch Resolve.

The steps on screen are: connect the DaVinci Resolve MCP from github.com/blackmagic-design/davinci-resolve-mcp, say where the files are, give a brief to cut, mix, caption, and grade, cut pauses, fix and normalize the voice and add music lightly, add captions in his font that follow the voice, color correct against reference videos, and place images behind him to match the captions. He says he gave four references of his own videos so the model could study the style frame by frame. The model shown is GPT-6 Astra in ChatGPT. The cheat sheet is offered by commenting edit.

- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: orenmeetsworld
- Entries: e354
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DdZIP2JN0NF/

### m379 Two readers for a YouTube tutorial

Install bradautomates/claude-video so Claude gets frames and a transcript, get a Gemini API key from Google AI Studio because Gemini can take a YouTube link, and merge both reads into one timeline.

Source sentence: Jens Heitmann's earlier reel says to install bradautomates/claude-video so Claude gets frames and a transcript, get a Gemini API key from Google AI Studio because Gemini can take a YouTube link, and merge both reads into one timeline.

The framework on screen treats frames as what was seen and the transcript as what was said, builds beats with timestamp, screen, speech, and change, and marks inference and gaps. The caption adds that the two reads are reconciled into a spec labeled confirmed, single source, or conflict, and that only the conflicts need a human check before skill-creator writes the agent. The guide is offered by commenting YouTube.

- Check: The caption adds that the two reads are reconciled into a spec labeled confirmed, single source, or conflict, and that only the conflicts need a human check before skill-creator writes the agent.
- Use: apply
- Category: Workflow
- Evidence: watched
- Creator: jens.heitmann
- Entries: e356
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Db1USzsMNnZ/

### m380 Factory house rules

The public guide's CLAUDE.md rules say: nothing posts, sends, spends, or deletes without a yes for that action; keys stay in a private folder outside the project; tests never touch live Instagram; screens that show numbers say when they were last checked; a part is not done without a screenshot, command output, or test; captions follow voice.md; work arrives through a doorbell watcher; and the computer stays usable, with one heavy render at a time.

- Check: The public guide's CLAUDE.md rules say: nothing posts, sends, spends, or deletes without a yes for that action; keys stay in a private folder outside the project; tests never touch live Instagram; screens that show numbers say when they were last checked; a part is not done without a screenshot, command output, or test; captions follow voice.md; work arrives through a doorbell watcher; and the computer stays usable, with one heavy render at a time.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: ty.farrago
- Entries: e2574
- Limit: Read from the public page. The video was not watched.
- Source: https://codetavern.world/factory

### m381 Build the video before recording

The public guide's build-ahead step writes script.md in the creator's voice, with the hook in the first line and about 45 to 75 seconds for short form.

beats.md lists each spoken line, what is on screen, and the sound under it. Assets are gathered with sources recorded. A practice cut checks timing, with voice around -16 LUFS and music 10 to 13 dB under the voice. The card gets a Record tag only after that practice passes.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: ty.farrago
- Entries: e2575
- Limit: Read from the public page. The video was not watched.
- Source: https://codetavern.world/factory

### m382 Timestamped review notes

The public guide calls the review room the Forge.

A note is left at a second in the video. Revise now queues the open notes. The new version records what changed for each note, and the reviewer can mark each note fixed or not yet. Approve is a separate button.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: ty.farrago
- Entries: e2576
- Limit: Read from the public page. The video was not watched.
- Source: https://codetavern.world/factory

### m383 Doorbell wakes the editor

The public guide describes tools/watch.mjs. It checks for queued revise and build requests every 2 seconds, waits until the newest request is at least 5 seconds old, then exits so Claude Code can take the work.

Source sentence: The public guide describes tools/watch.mjs.

It checks for queued revise and build requests every 2 seconds, waits until the newest request is at least 5 seconds old, then exits so Claude Code can take the work. A request allows reversible work on that video. Posting, messages, paid credits, and deleting files still need a yes.

- Check: It checks for queued revise and build requests every 2 seconds, waits until the newest request is at least 5 seconds old, then exits so Claude Code can take the work.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: ty.farrago
- Entries: e2577
- Limit: Read from the public page. The video was not watched.
- Source: https://codetavern.world/factory

### m384 Record and cut the first version

Record opens the creator's recorder and watches a recordings folder.

Source sentence: The public guide says Record opens the creator's recorder and watches a recordings folder.

The first finished file within 45 minutes is copied, and the original is left in place. Version 1 is transcribed with Whisper, long pauses and retakes are cut without cutting a word, B-roll is placed from beats.md, captions and music are added, loudness is checked at -16 LUFS with true peak under -1.5 dBTP, and the export is 1080x1920.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: ty.farrago
- Entries: e2578
- Limit: Read from the public page. The video was not watched.
- Source: https://codetavern.world/factory

### m385 Posting desk rules

The public guide's posting desk starts with live posting off.

A booking must be at least 2 minutes ahead and at most 15 days ahead, at least 1 hour from another booked post, and must have a caption of at most 2,200 characters. Default slots are 9:15, 11:15, 14:15, 17:15, 19:15, and 22:15. If the desk was off when a post was due, the post is marked missed and a new time is requested. Going live requires typing go live.

- Check: A booking must be at least 2 minutes ahead and at most 15 days ahead, at least 1 hour from another booked post, and must have a caption of at most 2,200 characters.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: ty.farrago
- Entries: e2579
- Limit: Read from the public page. The video was not watched.
- Source: https://codetavern.world/factory

### m386 Break the default AI layout

A vague request for a unique page still returns the average.

Source sentence: Hedhli says a vague request for a unique page still returns the average.

The article's method is to react to several rough directions, name what to avoid, and steer the next prompt from those reactions. It also says to delete extras the model adds: glows, highlights, repeated labels, and nested cards. A second model can critique screenshots, but that critic step is the author's method, not a measured result.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: sami-hedhli
- Entries: e2621
- Limit: Read from the public page. The video was not watched.
- Source: https://samihedhli.com/articles/ai-generated-design-tells/

### m387 Spacing before decoration

A practical order is: decide the relationships, apply a spacing scale, set type measure and line height, then add color and motion.

Source sentence: Extrapolation from the sources added in this scan.

Chainlift, Flux Academy, Dan Liu, and the Reddit checklists all put spacing and type relationships ahead of color and effects. A practical order is: decide the relationships, apply a spacing scale, set type measure and line height, then add color and motion. This note is drawn from those sources, not from one video.

- Use: apply
- Category: Workflow
- Evidence: extrapolated
- Creator: multiple
- Entries: e2558
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://www.youtube.com/watch?v=9ElrcTtAxzA

### m388 Give the agent a real tool

When adding a note, record the tool the video actually shows.

Source sentence: Extrapolation from the watched set.

Posts that show a working result usually attach a named repo, connector, or app: HyperFrames, reanimate, a DaVinci Resolve MCP, Lupa, ElevenLabs, Blender MCP, or a GitHub URL swap. Posts that only say an AI 'killed' a job, and leave the tool in a DM, do not contain the method. When adding a note, record the tool the video actually shows. Sources: e339, e345, e354, e353.

- Check: Posts that only say an AI 'killed' a job, and leave the tool in a DM, do not contain the method.
- Use: apply
- Category: Workflow
- Evidence: extrapolated
- Creator: multiple
- Entries: e359, e339, e345, e354, e353
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://www.instagram.com/reel/Dg6Mwjhx8v-/

### m389 Write the taste down

The shared rule is to store the reference, the rule, and an example with a timestamp, then ask the agent to report any rule it could not follow.

Source sentence: Extrapolation from the watched set.

Angus Sewell says an edit fails when the model has no tastebook. Jens Heitmann's editor saves each approved move. Aiden Johnston compares a new hook with his best videos. The shared rule is to store the reference, the rule, and an example with a timestamp, then ask the agent to report any rule it could not follow. Sources: e350, e339, e330.

- Use: apply
- Category: Workflow
- Evidence: extrapolated
- Creator: multiple
- Entries: e360, e350, e339, e330
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://www.instagram.com/reel/Dfr-53Pt5Bm/

### m560 Unslop skill, read

The charles-unslop skill turns an AI-looking screen into a designed one.

Render the screen and judge the screenshot. Audit the tells. Write a direction from the product: what it does, a concrete character, the world it belongs to, one moment, and one signature. Subtract before restyling. Delete anything whose loss you cannot name. Then fix copy, layout, spacing, type, colour, and icons, and add one moment only that product could have. Keep the product, its features, and its name. Do not invent capabilities. The skill says it is adapted from Damir Sokolovsky's unslop, CC BY 4.0.

- Check: Do not invent capabilities.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3048
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unslop/SKILL.md

### m561 Design principles skill, read

The charles-design-principles skill builds and critiques UI on principles. Use the fewest invisible lines.

Source sentence: The charles-design-principles skill builds and critiques UI on principles.

Use the fewest invisible lines. Balanced spacing beats equal spacing: the skill gives an icon side of a button 3px less padding than the text side, and trims 4px above a title. One primary action per view. One style language, with nested radius equal to outer minus border minus padding. Edges are translucent, black or white at 6 to 10 percent. One neutral temperature. Colour in OKLCH. Type by role: at most 5 sizes, 45 to 75 characters, leading 1.1 for display and 1.5 for body. Mask rather than cover. Map every state. Text at least 4.5:1, or 3:1 for large text. Hit areas at least 44 by 44 px on touch and 40 by 40 px on desktop. Hover only inside a hover media query. Inputs at least 16px on phones.

- Check: Text at least 4.5:1, or 3:1 for large text.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3049
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-design-principles/SKILL.md

### m562 Polish skill, read

The charles-polish skill takes a working interface from fine to finished.

Render it, name the weakest thing, fix hierarchy before details, and design empty, loading, error, and success states. Loading answers the press at once, shows a spinner only after 300ms and then for at least 500ms, and past 1 second uses a skeleton the size of the result. Use tabular numbers. Do not change font weight on hover. Reserve space so content does not jump. Verify frame by frame. The skill says not to award a 10 to your own work.

- Check: Loading answers the press at once, shows a spinner only after 300ms and then for at least 500ms, and past 1 second uses a skeleton the size of the result.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3050
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-polish/SKILL.md

### m568 Unreasonable craft skill, read

The charles-unreasonable-craft skill holds a page or app screen to an award bar.

Explore at least three rendered directions before picking one. Design from one system. Every value is chosen on purpose. Say less in the copy. Check phone, tablet, laptop, and wide desktop, plus awkward widths. Measure from captures rather than trusting the eye. Use a fresh critic. The final pass looks for console errors, layout shift, typos, invented stats, contrast, focus, and reduced motion.

- Check: Explore at least three rendered directions before picking one.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3056
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unreasonable-craft/SKILL.md

### m588 Process reference, read

Explore only while a decision is open, and build the one thing once it is made.

Source sentence: The design-principles process page says explore only while a decision is open, and build the one thing once it is made.

If the person can describe the exact result, build it. If they have only a feeling, write 5 to 10 rules they can keep or cut, then build. Variants are three by default and never more than five. Name each variant's axis and title it by direction, never Option A, B, C. Variants that differ only in accent colour or copy count as one. Every variant uses the real fonts, tokens, components, hardest real content, and every state. Judge one at a time, at full size, never as thumbnails. A value nobody chose goes on a slider, then is hard-coded. A review opens with Blocked, Approve with changes, or Ship it. Every finding names the current value, the target, and the principle. Never pad a review with invented nitpicks.

- Check: Variants are three by default and never more than five.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3076
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-design-principles/references/process.md

### m598 Polish critique, read

Walk six lenses one at a time, so one kind of problem does not hide another: context, first look, looks, behavior, consistency, and the person.

Source sentence: The polish critique page says walk six lenses one at a time, so one kind of problem does not hide another: context, first look, looks, behavior, consistency, and the person.

Look at captures at the real viewing size. Write each finding as severity, what is on screen, what it costs the person, the evidence, and the fix and why. Count, name, and measure. Sort by severity. Within a severity, wrong structure comes before wrong behavior, which comes before wrong looks. End with the three to five changes that matter most. A fresh critic gets only the brief, the captures, this file, and the skill's score anchors. Use a new critic for each pass.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3086
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-polish/references/critique.md

### m600 Craft critique, read

Walk six lenses in order and keep each lens separate: context, first impression, visual, interface, consistency, and the person. Write each problem as what is on screen, what it costs the person, and the fix.

Source sentence: The unreasonable craft critique page says walk six lenses in order and keep each lens separate: context, first impression, visual, interface, consistency, and the person.

Write each problem as what is on screen, what it costs the person, and the fix. Rank wrong structure before wrong behavior, and wrong behavior before wrong looks. Website scores follow Awwwards weights: design 40 percent, usability 30, creativity 20, content 10. On this skill's scale, solid professional work that nobody will remember scores 7, and 6 and below has visible problems. Use a fresh critic every round. One round is the default. Keep going only when the user asks. If they name a bar and no number, the bar is 9 or more, with no criterion below 8.5. If three rounds in a row do not raise the score, stop and say what is holding it back. Naming an award is not a request for more rounds.

- Check: If three rounds in a row do not raise the score, stop and say what is holding it back.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3088
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unreasonable-craft/references/critique.md

### m601 Craft verification, read

Capture the work, read its motion frame by frame, and measure it.

Source sentence: The unreasonable craft verification page says capture the work, read its motion frame by frame, and measure it.

Default web widths are 360, 390, 768, 1024, 1280, 1440, and 1920. Add the widths where the layout changes. Capture again with reduced motion: the motion should turn into a fade or nothing. Read a contact sheet for a jump, an abrupt start or stop, overshoot that never settles, straight-line paths where an arc would be natural, layout shifting mid-animation, and interruption that snaps back. Measure edges in points. One text edge per screen. Icon buttons line up by the glyph, not the tap target. The same relationship gets the same gap. Capture every screen as empty, loading, error, success, and offline, in light and dark, with reduced motion. Do not skip verification because a tool failed. Fix the tool, or capture another way.

- Check: Read a contact sheet for a jump, an abrupt start or stop, overshoot that never settles, straight-line paths where an arc would be natural, layout shifting mid-animation, and interruption that snaps back.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3089
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unreasonable-craft/references/verification.md

### m603 Craft assets, read

Art-direct generated assets from the system and ship them light.

Source sentence: The unreasonable craft assets page says art-direct generated assets from the system and ship them light.

Model lineups change, so never pick a model from memory: check today's date and what each provider offers now, use the best model for the job, and record the model and the date. Brief every generation with palette, light, lens, materials, mood, composition, and the space the layout needs. Reject garbled text, wrong hands, plastic skin, impossible light, stock-photo staging, and the same face everywhere. Keep a series on the same light, grade, and style. Ship images as AVIF or WebP with a fallback, srcset, and explicit width and height. Video uses H.264, with a poster frame. Autoplay only when muted decoration, and never play sound without a tap. Do not present generated people as real customers, staff, or reviewers, and do not use a real person's likeness without permission. The page also says to find key names in env files without printing the values.

- Check: Model lineups change, so never pick a model from memory: check today's date and what each provider offers now, use the best model for the job, and record the model and the date.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3091
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-unreasonable-craft/references/assets.md

### m606 Writing the look up, read

The style guide carries every decision and stays under 150 lines.

Source sentence: The extract-aesthetic write-up page says the style guide carries every decision and stays under 150 lines.

It holds 3 to 8 rules, each held by at least 80 percent of the set, then what changes per piece, how to make one, materials, avoid, and never. A rule any good designer follows anyway is deleted. How to make one is a process, not a layout, because positions produce one layout and three of those read as a template. Picture prompts come from measurements, never from the look's name or words like moody or cinematic. Never put the source's name, logo, words, watermark, or pictures on the new piece, and never give a reference image to an image model. The finished page shows the source's pieces, so it stays local or is published privately. Never publish it publicly. A good line carries a number and a why. A bad line says moody lighting or lots of negative space.

- Check: It holds 3 to 8 rules, each held by at least 80 percent of the set, then what changes per piece, how to make one, materials, avoid, and never.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3094
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-extract-aesthetic/references/write-up.md

### m634 Words, sets, and checks, read

Whose facts go on the sheet, how small type may be, how a set differs, and how a render is checked.

Source sentence: The words, sets, and checks page says whose facts go on the sheet, how small type may be, how a set differs, and how a render is checked.

Where the look's page gives a number for the same thing, the look's page wins. Never invent a date, a venue, a price, a name, or a figure. A figure goes on only when the primary record gives it or two sources agree. Fiction is labelled as fiction. A headline names the thing, states a fact with a number, or says plainly what happens. Never a twist or a tagline. Nothing is printed twice. Small type that the viewer must act on has a floor of 3.4 percent of the sheet's width. Furniture has a floor of 1.7 percent. Cut words before shrinking type. No two pieces in a set share more than one column after the first. On the phone copy, say which look it is, name the subject, and read the headline. A near-miss of 4 to 16 pixels is an error. With no way to start a fresh agent, skip the blind check and say so. Never report a blind check that did not run. The cover poster rules e3116 said facts and credits have a floor of 1.2 percent. This page's furniture floor is 1.7 percent, and it says the look's page wins. Both stay.

- Check: Never invent a date, a venue, a price, a name, or a figure.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3122, e3116
- Disagrees with: m628, m638
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/words-sets-checks.md

### m635 Generated pictures, read

Type and layout stay live and in code. If the person has their own picture, use it, never a generated stand-in.

Source sentence: The generated pictures page says type and layout stay live and in code.

If the person has their own picture, use it, never a generated stand-in. Make three and keep one. Count fingers, wheels, buttons, and anything else with a known count. Never ask for a poster, a layout, or a design. Never ask for lettering, numbers, or a logo. End every request with no text, numbers, logos, or watermarks. Name the light and where the darkest dark sits. Never give an image model anyone else's picture but the swipe file's. At most three reference images. After two copies, use the words alone. A generated picture is recorded as generated, and the delivery line says so. The page says its request rules are untested until a run uses them, and that every look with a picture moved to the model on 10 Dec without blind rounds. The neo-Swiss look page said never give a reference image to an image model. This page says its reference tree holds over a look page's older line. Those rules disagree. The neo-Swiss look note is e3117.

- Check: If the person has their own picture, use it, never a generated stand-in.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3123, e3117
- Disagrees with: m629
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/design/charles-create-graphics/references/generated-pictures.md

### m688 App audit skill, read

Map the app before checking anything: the stack, every third-party service, the personal data stored, who signs up, whether children could use it, what it charges for, what it texts or emails, and what its AI features can see and do.

Source sentence: The app audit skill says map the app before checking anything: the stack, every third-party service, the personal data stored, who signs up, whether children could use it, what it charges for, what it texts or emails, and what its AI features can see and do.

Then pick the checks that apply, and run each one as find, prove and rate. A match from a tool or a search is a lead, never a finding. Write the report, then stop: change no code until the owner says which fixes to make. Fix one finding at a time, then run that check again. A finding names its evidence and is traced to a stranger. Legal checks flag risk, they do not rule on it. The report ends by saying this is a checklist, not legal advice. The watched launch and privacy note e2960 said that sentence was not in the watch, while the earlier note e322 said he called this not legal advice. Both stay.

- Check: A match from a tool or a search is a lead, never a finding.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3176, e2960, e322
- Disagrees with: m472
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/SKILL.md

### m689 App audit README, read

The skill maps the app first, then runs only the checks that apply, and asks before it changes a line.

Source sentence: The app audit README says the skill maps the app first, then runs only the checks that apply, and asks before it changes a line.

The ten from the reel are PRIV-1 no privacy policy, SEC-1 a key in the frontend, MSG-1 texts without consent, DB-1 no row level security, KID-1 kids' data, COST-1 no rate limit on login codes, PRIV-2 Google Fonts from Google's servers, COST-6 no spending limit, SENS-1 face scans, and AI-1 a chatbot that makes up a policy. There are 92 checks in all. Which laws apply depends on where the business and its users are, so the legal checks flag risks and leave the ruling to the owner or their lawyer. The page ends: this is a checklist, not legal advice. The watched note e2960 said that sentence was not in the watch.

- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3177, e2960
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/README.md

### m690 Secret keys, read

A secret is anything that lets its holder spend money, read data or act as the app.

Source sentence: The secrets page says a secret is anything that lets its holder spend money, read data or act as the app.

Once it reaches the browser, a phone, a public repo or that repo's history, it is public. A leaked secret is rotated, not moved: create a new key, deploy it, then revoke the old one. A key that belongs in the client is not a leak while what it relies on holds. A browser key is restricted to its sites or app ids and to the APIs it needs, and a model key stays on the server. A missing secret fails closed, with no fallback. Logs keep ids, not secrets, and production source maps are not served. The host stores each secret as write-only, with separate values for production. The page says a leaked Google API key ran up $15,400 of Gemini charges. The watched note e2960 showed $15,400 for an API key in the frontend. The figures match as claims, and neither was rechecked here.

- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3178, e2960
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/secrets.md

### m691 Sign-in checks, read

Most apps inherit a provider's defaults, and the holes are the pieces the app adds around it.

Source sentence: The sign-in page says most apps inherit a provider's defaults, and the holes are the pieces the app adds around it.

The server verifies who the user is on every request and takes the user id only from that result. A one-time code the app checks itself is random, stored hashed, expires, and stops after a few wrong tries. A reset link is built from a configured address, never from the request, and works once. A redirect after sign-in accepts only a path on this site. Session cookies are HttpOnly, Secure and SameSite, and a password change ends the other sessions. An email is confirmed before the account can do anything that matters, and accounts link only on verified emails. An admin role is set only by the server, with a second factor, and the owner's own platform accounts need a second factor and a second owner. Sign-in, sign-up and reset screens give one message whether or not the account exists.

- Check: A reset link is built from a configured address, never from the request, and works once.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3179
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/auth.md

### m692 Data access checks, read

When the browser talks to the database directly, the database's rules are the only thing between a stranger and every row.

Source sentence: The data access page says when the browser talks to the database directly, the database's rules are the only thing between a stranger and every row.

Every table the client can reach has row level security on, and each policy is scoped to the owner. A policy of true on anything personal is a finding, and so is a role read from data the user can write. Plan, role, credits and similar columns are not on a row the user can update. A view or a function does not skip those rules. Uploads sit in private storage, with a short-lived signed link. A server route checks the session, filters by the signed-in user, and lets the user set only the fields they may set. A check that runs only in the browser is not a check. The page says California lets each consumer claim $107 to $799 after a breach of certain unencrypted data, if the business is under the CCPA. The watched note e2960 showed up to $799 per user for no row-level security. Both figures stay, and neither was rechecked here.

- Check: A check that runs only in the browser is not a check.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3180, e2960
- Disagrees with: m472
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/data-access.md

### m693 Input checks, read

Every check traces something a stranger controls to a place that interprets it.

Source sentence: The input page says every check traces something a stranger controls to a place that interprets it.

A query is built with parameters, never by joining the input into the query text. User content and model output are rendered as text, or sanitized before they are shown as HTML, and a link allows only http, https and mailto. A server that fetches a URL allow-lists the hosts, and otherwise refuses private and loopback addresses and redirects to them. A file is looked up by id, and a path that must be used is resolved and checked against the allowed folder. An upload has a size cap, its type is checked from the file, and it is served from a separate domain with the photo location data stripped. A server does not run input or model output as a command or as code. A redirect accepts a path on this site. A browser API allows a fixed list of origins, and a change of data is not made on a read. Security headers limit the damage when something else fails. The page says to prove a path by quoting each step, never by sending a payload to a live app.

- Check: The input page says every check traces something a stranger controls to a place that interprets it.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3181
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/injection.md

### m694 AI feature checks, read

A model is an untrusted input and an untrusted output at once.

Source sentence: The AI features page says a model is an untrusted input and an untrusted output at once.

An assistant that talks about prices, refunds, policies, bookings, health, money or the law answers only from the real policy text, with a link to it, and says so when the text does not cover the question. A tool that moves money has a hard limit and a confirmation. Every tool runs as the signed-in user, takes ids from the session, and asks before anything it cannot undo. Model output is treated like user input. Secrets and other customers' data stay out of the prompt. The privacy policy names each AI provider and what it receives, and training on users' content needs consent. A chat says it is an AI, and generated media is labelled. The page says Air Canada had to honour a bereavement refund its chatbot made up, CA$812.02 with interest and fees. The watched note e2960 showed $812. Both figures stay, and neither was rechecked here.

- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3182, e2960
- Disagrees with: m472
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/ai.md

### m695 Kids and sensitive data, read

An app aimed at children, or one whose owner knows children under 13 use it, asks for age in a neutral way and collects nothing beyond what is needed until a parent agrees.

Source sentence: The kids and sensitive data page says an app aimed at children, or one whose owner knows children under 13 use it, asks for age in a neutral way and collects nothing beyond what is needed until a parent agrees.

For under-13s there is no third-party tracking or ads before that consent. An app teens use reads the store's age signal where it is offered and limits features for minors. A face, voice or fingerprint scan comes after written consent, with a public retention policy and deletion when the purpose ends. Health pages carry no ad pixels, and sharing health data needs its own consent. Precise location is asked only when a feature needs it, and it is not sold. The page says BIPA gives each person $1,000 per negligent violation and $5,000 per reckless or intentional one, and since August 2024 that is once per person, not per scan. The watched note e2960 showed $5,000 per person for face scans without consent. The page says HyperBeard paid $150,000 in 2020 for ad trackers in its kids' games, and that civil penalties run up to $53,088 per violation. The watched note showed a $150,000 FTC settlement for kids' data without a parent. Both sides stay, and the amounts are claims.

- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3183, e2960
- Disagrees with: m472
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/kids-and-sensitive-data.md

### m696 Texts and email, read

A login code or a booking confirmation the person asked for is transactional, and a deal, a we-miss-you or a new-feature announcement is marketing.

Source sentence: The messaging page says a login code or a booking confirmation the person asked for is transactional, and a deal, a we-miss-you or a new-feature announcement is marketing.

A marketing text to a US number needs written consent kept on record: a checkbox that starts unticked, separate from the terms, with the business named and a way to opt out. An opt-out is honoured, including the standard words and any other reasonable no. Marketing texts and calls go between 9 a.m. and 8 p.m. in the recipient's local time. A business texting number is registered before launch. An AI or recorded voice call goes only to people who agreed to be called that way. A marketing email has a working unsubscribe link and the sender's postal address. The page says the TCPA lets each person sue for $500 per text, $1,500 if the sender knew. The watched note e2960 showed $500 per text. Both stay, and neither was rechecked here.

- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3184, e2960
- Disagrees with: m472
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/messaging.md

### m697 Privacy checks, read

Tell people what you collect and who gets it, do not do more than you said, and let them get out.

Source sentence: The privacy page says tell people what you collect and who gets it, do not do more than you said, and let them get out.

Every app that collects personal data posts a privacy policy written from what the app actually stores and sends, linked from the footer, every sign-up screen and the store listings. Fonts are served by the app, and analytics and ad pixels load only after consent, with Reject as easy as Accept. Where the sale and sharing rules apply, the app honours the Global Privacy Control signal before any tag loads. An account can be deleted inside the app, and the deletion removes the user's rows, files and processor records. A privacy address someone reads can produce one user's data. Each processor has its agreement accepted. The app stops collecting what it does not use, and keeps access logs long enough to investigate a breach. The page says CalOPPA sets up to $2,500 per violation. The watched note e2960 showed $2,500 per download. The page says a Munich court made a website pay a visitor 100 euros for sending their IP address to Google through Google Fonts. The watched note showed 100 euros. Both sides stay, and the amounts are claims.

- Check: The privacy page says tell people what you collect and who gets it, do not do more than you said, and let them get out.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3185, e2960
- Disagrees with: m472
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/privacy.md

### m698 Payment checks, read

Money is where a small mistake pays a stranger the most.

Source sentence: The payments page says money is where a small mistake pays a stranger the most.

A payment webhook verifies the signature on the raw body before it reads the event, and access is granted from that verified event, not from the success page. The price is looked up on the server. The plan is written only by the webhook and ends when the subscription does. A webhook that grants, credits or emails skips an event it already handled. Card numbers go to the payment provider's hosted page, never to the app's own server. A subscription shows the price, the renewal and how to cancel next to the button, and cancelling is online, in the same place the person signed up. Digital goods in a store app use the store's billing, except where a US link-out is allowed. A payment route requires a session and a limit, and the secret key is restricted and rotated. A marketplace that pays other people uses a product built for that, with written terms.

- Check: Card numbers go to the payment provider's hosted page, never to the app's own server.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3186
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/payments.md

### m699 Abuse and bills, read

A metered service with nothing in front of it is a bill anyone can run up.

Source sentence: The abuse and bills page says a metered service with nothing in front of it is a bill anyone can run up.

A text, an email, a model call or a sign-up that costs money has a limit per number, address, account or IP, and a bot check on a public form. A model route requires sign-in, a daily budget on the server, a cap on the output, and the model and the system prompt fixed on the server. Files are served from a store or a CDN, with upload caps. Every metered service has a hard cap where one exists, and an alert everywhere else. A function that can trigger itself has a guard, and retries are capped. A cost finding names the path to the paid service, the missing limit and a worst-case spend a day, from the provider's price. The page says never to test a limit by sending traffic. The page says Twitter said it lost $60 million a year to SMS pumping, and that a DDoS left one developer with a $104,500 Netlify bill. The watched note e2960 showed $60 million a year and a $104,500 hosting bill. Those figures match as claims, and neither was rechecked here.

- Check: A text, an email, a model call or a sign-up that costs money has a limit per number, address, account or IP, and a bot check on a public form.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3187, e2960
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/abuse-and-bills.md

### m700 Stores and accessibility, read

The privacy labels match what the app and each SDK collect, and a feature that sends personal data to an AI model asks before it shares it.

Source sentence: The stores page says the privacy labels match what the app and each SDK collect, and a feature that sends personal data to an AI model asks before it shares it.

An app that lets people create an account has a way to delete it inside the app, and Google Play also wants a web link. An iOS app that offers another company's sign-in also offers a login with equal privacy features. An app where people post or generate content has report and block, a filter, and a published contact. An iOS app ships its privacy manifest and asks before tracking. An Android app meets the current target SDK and asks only for the permissions it needs. A public page labels its images and inputs, uses real buttons, shows focus, meets 4.5 to 1 contrast, and respects reduced motion. A host of user uploads publishes a takedown process, and a reported intimate image is removed within 48 hours.

- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3188
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/stores-and-accessibility.md

### m701 Supply chain checks, read

Check the installed versions in the lockfile, not the ranges in the manifest, and upgrade a framework line that has a known hole.

Source sentence: The supply chain page says check the installed versions in the lockfile, not the ranges in the manifest, and upgrade a framework line that has a known hole.

A production dependency with a high or critical advisory is upgraded, replaced or removed, and the lockfile is committed. A package an AI added is confirmed to exist, with a real history, before it stays. A debug, test or seed route is deleted or guarded, and it is off in production. A preview uses its own database and keys, and it is not open to the public. CI does not check out untrusted code in a workflow that holds secrets, and an agent is pointed at a development database, read-only. A closed-source app checks licences, including fonts and images.

- Check: The supply chain page says check the installed versions in the lockfile, not the ranges in the manifest, and upgrade a framework line that has a known hole.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3189
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/drops/charles-app-audit/references/supply-chain.md

### m702 Reel plans, read

The plan is a skeleton of the reel, not its edit, and wherever the two disagree, the edit is right.

Source sentence: The reel plans skill says the plan is a skeleton of the reel, not its edit, and wherever the two disagree, the edit is right.

The plan holds the script he reads, the caption with its credits, the real assets with their sources, the music, and a published page with a moving mockup. A talk reel gives each line the layout the edit would pick. A list label is at most 5 words and names the one moment the item is remembered for. The script is what he says and nothing else. A comment ask is the last thing he says, as a sentence of its own, and the TikTok, YouTube and Facebook cut leaves it out. The caption credits everyone the reel draws on in one IB line, and no credit is drawn on screen. Real assets are used as they are, never rebuilt when the site already publishes the video. Timing stays an estimate until there is a cut.

- Check: Real assets are used as they are, never rebuilt when the site already publishes the video.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3190
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-reel-plans/SKILL.md

### m705 Claude editing, read

The goal is viewer retention, and the reel should feel like he made it himself on his phone, with the real thing over a recreation.

Source sentence: The editing skill says the goal is viewer retention, and the reel should feel like he made it himself on his phone, with the real thing over a recreation.

The word is the clock: every change is visible within 2 frames after the word that names it, and never before it. Captions, labels and timing follow what he said on the take, not the script. When he says a line more than once, keep the last clean take. Captions are Helvetica Neue Bold, 66 px, 2 or 3 words, white with a black outline. Music sits 8 to 9 dB under his voice, with no sidechain ducking. The export is 1080x1920, H.264, CRF 16. A reel that ends on a comment ask also gets a second cut without it, for TikTok, YouTube and Facebook. No hook title unless he asks for one. Something on screen changes every 2 to 3 seconds, and nothing stays still for more than about 3 seconds unless he is reading it or it is the payoff.

- Check: The word is the clock: every change is visible within 2 frames after the word that names it, and never before it.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3193
- Disagrees with: m734
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-claude-editing/SKILL.md

### m706 Editing formats, read

The format notes say a format is named by what one line gives the viewer, and these notes never override the editing skill's nevers.

A fast list shows each item on the first frame of its first word, and the payoff is the whole set. A list with explanations cuts to the full demo on the first word of the explanation. A step-by-step keeps one page changing in place, and each change is the only thing moving when it lands. A setup and payoff lands the result on the payoff word and holds it. A story puts a picture on every name, date, number and object as he says it. A claim shows its source, with the words he is saying highlighted. A showcase swaps demos fast. A quiz shows a countdown, and nothing marks the answer before the word that gives it. A format the notes have not seen starts by writing what one line gives the viewer.

- Check: The format notes say a format is named by what one line gives the viewer, and these notes never override the editing skill's nevers.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3194
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-claude-editing/references/formats.md

### m707 Launch videos, read

A launch film is 15 to 32 seconds, 8, 12 or 16 bars, and the product's real interface is filmed like a car commercial.

Source sentence: The launch videos skill says a launch film is 15 to 32 seconds, 8, 12 or 16 bars, and the product's real interface is filmed like a car commercial.

The cinematic style is the default, with words up 10 to 35 percent of the time. The cards style is used only when asked: on a real launch it was rejected as too much text. Every cut and hit sits on the song's beats. Words appear only where a picture cannot speak: the name and its promise in the first two seconds, a short line for each feature that needs one, and the close. The hit frame is still, and the camera moves between hits. Nothing on screen may show or claim what the product does not do. A muted feed still has to carry every idea.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3195
- Disagrees with: m721
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/SKILL.md

### m709 Launch music, read

A launch film starts where the song is already at full energy, the chorus or the drop, on its first downbeat.

Source sentence: The music page says a launch film starts where the song is already at full energy, the chorus or the drop, on its first downbeat.

The film is whole phrases long: 8, 12 or 16 bars, then a ring of 1 to 1.5 seconds. When the user's limit falls between two phrase lengths, the limit wins and the shorter phrase is used. Every cut lands on a beat, and something happens on every hard hit. A commercial song is fine in a private cut, and it never goes inside a published page or a shared preview. A preview uses a stand-in at the same tempo, and publishing the film needs a licence for the song.

- Check: A commercial song is fine in a private cut, and it never goes inside a published page or a shared preview.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3197
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/references/music.md

### m710 Explainer assets, read

Every line he explains gets one visual a muted viewer understands in the time it is up: the real thing, doing the thing, changing on his word.

Source sentence: The explainer assets skill says every line he explains gets one visual a muted viewer understands in the time it is up: the real thing, doing the thing, changing on his word.

The look changes how a card looks, never what it does, and a reel never mixes looks. Pick the form from what the line is doing: a fix, a principle, a term, a claim about a real product, a number, a mechanism, a showcase, or no explainer for a joke. Each frame has one subject and one change. The fix starts on the change word. Aim for 15 characters a second of reading time, never over 20. Text the viewer must read is 26 px or more, and anything that cannot reach its size is dropped, not shrunk. Before handing over, check every clip at phone size.

- Check: The look changes how a card looks, never what it does, and a reel never mixes looks.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3198
- Disagrees with: m716
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/SKILL.md

### m713 3D explainers, read

Every clause of the voiceover becomes something the viewer sees happen, on its word.

Source sentence: The 3D explainers skill says every clause of the voiceover becomes something the viewer sees happen, on its word.

Every noun, number, place and app the voice names is visible within 0.2 seconds of its word. One running example is introduced in the hook and carried through the beats that can show it. The skill says it returns at least every 40 seconds and is on screen in the last 5 seconds. The world is dark, with one warm accent on the subject of the explanation. Plan one event per 0.7 to 1.2 seconds of voice, and never 2.0 seconds without one. A camera setup lasts 1.5 to 4 seconds. Frame 0 is a finished beauty shot, already moving, and the camera dives between 1.0 and 2.0 seconds. In a talking-head reel, keep the face on screen for at least a third of the runtime, and leave the face for opinions, jokes and the hook. The kit file is too long to read whole, so a build reads one section at a time.

- Check: The skill says it returns at least every 40 seconds and is on screen in the last 5 seconds.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3201
- Disagrees with: m735, m752
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/SKILL.md

### m714 Arcade assets, read

Every idea in the voiceover becomes a playful, literal moment: the mascot doing it, the product UI doing exactly what is said, or the real thing, landing on the word.

Source sentence: The arcade assets skill says every idea in the voiceover becomes a playful, literal moment: the mascot doing it, the product UI doing exactly what is said, or the real thing, landing on the word.

The key change lands within 0.1 seconds of its word. Something moves at least every 0.4 seconds, and a hold over 1 second stays only on the last beat or a page being read. A beat's first frame already shows its finished world. The mascot causes the change in about two thirds of the beats. A product, site, book or person the voice names shows the real thing. Real people and brands are always real images, never generated. Captions and music are not this skill's job.

- Check: Something moves at least every 0.4 seconds, and a hold over 1 second stays only on the last beat or a page being read.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3202
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/SKILL.md

### m715 Sourcing reel assets, read

Write an asset brief before the search: the pick shows the line's words, and the other images are anchors a viewer recognises that are still about the subject. Use the real thing, not a recreation, and no stock photo.

Source sentence: The sourcing page says write an asset brief before the search: the pick shows the line's words, and the other images are anchors a viewer recognises that are still about the subject.

Use the real thing, not a recreation, and no stock photo. A found image is accurate to the date. Live pages are captured in dark mode when they have one, and an archived page stays as it was. Nothing political. No watermark, black bar or letterbox. Under the chin, a screen, photo or art is 1400 px or more on the long side, with 800 px as the floor, and a logo is 1000 px or more. Prefer the real page from the Wayback Machine on the right date, then official press images, then Wikimedia Commons. A famous artifact that exists only as a tiny copy is swapped for another real artifact from the same time, never upscaled. At most four sourcing agents, and only one captures from the Wayback Machine at a time. Look at every pick before keeping it.

- Check: A famous artifact that exists only as a tiny copy is swapped for another real artifact from the same time, never upscaled.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3203
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-reel-plans/references/sourcing.md

### m716 Reel plan file, read

The plan lives in one file, and the editing session reads it as a first draft.

Source sentence: The plan file page says the plan lives in one file, and the editing session reads it as a first draft.

Everything is on the 1080 by 1920 grid. A beat's say is the words as he says them, and a label is the written form when it differs. A change lands on the word that names it, never by seconds. Before there is a cut, a list line is estimated at 0.17 seconds a syllable plus 0.45 seconds, and at least 0.9 seconds, and a talk line at 3.3 words a second. The scripting voice note e3191 says he speaks about 3.3 words a second in a cut with demos and about 3.7 in a talking monologue. The explainer note e3198 says that before a take is cut, estimate 4.7 spoken words a second. Those rates are for different moments, and all three stay. A green-screen line puts his eyes at y 1245 and his chin at 1475, and the captions go above his hair. Never write a shorter caption that drops the credit. A list reel's title is Helvetica Neue Medium 56, and the subtitle is Regular 40. Timing stays an estimate until the cut file exists.

- Check: A change lands on the word that names it, never by seconds.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3204, e3191, e3198
- Disagrees with: m703, m710
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-reel-plans/references/plan.md

### m721 Launch grammar, read

Most of the file is the cards style, used only when asked, and where the two styles differ the cinematic page wins for a cinematic film.

Source sentence: The launch grammar page says most of the file is the cards style, used only when asked, and where the two styles differ the cinematic page wins for a cinematic film.

A cards film is a chain of claims, each followed by its proof within one or two bars. Two claims in a row read as slides, and a proof with no claim reads as a screen recording. Pick one spine before writing a word: promise then proofs, problem then product, or one task from start to finish. The first frame is already designed, with no fade from black. A new shot comes every one to two bars, and nothing holds longer than two bars. In the cards style, text fills 30 to 60 percent of the running time. The launch note e3195 says a cinematic film keeps words to 10 to 35 percent. Both stay, for their own style.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3209, e3195
- Disagrees with: m707
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/references/grammar.md

### m724 Explainer forms, read

Copy the gold's structure and change its content, and a copy that only changes the words is not done.

Source sentence: The forms page says copy the gold's structure and change its content, and a copy that only changes the words is not done.

A term gets one small move and a definition tab, with no Before or After tag. A flip keeps one crop and one scale for both states, and the change lands on the change word. A side by side shows one component twice, left always the before and right the after, and shows the difference instead of describing it. A fast list's item is the after only, filling the card, with no Before or After label. A real thing is cropped and marked, and the red never covers the tell. A measure draws a redline or a timeline on the number's word. A cause and effect holds everything else still for that beat. A showcase uses the strongest 3 to 8 examples, at 0.5 to 1.5 seconds each.

- Check: A real thing is cropped and marked, and the red never covers the tell.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3212
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/forms.md

### m726 Change marks, read

A flip whose difference is a still property marks the part that changes, and the mark is picked by what the line says changes.

Source sentence: The marks page says a flip whose difference is a still property marks the part that changes, and the mark is picked by what the line says changes.

An event that the viewer watches happen gets no mark, because the event is the mark. Alignment gets a guide, space gets a hatched band or a dimension line, and a part that moves is carried by the agent. The mark is on, in red, before the change, moves on the word, and turns green as the fix lands. One kind of mark a flip, up to 6 of it. The mark never covers what it marks, and it never looks like the UI: corner brackets, not a full box, and never a red ring round a field. Red only on the flaw, green only on the fix. No words, numbers or arrows on the mark.

- Check: The mark never covers what it marks, and it never looks like the UI: corner brackets, not a full box, and never a red ring round a field.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3214
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/marks.md

### m728 Agent cursor, read

A labelled, coloured pointer makes the change on his word, so the eye is already where the change happens.

Source sentence: The agent cursor page says a labelled, coloured pointer makes the change on his word, so the eye is already where the change happens.

A line under 2 seconds gets the agent only when the agent's action is the change itself. A longer line gets the agent for the change, and a plain pointer or a fingertip uses the product. One pointer at a time. The agent comes only where it changes the design itself. At most 4 agents, and their changes land at least 0.5 seconds apart unless the line is about them working at once. The colours, in order, are blue #0079CD, violet #9747FF, magenta #DE04A3 and teal #058193, never red or green. The cursor is never under 36 px tall in the final frame. It arrives before the word, acts on the word, and holds still while the result lands. It never covers what it changes, and it never travels on the word unless it is carrying the change.

- Check: At most 4 agents, and their changes land at least 0.5 seconds apart unless the line is about them working at once.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3216
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/agent-cursor.md

### m729 Real instances, read

When a line claims something about what AI or a real product makes, the card shows a page that really made it, never a recreation. Find the tell in the page's own code, not by eye.

Source sentence: The real instances page says when a line claims something about what AI or a real product makes, the card shows a page that really made it, never a recreation.

Find the tell in the page's own code, not by eye. The tell is 20 px or more in the final frame, true to the tab, out of place, and not the same page as the card before or after. Crop so every edge falls in a gap between lines of ink, and never cut a line of text through its letters. The clean look shows the plain crop and marks it. The playful look takes the tell out, puts it back with one move, and marks it in #ff2626. The page says the first AI-tells reel, raw crops with the tell marked in red, is his most-watched list reel. That play claim was not rechecked here.

- Check: The real instances page says when a line claims something about what AI or a real product makes, the card shows a page that really made it, never a recreation.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3217
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/real-instances.md

### m736 3D characters, read

A character beat is 1 to 1.5 seconds of a body part at macro scale, graded to the world, never a full cartoon figure or a clay mannequin. Use one when the line is about a human moment the viewer has to feel.

Source sentence: The characters page says a character beat is 1 to 1.5 seconds of a body part at macro scale, graded to the world, never a full cartoon figure or a clay mannequin.

Use one when the line is about a human moment the viewer has to feel. Never use one for a device action: build the device screen with the real interface and a thumb. At most one character beat per 15 seconds. Invent the person, and never prompt for a real person's likeness. One action per clip. Hold a beat 1.0 to 1.5 seconds, and cut out on motion. The page says the route it chose costs about $0.62 and 6 minutes a beat, at fal's November 2026 prices. Those costs are the page's claims. No text in the generated frames: put the words in the type layer.

- Check: The characters page says a character beat is 1 to 1.5 seconds of a body part at macro scale, graded to the world, never a full cartoon figure or a clay mannequin.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3224
- Disagrees with: m752
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/references/characters.md

### m737 3D plates, read

Use a plate when the scene is a place, and model it when the camera must go around it, inside it, or when the thing has to move.

Source sentence: The plates page says use a plate when the scene is a place, and model it when the camera must go around it, inside it, or when the thing has to move.

A plate holds for small moves only. One clear subject sits in the middle third, with depth layers and gaps between them. Nothing important touches the frame edge, and no thin thing, glass, mirror or water sits in front of the subject. Push-ins are the plate's best move. A sideways move stays slow and small. If the still has text, a cut-off subject, or a mirror in front, make it again. The page says a plate costs about $0.19 at fal's November 2026 prices. That cost is the page's claim.

- Check: The plates page says use a plate when the scene is a place, and model it when the camera must go around it, inside it, or when the thing has to move.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3225
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/references/plates.md

### m738 3D kit sections, read

The 3D kit sections read here say an overlay stays at least 60 px from the sides, and a caption fails the audit when more than 2 percent of its box is above luma 120.

A hero or title fails when more than 10 percent of its box is above luma 150, and a label fails above 20 percent. This note covers the contents, overlays, the lens, the film stage, the look palettes, and the gotchas. The later kit notes cover the shot rules, the captions, the props, and the checks. A caption chunk can wrap onto two balanced lines when a natural clause is over about 28 characters. A title's small line is at least 40 px, and a label's second line is at least 34 px. With a HUD on screen, a wide hero sits at y 400 or lower. The hook is finished on frame 0. Do not use fadeIn for a hook, because it fades the overlays with the picture, and the kit describes fadeIn as a fade from black. A word miss lands at the start of the shot or the video, so the console is checked after every render. A defocused object passing in front of the subject renders badly: keep it at the focus distance, or rack to it. Generated textures have light and shadow baked in, so a generated model takes a kit material. A draft renders 1 sample, with no depth of field, motion blur or soft shadows, and those are checked on 16-sample stills. Lens blur is scale-free: 0.006 is a hint, 0.01 subtle, 0.02 cinematic and 0.04 macro. The bokeh fill must stay above about 1.8, and the default of 2 closes the gaps between samples. The film stage's caption shade takes light out under the caption band, and 0.5 is one stop. A range of 0.4 to 0.6 suits most worlds, and 0.7 is strong. The shade cannot hide a glowing line, so the line stays out of the caption band. A hand-made scrim reads as a letterbox bar. One palette covers the whole video. Night-amber is a navy night with amber light, accent #ffb43c and glow #5aa8ff.

- Check: The 3D kit sections read here say an overlay stays at least 60 px from the sides, and a caption fails the audit when more than 2 percent of its box is above luma 120.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3226
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/references/kit.md

### m739 Arcade metaphors, read

Take the words being spoken and draw them literally, as a moment from a video game: the mascot doing it, the product doing it, or the real thing.

Source sentence: The metaphors page says take the words being spoken and draw them literally, as a moment from a video game: the mascot doing it, the product doing it, or the real thing.

Not a diagram, and not an icon. The cast is a host and one to three others, decided before the beat sheet. Claude sessions stay coral and differ by props, never by colour. Frame 0 is the hook. A beat's median is 0.8 to 1.0 seconds, and the key change lands on the stressed word. The mascot causes the change in about two thirds of the beats. Real things beat drawn things. A bad example is an invented product, unless he names the company himself. Show an idea first as the game moment, then as the product doing it. A tool launch follows the page's segment order, from the hook gag to the ask. The page credits the measured examples to Jake's reels. Those measurements are the page's claims.

- Check: Claude sessions stay coral and differ by props, never by colour.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3227
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/references/metaphors.md

### m741 Arcade build, read

A project is one scene file per beat, and a blueprint is a starting point, not a template to fill blindly.

Source sentence: The build page says a project is one scene file per beat, and a blueprint is a starting point, not a template to fill blindly.

Scene time starts at 0, and each key moment is the word's start minus the beat's start. Entrances start 0.05 to 0.12 seconds before the word so they land on it. Beats are contiguous, and a hard cut is the default. Every name the video shows lives in one names file. Key text is 30 px or more on the phone. Supporting interface text can be smaller, and texture text can be smaller still. When the viewer must read something small, push the camera onto it. A scene is a function of the timeline time: no clock, no unseeded random, and no timer. Fonts are named only through the kit's classes.

- Check: When the viewer must read something small, push the camera onto it.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3229
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/references/build.md

### m743 Arcade marks, read

A marker loop, an underline, an arrow, a stamp, a counter and a chart land on the timeline, copied from the blueprints rather than written from scratch.

Source sentence: The arcade marks page says a marker loop, an underline, an arrow, a stamp, a counter and a chart land on the timeline, copied from the blueprints rather than written from scratch.

A counter is stepped, not a smooth roll. A number the voice says is formatted as a real figure. A stamp lands turned, with a squash. Marker strokes default to 6 px at 1280 wide. A chart's bars grow while their values count. The page credits the marker measure to Jake's reels.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3231
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/references/annotate.md

### m745 Arcade cast, read

A generated character acts like the critter: placed by its feet, posed, and holding library props.

Source sentence: The cast page says a generated character acts like the critter: placed by its feet, posed, and holding library props.

Any blueprint that features the host takes the critter, the pal, or a generated character. A cast without anchors is measured before it is given a hand prop. The tall-card copies are regenerated from the wide file, or the two drift apart. A tier list, a loot bar, a book reveal and an author card each land on the word, and a real cover or a credited photo is the real thing.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3233
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-arcade-assets/references/cast.md

### m748 Launch kit rules, read

Every hit is written as a grid call, because a sum can round a frame away from the grid.

Source sentence: The launch kit page says every hit is written as a grid call, because a sum can round a frame away from the grid.

Frame 0 is the downbeat the song starts on. A held claim, card or diagram takes a slow push of 0.04. The claim sizes are shares of the frame's height: hero 0.15, claim 0.11, a long claim 0.08, support 0.045 and a label 0.03. One claim size is fitted for the film, and a size under 0.10 means the line is too long, so words are cut rather than the smaller size accepted. A claim's words start 0.1 seconds early, so the first word is legible on the cut frame. The camera shutter stays at 0.25 or less when text must stay readable through the move, because 0.5 smears it. Keycaps stay in one place, bottom centre, at 8 percent of the frame's height, and a proof that shows keys keeps its bottom 15 percent clear. At 1x the Mac parts' type is under the 3.5 percent floor, so a proof that asks the viewer to read them needs the camera at 1.3x or more. The end card's line and address are each at least 3.6 percent of the frame's height, and the cut frame is never empty. A cinematic storyboard keeps words to 10 to 35 percent of the running time and takes 0.8 seconds as the shortest hold. The launch note e3195 and the cinematic note e3196 say the same word share and hold. The measure tool fails a frame whose accent is over 10 percent outside the full-bleed moment, and it flags text under 3.5 percent. A quiet span of more than two beats is dead air unless the viewer is still reading a dense proof. The final render is H.264 at CRF 14.

- Check: The camera shutter stays at 0.25 or less when text must stay readable through the move, because 0.5 smears it.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3236, e3195, e3196
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/references/kit.md

### m749 Explainer kit rules, read

Every scene is a pure function of time, with no clock and no CSS transitions or animations.

Source sentence: The explainer kit page says every scene is a pure function of time, with no clock and no CSS transitions or animations.

The beat sheet is written before any scene. A build starts by copying the kit example, or the closest gold scene of the reel's look. The playful kit files are not edited in place, because the lock file hashes them. Text the viewer must read is 26 px or more in the final frame, and an outline is 2 px. The explainer note e3198 says the same 26 px floor. The code block is 24 px or more in the final frame. The stage push-in is 2 percent a second, and a slow push of 0.6 percent a second runs under the camera. A lesson under 4 px gets one zoom, never a punch-in and a pull-back on every card. Anything that crosses the card uses the travel curve. A change mark draws in before the word, turns green as the fix lands, and is gone after it. Corner brackets sit 6 to 8 px clear of the part. The phone check shrinks the hack card to 280 px. A flip is 9.0 seconds, with the change at 4.5 seconds. The page says a 9.0 second clip at 60 fps and twice scale takes about 30 seconds, and four render at once. That time is the page's claim.

- Check: Text the viewer must read is 26 px or more in the final frame, and an outline is 2 px.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3237, e3198
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-explainers-assets/references/kit.md

### m750 3D kit shots and captions, read

The 3D kit shot rules say a shot is a pure function of time, with no random calls, no clock, and no state carried from the last frame.

In-world text and counters are set from the output frame's time, because a value set from the sub-frame time would blend several values in one frame. Objects are built up front and hidden rather than added late. At most 6 shots stay alive. A move that ends on a hard cut lands by 0.2 seconds before the out point. A light transition is used at most once per 20 seconds. On a whip, a zoom or a light, the outgoing type leaves in the first third and the incoming type arrives in the last third, so no type rides the smear. Captions default to 4 words and 24 characters, a chunk stays at least 0.7 seconds, and the first chunk is fully up from frame 0 when the first word starts within 0.8 seconds. A highlighted phrase stays in one chunk, and a chunk that ends on a word leaning on the next is avoided. The 3D look note e3222 says the measured captions are 3 to 5 words and the kit column says at most 4 words and 24 characters. Both stay. The default project is 1080 by 1920 at 30 fps, with 16 samples and a shutter of 0.5.

- Check: Captions default to 4 words and 24 characters, a chunk stays at least 0.7 seconds, and the first chunk is fully up from frame 0 when the first word starts within 0.8 seconds.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3238, e3222
- Disagrees with: m734
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/references/kit.md

### m754 Noise cancel example, read

One running example carries the whole 37 second reel, and the reel ends back on frame 0 so it loops.

Source sentence: The noise-cancel example says one running example carries the whole 37 second reel, and the reel ends back on frame 0 so it loops.

The palette is night-amber. The hum is the cool secondary, the inverted wave is the amber accent, and silence is white. The hook is a lit beauty shot with the camera moving and an event by 1 second. The dive is three stages by 2 seconds, then the claim is square-on. The camera stays in the world. A teaching frame holds two states square-on for 1.5 seconds. A light marks a chapter. The page says the final hook score was 6.5 and the reel ran 1.81 events a second. Those figures are the page's claims. The plan file says the voiceover is 98 words, 2.7 a second, and that count-ups end within their word's planned window.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3242
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/examples/noise-cancel/README.md

### m756 Earth texture credit, read

A published video credits Solar System Scope, under CC BY 4.0, when those earth textures are visible.

Source sentence: The earth texture notice says a published video credits Solar System Scope, under CC BY 4.0, when those earth textures are visible.

The city-lights texture is described as public domain.

- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3244
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/kit/textures/earth/NOTICE.md

### m769 Review artifact, read

One page lets someone check every change without opening the app.

Source sentence: The review skill says one page lets someone check every change without opening the app.

One item per thing they asked for, including what was not done. Work they did not ask for is marked extra. Refactors, tests, renames and dependencies are not items unless asked for. Show the real app, never a mockup. Use a recording when seeing the change takes time or steps, and a screenshot when nothing moves. A subtle difference gets Before and After. Use test data, never their accounts, emails, keys or private content. One flow per clip, 3 to 15 seconds. A change smaller than a quarter of the screen gets a close-up. Read every contact sheet before using its clip, and never publish a clip whose sheet you have not read. The reply is the link, the tally and what needs them.

- Check: The review skill says one page lets someone check every change without opening the app.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3257
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-review-artifact/SKILL.md

### m770 Review recording, read

Fix console errors and failed requests, or name them in the limits. Use the dev server that is already running, and never stop one you did not start.

Source sentence: The recording page says fix console errors and failed requests, or name them in the limits.

Use the dev server that is already running, and never stop one you did not start. Behind a login, sign in with the project's test account, and never copy cookies from their browser. Type with pressSequentially, never fill. Wait 500 ms between actions. Use the booted simulator only if it is free, and never erase or reset a simulator. Never install a driver without asking. If Screen Recording permission is not already granted, do not trigger the prompt: prove the change with tests and put not recorded in the limits.

- Check: Use the dev server that is already running, and never stop one you did not start.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3258
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-review-artifact/references/recording.md

### m771 Storage cleanup, read

The result is the change in free bytes on the data volume, measured before and after.

Source sentence: The storage cleanup skill says the result is the change in free bytes on the data volume, measured before and after.

The size of what was deleted is not the result, because clones and snapshots share blocks. Loading the skill allows nothing. Only the person's own words authorize a deletion. Keep anything in use, anything uncertain, and anything a check could not clear. A generic clear of unused files never covers source code, uncommitted work, credentials, unique research or media, current releases, or the data inside virtual machines and containers. Delete spent output and redundant copies only after the matching check. A matching filename alone proves nothing about the bytes. Never clean a whole repository. If a check failed or timed out, the use is unknown, not unused.

- Check: Keep anything in use, anything uncertain, and anything a check could not clear.
- Use: check
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3259
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-storage-cleanup/SKILL.md

### m772 Storage discovery, read

The locations are leads, not deletion rules. Historical sizes and app names are not evidence of present garbage.

Source sentence: The discovery page says the locations are leads, not deletion rules.

Historical sizes and app names are not evidence of present garbage. A permission failure or a timeout means uninspected, not empty. Many separate stores of 200 MB to 2 GB can add up even when no single file dominates. Missing last-use metadata is unknown, and an install date is not a launch date. A browser profile or a directory named Data is not inherently disposable. Emptying Trash needs a request that covers it. Do not disable system protections or delete protected databases to meet a target.

- Check: Do not disable system protections or delete protected databases to meet a target.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3260
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-storage-cleanup/references/discovery.md

### m773 Mac storage accounting, read

The macOS notes say start with the data volume's free bytes, and keep allocated size, logical size, and the measured free-space change separate.

A file flagged dataless is in iCloud only and allocates nothing locally. Reading its content can download it and fill a nearly full disk. A failed or timed-out use check is not evidence of zero use. Do not stop an emulator, build, app, or Git operation solely to make cleanup possible. Do not delete signed parts of an app as casual cleanup. Never disable system protections to remove a leftover simulator runtime. A temporary Git pack is not garbage from its name alone. Never report compression as deletion.

- Check: A failed or timed-out use check is not evidence of zero use.
- Use: apply
- Category: Workflow
- Evidence: read
- Creator: lemonface0309
- Entries: e3261
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-storage-cleanup/references/macos.md

## Make the content

### m390 Hook Lab editorial review

Brody Automates shows a Hook Lab workflow. Generic prompts such as 'Give me viral ideas' produce vague hooks.

Source sentence: Brody Automates shows a Hook Lab workflow.

Generic prompts such as 'Give me viral ideas' produce vague hooks. The dashboard uses Apify to scrape chosen creators' Instagram reels, then reads views, likes, shares, saves, retention, and transcripts. /write-hooks drafts a line, then a 14-question review rejects warm-ups, vague claims, and missing numbers. On-screen questions include whether the subject is clear, whether the result leads, whether viewers can relate, and whether the language is plain. The revised example is 'This agent booked 40 calls while I slept.' Target hook length shown is 11 to 15 words. The repo itself is offered only by commenting REPO, so the GitHub URL is not in the video.

- Use: apply
- Category: Content
- Evidence: watched
- Creator: brodyautomates
- Entries: e326
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dg6Dh8Vowhq/

### m391 Nine content strategies

Robert McKeaveney lists content strategies under the title '10/10 content strategies'.

The video shows nine points: watch time is the factor that makes a video travel, illustrated with an average watch time of 21 seconds; structure the video as hook, buildup, and payoff; the hook presents a question and the payoff answers it; if a video works, change one or two parts and repost it a month later; make five versions, post them as Instagram trial reels, and share the winner to everyone; borrow a winning format and put your own topic in it; a viral video carries entertainment, education, or emotion; three weak videos in a row shrink the next video's starting audience, and three strong ones grow it. Point 9 is a follow request, not a strategy.

- Use: apply
- Category: Content
- Evidence: watched
- Creator: robertmckeaveney
- Entries: e328
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DfY-8rETTPs/

### m392 Shorts hook formula

A hook should start with a power word such as free, or with an action rather than a flat statement.

Source sentence: Jenny Hoyos, in a My First Million conversation, says a hook should start with a power word such as free, or with an action rather than a flat statement.

The hook should foreshadow the ending in one sentence. After the hook, the video needs progression: the viewer should feel the story moving. She describes a strong Short as one whose opening could work as a title and thumbnail, understandable without sound. View counts she cites are her claims.

- Use: apply
- Category: Content
- Evidence: read
- Creator: jenny-hoyos
- Entries: e2551
- Limit: Read from the public page. The video was not watched.
- Source: https://www.mfmindex.com/episodes/580

### m393 TikTok story structure

TikTok's creator academy describes a short story as motivation, obstacle, and punchline, and also maps a longer story to exposition, rising action, climax, falling action, and resolution.

It says to hook viewers in the first seconds with a question, a tease of the result, a time promise, or a striking moment. After the hook, keep attention with captions, a change of shot or place, on-screen text, and clear narration.

- Use: apply
- Category: Content
- Evidence: read
- Creator: tiktok-creator-academy
- Entries: e2552
- Limit: Read from the public page. The video was not watched.
- Source: https://www.tiktok.com/creator-academy/en/article/captivating-content-with-great-storytelling

### m394 Carousel slide rules

An i-vory studio article gives five carousel rules from the studio's own posts. Slide one gets at most three type levels, with a headline around 40 to 60 pixels.

Source sentence: An i-vory studio article gives five carousel rules from the studio's own posts.

Slide one gets at most three type levels, with a headline around 40 to 60 pixels. Main text contrast above 7 to 1. Line height 1.3 for multi-line text. Stay under 12 words a slide, with a FAQ exception up to about 15 to 18 words. Use two main colors plus one accent across the series. The retention figures in the article are the studio's own data and were not rechecked.

- Use: apply
- Category: Content
- Evidence: read
- Creator: i-vory-studio
- Entries: e2553
- Limit: Read from the public page. The video was not watched.
- Source: https://i-vory.studio/en/blog/carousel-typography-instagram-tiktok-2026

### m395 Safe zone for vertical posts

Design notes for TikTok, Reels, and Instagram say platform buttons cover the lower and right edges.

One lesson says to keep crucial text out of the bottom 25 percent and the right 15 percent. Another guide says to keep important content in the middle 80 percent and out of the bottom 15 percent. The guides also say a headline has to survive as a small profile tile, and that text over a photo needs a scrim. The exact percentages differ by guide, so treat them as working margins rather than one official spec.

- Use: apply
- Category: Content
- Evidence: read
- Creator: virallized
- Entries: e2554
- Limit: Read from the public page. The video was not watched.
- Source: https://www.virallized.com/how-to-design-instagram-posts

### m396 Lead with the result

For a short video, put the visible result in the first line and keep the setup short.

Source sentence: Extrapolation from the watched set.

Brody Automates rejects hooks that warm up or hide the result, and keeps a line that states a specific outcome. Robert McKeaveney says the hook should pose a question and the payoff should answer it. Jake's animation commands open on the thing being explained. For a short video, put the visible result in the first line and keep the setup short. Sources: e326, e328, e335.

- Use: apply
- Category: Content
- Evidence: extrapolated
- Creator: multiple
- Entries: e361, e326, e328, e335
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://www.instagram.com/reel/Dg6Dh8Vowhq/

### m703 Scripting voice, read

The script has to sound like him telling a friend about something he found: plain words, his own reactions and facts, sentences that keep going with and then, so and which.

Source sentence: The scripting voice skill says the script has to sound like him telling a friend about something he found: plain words, his own reactions and facts, sentences that keep going with and then, so and which.

It covers spoken words only. A caption written like a spoken run-on reads badly. Cut a joke or simile about the topic, a clever closing clause, a punchy verdict, a verdict with no verb, compressed grammar, em dashes, "real" as an intensifier, and "as a designer". Keep an analogy only if it explains how the thing works. Add what he can do, the small words, and one fact of his own, except on a fast list. He speaks about 3.3 words a second over demos and about 3.7 in a talking monologue. To shorten, cut a whole item or a whole clause, never the small words. Read every line aloud, and fix any line where you trip.

- Check: To shorten, cut a whole item or a whole clause, never the small words.
- Use: apply
- Category: Content
- Evidence: read
- Creator: lemonface0309
- Entries: e3191
- Disagrees with: m716
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-scripting-voice/SKILL.md

### m704 Script rewrites, read

On camera, and says every change was his. The moves it names are cutting the joke or simile, cutting the clever closer, swapping a punchy claim for a plain cause and a fix, softening an absolute, adding his own angle, adding a reaction, pointing at the screen, saying what the viewer can do, and putting the small words back.

Source sentence: The rewrites page lists lines an AI wrote for him and what he said on camera, and says every change was his.

The moves it names are cutting the joke or simile, cutting the clever closer, swapping a punchy claim for a plain cause and a fix, softening an absolute, adding his own angle, adding a reaction, pointing at the screen, saying what the viewer can do, and putting the small words back. Three reels are kept out of the file so they can test the skill. The page says the accent format's fixed lines still had words swapped for plainer ones.

- Use: apply
- Category: Content
- Evidence: read
- Creator: lemonface0309
- Entries: e3192
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-scripting-voice/references/edits.md

### m717 Script lines by job, read

Pick the closest real line for the job and adapt its shape to the new facts.

Source sentence: The lines page says pick the closest real line for the job and adapt its shape to the new facts.

The jobs it groups are hooks, moving through a list, explaining, telling a story, turns and evidence, quoting his past self, talking to the viewer, jokes that are always about himself, his take, reactions, wraps, and asks. The scripting voice note e3191 says never paste one of his lines word for word into a new video, because a repeated hook or joke makes the reel feel recycled. The exceptions are a format's fixed lines and the item openers. The page gives each line's reel date and Instagram plays, and says those plays were read on 16 Nov 2026. Those counts are the page's claims. Three reels are kept out of the file so they can test the skill.

- Check: The scripting voice note e3191 says never paste one of his lines word for word into a new video, because a repeated hook or joke makes the reel feel recycled.
- Use: apply
- Category: Content
- Evidence: read
- Creator: lemonface0309
- Entries: e3205, e3191
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-scripting-voice/references/lines.md

### m718 Launch copy, read

A cinematic film puts four kinds of words on screen: the name and a promise of five words at most, a line of two to five words for each feature that needs one, a full-bleed line of one to three words, and the end card.

Source sentence: The launch copy page says a cinematic film puts four kinds of words on screen: the name and a promise of five words at most, a line of two to five words for each feature that needs one, a full-bleed line of one to three words, and the end card.

Each line holds for 0.3 seconds plus 0.2 seconds a word, plus one frame, and never under 0.8 seconds. The cinematic note e3196 says the same hold. The cards style, used only when asked, holds a claim for 0.3 seconds plus 0.2 seconds a word, and at least 1.2 seconds. A claim says what the product is before any feature. A subhead that only repeats the headline is an echo, and a subhead that could close any product's film is generic. Never use seamless, powerful, revolutionary, unlock, supercharge, effortless, next-level, game-changing, leverage, or AI-powered without saying what it does. A stand-in in the interface is plain and nobody's real data, and an address, a price, or a figure a viewer would quote is never invented.

- Check: Each line holds for 0.3 seconds plus 0.2 seconds a word, plus one frame, and never under 0.8 seconds.
- Use: apply
- Category: Content
- Evidence: read
- Creator: lemonface0309
- Entries: e3206, e3196
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-launch-videos/references/copy.md

### m764 Explain like a teacher, read

Pick one idea, answer the question in the first one or two sentences, and build from zero in order. Keep the real term, bold it the first time, and define it in the same sentence.

Source sentence: The explain skill says pick one idea, answer the question in the first one or two sentences, and build from zero in order.

Keep the real term, bold it the first time, and define it in the same sentence. Never swap a real term for a baby word. At most four new terms per answer. Use an analogy only where the idea is invisible, abstract or counter-intuitive, at most one analogy per answer, and say where it breaks. Never write great question, simply put, it's easy, just, obviously or basically. A what-is answer is 80 to 200 words, and a how-it-works answer is 150 to 350 words. Past 150 words, end with the one-line version.

- Check: Never swap a real term for a baby word.
- Use: apply
- Category: Content
- Evidence: read
- Creator: lemonface0309
- Entries: e3252
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-eli14/SKILL.md

### m765 Short lesson, read

Pin down one topic and outline 4 to 7 steps, one idea per step.

Source sentence: The lesson skill says pin down one topic and outline 4 to 7 steps, one idea per step.

Narration is at most 900 words, and at most 150 words per step. Put 3 to 6 key terms on the intro screen. A demo starts in a state that already shows the point, has at most 2 controls, and a lesson has at most 3 demos. Change the picture on the word that describes the change. Labels go on the parts, never in a legend. Never add decorative images, stock photos, mascots or music. Each step hangs on a named real-life example. Put 1 to 3 stand-out facts in the lesson, each checked against a source, and leave a number out when sources disagree. Dot jots are 2 to 4 bullets of at most 8 words. A predict question goes on 1 or 2 steps, a check on 2 to 4 steps, and the quiz has 3 questions. The page says building a lesson takes about 10 minutes, and a natural voice costs about $0.12 for a 900-word lesson. Those figures are the page's claims.

- Check: Labels go on the parts, never in a legend.
- Use: apply
- Category: Content
- Evidence: read
- Creator: lemonface0309
- Entries: e3253
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-learn-anything/SKILL.md

### m767 Lesson narration voice, read

Write the lesson as an expert explaining it to a smart friend.

Source sentence: The narration page says write the lesson as an expert explaining it to a smart friend.

Claim, then reason, then example. Most sentences run 12 to 30 words. React at most once a step, and hedge once where the field is unsure. Sweep each step for model words, filler, hype, slogan endings, fragments, and setups such as here's the thing. No em dashes or semicolons, and a colon only before a list. End on the fact. Read each step aloud and rewrite any sentence you would never say to a friend.

- Check: Read each step aloud and rewrite any sentence you would never say to a friend.
- Use: apply
- Category: Content
- Evidence: read
- Creator: lemonface0309
- Entries: e3255
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-learn-anything/references/voice.md

## Check a claim

### m397 Line-height caption not shown

Once sizes are set, bigger text gets tighter line height: headlines 110 percent, subheadings 130 percent, body 160 percent.

Source sentence: The public caption for this Charles Liu video says that once sizes are set, bigger text gets tighter line height: headlines 110 percent, subheadings 130 percent, body 160 percent.

The watched video shows the type-scale math and does not show those line-height numbers. e021 stores the caption figures. A later frame recheck of the type-scale video also does not show those line-height numbers. The caption figures stay.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2626, e021
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7720002173085420820

### m398 Line clamp count disagrees

Cap card titles at two lines with -webkit-line-clamp: 2.

Source sentence: e037 says to cap card titles at two lines with -webkit-line-clamp: 2.

The watched video for the same URL shows -webkit-line-clamp: 3. The watched value is the one checked on screen. Watched note: e2640.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2641, e037, e2640
- Disagrees with: m038
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7708791329932774662

### m399 Headline line height and the earlier caption

Headlines 110 percent, subheadings 130 percent, and body 160 percent.

Source sentence: e021 says headlines 110 percent, subheadings 130 percent, and body 160 percent.

The watched type-scale video did not show those numbers. The watched tips video shows a headline line-height change from 1.5 to 1.1. It does not show the subheading or body figures from e021.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2689, e021
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711780658196073749

### m400 Laws video did not show four earlier notes

The watched laws video shows 20 laws. The earlier scan also stored Hick's law, Fitts's law, Jakob's law, and labor illusion against this video, as e293, e294, e295, and e296.

Source sentence: The watched laws video shows 20 laws.

The earlier scan also stored Hick's law, Fitts's law, Jakob's law, and labor illusion against this video, as e293, e294, e295, and e296. Those four were not shown in this watch, so they stay unchecked.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2741, e293, e294, e295, e296
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711030656335154433

### m401 Icon blur values disagree

Two watched Charles Liu videos give different blur amounts for an icon swap.

The UI rules video shows filter: blur(4px). The animation tips video shows filter: blur(2px). Both were checked on screen.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2782
- Disagrees with: the other figure is on this method, and no second method holds it.
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7712927373347392788

### m402 Hick video did not name the laws

The watched redesign video cuts eyebrows, taglines, and extra text, makes the driver and the name huge, adds a liquid cursor trail, a start-light loader, a look-up before the page animates, and a scroll into the helmet.

The watched video does not say Hick's law, Fitts's law, or Jakob's law. Those names are in the public caption, stored earlier as e293, e294, and e295. They were not checked on screen.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2824, e293, e294, e295
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713302639097728262

### m403 Tools video showed ten of the earlier list

The watched tools video is titled 10 UI libraries.

It shows motionsites.ai, horizonx.so, libraries.dev, bencho.dev, BoardUI, beui.dev, transitions.dev, uiarc.dev, kobra.systems, and evilcharts.com. The earlier notes e251 through e273 name more tools against this same video. Those later tools were not shown in this watch.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2842, e251, e273
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7721068181162347828

### m404 Product-flip brand not confirmed

The earlier note e146 names MANA for the 3D product flip.

The watched effects video shows the can spin and the label swap. A still frame from this pass did not show the brand name, so MANA was not rechecked.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: charles.unemployed
- Entries: e2863, e146
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7713303348547472641

### m405 One person beats Call of Duty

Riley Brown's first AI prediction for 2027 is that one person who does not know how to code will make a game better than Call of Duty with over one million concurrent users.

He treats that as a prediction, not a result. He contrasts Ann Nguyen's Gemini 3.0 retro camera app from November 2025 with Jan Split Ilavsky's ChatGPT Astra 6.3 downhill bike sim, No Flat Ground, playable at split82.itch.io. He says gaming will be the biggest vibe-coding category, and that creators should open games for followers to play. The prompt shown asks ChatGPT to build a game as a Site, make it multiplayer, allow lobby invites, and allow discoverable lobbies. He says a ChatGPT subscription is required for that prompt. Claims about GPT-6.3 Astra and a 24-hour one-prompt build are the speaker's and the cited posts' claims.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: realrileybrown
- Entries: e325
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DhJx757hfqG/

### m406 Kling 4.5 anime studio claim

Kling 4.5 Preview landed on Higgsfield at $0.19 per second and can generate up to 45 seconds with consistent characters and hand-drawn anime styling, and that pairing it with GPT-6.3 Astra and the Higgsfield plugin can design characters and manga pages.

Source sentence: The metav3rse caption says Kling 4.5 Preview landed on Higgsfield at $0.19 per second and can generate up to 45 seconds with consistent characters and hand-drawn anime styling, and that pairing it with GPT-6.3 Astra and the Higgsfield plugin can design characters and manga pages.

The video itself is a split screen: color anime above, manga panels below, with the overlay 'GPT-6.3 ASTRA + HIGGSFIELD KLING 4.5 = A $1,000,000,000 ANIME STUDIO'. The price and the billion-dollar line are the post's claims. The clip shows a convenience-store fight and does not demonstrate the generation steps.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: metav3rse
- Entries: e338
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dg80EQQkVZf/

### m407 Claude recreates a Suno instrumental in Logic

Tiffy Bomb relays a live-stream example she credits to a viewer.

The viewer made a song in Suno, removed the vocals, and downloaded the instrumental. Claude analyzed that instrumental, then ran Logic on its own and rebuilt the instrumental with MIDI only. She says the result was not half bad, and the viewer then edited and added parts. Her claims that Suno is about to be obsolete except for vocals, and that AI-made tracks will become hard to trace, are her opinions. The video is a talking-head account and does not show the Logic session.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: tiffy.bomb
- Entries: e344
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/DedJvH9toyw/

### m408 Technology carousel of Claude projects

The @technology carousel has 14 slides. Slide claims, not independently checked, include: Claude Opus 5.5 coded an animated film with only Python and Blender; 16 free GitHub repos turn Claude Opus 5.5 into a video editing studio, with Theatre.js and HunyuanVideo labeled on one slide; Opus 5.6 reportedly coded scenes that rival game engines; Opus 5.5 graded gym reps from footage; Opus 5.6 reportedly coded a stone murmuration film with zero external textures or sounds; a creator talked for 5 minutes and Opus 5.5 worked 12 hours on a finished video; Opus 5.5 coded a 3 minute AI-history film in 1 hour with 7,400 lines; Opus 5.5 made a realistic video from scratch in 45 minutes; Opus 5.6 reportedly built The Portal in one shot in 30 minutes; Opus 5.5 turned the US into a Civilization-style map from public data, with 19 lenses; Sonnet 5.6 built a turtle POV journey from one prompt for $8.95.

Source sentence: The @technology carousel has 14 slides.

Slide claims, not independently checked, include: Claude Opus 5.5 coded an animated film with only Python and Blender; 16 free GitHub repos turn Claude Opus 5.5 into a video editing studio, with Theatre.js and HunyuanVideo labeled on one slide; Opus 5.6 reportedly coded scenes that rival game engines; Opus 5.5 graded gym reps from footage; Opus 5.6 reportedly coded a stone murmuration film with zero external textures or sounds; a creator talked for 5 minutes and Opus 5.5 worked 12 hours on a finished video; Opus 5.5 coded a 3 minute AI-history film in 1 hour with 7,400 lines; Opus 5.5 made a realistic video from scratch in 45 minutes; Opus 5.6 reportedly built The Portal in one shot in 30 minutes; Opus 5.5 turned the US into a Civilization-style map from public data, with 19 lenses; Sonnet 5.6 built a turtle POV journey from one prompt for $8.95. The carousel does not name the 16 repos.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: technology
- Entries: e347
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/Dgv5SkpjfM2/

### m409 Arcade carousel of AI game examples

Sebastian Hardy's 12-slide post opens with the claim that you can make $87K a month making games with Claude, and offers a guide by commenting ARCADE.

Slide claims include Slotbound, a first Steam game the slide says sold 100,000 copies in 3 days with 92 percent positive reviews and $356K in 48 hours; a browser flight sim the slide says was built in 3 hours, made $1M a year in 17 days, and has 22,000 players a day; and a Three.js game the slide says Claude Code wrote in 27,000 lines and that won a $25,000 Vibe Jam prize. Repos named on later slides: Donchitos/Claude-Code-Game-Studios, described as 49 agents and 75 workflow skills; leigest519/OpenGame; mxgmn/WaveFunctionCollapse; Tencent-Hunyuan/Hunyuan3D-2; ahujasid/mcp-for-blender; CoplayDev/unity-mcp; Coding-Solo/godot-mcp. Revenue and download figures are the slides' claims.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: sebastianhardy_
- Entries: e348
- Limit: Checked against the video.
- Source: https://www.instagram.com/p/DgQL_lGoOoM/

### m410 ChatGPT photo-search claim

MavGPT claims ChatGPT can find photos of you online and help get them removed.

The shown prompts ask the model to list recognizable features from a selfie, then to reverse-image-search those features, then to write removal requests. The scan graphic in the video is labeled simulated. The result links shown are Google image-search URLs, not confirmed pages that contain the photo. The claim that it found every hidden photo is the creator's claim and is not supported by the links visible on screen.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: mavgpt
- Entries: e357
- Limit: Checked against the video.
- Source: https://www.instagram.com/reel/Dai0t_9hXw6/

### m411 Eight-second attention claim

The claim that human attention fell to eight seconds, shorter than a goldfish, traces to a 2015 Microsoft Canada report and a Statistic Brain figure.

BBC and Ars Technica report that attention researchers do not treat that number as a measure of attention span. Nature's 2026 summary says Gloria Mark's workplace studies found average time on a screen task falling from about two and a half minutes in the mid-2000s to about 47 seconds in the early 2020s, and that this measures task switching, not a fixed cognitive limit. The eight-second line should not be used as a design requirement.

- Check: BBC and Ars Technica report that attention researchers do not treat that number as a measure of attention span.
- Use: check
- Category: Claims
- Evidence: read
- Creator: bbc
- Entries: e2555
- Limit: Read from the public page. The video was not watched.
- Source: https://www.bbc.com/news/health-38896790

### m412 People do scroll

Users learned to scroll once long pages became common.

Source sentence: NN/g's 2018 eyetracking writeup says users learned to scroll once long pages became common.

In that study, about 57 percent of viewing time was above the fold, and 74 percent was in the first two screenfuls. The 2010 figure cited in the same article was 80 percent above the fold. The article says people will scroll when they have a reason, and that content lower on the page is still less likely to be seen. The old claim that people do not scroll is not what this study found.

- Check: The old claim that people do not scroll is not what this study found.
- Use: check
- Category: Claims
- Evidence: read
- Creator: nngroup
- Entries: e2556
- Limit: Read from the public page. The video was not watched.
- Source: https://www.nngroup.com/articles/scrolling-and-attention/

### m413 Tour claims stay labeled

The 3D tour page needs JavaScript and did not finish loading in this scan.

The tour script, read from the site files, has the guide say the factory is about twenty thousand lines written by AI, that agents built the world in about 72 hours, and that Ty built it from a couple of prompts. Those are claims in the tour script. The written guide is the source for the build steps. The tour offers the build prompt and a cleanup kit after an email step, and it pitches a paid community. The reel caption only says Comment FACTORY.

- Use: check
- Category: Claims
- Evidence: read
- Creator: ty.farrago
- Entries: e2581
- Limit: Read from the public page. The video was not watched.
- Source: https://codetavern.world/factory/tour

### m414 AI tells video unavailable

A download request for this TikTok URL returned that the video was not available.

The video was not watched. The 20 earlier AI-tells notes from this video stay unchecked.

- Use: check
- Category: Claims
- Evidence: read
- Creator: charles.unemployed
- Entries: e2803
- Limit: Read from the public page. The video was not watched.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m415 Eyebrow labels, Contra Labs blog page

The Contra Labs blog page, read the same day, repeats the 93 percent and 11 percent training-set figures.

It then says Gemini 4 Argon does the eyebrow label on every page and GPT-6.1 Sol on 96 percent. Those model rates differ from the research page.

- Use: check
- Category: Claims
- Evidence: read
- Creator: contra-labs
- Entries: e2826
- Limit: Read from the public page. The video was not watched.
- Source: https://contralabs.com/frontierdesign/blog

### m416 AI tells video still unavailable on this pass

The AI-tells TikTok was still unavailable. TikTok returned that the video was not available.

Source sentence: The AI-tells TikTok was still unavailable.

TikTok returned that the video was not available. The 20 earlier AI-tells notes stay unchecked.

- Use: check
- Category: Claims
- Evidence: read
- Creator: charles.unemployed
- Entries: e2907
- Limit: Read from the public page. The video was not watched.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m417 Line length sources disagree

These sources give different body line lengths. Butterick says 45 to 90 characters.

Source sentence: These sources give different body line lengths.

Butterick says 45 to 90 characters. Baymard says 50 to 75, and cites Ruder at 50 to 60. Earlier notes in this dataset from typography videos say 45 to 75. WCAG, as cited by Baymard, allows up to 80. The ranges overlap, and the upper limits differ. Sources: e2591, e2595.

- Use: check
- Category: Claims
- Evidence: extrapolated
- Creator: multiple
- Entries: e2596, e2591, e2595
- Disagrees with: m051, m053
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://baymard.com/research-articles/line-length-readability

### m418 Swiss recipes disagree

Gradiently and UIStyle both describe Swiss design as a grid, one grotesque family, and flush-left type.

They disagree on the recipe. Gradiently uses warm paper #f4f1ea and red #d52b1e, and says a gradient background can work. UIStyle uses white #FFFFFF and red #E30613, and its prompt says not to use gradients, rounded corners, or shadows. Both are style guides, not a single historical standard. Sources: e2643, e2644.

- Use: check
- Category: Claims
- Evidence: extrapolated
- Creator: multiple
- Entries: e2645, e2643, e2644
- Disagrees with: m261, m262
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://gradiently.design/guide/swiss-design

### m419 Keep creator claims labeled

A later model should repeat that limit instead of treating the number as verified.

Source sentence: Extrapolation from the watched set.

Revenue, download, ranking, model, and legal claims appear as on-screen text: Slotbound sales, a billion-dollar anime studio, a public-domain commercial, a site already cited by AI search. Those lines are stored as the creator's claims. A later model should repeat that limit instead of treating the number as verified. Sources: e348, e338, e341, e352.

- Use: check
- Category: Claims
- Evidence: extrapolated
- Creator: multiple
- Entries: e364, e348, e338, e341, e352
- Limit: Drawn from the cited entries, not from a new source.
- Source: https://www.instagram.com/p/DgQL_lGoOoM/

### m473 AI tells video still unavailable

The AI-tells TikTok was still unavailable on this pass.

The download returned that the video was not available. The 20 earlier AI-tells notes stay unchecked.

- Use: check
- Category: Claims
- Evidence: read
- Creator: charles.unemployed
- Entries: e2961
- Limit: Read from the public page. The video was not watched.
- Source: https://www.tiktok.com/@charles.unemployed/video/7711428398635076885

### m544 App revenue list, watched

Charles Liu lists the top apps launched in 2026 by monthly revenue and credits Appkittie.

The figures are on-screen claims, not rechecked here. The top three are VibeShort at $11.2M, BlinkDrama at $9.4M, and StoryReel at $5M. He says the top categories are microdramas, AI photo and video, and AI companions.

- Use: check
- Category: Claims
- Evidence: watched
- Creator: charles.unemployed
- Entries: e3032
- Limit: Checked against the video.
- Source: https://www.tiktok.com/@charles.unemployed/video/7715492777122860294

### m757 Model file limits, read

The people models are fal output, and the terms should be checked before the files are redistributed outside your own videos.

Source sentence: The models notice says the people models are fal output, and the terms should be checked before the files are redistributed outside your own videos.

The notice says those terms grant use for personal or internal business use, and that they do not explicitly assign ownership. Generated headphones and a generated microphone were not shipped, because seams melted together or parts could not move. The page's November 2026 prices are its claims: the chosen image-to-3D endpoint is $0.375, and a textured model was $0.525.

- Check: The notice says those terms grant use for personal or internal business use, and that they do not explicitly assign ownership.
- Use: apply
- Category: Claims
- Evidence: read
- Creator: lemonface0309
- Entries: e3245
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/editing/charles-3d-explainers/kit/models/NOTICE.md

### m760 Analytics benchmarks, read

Match the segment before using a benchmark: category, price tier, trial length, platform, region, and paywall placement.

Source sentence: The analytics benchmarks page says match the segment before using a benchmark: category, price tier, trial length, platform, region, and paywall placement.

Cite the source, its year and its sample. Re-verify any number older than a year, and mark a number unverified when the primary source cannot be found. A benchmark is a prior, not a target. The page's anchor table is dated 2025 to 2026 and says to re-verify before use. Those figures are the page's claims, including Health and Fitness trial to paid median 37.7 percent from RevenueCat 2026, and install to paid 2.9 percent from the same report.

- Use: check
- Category: Claims
- Evidence: read
- Creator: lemonface0309
- Entries: e3248
- Limit: Read from the public page. The video was not watched.
- Source: https://raw.githubusercontent.com/LemonFace0309/charles-skills/main/skills/qol/charles-analytics-deep-dive/references/benchmarks.md
