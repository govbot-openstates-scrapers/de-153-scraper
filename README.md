# Delaware legislature: 153rd General Assembly (2025-2026), raw scrapes (archived)

**Archived. Nothing runs here.** This repo holds the raw output of Govbot's daily OpenStates scrapes of this
finished session, 2026-12-07 to 2026-12-09, after the session had ended. It is not the data most
people want: **for the bills, votes and text, use [`govbot-archive/de-153`](https://github.com/govbot-archive/de-153)**, which was formatted from
these scrapes. Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/de-153/blob/HEAD/PROVENANCE.md) says
how they were run, formatted and checked.

## What this repo is
- The scrapes: 3 daily runs, 2026-12-07 to 2026-12-09, on GitHub-hosted runners: OpenStates'
  `de` scraper, `bills`. The last, run [48366793468](https://github.com/govbot-archive/de-153-scraper/actions/runs/48366793468), wrote commit [`6eecbcaf`](https://github.com/govbot-archive/de-153-scraper/tree/6eecbcafa8bad525576a10ee9e541870348e8580); nothing was scraped after it.
- The data repo's record from before 2026-12-06 was copied from `govbot-history/de-legislation-data`, not built from this repo.
- It was `govbot-openstates-scrapers/de-153-scraper` until 2026-12-10, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/de/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrapes (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
