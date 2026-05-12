# Speaker's Notes

**Talk total: 6 minutes.** Per-slide timings are targets, not contracts. Eight slides, ~45 seconds each.

## Slide 1: Title — Let's Talk About Metadata (30 sec)

WXYC has been collecting records for fifty years. The card catalog migrated from typewriter to FoxPro to MySQL to a SQLite file we ship to a Railway service every night. About seventy thousand releases. Five decades of human typing.

[Click] We have a ~70,000-release library, hand-typed across five decades, with its own spellings, abbreviations, and filing conventions. "Various Artists" is a catch-all. Diacritics are inconsistent. The label column sometimes contains the literal four-character string "NULL".

[Click] The rest of the music world doesn't speak that language. Discogs, MusicBrainz, Spotify, Apple Music, Wikidata — they have their own canonical names, their own IDs, their own normalization rules.

[Click — divergence example] To make that concrete: in our library, J Dilla is filed as `"J Dilla / Jay Dee"` — slash-separating the producer's two stage names because, to a WXYC DJ in the 2000s, both were valid ways to introduce a track. Discogs, MusicBrainz, and Wikidata all picked one primary — `"J Dilla"` — and made the other an alias. So the same artist has different *names* depending on which catalog you're reading. LML is the service that translates between WXYC's idiom and the canonical music universe.

## Slide 2: A song hits the air (45 sec)

Here's the everyday motion. A DJ adds FKA Twigs — MAGDALENE to the flowsheet at 10:42 PM. That's the only thing they typed.

[Click — LML hub and arrows appear] But within seconds, six things have to happen. We need album artwork to render the now-playing card on dj-site, on iOS, on Android. We need a Discogs ID, a MusicBrainz GID, and a Wikidata QID so the artist node in the Freeform Map points to the same person on every external service. We need streaming URLs so the listener app can deep-link to Spotify.

[Click — values fill in] All of those come back from a single LML lookup. The DJ does nothing different. The flowsheet "just works."

When LML fails, all six of those silently turn into question marks. Album entries land in the database with `on_streaming = NULL` and no canonical_entity_id. There's no UI signal to the DJ. Backend-Service catches the error and logs a warning. That's it.

## Slide 3: Six surfaces, one source (50 sec)

Before going further into mechanics, here's the scope. LML doesn't exist for itself. It exists because half a dozen services were each maintaining buggy clones of the same fuzzy-matching, cross-referencing, streaming-availability code.

Three services talk to LML directly. **request-o-matic** parses Slack messages — `play that one new sufjan track` — and asks LML to make sense of them. **tubafrenzy** — the legacy Java flowsheet — fires `streaming-check` against LML on every add. **semantic-index** reads the `entity.identity` table directly: every artist node in the Freeform Map speaks Discogs, MusicBrainz, and Wikidata because LML resolved it for them.

A fourth service — **Backend-Service** — is an intermediary. It calls LML for now-playing artwork and streaming links, then re-serves three surfaces of its own: **dj-site**, **iOS**, **Android**. They never call LML themselves. If LML is degraded, all three see the WXYC cassette-icon fallback. (We've shipped that fallback more often than I'd like to admit.)

And one more thing — **discogs-etl** is *upstream*. Every night it pulls the WXYC catalog out of the Kattare MySQL, joins in Discogs cross-references and streaming links, and writes the SQLite file LML reads. It's the reason LML has anything to look up at all.

Six downstream surfaces. One source. One upstream feeder. *Now* let's see how it works.

## Slide 4: The library has quirks (40 sec)

The hard part of this job is that the input is a real-world artifact. Look at four real entries.

Top-left: "Nilufer Yanya" — the ü is missing. There are many of these.

Top-right: "Various Artists" — the WXYC filing convention for any compilation. ~15,300 V/A flowsheet entries, every track's actual performer hidden behind the same shared field.

Bottom-left: "Hermanos GutiÃ©rrez — El Bueno y el Malo". Mojibake. UTF-8 bytes of "Gutiérrez" got reinterpreted as Latin-1 because the MySQL CLI was missing `--default-character-set=utf8`. ~10,000 corrupted rows came in on a single import.

Bottom-right: a literal four-character string `'NULL'` in the label column. Sent verbatim to Discogs, which returned no results. The fuzzy matcher then picked different release IDs across deploys, because Discogs's ranking drifts. Same library, two LMLs, different canonical IDs.

## Slide 5: Try, then fall back (50 sec)

Here is what LML does behind every lookup. A DJ types `lucinda willias - Car Wheels`. Misspelled artist, real album.

[Click] First strategy: SQLite FTS5. Fast, exact-token match. There's no row containing the substring "willias." Miss.

[Click] Second: SQL LIKE — tokenize the query, AND-chain the substrings. Still nothing — "willias" is not a substring of "Williams." Miss.

[Click] Third: rapidfuzz. Pull the 500 most-likely candidates by prefix, run `token_set_ratio` on each, keep anything ≥ 0.85. "Lucinda Williams" comes back at 0.91. **Match.**

If even fuzzy fails, there's a fourth move: cross-reference Discogs tracklists. The library says "Various Artists"; Discogs says "Track 7 is by Chuquimamani-Condori"; LML reconciles them. That's how we recover the fifteen thousand V/A plays.

The pipeline is willing to look stupid. Each strategy is allowed to fail noisily before the next takes over.

## Slide 6: Many names for the same artist (40 sec)

Search gets you a *library row*. Identity is a different problem: who *is* this row, in everyone else's catalogs?

WXYC says "Hailu Mergia." Discogs has its own ID. MusicBrainz has a GID. Wikidata has a QID. Spotify and Apple Music and Bandcamp each have their own opaque strings.

LML maintains a single table — `entity.identity` — that holds all of them, keyed by the WXYC library name. Twenty-four thousand artists, each with up to six external IDs, all resolved offline through a separate reconciliation pipeline that runs against the discogs-cache, the MusicBrainz dump, and Wikidata SPARQL.

The write path uses `ON CONFLICT DO UPDATE` with `COALESCE`, so a new ID from one source never clobbers a confirmed ID from another. Each source can fill in the gaps without overwriting what's already known.

This is what semantic-index reads every night. "Hailu Mergia" in the Freeform Map graph is the same Hailu Mergia as in the iOS now-playing card and the Slack request bot.

## Slide 7: What LML helped us find (35 sec)

All of that infrastructure — search, identity, fallbacks — isn't theoretical. Here's a concrete project I ran on top of it.

WXYC's library has 65,147 releases. We didn't know how many of them were truly *not* on streaming — only on the physical shelves. So I asked LML: cross-reference each release against Spotify, Apple Music, Bandcamp, Deezer, Tidal, plus the local Discogs / MusicBrainz / Wikidata caches.

Forty-four methods. Seventeen phases. About ninety-five dollars in API and LLM costs.

Result: **3,490 albums truly not on streaming. Exactly 5.4% of the catalog.** Another 90.2% confirmed on streaming, 3.7% still uncertain.

Those 3,490 now carry a "WXYC EXCLUSIVE" badge in dj-site and tubafrenzy. The exclusivity isn't aspirational — it's measurable, attributed, and shipped. Every one of those 3,490 lookups went through the same FTS5 → LIKE → fuzzy → cross-reference cascade you saw on slide 5, and every confirmed-on-streaming row passed through the same `entity.identity` reconciliation you saw on slide 6.

This is what the infrastructure is *for*.

## Slide 8: Connective tissue (20 sec)

[Click] Every Slack reply, every Apple Music deep-link, every artist node in the Freeform Map — translated through LML.

[Click] The library was built by hand.

[Click] LML lets the rest of the world read it.

## Hidden material (skip live, share if asked)

- **The 17% match rate.** When the diacritic-reconciliation pipeline first shipped, it produced a 17.3% match rate (4,163 of 24,062 artists) because the cache loader stripped diacritics on insert but the join didn't strip on the input side. One missing `f_unaccent()` hid 83% of the artist table. Fix added `f_unaccent()` on both sides; match rate jumped to 89%.
- **The 0.79% match rate week.** A backfill against 64,163 library rows came back at 0.79%. LML's Discogs API token had quietly expired. `/health` reported `degraded` for an unknown duration with no alert wired up. Production was running cache-only.
- **Mojibake un-corruption story.** Cross-repo cleanup that needed LML *itself* to repair the data LML had corrupted. The lossy fuzzy matcher in tubafrenzy got `Astrid Ã?ster Mortenson` back to `Astrid Øster Mortenson` at distance 0.
- **The Discogs 429 cascade.** Two parallel backfill containers were *slower* than one (22.5/min → 13.85/min) because they 429-cascaded each other.
- **`OSError: [Errno 24] Too many open files`** from leaked httpx clients and asyncpg pools. Fix was a shared httpx client and a pool lock.
- **"Flow Coma" by 808 State.** LML returned the self-titled "808 State" album, which doesn't contain that track. Track validation step now rejects results when the song isn't on the candidate's tracklist.
- **MySQL 4.1 on Kattare.** The daily library sync needs to handle pre-plugin auth that `pymysql` can't speak. We switched to `mysql-connector-python` with `allow_old_password=True`. Five distinct fixes in one PR. Without LML, every consumer would do this dance.
