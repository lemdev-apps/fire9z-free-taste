# START HERE — FIRE9z free taste

Two codes are in this repo. Both are plain Markdown files — your AI reads
the file and runs the work order inside it.

## Before your first run

You need two things:

1. An AI chat that can read files (so it can open the code files here).
2. A local build of the open-source Firecrawl tool (AGPL-3.0, free)
   running on your machine. The engine is **not** in this repo — the
   codes are work orders that drive it. If your AI has no local engine,
   it should tell you that, not quietly use a cloud service — by the
   codes' own rules, that is a failed run.

## Your first run (about a minute)

1. Open `FIRE9z.md` and copy its launch line:

   `FIRE9z [tool] [target] — run the local web tool (SCRAPE / CRAWL / MAP / BATCH / DOCS / SERVE), cloud off, and prove it: source local, credits zero.`

2. Paste it into your AI chat and name a public web page, e.g. add
   "SCRAPE https://example.com".
3. Your AI runs the tool locally and reports back: source local, credits
   used 0, byte count and time named. Anything else is a failed run — the
   code says so itself.

## The two codes

- **FIRE9z** — the master: all six local web tools (scrape, crawl, map,
  batch, docs, serve) behind one code.
- **SCRAPE9z** — just the single-page scraper, with its own launch line:
  `FIRE9z SCRAPE [url] — scrape locally, cloud off, return clean Markdown + byte count + time.`

## The rules baked into every code

- Local only, cloud OFF. No key, no account, no credits.
- Public web pages only — never login pages, never confidential material.
- A blocked page is reported as a block, never worked around in secret.
- Every run appends a 5-line report to `run-logs/<CODE>.md` — that log is
  how the code learns. A log with no entries means the code has never run.

More from the same library: [LemDev.com](https://lemdev.com) · [desk@lemdev.com](mailto:desk@lemdev.com)
