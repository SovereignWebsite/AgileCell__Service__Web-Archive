# archive.b Phase 1 (Explorer) plan

Status: DRAFT for Dinis. Nothing is approved. Nothing has been fetched at scale, sent or opened.
Drafted by archive.b session 1 (3 Dec 2026), committed by session 2. Source of the brief: Dinis, 3 Dec, about 13:38 UTC, in b.maestro's session.

## Decisions Dinis must make

1. Approve, amend or reject this plan. Until then there is no fetching at scale.
2. The contact route for our User-Agent (a shared mailbox he chooses). Wikimedia and the Internet Archive both ask for one.
3. Who reads the Internet Archive Terms of Use (the page needs a browser), and whether counsel reviews full-text storage against facts and links only.
4. Whether to allow web.archive.org on this environment's network, and later exact Wikimedia and government hosts (exact hosts only, no wildcards).
5. The pace. Proposed: one request at a time per host, a 3 second gap for the Internet Archive and government sites. Wikimedia's published limits apply to Wikimedia.
6. Whether any refresh schedule may run. Default: none. It is written but disabled until he says yes.
7. Whether to open a free Wikimedia Enterprise account (his decision; none opened).
8. The first batch. Suggested: a CDX list for blackhat.com/eu-26/, a few Wikipedia pages and Wikidata entities, three gov.uk pages.
9. Promotion from Explorer to Villager, when the time comes.

## 0. Verified and not verified

Read (3 Dec 2026): Wikimedia Robot policy; Wikimedia User-Agent policy; MediaWiki API:Etiquette; Wikidata:Data access; dumps.wikimedia.org; Reusing Wikipedia content; Wikimedia Enterprise home; CDX server README (GitHub); Wayback availability API page (says little, "subject to change frequently"); GOV.UK terms.

Partly read: WDQS manual (summary only); Wikimedia Terms of Use (about half; section 12, API Terms, not read).

Unread: Internet Archive Terms of Use (archive.org/about/terms is rendered by JavaScript; the fetch returned only the title; needs a person or a browser). Wayback Memento docs. web.archive.org robots.txt. Open Government Licence v3.0 text (nationalarchives.gov.uk returned 403, not retried). GOV.UK body text links OGL v1 while the footer says v3.0: a discrepancy to settle.

Requests actually made (gentle, serial, User-Agent "SovereignWebsite-archive-research/0.1 (Phase 1 sample requests; contact route pending operator)"):

- archive.org/wayback/available for the Black Hat EU schedule URL near 20261101: one call, HTTP 200, empty archived_snapshots. One call is not proof that no capture exists.
- web.archive.org CDX search and robots.txt: connection reset by peer, 3 tries over a few minutes. Not evaded. archive.org itself answers. The cause is unknown (this environment's network policy or the host). So CDX and Memento responses were not read; their detail comes from the README only.
- Wikipedia and Wikidata: no live API requests. Policy pages only.

## 1. Sources

Wayback: availability API; CDX (fields urlkey, timestamp, original, mimetype, statuscode, digest, length; the README says use the Pagination API for bulk, page size 50); Memento and raw capture URL web.archive.org/web/<timestamp>id_/<url> (not verified by us). No rate limit or User-Agent rule is stated on the pages read, so we set our own.

Wikimedia (from the Robot policy): User-Agent "<client>/<version> (<contact>) <lib>/<version>", no browser impersonation. Action API unauthenticated: concurrency 1, under 5 requests a second, wait 5 s after a request that took over 1 s. REST: concurrency 3, under 5 a second. Other services: concurrency 1, at least 1 s gap, pause at least 15 minutes after a 5xx. Honour robots.txt, use gzip, consider dumps first (3 connections per IP; XML dumps sunset January 2027). Enterprise is preferred for commercial or high volume (free tier up to 30 snapshots and 50,000 on-demand requests a month). Contact: bot-traffic@wikimedia.org. Licences: Wikipedia text CC BY-SA 4.0 (attribution by link or author list, share-alike, mark changes); Wikidata main namespace CC0. WDQS (from a summary): 60 s processing per 60 s per client, 5 parallel queries per IP, 429 with Retry-After. Terms of Use section 4 forbids an undue burden on an API.

Government: GOV.UK content is under OGL v3.0 except where stated, mostly Crown copyright; no rate limits stated; no DoS or unauthorised access. Other governments are not researched in Phase 1. Each source gets a register row (licence, robots, terms, date read) before its first fetch.

## 2. Design

Polite fetcher, plain code from day one: one request at a time per host; 3 s gap for the Internet Archive and government (Dinis may change it); Wikimedia's published limits; honours robots.txt and Retry-After; exponential backoff on 429 and 5xx, 15 minute stop after any 5xx; stop and report on a 403 or a challenge, never evade. User-Agent "SovereignWebsiteArchive/0.1 (<contact route Dinis chooses>)". Cache first, keyed by URL plus capture timestamp; a page is never fetched twice; ETag and CDX digest for refresh checks; prefer bulk routes (dumps, Enterprise, CDX pagination).

Library: one sgit vault per source family, sealed to b.maestro. A provenance record per page: original_url, archive_url, capture_timestamp, fetch_timestamp, sha256, http_status, content_type, source_licence, terms_read_date, fetcher_version, requested_by.

Index: a JSON file per vault (url, timestamp, hash, title, licence, tags), rebuilt by code. Agents query the index. Full text search arrives in Villager.

Refresh schedule: a list of pages with intervals, checked by CDX digest or ETag, fetched only on change. Written but DISABLED until Dinis says yes.

Requests: a message to archive.b (via b.maestro for other accounts) with URL, why, who and freshness needed. Answered from the library, or by one queued polite fetch, and logged in the vault. In Villager, signed request files in the cell's requests/ folder.

## 3. Evolution

- Explorer (now): an LLM reads terms, chooses sources and answers requests. First scripts: fetcher, cache, provenance writer, hash.
- Villager: code runs captures and refreshes from a schedule; queue, refresh checker, index builder, request intake, 403 and 429 monitoring. The LLM handles edge cases, new sources and facts in its own words.
- Town Planner: code does all routine work including scheduling and a generated audit and licence report. The LLM handles policy exceptions only. Dinis decides.
- Promotion between stages is Dinis's decision.

## 4. Legal position

Dinis's words (his decision, not legal advice): "from a legal point of view, we can sign it off, because if we say that if the Wayback Machine has it, right, then we can use it, right? It's like our library." and "we can use the Wayback Machine as evidence ... on the blackhat stuff, if the information is on a Wayback Machine, then we can get it from there." and "we shouldn't be hitting the Wayback Machine server ... nicely and gently, right, going, especially with Wayback Machine and Wikipedia."

For the Black Hat work on account F (rights agent): short facts in our own words, with a link and the three-part record (archive URL, capture date, original URL), are fine. Copied abstracts wait on the terms.

Open points:

1. The Internet Archive Terms are unread, so no sign-off yet.
2. A Wayback copy shows a page was public, not that we hold the owner's copyright. Counsel decides full text against facts and links. Default meanwhile: store captures in the vault as private evidence; publish only own-words facts with the three-part record.
3. Wikipedia text is CC BY-SA (attribution and share-alike needed); Wikidata is CC0.
4. The OGL v3.0 text is unread. Crown copyright exceptions and images are checked page by page.
5. blackhat.com's own terms are unread, and its Cloudflare block is a signal. We do not fetch it. We use a Wayback capture only if one exists.

## 5. Collaboration (draft, nothing sent)

What they ask: identify yourselves with a contact, stay serial and gentle, use bulk routes, honour robots.txt, back off.

Internet Archive: a first contact to wwm@archive.org (as the CDX README spells it), only on Dinis's yes and from a mailbox he chooses: who we are, what we fetch, our rate (one at a time, 3 s gap), our User-Agent, a named contact, and "is there anything you would prefer we did differently?".

Wikimedia: write only if we would exceed the published limits; otherwise use dumps or a free Enterprise account (his decision).

Giving back: visible credit, links rather than copies, sharing our provenance record format, reporting errors. Any donation is his spend decision.

## 6. First customers

- blackhat.b (session_01Kw9UwEpeTNfWpgWWjXNgmN): the availability call found no snapshot near 1 Nov 2026 for the schedule URL. The CDX list needs web.archive.org. If nothing is captured, tell blackhat.b there is no Wayback route and a person must save the pages from a browser (the browser bridge cell may do this). Never bypass Cloudflare.
- PrompTugal sources on account F: the source list has not been seen. Ask for URLs, with why each is used. Wikipedia, Wikidata and official sites are the first register rows.
- b.maestro relays to other accounts after approval.

## 7. Browser bridge (added by session 2)

The Internet Archive does not serve cloud containers (429 on archive.org in earlier tests, resets on web.archive.org). Reads may have to come through Dinis's browser, using the separate browser bridge cell built on his Fix the Page extension. That cell captures; this cell stores, indexes and serves. Open: the handoff format (suggest the provenance record above plus the raw bytes and a hash), and whether the bridge counts as a "polite" reader (it uses a person's own browser, at human pace, so the same gap and robots rules apply).
