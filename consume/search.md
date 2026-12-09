---
description: One bar, one chip, everything in the directories.
---

# Search

The search bar at the top of the site is dominated by one mode: **Directory +**. Pick it from the chip at the right edge of the bar, type anything - a track title, an artist, a playlist name, a genre, a wallet address, an ENS name, an Arweave transaction id - and the directories answer in one merged, relevance-ordered feed.

The chip remembers your choice, and it starts on Ethereum for new visitors - the other scopes are still there for chain-level hunting, listed below. But Directory + is where search lives now.

## Directory + Searching

Type a few words and three searches fire at once - track titles and artist names, playlist names, and everything *inside* every playlist - all merged into one ranked feed. The match is typo-tolerant: "Damselfly" finds "Damsel Fly", and a longer clean run of your words beats scattered fragments. A query that lands as one exact phrase gets a premium, so titles win when they should.

Above the results, five pills - **All, Tracks, Playlists, Artists, Genres** - filter the feed, each with a live count. **Load more results** digs deeper into the same search, and revealed tracks join the play queue: click any track and the queue is the feed itself, in order.

Every row says why it matched. Playlists matched through their contents carry lines like `Matches playlist artist + 2 track matches` - and a playlist whose only match is a single strong track steps aside for that track entirely. Rows click through to the [directory pages](../curate/the-directory/README.md) as permalinks, so browser back walks naturally.

### It Also Recognizes The Chain Stuff

Paste or type a **wallet or contract address** (a `0x...` address) and Directory + probes it across the EVM chains - Ethereum mainnet tells you whether it's a contract or a wallet, and a row of chain chips (ETH, OP, BASE, POLY, ARB, ZORA) counts its tokens on each chain you toggle on. The chips remember which chains you picked, counts arrive as they finish, and every probe fails quietly: a flaky chain never blanks your directory results.

Type an **ENS name** and it resolves on mainnet - "Cosmo Doris" finds cosmodoris.eth the same way the Ethereum scope does. An address with a verified reverse-ENS name shows the name instead of the hex, with the short address tucked into the subtitle. Contracts even pull their own art from their contract metadata.

Type an **Arweave transaction id** and it becomes a card that says what it is: an Arweave playlist, a track, a raw audio file, an NFT - resolved by the same code the player runs on click. If that transaction turns out to be a playlist already in the Playlist Directory, the card upgrades itself into the full directory row.

### Why It's Instant

The search runs against the published directory files - typo-tolerant trigram indexes your browser queries a few kilobytes at a time. No server, no waiting. The whole mechanism is documented in [Querying The Directory →](../create/build-your-vision/querying-the-directory/README.md).

## The Other Scopes

The chip has a scope for looking things up directly on the chains:

* **Arweave** - a transaction id opens it in the player; any other term becomes a tag query in the [Arweave Feed](discover/the-browse-page/arweave-feed.md), filters panel already filled in.
* **Ethereum** (and Optimism, Base, Polygon, Arbitrum, Zora) - a wallet or contract address, or any word as an ENS name, opened in the player for that chain. The chip's menu also carries a token-id **Range** filter for walking a contract start-to-end.
* **Eth. Testnet** - raw contract addresses on Sepolia, for testing. No ENS here.
* **Solana** - wallet searches, once you've set a Solana RPC URL in Settings → Network.
* **Tezos** - wallets (`tz...`) and contracts (`KT1...`).

Each scope's placeholder text in the bar tells you the format it wants.

## Pasted Links

Paste a YouTube video link and it plays immediately - the chip doesn't matter. A YouTube *playlist* link points you at Import YouTube Playlist instead, since those import rather than play.
