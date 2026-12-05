---
name: opendata-scout
description: Find, rank and register public healthcare datasets with Open Dataset Scout, and follow the research-news topics behind them. Use when the user asks which open datasets exist for a disease, modality or assay, whether a dataset can be used commercially, what a candidate's license or scores are, what is trending in research news, or wants to register a candidate on the Loopora portal or start a crawl.
---

Open Dataset Scout crawls public dataset sources (Hugging Face, PhysioNet, HealthData.gov and CDC, TCIA, openFDA, MetaboLights) and research news. Call `scout_overview` first when you need totals or the allowed filter values.

## Datasets

Each candidate has two scores that stay separate. `useful_score` (0 to 100) comes from metadata: modality, disease area, assay, sample count and format. `touchable_score` (0 to 100) comes from the license: permissive 100, non-commercial 50, credentialed 15, unknown 0. `usable_commercially` is true only for permissive licenses. Report both scores and the license class; do not average them.

Only candidates in a buyer lane (`metabolomics` or `radiogenomics`) have status `ranked`. Synthetic EHR is `sandbox`, and everything else is `watch`.

- List and filter with `search_candidates`. It takes `q` (name, description, source id), `source`, `status`, `lane`, `license_class`, `commercial`, `min_score`, `portal`, `sort`, `direction`, `limit` and `offset`. "Commercially usable ranked datasets" is `status="ranked", commercial="yes"`.
- `portal` filters by state on the Loopora portal: `registered` (on the portal, not published), the portal's own statuses `draft`, `in_review`, `verified`, `published` and `unpublished`, or `neither`. Stored statuses refresh after the daily crawl. Call `refresh_portal_status` first when the user needs them current.
- Open one with `get_candidate`. It returns every stored field, the latest ingest events, and links to the Scout page and the portal dataset.
- Each result has a `web_url`. Give it to the user when they want to see the page.

## Research news

News is grouped as topic, then story, then sources. A story is one event with a neutral `fact_summary`, reported by `source_count` outlets.

- `list_trending_topics` returns the topics with the highest `trend_score`, with a few stories and sources each.
- `get_topic` returns one topic with all its stories and any dataset candidates matched to it.
- `search_news` finds stories by text, optionally within the last N days.

Quote the fact summary, name the outlets and link the articles. Do not present a topic label as a finding.

## Actions

`register_candidate`, `delete_registered_copy` and `start_crawl` change state. Say what will happen and get the user's confirmation before calling them.

- `register_candidate` registers the dataset on the Loopora portal as an open dataset. It refuses a candidate that is already registered.
- `delete_registered_copy` deletes the stored catalog card. The portal dataset stays.
- `start_crawl` runs one source or `all` in the background. Check progress with `list_crawl_runs`. A full MetaboLights crawl takes about ten minutes.

If a tool reports that it is not configured or fails, tell the user and do not retry the same call.
