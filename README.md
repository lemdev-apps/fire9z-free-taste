# FIRE9z — Free Taste

Local web scraping tools that run on your own machine — cloud off, no API
key, no account, $0 per run.

A **code** is a short word you type into your AI chat (like `FIRE9z`) that
loads a complete, tested work order: what to do, in what order, with proof
at the end. No prompt-engineering degree. Type the code, name your target,
watch it work.

**New here?** Open `START-HERE.md` — it walks your first run in about a
minute.

## What FIRE9z does

One code runs the whole local web-tool family:

| Tool | Job | Proven result |
| --- | --- | --- |
| SCRAPE | One page → clean Markdown (JavaScript pages included) | firecrawl.dev returned 31,946 bytes; example.com in 1.15 s |
| CRAWL | A whole site → one Markdown file per page | 10 pages in 0.60 s, 0 errors |
| MAP | Every URL on a site, as a list | 5,000 links returned |
| BATCH | A list of URLs fetched at once | Multi-URL scrape proven |
| DOCS | A PDF or Word file → clean text | PDF 84,203 B and DOCX 11,103 B parsed |
| SERVE | The tools as a local API on your machine | Answers source "local", credits used: 0 |

Every run proves itself: the source reports **local** and the credit count
reports **zero**. If it ever doesn't, the run has failed — the code says so
out loud instead of quietly falling back to a cloud service.

## Free in this repo

- **FIRE9z** (`FIRE9z.md`) — the master code for the whole family above.
- **SCRAPE9z** (`SCRAPE9z.md`) — the single-page tool, broken out on its
  own: one page in, clean Markdown + byte count + time out.

Both are free for your own use — no account, no sign-up, no key. Terms in
`LICENSE.md`.

## Run one in 60 seconds

**What you need:** an AI chat that can read files, and a local build of
the open-source Firecrawl tool (AGPL-3.0, free) running on your machine.
The engine is **not** in this repo — these codes are the work orders that
drive it. No local engine, no honest run: a code that reports a cloud
source has failed, and it says so itself.

1. Clone or download this repo where your AI can read files.
2. Open `START-HERE.md` — or open a code file, copy its launch line, paste
   it in your AI chat, and name your target.
3. The run ends with a short report appended to `run-logs/<CODE>.md`.

The codes drive a local build of the open-source Firecrawl tool
(AGPL-3.0). That engine stays free and is not included here — what LemDev
publishes is the codes, the methods, and the proof discipline around it.
Public web pages only: never login pages, never confidential material.

## What's coming

FIRE9z is one family from the LemDev Code Sets library. The full sets —
COLLECT (all six tools as their own codes), SORT & EXTRACT, and
SEARCH & WATCH — are in preparation at LemDev.com.

Publisher: **LemDev** · https://lemdev.com · Contact: [desk@lemdev.com](mailto:desk@lemdev.com)

## Terms

The codes in this repo are free for your own use — see `LICENSE.md`.
Please don't redistribute them as part of a competing pack; a lot of work
went into them.

*Descriptions above are summaries. The codes themselves are the meal.*
