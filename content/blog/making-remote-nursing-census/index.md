---
title: 'Remote nursing jobs census with SearchApi'
date: '2026-12-15'
categories:
    - dev
    - data
description: "How I built a reproducible snapshot census of US remote nursing jobs with four SearchApi job engines, from query matrix to normalization, dedupe, and cost."
image: ../../assets/profile-pic.jpg
keywords:
    - SearchApi
    - remote nursing
    - job census
    - data engineering
    - google jobs
    - indeed
    - linkedin
    - ziprecruiter
---



> TL;DR: I made a snapshot data dive into the remote nursing jobs industry using SearchApi and Jobboardly jobs data and there were some interesting insights. Here is the [snapshot article](https://www.nurseremotely.com/blog/state-of-remote-nursing-jobs)

I help run [Nurse Remotely](https://www.nurseremotely.com/jobs), and my buddy [Philip Layog](https://www.instagram.com/wfh.nurse.life/) has been doing his best to put out the idea and reality that nurses have a growing stake in the work-from-home movement. We built a job board catering to that crowd. I wanted to shed some light on what the state of this growing industry is.

So through a few searches using [SearchApi](https://www.searchapi.io/?utm_source=dev&utm_medium=ambassador&utm_campaign=vietnguyen.site) and also the internal jobs data that comes from using Jobboardly (our platform that Nurse Remotely is built on), I built a census. The code lives in the [census repo](https://github.com/ulukfuni/remote-nursing-job-census). 

## Prerequisites

- Node 22.9+ (`node --version`) — no `npm install`, the repo has zero dependencies
- A SearchApi key as `SEARCHAPI_API_KEY` in `.env` (copy from `.env.example`)
- The census repo: `git clone https://github.com/ulukfuni/remote-nursing-job-census.git`

## How to Use SearchApi
```js

// check.mjs — minimal example, needs Node 22.9+ (.mjs for top-level await)
const API_URL = 'https://www.searchapi.io/api/v1/search';
const API_KEY = process.env.SEARCHAPI_API_KEY;

const params = new URLSearchParams({
  engine: 'google_jobs',
  q: 'remote registered nurse',
  location: 'United States',
  gl: 'us',
  hl: 'en',
});

const res = await fetch(`${API_URL}?${params}`, {
  headers: { Authorization: `Bearer ${API_KEY}` },
});

const data = await res.json();
const jobs = data.jobs?.slice(0, 3) ?? [];
for (const j of jobs)
  console.log(j.title, '|', j.company_name);
```
[SearchApi](https://www.searchapi.io/?utm_source=dev&utm_medium=ambassador&utm_campaign=vietnguyen.site) is a SERP API which means it's an API that scrapes search engines. Example of a use case above. You can just take this above code, change params to whatever you want and run it as a script, of course you would need a SearchApi API key first.

I wanted to speak more about [SearchApi](https://www.searchapi.io/?utm_source=dev&utm_medium=ambassador&utm_campaign=vietnguyen.site) before I start touch on remote nursing jobs. Given the rise of agentic development, having web search for your agents is super essential. Of course with agents, you are relying on their underlying training data so the agent may be biased towards one way or another (for instance, using NextJs as opposed to Vite/React). 

To get the agent to consider other avenues of information, for example, a deep research agent using [SearchApi](https://www.searchapi.io/?utm_source=dev&utm_medium=ambassador&utm_campaign=vietnguyen.site) would be a very token efficient way to do web search. SearchApi is just one REST endpoint and you give it a few params (engine, q for query and the API key) and it gives back a structured JSON shape. That is way better than telling the agent to use computer use and then waste tokens for it to go try web search via the Google website. 

If you are not building your own AI agent and just want those web search capabilities in your standard chatbot, [SearchApi](https://www.searchapi.io/?utm_source=dev&utm_medium=ambassador&utm_campaign=vietnguyen.site) also has an MCP server that is easy to set up for your chatbot of choice.

![SearchApi logo — black horizontal lockup for light backgrounds](/searchapi-logo.png)

## Why Remote Nursing Jobs Feel Undiscoverable 

So onto the remote nursing jobs. I set out to solve with the use of SearchApi and other data I have gathered to see if there was more out there in the wide world of search for a job seeker than just using Google/LinkedIn/Indeed. 

Remote nursing jobs are not much advertised all that well and it's really up to recruiters to look for established nurses already doing the nursing job and convince them that their nursing experience is needed here in the roles they are recruiting for. It is usually tech companies that are operating in the healthcare space that are in need of nurses.

I am here to give you a look into the actual job data that exists via my own research. Disclaimer: this is just a snapshot, there may be more data out there or some of the jobs data may be stale by the time you lay eyes on it.

## 12 Queries, 4 Engines, One Sweep for All the Data

In order to get all the data in one place, we need to have a bunch of queries in one sweep in order to get our snapshot. So we are targeting remote nursing jobs, telehealth-nurse, utilization-review, case-manager, triage, informatics, etc. A lot of the target keywords encompass where the field of remote nursing is going.  

```js
// queries.mjs — fixed 12-query matrix, frozen for the snapshot
export const QUERIES = [
  { slug: 'remote-registered-nurse', q: 'remote registered nurse' },
  { slug: 'remote-rn', q: 'remote RN' },
  { slug: 'telehealth-nurse', q: 'telehealth nurse' },
  { slug: 'telenursing', q: 'telenursing' },
  { slug: 'utilization-review-nurse', q: 'utilization review nurse' },
  { slug: 'rn-case-manager-remote', q: 'RN case manager remote' },
  { slug: 'nurse-triage-remote', q: 'nurse triage remote' },
  { slug: 'prior-authorization-nurse', q: 'prior authorization nurse' },
  { slug: 'cdi-specialist-rn', q: 'clinical documentation specialist RN' },
  { slug: 'nurse-informatics-remote', q: 'nurse informatics remote' },
  { slug: 'remote-nurse-educator', q: 'remote nurse educator' },
  { slug: 'home-health-rn-remote', q: 'home health RN remote' }
];
```

Engine describes what platform and we also want to set caps as well. I chose the platforms that are familiar to me and the most popular for job searching.

```js
// queries.mjs — engine caps for the US-only snapshot
export const ENGINES = [
  {
    engine: 'google_jobs',
    maxPages: 5,
    params: { location: 'United States', gl: 'us', hl: 'en' }
  },
  {
    engine: 'indeed_jobs',
    maxPages: 1, // no documented pagination parameter: extra pages would refetch page 1
    params: { location: 'United States', gl: 'us' }
  },
  {
    engine: 'linkedin_jobs',
    maxPages: 5, // page 1 = 60, later pages = 10
    params: { location: 'United States', time_period: 'last_week' }
  },
  {
    engine: 'ziprecruiter_jobs',
    maxPages: 10, // 20 per page, 10 pages max
    params: { location: 'Remote', country: 'us', work_arrangement: 'remote', time_period: 'last_10_days' }
  }
];
```

I have a [collector script](https://github.com/ulukfuni/remote-nursing-job-census/blob/main/census.mjs) that collects all the results from all the sources (engines above) and even handles the pagination as well.


## Normalizing Pay and Remote Flags

With any data from different sources, we have to make sure the data (even jobs data), is somewhat the same. This is normalization. [`lib.mjs`](https://github.com/ulukfuni/remote-nursing-job-census/blob/main/lib.mjs) is the script we are using to funnel all the data and make them all the same with these parameters: title, employer, location, pay, posted date, etc. There is one thing that the jobs data does not signal too well when it comes to remote: remote can be implied from the posting/title itself or there is an actual flag that denotes that it's remote. We are using assumptions here for that. 

Pay also has some weirdness to fix up as LinkedIn jobs don't show pay at all while Indeed and ZipRecruiter give numbers (like 54,000) and Google gives text.


## Cross Checking our Findings vs NurseRemotely Data

I also wanted to see how SearchApi results fared against what we have in the NurseRemotely job board. So in order to gather jobs data from NurseRemotely, a script is needed to gather jobs data on the NurseRemotely job board side and a comparison as well ([board comparison script](https://github.com/ulukfuni/remote-nursing-job-census/blob/main/compare-jobboardly.mjs) and some [metric analysis](https://github.com/ulukfuni/remote-nursing-job-census/blob/main/analyze.mjs#L584)).

From what I can tell, jobs data from SearchApi is a wider net because of the engines we used and the jobs data from SearchApi is more implied to be remote because some did not come back with the remote flag and we had to infer from the data if they had some keywords in the title/description or other information that came back.

The numbers suggest that broad queries (using just the keywords like "remote nurse jobs" or "telehealth nurse") in SearchApi skewed the results to bring back a larger number of job data but quality-wise, the job postings were more surface-level than the job postings from NurseRemotely. I can only theorize that this is because of the tweaking of keywords search that was done by my partners at NurseRemotely that have more industry knowledge of what the job titles look like as the industry evolves as time goes on. 

## What the Sweep Found

- We got 2,271 results back and 1,602 were dated inside the 7-day window. Of those 1,602, 1353 were remote positions. There were a few results that came back as duplicates, 762 to be exact. That is quite a bit of duplication but we did do searches across 4 engines/platforms.
- In order to get the above results, there were 119 search queries and then 150 detail queries to get more information if necessary (dependent on engine and platform, some came back with all the information, some did not). The total cost that came back is around $1.08 which checks out since 1k requests cost about $4. 

## Reproduce the Census

You can pull down the repository from my [census repo on GitHub](https://github.com/ulukfuni/remote-nursing-job-census) and change any parameters to see other industries (I would be curious to see the state of SWE jobs at this point in time). To do so:

```bash
git clone https://github.com/ulukfuni/remote-nursing-job-census.git
cd remote-nursing-job-census
node --version           # needs 22.9+ (no npm install — zero dependencies)
npm test                 # offline: parsers, dedupe, mocked collector
cp .env.example .env     # set SEARCHAPI_API_KEY
npm run census            # live four-engine sweep into .data/
npm run analyze           # normalize, dedupe, write .data/report.{json,md}
npm run verify            # recompute the headline counts
```

More options are in the [repo quickstart](https://github.com/ulukfuni/remote-nursing-job-census#quickstart) - offline demo, cost plan, board comparsion.
