# Brand query "enwords" blocked — diagnosis bundle (2026-12-20)

Problem: Google search `enwords` shows ZERO enwords.com pages in 100 pages of results.
Previously (days before 2026-12-18) enwords.com was on page 1 for `enwords`.
This is blocking/filtering at query level, not a ranking drop.

## Verified facts
- `enwords.com` query: official site rank 1, old title.
- `site:enwords.com`: normal, official pages first.
- GSC https://enwords.com/en : indexed, last crawl 2026-12-16 17:51:16 (Googlebot smartphone), crawl allowed, indexing allowed, user canonical https://enwords.com/en, in sitemap.
- GSC query `enwords` (to 2026-12-17): 20 impressions, 0 clicks, avg position 2.3, landing /en.
- Manual actions: none. Security issues: none.
- Request indexing clicked multiple times, returned error; stopped.
- Sitemap resubmitted 2026-12-19, awaiting Google read.
- Community thread: https://support.google.com/webmasters/thread/481988911?hl=en
- SEO Office Hours form + GSC feedback submitted 2026-12-20 with this repo link.
- No human support chat/phone/email in GSC (verified 2026-12-20).

## Site state
- https, cert to Mar 2027, no ICP. Videos on B2 behind videos.enwords.com.
- Stop-loss deployed 2026-12-18 (commit 9092395): player 9:16 one button, sameAs YouTube+Pinterest only, comments default off fail-closed, title brand-first, alternateName "En Words".
- Directory submissions PAUSED 2026-12-18. Homepage frozen pending recrawl.
- GSC: video indexed 40, not-indexed 1379 incl watch-page 1376, pages indexed 3055, 404=491, 5xx=122.
- Host connection failures ~50% on 2026-12-12, recovering since 12-15; crawl throttled.

## What reviewers must check in this repo
robots, noindex, canonical, hreflang/alternates, sameAs/alternateName schema,
title/H1, internal anchor text dilution, sitemap generation, redirects
(www->apex, /->/en), footer SEO links, VideoObject on non-watch pages,
placeholder pages, /en Chinese mixing, Web3 wallet UI in header.

## Advisor consensus (ChatGPT/Claude/Gemini, 2026-12-18/19)
Not manual penalty. Brand SERP reshuffle + directory sites taking brand slots +
low-quality directory links triggering evaluation; sameAs bound to directories
reinforced it (fixed). Gemini 2026-12-20: query-level algorithmic filtering;
code review shows ~half; fix order: ensure Googlebot no connection failures,
5xx <0.5%, www single-hop 308, stop clicking request-indexing, wait recrawl
past Dec 18 before changing title/H1/canonical, then one-shot code fixes
(anchor text, header EnWords -> /en, hide wallet button, footer links 47->8-12,
remove non-watch VideoObject, placeholder 404/noindex).
