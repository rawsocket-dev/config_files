# beets config

[beets](https://beets.io) is a command-line music library manager that auto-tags files against MusicBrainz, fetches artwork, converts formats, and organizes your collection into a clean directory structure.

The config is split into focused files under `config.d/` that are assembled by the top-level `config.yaml` via beets' `include` directive.

## Setup

```bash
# Symlink or copy into your beets config directory
ln -s /path/to/shared_configs/beets_config ~/.config/beets
```

Or point beets at it directly:

```bash
beet --config /path/to/shared_configs/beets_config/config.yaml ...
```

## Plugins enabled

| Plugin | Purpose |
|---|---|
| `bucket` | Sorts artists into A–Z (+ `0-9` and `_`) top-level buckets |
| `chroma` | Acoustic fingerprinting via AcoustID for hard-to-match files |
| `discogs` | Discogs as a fallback metadata source |
| `badfiles` | Flags corrupt audio files during import |
| `duplicates` | Detects duplicate tracks and albums |
| `edit` | Opens tags in `$EDITOR` for manual fixes |
| `fetchart` | Pulls cover art from Cover Art Archive, iTunes, Amazon, Google, fanart.tv |
| `embedart` | Embeds fetched art into file tags (skips files that already have art) |
| `lastgenre` | Writes up to 3 Last.fm genres per album |
| `zero` | Strips unwanted tags — only the fields listed in `plugin_zero.yaml` are kept |
| `convert` | Transcodes to Opus at 192 kbps; never re-encodes already-lossy files |
| `scrub` | Cleans stale tags after a write |
| `mbsync` | Re-syncs tags from MusicBrainz for already-imported items |
| `rewrite`, `inline`, `hook`, `info`, `fromfilename`, `missing` | Various utilities |
| `extrafiles` *(disabled)* | Moves artwork dirs, scans, `.cue`/`.log` files alongside the album |

## Directory structure

Music is organized under `/music/Sorted` using this scheme:

```
<A-Z bucket>/<Album Artist>/<Album> (<Year>) [<Format> - <Media>]/
    <track> - <title>

Various Artists/<Album> (<Year>) [<Format>]/
    <track> - <artist> - <title>

Soundtracks/<Album> (<Year>) [<Format>]/
    <track> - <title>
```

The `[Format]` tag in folder names is smart: for MP3s it resolves to the actual bitrate (e.g. `320`, `V0`, `V2`) rather than just "MP3". For other formats (FLAC, Opus, AAC, etc.) it uses the format name directly. Media source (CD, WEB, Vinyl, SACD, etc.) is appended when known.

## Custom fields

**`mediatype`** (item field) — normalizes the raw MusicBrainz media string into a short label:

| MusicBrainz value | Label |
|---|---|
| Digital Media / File / WEB | `WEB` |
| CD / Enhanced CD / DualDisc / … | `CD` |
| Vinyl / 12" Vinyl / 7" Vinyl / … | `Vinyl` |
| SACD / Hybrid SACD / SHM-SACD / … | `SACD` |
| Cassette / DCC | `Cassette` |
| DVD-Audio | `DVD-A` |
| and more… | |

**`format_name_probably`** (album field) — returns the audio format name, with MP3 resolved to its actual quality tier (`320`, `V0`, `V1`, `V2`, `V3`, or `LOW`) by averaging track bitrates and checking for CBR vs. VBR.

**`multidisc`** (album field) — `1` when an album spans more than one disc; used to prepend the disc number to track filenames.

**`bootleg`** (item field) — `1` when MusicBrainz marks the release status as Bootleg.

## Import behavior

- **Moves** files into the library (no copy kept behind)
- Incremental mode: already-imported directories are skipped on re-runs
- Prompts on duplicates, ambiguous matches, and unrecognized files
- `from_scratch: yes` — rewrites tags cleanly on each import rather than merging

## Matching

Strongly weights `album_id` and `track_id` (MusicBrainz IDs) over fuzzy string matches. Prefers US and UK/GB releases. Allows up to medium confidence for albums with missing or unmatched tracks.

## Tag hygiene

`zero` strips everything except a strict allowlist: title, artist, album, year, track, disc, genre, images/art, MusicBrainz IDs, label, catalog number, and album disambiguation.
