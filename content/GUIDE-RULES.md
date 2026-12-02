# Jake's Floor Care guide rules

Guides live at /guides/<slug> as static HTML. One guide per run.

## How to build one
1. Take the top Ready topic from GUIDE-QUEUE.md. Check its volume and read the top 5 Google results for the main question before writing.
2. Copy `guides/how-often-clean-carpet.html` exactly (head, nav, footer, styles). Change only title, meta description, canonical, og tags, breadcrumb, Article + BreadcrumbList JSON-LD, and the body.
3. Add a card for it to `guides.html`, add the URL to `sitemap.xml` with today's lastmod, add a line to `llms.txt`, and link to it from the one most relevant service page.
4. Link from the guide to the matching service page and to /contact.

## What makes a guide worth publishing
- It answers real questions people type into Google (People Also Ask, related searches), in plain words, with the answer first.
- It is useful even if the reader never hires Jake. Practical steps, what to watch out for, what to ask a contractor.
- 900 to 1,600 words. No padding.

## Facts (strict)
- Jake-specific facts may only come from: the Google Business Profile facts in otterclick-seo/clients/jakesfloorcare/citations-nap.txt, verbatim Google reviews (otterclick-seo snapshots gbp-reviews JSON), or the existing site copy that is NOT on the unconfirmed list below.
- UNCONFIRMED, never use: "truck-mounted", "dry in 4-6 hours", "garage floors done in 2-3 days", "epoxy lasts 10-20+ years", any Angi award, years in business, any price or price range, guarantees, same-day service.
- General facts (how epoxy cures, why road salt damages concrete, industry cleaning guidelines) must be accurate; name the source when it is a number (for example the Carpet and Rug Institute's 12 to 18 months).
- No town or city pages, no money-page edits. Those need Janon's OK on a branch.

## Voice
- A local tradesman explaining things to a neighbor. Short sentences. Plain words.
- No em dashes or en dashes. No AI filler: delve, elevate, seamless, unlock, game-changer, peace of mind, "in today's world", "whether you're X or Y", "it's not just X, it's Y", stacks of three-item lists.
- Run the clean-user-facing-text skill on the body before publishing.

## Copy check (required before publishing)
1. Load the copywriter skill (~/.claude/skills/copywriter/SKILL.md) and use the brand file `brands/jakesfloorcare.md` for facts, Not usable and voice. It has the verified NRMCA and Michigan Concrete Association quotes; anything not in it needs its page opened first.
2. Save the body as markdown and run `node ~/.claude/skills/copywriter/scripts/copy-check.mjs <draft.md> --channel seo-article --brand ~/.claude/skills/copywriter/brands/jakesfloorcare.md --no-split`. Zero must-fix.
3. Run `node ~/.claude/skills/copywriter/scripts/copy-revise.mjs <draft.md> --library <each existing guide as .md>`. Add at least one source or figure the site does not already carry, and do not reuse another guide's sentences (the road salt explanation already lives in two guides; link to it instead).
4. No tidy moral at the end of a section ("That is how it should go."), no "nobody tells you" headings, a named source about once per section, not every paragraph.

## QC before deploy
Every JSON-LD block parses. No dashes. Every internal link resolves to a file. The page returns 200 live after deploy. Ping IndexNow (key 9112df910d594832af58a55eee86c35d).
