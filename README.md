# Caleb's Stremio — My Library

A free, non-commercial, Stremio-style catalog for my personal movies & shows collection. One static page: a poster grid, search, category chips, filters, a detail sheet for every title, and a Want to Watch / Watching / Watched status setter.

**Live demo:** https://cmcalebm-blip.github.io/stremio-catalog/

## What's inside

- **124 titles** — movies, series, and anime, with year, genres, streaming service, and a one-line synopsis each.
- **113 posters** hotlinked from the TMDB CDN. The other 11 titles show a generated gradient card — no TMDB poster could be verified for them, so nothing is bundled in their place.
- Search, type/genre/decade/status/service filters, A–Z / newest / oldest sorting, a featured title rotator, and a surprise-me button.
- Watch statuses are session-only (this is a static page — nothing is saved or sent anywhere).

## Attribution

Poster artwork and title data come from [The Movie Database (TMDB)](https://www.themoviedb.org).

![TMDB logo](assets/tmdb-logo.svg)

> This product uses the TMDB API but is not endorsed or certified by TMDB.

TMDB's API is free for non-commercial use as long as you attribute TMDB as the source. This project is non-commercial: no ads, no tracking, no revenue, no paid features.

## Why there are no ratings

The original private version of this catalog showed IMDb ratings. IMDb's datasets are **personal and non-commercial only** — the data "must not be altered / republished / resold / repurposed to create any kind of online / offline database of movie information (except for individual personal use)." So this public version ships with **zero IMDb data**: no ratings, no vote counts, no IMDb links, no IMDb-derived fields of any kind. The scores were removed rather than republished.

## Make it yours

Everything lives in `index.html`:

- **Add a title:** append an entry to the `DATA` array — `["Title", year, "movie" | "series" | "anime", ["Genre"], "Service", "One-line synopsis"]`.
- **Add its poster:** put the TMDB CDN URL (`https://image.tmdb.org/t/p/w500/<file>.jpg`) in the `POSTERS` map under the exact title, and the TMDB title page in `TMDB_LINKS` so the "View on TMDB" button works. Leave the poster out and the card shows a gradient with the title instead.
- **Remove a title:** delete its `DATA` entry (and its `POSTERS` / `TMDB_LINKS` entries if present).

## Live data with your own TMDB API key

This app is fully static by design — it needs no key, no backend, and no account. If you want live TMDB data in your own fork (fresh posters, ratings, new releases), get a free API key from your TMDB account settings (API section) and wire the fetch in yourself. **Never commit an API key to a repo** — keep it in your own local config or environment, never in a file you push.

## How the public version was built

The private catalog had 122 bundled poster files of mixed, undocumented provenance (TMDB and IMDb art) plus IMDb ratings. For this public copy, every poster URL was re-resolved from that title's own TMDB title or watch page, the ratings and all IMDb-derived fields were stripped, and the 11 titles whose TMDB poster could not be verified were left as gradient cards. Nothing of uncertain provenance is bundled.

## License

The code in this repo is MIT licensed (see `LICENSE`). TMDB artwork and data are **not** covered by that license — they remain under [TMDB's terms](https://www.themoviedb.org/api-terms-of-use), free for non-commercial use with attribution.
