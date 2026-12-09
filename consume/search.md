# Search

## Token and File Search

The search bar will currently search in the chain you choose, using the button next to the search bar.  All tokens on Ethereum and all files on Arweave.

![](<../.gitbook/assets/Screenshot 2025-07-12 at 1.16.56 AM.png>)

## Ethereum Searching

When set to Ethereum, you can search any wallet or contract address on the Ethereum blockchain. This allows you to explore NFTs containing music metadata associated with those addresses. Simply input the wallet or contract address in the search bar, and it will display relevant results.

### Ethereum Name Service

ENS is supported.  You can search an ENS without the ".eth" and it should still work. You can even add spaces and it will get rid of them. &#x20;

For example if I search "Cosmo Doris" it will search "cosmodoris.eth" or if I search "City Stranger" it will search "citystranger.eth".  Which lets you search artist and label names more naturally if the ENS is registered.

Hopefully your favorite artists registered their wallets to their ENS and their record label contracts to their label names! If not, tell them to!

Currently if you type in any word that isn't an address (42 characters long starting with 0x) it will assume you are searching an ens.

### Ethereum Testnet Searching

When set to Ethereum Testnet, you can similarly search any wallet or contract address on the Ethereum Testnet blockchain. This is useful for testing and development purposes without the risks or costs associated with the Mainnet.

![](<../.gitbook/assets/Screenshot 2025-07-12 at 1.17.56 AM.png>)

## Arweave Searching

For Arweave, you can switch the chain setting to Arweave and search using transaction IDs (tx\_ids). This enables you to find specific uploads, including **audio** files, **metadata** files, or **playlists**. If you are interested in searching Arweave tags, the Arweave Feed page is available.&#x20;

On the Arweave Feed page you can search for audio files and playlists using specific tags, providing a more targeted search option than just using tx\_ids.

## Directory Searching

The **Directory+** scope searches inside [The Directory](../curate/the-directory/README.md) itself - the researched index of tracks, artists, playlists, and genres - all in one query, merged into a single relevance order.

Type anything: a track title, an artist, a playlist name. Fuzzy matching is built in, so "Damselfly" finds "Damsel Fly", and searching a track title will also surface the playlists that contain it - a playlist doesn't have to be named after a song for the song to find it. What each result matched, and how strongly, is shown right on the result.

Directory+ also recognizes the things the other scopes look for, across all of your selected chains:

* **Wallet and contract addresses** (0x... addresses) get looked up on-chain - contracts report their token supply, wallets report what they hold.
* **ENS names** resolve like they do on the Ethereum scope.
* **Arweave tx\_ids** get recognized and pulled up directly.

The reason this all loads instantly: the directories are published as files your browser queries a few kilobytes at a time. The whole story is in [Querying The Directory →](../create/build-your-vision/querying-the-directory/README.md).
