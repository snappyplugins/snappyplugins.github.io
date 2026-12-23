# Snappy journal: weekly post playbook

This repo is the Jekyll source of https://snappyplugins.github.io (GitHub Pages builds `main` automatically).
A scheduled session writes **one post per week** from a real run of one Snappy Actor on Apify.
Follow this file exactly. If anything here can't be done, stop and report; never publish a guess.

## 1. Pick this week's topic

Rotate through the topics below in order. Look at `_posts/` (front matter `topic:`) to find the topic used last and take the next one;
if a topic would repeat a post from the last 8 weeks with the same angle, pick a new angle (different city, trade, sector or research field).

| topic | Actor (apify.com/snappytools/…) | Example to link (`tool_url`) | Reader | Angles to rotate |
| --- | --- | --- | --- | --- |
| gelbe-seiten | gelbe-seiten-business-scraper | …/gelbe-seiten-business-scraper/examples/get-tax-advisers-and-lawyers-in-munich-with-email | B2B sales and agencies selling to German local businesses | a trade × a city: Elektriker Köln, Zahnärzte Berlin, Immobilienmakler Hamburg, Physiotherapeuten Frankfurt, Restaurants Stuttgart |
| companies-house | companies-house-uk-scraper | …/companies-house-uk-scraper/examples/find-new-it-companies-in-manchester | accountants, banks, insurers, SaaS selling to UK start-ups | new companies in the last 30 days: restaurants in London, construction in Birmingham, e-commerce in Leeds, consultancies in Bristol |
| willhaben | willhaben-scraper | …/willhaben-scraper/examples/find-vw-golf-dealers-in-austria | car dealers, auto marketers, property agents in Austria | used-car prices and dealer share for one model; Vienna rental listings by district |
| spanish-property | fotocasa-property-scraper (Madrid, Málaga, Valencia, rest of Spain) or habitaclia-property-scraper (Barcelona and Catalonia) | the Actor page itself, https://apify.com/snappytools/fotocasa-property-scraper or …/habitaclia-property-scraper (no example page yet) | buy-to-let investors, relocation firms, agents and proptech teams in Spain | asking rents or prices per m² in one city by district and size; share of listings from private owners vs agencies; one city on both portals compared |
| pubmed | pubmed-article-search | …/pubmed-article-search/examples/get-the-newest-pubmed-articles-on-semaglutide | med-tech/pharma sales, MSLs, recruiters, research analysts | publishing activity on one topic in the last 90 days: who publishes, which countries/institutions, share with a corresponding-author email |
| news-sites | smart-sitemap-article-extractor | …/smart-sitemap-article-extractor/examples/get-this-week-s-articles-from-the-verge-and-ars | content teams, PR, AI/RAG builders | how much major sites in one niche publish per week, topics, word counts |
| polish-property | otodom-scraper | …/otodom-scraper/examples/find-2-3-room-flats-to-rent-in-krak-w-and-gda-sk | investors, agents, relocation firms | asking rents or prices per m² in one Polish city, by district and size |
| research-trends | openalex-works-monitor | …/openalex-works-monitor/examples/track-new-research-articles-on-openalex | R&D teams, analysts, grant writers | most-cited recent work on a topic, top institutions and countries |
| polish-cars | otomoto-car-listings-scraper | …/otomoto-car-listings-scraper/examples/find-hybrid-toyota-corollas-near-warsaw | dealers, importers, fleet buyers | asking prices for one model by year and mileage |

## 2. Get the data (real run, small and cheap)

- Read the Actor's input schema (`GET https://api.apify.com/v2/acts/snappytools~<actor>/builds/default` → `inputSchema`, or `actors/<actor>/.actor/input_schema.json` in snappyplugins/apify-actor-factory). Start from the example task's input and change only what the angle needs.
- Run it with `POST https://api.apify.com/v2/acts/snappytools~<actor>/runs?timeout=900` (the Apify token is injected by the proxy). Keep it to **at most 300 rows** and about **$1**. Wait for it to finish, read the dataset.
- Analyse the rows with a short Python script. Every number in the post must come from this data (or from the Actor's own run summary/OUTPUT, e.g. a total count). Keep the script's printed results; you'll check the draft against them.
- If the run fails or returns too little to say anything (fewer than ~30 rows), try one other angle once. If that fails too, publish nothing and report.

## 3. Write the post

**Audience first.** Write for the reader in the table: what they're trying to do, in their words, with examples from their work (a trade, a postcode, a model, a drug name), not ours. The post must be useful even to someone who never runs the tool.

**Voice.** Professional, plain, specific. Short sentences, active voice, British-neutral English. Concrete numbers over adjectives.
Not salesy: no "unlock", "supercharge", "game-changer", "seamless", "leverage", "in today's fast-paced world", "dive in", "look no further", no exclamation marks, no emoji, no rhetorical openers. Mention the tool where it's genuinely the next step (the "How to reproduce this" section and the CTA box), nowhere else.

**Structure** (copy the two existing posts as the model):
1. Opening (2 short paragraphs): the reader's problem, then what we measured (source, place, date range, sample size).
2. `## ` findings section(s) with a Markdown table and 2–4 bullets that interpret the numbers (what's surprising, what it means).
3. `## What this means if you're …` practical advice for the reader.
4. `## How to reproduce this` numbered steps using the example task, naming the real input fields; give time and cost only from the run.
5. `## Using … data responsibly` (2–3 sentences: GDPR/UWG/PECR or the site's terms, whatever applies).
6. `## Frequently asked questions` 3 questions people actually search, as `<details><summary>…</summary><p>…</p></details>`.

**SEO.**
- `title`: ≤ 65 characters, the main search phrase first (e.g. "Electricians in Cologne: …", "New restaurants in London: …"). No clickbait, no year unless the data is time-bound.
- `description`: 140–160 characters, includes the headline number and the reader's goal.
- Use the main phrase once in the first paragraph and in one `##` heading; use the local-language term once where people search for it (Steuerberater, mieszkania).
- File name `_posts/YYYY-MM-DD-<short-keyword-slug>.md` (lowercase, hyphens, 3–7 words).
- Link to one earlier post when it's genuinely related.

**Front matter** (all fields required):
```yaml
---
title: "…"
description: "…"
date: YYYY-MM-DD 09:00:00 +0000
topic: <topic key from the table>
actor: <Actor name from the table, e.g. gelbe-seiten-business-scraper>   # shows the tool card under the date
category_label: Data snapshot        # or "Guide" for a how-to without a fresh dataset
tags: [ … 3–5 lowercase tags … ]
key_facts:                            # exactly 4, short; values straight from the data
  - { value: "…", label: "…" }
tool_url: <example URL from the table>
cta_title: "…"                        # e.g. "Build this list for your trade and city"
cta_text: "…"                         # one sentence, what they can change
cta_button: Open the example
disclosure: "Figures come from a run of the <tool> on <date>. Article drafted with AI assistance and checked against that data. <Site> is a trademark of its owners; Snappy is not affiliated with them."
---
```

**Privacy (hard rules).** No personal names, personal emails, phone numbers, home addresses or photos of individuals, ever, in text, tables or examples. Company names only when they're large, well-known organisations and the point needs it; otherwise aggregate. Generic office addresses may be described ("info@ addresses") but not listed.

**Accuracy.** Before publishing, re-read the draft against the analysis output and check every number. Don't state anything about a site, a law or a market that you can't support; leave it out instead.

## 4. Publish

- The `actor:` must have an entry in `_data/actors.yml` and an icon at `assets/img/actors/<actor>.png`. If it doesn't, add both: name and a one-sentence summary (plain, no marketing words), and the Actor's `pictureUrl` from `GET https://api.apify.com/v2/acts/snappytools~<actor>` resized to 128×128 PNG.
- Commit only the new post (plus any new image under `assets/img/` and a new `_data/actors.yml` entry) to `main`; message `Weekly post: <title>`, ending with the session's attribution lines. Never change layouts, CSS or other posts in the weekly run.
- Push, wait for https://snappyplugins.github.io/<permalink> to return 200 (up to ~5 minutes), and fetch it once to confirm the title renders.
- Report back in one short message: the title, the link, the run's cost, and anything that went wrong.
