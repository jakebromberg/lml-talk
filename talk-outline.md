# LML Talk — Outline

Eight slides, ~6 minutes, ~45 seconds per slide.

## 1. Let's Talk About Metadata (30 sec)
- WXYC has a ~70,000-release library — hand-typed across five decades, with its own spellings, abbreviations, filing conventions.
- The rest of the music world — Discogs, MusicBrainz, Spotify, Apple Music, Wikidata — doesn't speak that language. Each has its own canonical name and stable ID.
- *Concrete divergence:* WXYC's `"J Dilla / Jay Dee"` is Discogs's, MusicBrainz's, and Wikidata's `"J Dilla"`. The slash-separated alias is a WXYC filing convention; the canonical sources pick one primary name and treat the rest as aliases.
- LML is the service that translates between WXYC's idiom and the canonical music universe.

## 2. A song hits the air (45 sec)
- A DJ types `FKA Twigs — MAGDALENE` and clicks "add" on the flowsheet.
- That single action triggers a fan-out: artwork URL, Discogs ID, MusicBrainz GID, Wikidata QID, Spotify and Apple Music URLs, "is it on streaming" boolean.
- All of it comes back from a single LML lookup. The DJ does nothing different.
- *Subtext:* When LML is degraded, all six fields silently turn into question marks. Backend-Service catches the error and logs a warning. We've shipped that fallback more often than we'd like.

## 3. Six surfaces, one source (50 sec) — *the scope, up front*
- Three direct downstream consumers:
  - **request-o-matic** (Slack) — listener requests matched to library inventory. Album art, "did you mean" suggestions.
  - **tubafrenzy** — legacy Java flowsheet, fires `streaming-check` against LML on add.
  - **semantic-index** — reads `entity.identity` directly for the Freeform Map graph.
- One intermediary, three downstream surfaces:
  - **Backend-Service** is an API gateway that calls LML for now-playing artwork and streaming links, then re-serves three surfaces of its own: **dj-site**, **iOS**, **Android**.
  - These three never call LML themselves. If LML is degraded they all fall back to the WXYC cassette icon together.
- One upstream source:
  - **discogs-etl** — nightly job that pulls the WXYC catalog from Kattare MySQL, joins in Discogs cross-references and streaming links, and writes the SQLite that LML reads. Without it, LML has nothing to look up.
- Six downstream surfaces. One source. One upstream feeder.
- LML didn't get built because someone had spare time. It got built because half a dozen services were each maintaining buggy clones of the same fuzzy-matching, cross-referencing code.

## 4. The library has quirks (40 sec)
- "Nilufer Yanya — Painless" — the ü is missing. One of many stripped-diacritic entries.
- "Various Artists" — the WXYC filing convention for compilations. ~15,300 V/A flowsheet entries, every track's actual performer hidden.
- "Hermanos GutiÃ©rrez — El Bueno y el Malo" — mojibake from a missing `--default-character-set=utf8` flag. ~10,000 corrupted rows.
- `label: 'NULL'` — the literal four-character string, not SQL NULL. Discogs returns nothing, fuzzy matcher fills the gap, picks different release IDs across deploys because Discogs's ranking drifts.
- Five decades of cards, typed by humans. The world LML lives in.

## 5. Try, then fall back (50 sec)
- Walk through a real lookup: query `lucinda willias - Car Wheels`. Misspelled artist, real album.
- **SQLite FTS5** — exact-token. No row contains "willias." Miss.
- **SQL LIKE** — tokenized substring. "willias" is not a substring of "Williams." Miss.
- **rapidfuzz `token_set_ratio`** — fetch top-500 prefix candidates, score each, keep ≥0.85. "Lucinda Williams" returns at 0.91. Match.
- If still nothing: cross-reference Discogs tracklists — recovers the ~15,300 V/A plays by asking Discogs which release contains the track and matching back into our library.
- The pipeline is willing to look stupid. Each strategy fails noisily before the next takes over.

## 6. Many names for the same artist (40 sec)
- Search gets you a *library row*. Identity is a different problem: who is this row in everyone else's catalogs?
- LML maintains `entity.identity`: one row per WXYC library name, holding Discogs, MusicBrainz, Wikidata, Spotify, Apple Music, and Bandcamp IDs.
- Reconciliation runs offline against the discogs-cache, the MusicBrainz dump, and Wikidata SPARQL.
- Write path: `ON CONFLICT DO UPDATE` with `COALESCE` — new IDs from one source never clobber confirmed IDs from another.
- semantic-index reads this table every night. "Hailu Mergia" in the Freeform Map is the same Hailu Mergia the iOS app deep-links to Apple Music.

## 7. What LML helped us find (35 sec)
- All of LML's infrastructure isn't theoretical — here's a concrete project that ran on top of it.
- The catalog has 65,147 releases. To find which were *truly* not on streaming, I cross-referenced every release against Spotify, Apple Music, Bandcamp, Deezer, Tidal, and the local Discogs / MusicBrainz / Wikidata caches.
- Forty-four methods, seventeen phases, ~$95 in API + LLM costs (Haiku canonicalization, Kagi FastGPT search, Anthropic web search).
- Result: **3,490 albums truly not on streaming — 5.4% of the catalog.** 90.2% confirmed on streaming, 3.7% uncertain.
- Now shipped as the "WXYC EXCLUSIVE" badge in dj-site and tubafrenzy. Exclusivity is measurable, attributed, and visible.
- Every one of those 3,490 lookups used the same cascade and the same `entity.identity` table the rest of the talk described — *this* is what the infrastructure was for.

## 8. Connective tissue (20 sec)
- Every Slack reply, every Apple Music deep-link, every artist node in the Freeform Map — translated through LML.
- The library was built by hand.
- LML lets the rest of the world read it.
