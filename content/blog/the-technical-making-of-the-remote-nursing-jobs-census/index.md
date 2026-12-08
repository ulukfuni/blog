---
title: 'The technical making of the remote nursing jobs census'
date: '2026-12-07'
draft: true
categories:
    - dev
    - data
description: "How I built a reproducible census of US remote nursing jobs with four SearchAPI job engines, from query matrix to normalization, dedupe, and cost."
image: ../../assets/profile-pic.jpg
keywords:
    - searchapi
    - remote nursing
    - job census
    - data engineering
    - google jobs
    - indeed
    - linkedin
    - ziprecruiter
---

> TL;DR: I counted US remote nursing postings across four SearchAPI job engines with a fixed 12-query sweep. 2,271 rows in, 484 strictly remote postings out (746 if you count query-implied LinkedIn rows), for about a dollar in API spend. The interesting part was not the count. It was how differently each API describes the same job.

I run [Nurse Remotely](https://www.nurseremotely.com/jobs), so I spend a lot of time thinking about where remote nursing jobs actually live. The answer is annoying: everywhere, in four different shapes, with four different ideas of what "remote" and "recent" mean.

So I built a census. Fixed queries, saved raw responses, published dedupe rules, numbers anyone can re-run. The code is [here](https://github.com/ulukfuni/remote-nursing-job-census). This post is how it works under the hood.

For those who don't know: [SearchAPI](https://www.searchapi.io/) is a SERP-style API that wraps job boards behind one interface. Same request shape, different `engine` param — `google_jobs`, `indeed_jobs`, `linkedin_jobs`, `ziprecruiter_jobs` — and each engine returns its own version of reality.

## The problem

Remote nursing search is fragmented. Google Jobs aggregates, Indeed ranks its own board, LinkedIn has the inventory but hides the details, ZipRecruiter has the cleanest remote filter. No single source tells you how many remote nursing postings exist in a week, which source found what, or what those postings disclose about pay and licensure.

I wanted a snapshot that answers three questions honestly: how many distinct postings can I observe in one sweep, which source contributes what, and what do the postings actually disclose. Snapshot is the key word. This is not "all remote nursing jobs." It is one 7-day window, four engines, twelve queries.

## The four APIs

Same API, four data models. That sentence explains half the engineering.

Google Jobs is the broadest aggregator and the messiest row. Pay, posted date, and the work-from-home flag often show up as loose strings in `extensions` instead of structured fields — stuff like `54,095–116,760 a year` or `4 days ago` sitting next to a missing `detected_extensions.salary`. You parse the strings or you lose half the signal.

Indeed is the most structured and the most capped. Structured pay, structured benefits, a real `is_remote` boolean. But there is no documented pagination parameter, so you get one page per query. One page biases everything toward whatever Indeed ranked first that day.

LinkedIn is the biggest pile with the least certainty. The list endpoint returns 60 jobs on page one, then 10 per page after that, with `time_period=last_week` doing the freshness work. But list rows have no description. Remote is title text or nothing. Pay is nothing — 0% disclosure on list rows, 24% even after I fetched details for a 50-job sample.

ZipRecruiter is the cleanest. `location=Remote` plus `work_arrangement=remote` actually filters, `is_remote` is a boolean, pay is structured annual numbers 76% of the time. It has no `last_week` value so I used `last_10_days` and enforced the 7-day window myself in the analyzer.

Then there are the detail endpoints: `linkedin_job_details`, `ziprecruiter_job`, and `google_jobs_listing`. I sample up to 50 per engine for spot checks — applicant counts on LinkedIn, still-active checks on Zip, employer ratings on Google — but details stay out of the census counts. They are too expensive to run on everything and too sampled to treat as the market.

## The sweep

The whole thing is driven by one fixed file, `queries.mjs`. Twelve queries, four engines, per-engine caps. I keep the list fixed so the snapshot can be repeated:

```js
export const QUERIES = [
  { slug: 'remote-registered-nurse', q: 'remote registered nurse' },
  { slug: 'remote-rn', q: 'remote RN' },
  { slug: 'telehealth-nurse', q: 'telehealth nurse' },
  // ... utilization review, case manager, triage,
  // prior auth, CDI, informatics, educator, home health
];
```

Each engine gets its own params and page cap:

```js
{ engine: 'google_jobs', maxPages: 3,
  params: { location: 'United States', gl: 'us', hl: 'en' } },
{ engine: 'indeed_jobs', maxPages: 1, // no documented pagination
  params: { location: 'United States', gl: 'us' } },
{ engine: 'linkedin_jobs', maxPages: 3, // 60 + 10 + 10
  params: { location: 'United States', time_period: 'last_week' } },
{ engine: 'ziprecruiter_jobs', maxPages: 3, // 20 per page
  params: { location: 'Remote', country: 'us',
    work_arrangement: 'remote', time_period: 'last_10_days' } },
```

The collector (`census.mjs`) walks that matrix with early stops: no next page, or zero jobs, and the remaining preplanned pages for that query+engine get skipped. Google chains on `next_page_token` read back from the previous raw file. LinkedIn and ZipRecruiter walk `page`. Indeed just does its one page and moves on.

Everything lands in `.data/raw/<engine>/<query>/p<N>.json`, untouched, plus a `manifest.jsonl` of what was fetched when. That decision was the best DX call in the project: raw responses are saved first, analysis reads the files, so I can re-tune every parser without spending another request. `npm run plan` prints the request count before anything billable happens, and resume is just "skip files that already exist."

## Normalization

`lib.mjs` is where the four data models become one row shape. Four parsers, one record: title, employer, location, remote flag, pay, posted date, licensure signals.

Remote gets two buckets, and I report both because collapsing them would be lying:

- **Strict remote**: the engine flag says remote (`work_from_home`, `is_remote`), or the title/description matches remote language and does not contain an on-site contradiction. Negative text wins — `must be on-site` overrides a positive flag, and hybrid never counts.
- **Query-implied**: no flag and no remote text, but the row came back from a query containing `remote` or `telehealth`. That is an assumption about the engine, not a fact about the posting. LinkedIn contributes 457 of these, which tells you everything about LinkedIn list rows.

```js
// lib.mjs (simplified)
export function workMode(record, { query = '' } = {}) {
  // negative text overrides a positive flag; hybrid is not remote
  // no flag + no text + remote-ish query => 'likely_remote'
}
```

Pay is the same story in a different costume. Indeed and ZipRecruiter give structured numbers, so I annualize (hourly × 2080, weekly × 52, monthly × 12). Google gives text, so `parseMoneyText` pulls amount, period, and currency out of strings. LinkedIn list gives nothing. The median uses the midpoint of annual min/max, USD only, and throws out values under $20k so an unclassified hourly rate does not pose as a salary.

Location and licensure are heuristics with the rough edges left visible. `parseLocation` pulls state out of `Tennessee, United States` versus `TN` versus `Anywhere`. `extractLicense` looks for state abbreviations near the words license/licence plus compact/NLC/multistate mentions. It only sees text the source returns, so LinkedIn list rows cannot contribute at all. That gap later became a product note for Nurse Remotely: parse licence requirements at ingest, because the boards will not hand them to you.

## Dedupe

Same job, four spellings. `Monogram Health` vs `Monogram Health Inc`. `RN` vs `Registered Nurse`. `Tennessee, United States` vs `TN` vs `Anywhere`. Strict keying misses most of that, so I publish two counts.

The strict key is normalized employer + normalized title + state. Normalization lowercases, strips legal suffixes and generic words (`health`, `hospital`, `system`, `group`), expands `RN`, and drops parentheticals, `remote`, and shift words. Two different units at the same employer with the same normalized title in the same state collapse into one cluster — I print cluster sizes so you can see it happening.

Then a fuzzy second pass merges clusters with the same employer, a title-token Jaccard of at least 0.75, and compatible locations (same state or one side missing). That pass caught 177 LinkedIn↔Zip row pairs collapsing into 25 jobs. Without it the overlap story would be completely wrong.

## Findings

The December 5 snapshot, 7-day window: 2,271 rows returned, 1,602 inside the window, 869 strictly remote rows, 484 strict clusters. Include the query-implied rows and it is 1,354 rows → 762 clusters → 746 after fuzzy merge.

Freshness is the biggest difference between the APIs, and it is not close:

| source | rows | in window |
|---|---:|---:|
| Google Jobs | 325 | 79 (24%) |
| Indeed | 486 | 113 (23%) |
| LinkedIn | 960 | 958 (99.8%) |
| ZipRecruiter | 500 | 452 (90%) |

Google has no date filter and Indeed's one page is mostly stale inventory (373 of 486 rows older than 7 days). If freshness matters, two of the four APIs are discovery-only and you filter post-hoc.

"Remote" really is four data models: ZipRecruiter gave 452 strict rows and zero query-implied. LinkedIn gave 278 strict and 457 query-implied. That is why the census publishes 484 and 746, not one number.

Pay disclosure is a source property, not a market property: Indeed 97% ($88,400 median), ZipRecruiter 76% ($85,000), Google 54% ($84,450), LinkedIn details 24% ($72,730 on 12 salaries — do not quote that as the market). Medians only describe postings that disclosed pay.

Overlap is real but thin: 464 strict jobs on one source, 20 on two, zero on three. Almost all sharing is LinkedIn↔ZipRecruiter. Top states were TX, CA, FL, IL, NY. Top employers were Optum (11), CVS Health (8), VHA (7). Full-time dominated, 481 of 869 strict rows.

Query yield surprised me. `remote RN` after `remote registered nurse` added only 17 new uniques — the engines treat them as near-duplicates. `telehealth nurse` added 79. The specialty queries (utilization review, prior auth, informatics, CDI) each added 36–48. Wording drives coverage, which is why the matrix is fixed and published.

Licensure language is sparse: 59 of 869 strict rows (7%) name a state licence or compact/NLC, 10% of rows that actually have a description. Only 5 rows named a specific state. For a profession where the license is the whole ballgame, the boards barely say it in machine-readable text.

## Cost and ops

The live snapshot ran 119 search requests plus 150 detail requests: 269 total, about $1.08 at $4 per 1,000 on the Developer tier. SearchAPI bills only HTTP 200s, which makes retries cheap, and the per-plan ceiling is 20% of monthly credits per hour so the 350ms delay between requests was plenty. That works out to roughly 2.8 broad jobs per request after dedupe, or about half a percent of a 50k monthly allocation. Honestly the cheapest part of the project.

The ops details that actually mattered: 90-second timeouts, retries on 429/500/502/503/504, per-page error files so one bad page does not kill the sweep, and request accounting counted from saved raw files rather than the plan so the cost number is real. `npm run verify` recomputes the headline counts (484 strict, 746 broad, 40 RN-type board jobs, 15 matched / 25 unmatched) so drift gets caught.

## What the board comparison added

Optional sidebar, and I am glad I built it. The Jobboardly admin export for Nurse Remotely held 991 jobs (748 published, 243 draft/pending). In the same 7-day window: 61 published, 40 RN-type, and only 15 of those 40 (38%) matched at least one API row. 25 did not surface anywhere in the four-engine sweep. All 61 were imported, zero direct employer postings, with a median publish lag of −2.5 days (`published_at` is the source date, `created_at` is the import time — use the wrong one and your window is fiction). Board pay disclosure was 53% at an $85,428 median, right in line with the APIs.

The honest read: the APIs missed 63% of my own board's fresh RN jobs. That is not a failure of the census. That is the finding — the boards do not fully cover each other, in either direction.

## Limitations

I will say the quiet parts out loud since they decide whether you trust any of this.

Indeed has no documented pagination, so one page per query biases everything toward first-page ranking. Google Jobs has no date filter, so freshness is parsed after the fact from strings like `4 days ago`. LinkedIn list rows have no description, so remote-only-when-the-title-says-so unless you accept the query-implied bucket. Titles, locations, and employer names drift across boards, so dedupe undercounts when spellings diverge past the fuzzy threshold. Pay medians describe disclosers, not the market. And the whole thing is one snapshot day — boards re-rank inventory intraday.

## Reproduce it

One sweep, one analysis, no dependencies beyond Node 22:

```bash
cp .env.example .env   # set SEARCHAPI_API_KEY
npm run census          # live four-API sweep into .data/
npm run analyze         # normalize, dedupe, write .data/report.{json,md}
npm run verify          # recompute the headline counts
```

Offline (no keys, no network): `npm test` runs the parser/dedupe/analyzer tests plus a mocked collector end-to-end, and `npm run demo` builds a report from fixtures. `npm run plan` shows the request count and cost estimate first. Keep `raw/` and you can re-analyze forever without re-requesting.

Looking back, the census taught me less about nursing jobs than about job data: every field you want — remote, recent, pay, license — is expressed differently by every source, and the gaps are the actual story. I hope the sweep setup saves someone else the month of staring at `extensions` arrays. More snapshots to come.
