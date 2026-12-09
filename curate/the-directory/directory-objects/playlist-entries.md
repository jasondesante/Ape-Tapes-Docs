# Playlist Entries

A playlist entry is one playlist's record inside the Playlist Directory. It is the full [Serverless Playlist](../../playlists/playlist-objects/playlist-structure.md) - name, genre, tags, artwork, `playlist_artist`, and the complete `tracks` array - carried intact, with the upload lifecycle's state on top.

### Carried In Full

A directory playlist embeds its entries, not pointers to them. Every track inside is a complete track object with its resolved audio and artwork, exactly as the uploading curator built it. That's what makes a directory playlist a portable artifact the same way an uploaded one is: a player that fetches one playlist entry holds everything it needs to play the whole thing.

Web2 tracks ride along inside directory playlists the same as uploaded ones - YouTube entries carrying platform identity only (see [Track Entries →](track-entries.md#web2-entries)). Their presence in the directory doesn't promote them into researched tracks.

### Upload Lifecycle Fields (v0.4)

Directory playlists carry the state of their own publishing history - the fields that let the tools tell "this record matches what's on Arweave" from "this record was edited after its upload":

* `uploadedAt` - When the current transaction was uploaded. This timestamp is what the directory's recency order keys on, ahead of the playlist's `createdAt`
* `edited_since_upload` - Set when the record is edited after its upload; cleared when a verify pass or a re-upload confirms it matches the published copy again
* `upload_check` - The latest verification result: when it ran, whether the published body matched, and the differences when it didn't

These fields exist so the uploader and verifier can do their jobs without re-fetching every playlist on every run. A playlist in the directory is not frozen - curators keep editing it, and these fields are the honest record of where the edited copy stands against the published one.

### Order

The Playlist Directory's browse order is recency: `uploadedAt` first, falling back to `createdAt`, newest first. An alphabetical order rides alongside as a separate index. Both are documented from the reader's side in [Querying The Directory →](../../../create/build-your-vision/querying-the-directory/README.md).

***

The Playlist Directory and the Track Directory are one system: the playlists reference the researched tracks, the track entries point back at the playlists containing them, and both sets of records publish together. That cross-reference is what powers things like an artist page showing the playlists their tracks appear in.
