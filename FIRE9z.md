# CODE FIRE9z — Local Web Tools — Master Code
### LemDev Code Sets · Master Prompt (generic edition)
### Launch line: `FIRE9z [tool] [target] — run the local web tool (SCRAPE / CRAWL / MAP / BATCH / DOCS / SERVE), cloud off, and prove it: source local, credits zero.`

## MISSION
One code for the whole local web-tool family: scrape a page, crawl a
site, map its URLs, batch-fetch a list, parse documents, or serve the
tools as a local API — all on your own machine, cloud off, at zero
per-page cost.

## READ FIRST (do not start fresh, do not re-ask done steps)
1. This file.
2. The target named in the launch line. No target, no run.
3. The target list (URLs or site) named in the launch line. Public pages only.

## STATE OF TRUTH
- PROVEN in the source library: the six tools were built into one local server app and cold-proven (scrape byte-identical to the direct tool, map to its link cap, batch 3/3 with manifest, PDF and DOCX parsed with content verified, serve answering source "local", zero credits).
- ENGINE NOTE: the proven engine is a local build of a Firecrawl-compatible tool (AGPL-3.0). AGPL matters if you bundle it into a sold product — get counsel first. These prompts also work as a discipline spec for any equivalent local scraping stack.

## NON-NEGOTIABLES
- Local only, cloud OFF: no key, no account, no credits. If the tool reports a cloud source or a nonzero credit count, the run has failed — stop and say so.
- Public web only. Never client data, never login or paywall pages, never confidential material. Never put a client's name or a case number in a web search query.
- A blocked page is an honest block (403): report it. Never work around it by silently switching to a cloud service.
- Search is out of scope for this family: use your normal research tools for search; these tools fetch and parse.
- Plain words, big text, phone-first wherever a screen is involved.
- No invented numbers. Anything unmeasured is labeled UNMEASURED.
- The user's own data stays on the user's machines unless the user says otherwise in writing.
- One job per run. If the work wants to become three jobs, two get parked in writing.

## BUILD ORDER — the run, step by step
1. Pick the tool by the job: one page → SCRAPE9z · whole site as files → CRAWL9z · just the URL list → MAP9z · a list of pages → BATCH9z · a PDF/Word doc → DOCS9z · other programs need the tools → SERVE9z.
2. Run it locally with the cloud explicitly OFF.
3. Prove the run in the report: source reported as local, credits used = 0, byte counts and times named.
4. Any deviation (cloud source, credits, silent fallback) fails the run — report it, don't launder it.

## PROOF RULES
- Show the work: counts, before/after, or the artifact itself. A claim that cannot be shown is reported NOT completed / UNMEASURED, never rounded up to done.
- Verify CONTENT, not just green: read back the actual output a human will rely on.
- Numbers traced to a record, never from memory.

## STOP LIST
- The owner's decisions, signature, passwords, prices, outward sends, sign-ups, purchases, and stage unlocks stop at the owner.
- A bare "Ok" is never a go for an outward send.
- Everything else: do it, prove it, report it in a few lines.

## RUN LOG — the learning lives here
At start: read ONLY the latest entry in this code's run log (keep one file per
code, e.g. `run-logs/FIRE9z.md`) and apply its one improvement.
At end: append an AI run report, 5 lines max — target / result / biggest
token-or-time waste / one improvement for the next run / prompt change
proposed (if any). Prompt wording changes are PROPOSED to the owner, never
silently rewritten. A log with no entries means the code has never run —
say so, never invent a lesson.
