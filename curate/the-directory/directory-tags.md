---
description: On chain and searchable, like everything else here.
---

# Directory Tags

This is detailing the Arweave tags for the directory files. These are the tags put onto each published directory extract that make it findable on chain - the same idea as the [audio tags](../../create/files/audio-uploader/audio-tags.md) and the [playlist tags](../playlists/playlist-tags.md), one level up.

View an example of the Track Directory's tags [here](https://viewblock.io/arweave/tx/ZO1uoGPY04Xbl_v3NoLZRUxTIGMtzYWd4Da_hHQap0M).

## Default Tags

Every published directory file carries these tags:

* `App-Name:Contract-Wizard`
* `Uploaded-Type:Directory-Extract`
* `Extract-Kind:`(main, playlist, or generative)
* `Extract-Version:`(the container format version)
* `Extract-Build-Time:`(when the file was built, in epoch milliseconds)
* `Extract-Fingerprint:`(the store clocks the file was built from)

The most important is **Uploaded-Type:Directory-Extract**. Make sure you write that exactly - it is the tag that separates directory files from every other thing the Contract Wizard uploads. The `Extract-Kind` tag does the splitting from there: `main` is the Track Directory, `playlist` is the Playlist Directory, `generative` is the Generative Directory.

## Directory Tags Explained

**Uploaded-Type:Directory-Extract** The tag that identifies a directory file. The "Directory-Extract" value is capitalized because it is a value that will never change.

### **System Tags (Always the Same)**

* **App-Name** - Always "Contract-Wizard" to show what app published the file
* **Uploaded-Type** - Always "Directory-Extract" for the directories
* **Extract-Version** - The container format the file was built with. A reader that only knows older versions refuses a newer file with a "needs a newer app" message rather than guessing

### **Per-Publish Tags**

* **Extract-Kind** - Which directory this is: `main`, `playlist`, or `generative`. Lowercase, and it is how the three files are told apart
* **Extract-Build-Time** - When the file was built. Two files with the same kind and different build times are two different publishes
* **Extract-Fingerprint** - The store clocks the file was built from. It's how the publisher's tools tell "this file matches the working data right now" from "the working data has drifted since this publish"

### Finding The Current Files

A republish is a new transaction - old files stay on the weave forever, and the newest one carrying these tags is the current directory. That's the whole discovery story: same tags, newest transaction wins. No special indexer to trust, no database to point at.

### Ready To Build

These tags exist so anyone can find the directories - not just ar://listen. If you're building your own reader, the tags above are all you need to locate the current files. What you do once you have the bytes is covered in [Querying The Directory →](../../create/build-your-vision/querying-the-directory/README.md).
