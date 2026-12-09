# Track Entries

A track entry is one track's record inside the Track Directory. It is the same track object a playlist carries - chain, token, audio, artwork, the stringified metadata - with the directory's own fields on top.

### The Object And The Metadata

This is the distinction that matters when reading the directory, and it's the same one documented for playlists in [Track Objects](../../playlists/playlist-objects/track-objects.md):

* **The track metadata** is what gets grabbed from the NFT - the name, the artist, the image, the audio fields, the attributes. It lives inside the stringified `metadata` field and the directory does not change it. That's the [Track Metadata](../../playlists/playlist-objects/track-metadata.md) page's subject.
* **The track object** is the container around that metadata - the resolved audio and artwork URLs, the token fields, the playback fields.
* **The track entry** is the track object *plus* the directory's fields: who the artist is in the directory's own id space, whether the URLs were verified, when the track entered the directory, what the analysis tagged it with.

The metadata interior keeps its meaning. `metadata` still represents the track's `token_uri` - the stable description of what the track *is*. The directory fields around it record what the curation layer *knows*.

### Track Entry Structure

```json
{
  "title": "Midnight Transit",
  "id": "ethereum/0xF956b9B324ec32BFeC53cF4eEf33578371692658/23",
  "artist_id": "sound-ethereum-xF956b9B324ec32BFeC53cF4eEf33578371692658f9",
  "artist_name": "Night Platform",
  "chain_name": "ethereum",
  "platform": "sound",
  "token_address": "0xF956b9B324ec32BFeC53cF4eEf33578371692658",
  "token_id": "23",
  "nft": true,
  "audio_url": "https://arweave.net/abc123...",
  "artwork_url": "https://arweave.net/def456...",
  "audio_url_mime_type": "audio/mpeg",
  "artwork_url_mime_type": "image/jpeg",
  "crawl_status": "ok",
  "first_seen_at": "2026-08-14T02:11:09.221Z",
  "metadata": "{...stringified metadata object...}"
}
```

### Field Categories

#### The Playlist Track Object, Field For Field

Everything documented under [Track Objects →](../../playlists/playlist-objects/track-objects.md) is present on a directory entry: `title`, `id`, the token fields, the resolved media fields, the `metadata` interior. The lossless rule says the directory reproduces them exactly - a record that made it into a playlist before it made it into the directory reads identically in both places. That's deliberate: a track entry is immediately usable as a playlist track.

#### Identity Fields (directory only)

* `artist_id` - The directory's shared artist id. This is the field that makes the directory work across platforms: the same artist on Sound, Nina, and Arweave resolves to one `artist_id`, so their tracks collapse into one artist page. Format is `${namespace}-${source}-${random}` - `nina-solana-...`, `contract-wizard-...`
* `artist_name` - The artist's display name as resolved during research

#### Verification Fields (directory only)

* `crawl_status` - `ok`, `partial`, `failed`, or `confirmed_failed` - whether the track's original source data came back complete
* `audio_url_mime_type` / `artwork_url_mime_type` - Real MIME types, detected by magic bytes - not trusted from whatever the source claimed
* `audioUrlFailed` / `artworkUrlFailed` - Set when verification found the URL dead

**Read order for media: entry fields first, metadata interior second** - same rule as playlists. The entry's `audio_url` and `artwork_url` are the verified, resolved choices; the metadata interior stays the source of truth for what the track *is*.

#### History Fields (directory only)

* `first_seen_at` - When the track entered the directory. Set once and preserved across every merge - it never moves
* `last_merge_at` - The last time new information was merged into this record

#### Analysis Fields (directory only)

* `analysis_status` - `analyzed`, `failed`, `confirmed_failed`, or `skipped` - the ML audio analysis state
* `analysis_merged` - `{ genre, tags }` - what the analysis contributed, kept as a shadow record so re-analysis can strip its own tags without touching curation tags
* `duration_probe_status` - The duration probe's own two-strike ledger, separate from `analysis_status`

### Web2 Entries

Web2 tracks (YouTube) ride inside the Playlist Directory but never become Track Directory entries. A web2 entry carries platform identity only: `chain_name: "youtube"`, `platform: "youtube"`, and the video id in `tx_id`. No `artist_id` - that field means *the directory's researched artist*, and a YouTube channel hasn't been through that research. The capability fence enforces this at every ingestion point, so no converter can accidentally promote a YouTube video into a researched track.

**Next:** [Playlist Entries →](playlist-entries.md) - The Playlist Directory's side of the same deal.
