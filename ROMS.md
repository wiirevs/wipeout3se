# Disc image for Wipeout 3: Special Edition for Wii

You need a disc image of **WipEout 3 - Special Edition (Europe) (En,Fr,De,Es,It)** (SCES-02845), made from a disc you own. Copy it into `sd:/wiirevs/wipeout3se/` (or `usb1:/wiirevs/wipeout3se/`), unzipped: the game doesn't read zip files.

WiiRevs doesn't include or link to any game files. The checksums are here so you can check the image you made.

## Cue and bin

One data track and thirteen audio tracks (the music), as Redump lists them. Copy all of them:

| File | Size | CRC32 | SHA-1 |
|---|---|---|---|
| `... (Track 01).bin` | 94,660,944 bytes | `a0e9e5c2` | `a7bb5cdafdf97ba1cd99cc832439f57ce0c39a8a` |
| `... (Track 02).bin` | 43,472,016 bytes | `3058588f` | `1ab3a1225cbb7ae70b4e165a8c448552f63a5456` |
| `... (Track 03).bin` | 32,911,536 bytes | `08afc337` | `5a02fae4aa81abe346c3d8c6d6afa86af0df2ca0` |
| `... (Track 04).bin` | 45,706,416 bytes | `6b9b4720` | `7c9927feb991aaf714181a2c3a045318c82d63dc` |
| `... (Track 05).bin` | 44,490,432 bytes | `ce50f38b` | `fa49d2284bf05d96ab1aae1200ce94f42b510e78` |
| `... (Track 06).bin` | 44,518,656 bytes | `cb688ad4` | `05357cf0b316e207e99e231ad289f17dd2cad6a0` |
| `... (Track 07).bin` | 39,297,216 bytes | `ae2df12f` | `ddcdfff3142d804a90205b8bf9bfad60f8f2ecdb` |
| `... (Track 08).bin` | 38,991,456 bytes | `5eeffc5c` | `e7dd9d91a04ce214342439e157df6f4e3b774dfe` |
| `... (Track 09).bin` | 45,410,064 bytes | `303281da` | `a21043158f9fb199220db805e43216f7b2533d0a` |
| `... (Track 10).bin` | 44,953,776 bytes | `2fa1bdf9` | `22d6c12b7d5f08103e9f4e8e04961f5a833c66ff` |
| `... (Track 11).bin` | 45,106,656 bytes | `82a23edd` | `f67edec39211285513bf35d32227650e3f15e5ad` |
| `... (Track 12).bin` | 39,179,616 bytes | `0d23c295` | `a956cc2b399a24429d017e8c8095117aa06387ad` |
| `... (Track 13).bin` | 42,914,592 bytes | `573b1523` | `e9101cb49dc0182ecaf9e277123ce640c41283c2` |
| `... (Track 14).bin` | 43,961,232 bytes | `0df630aa` | `1245bb5263d95b06dee6094b041365aca3b2522f` |

`...` is `WipEout 3 - Special Edition (Europe) (En,Fr,De,Es,It)`. The `.cue` of the same name lists the fourteen tracks.

## Or a CHD

`chdman createcd -i "WipEout 3 - Special Edition (Europe) (En,Fr,De,Es,It).cue" -o wipeout3se.chd` makes a CHD of about 440 MB. Its data SHA-1, which `chdman info` shows, is `ceb6fc84a8cb557f49b170ce6640ba15a65d7868`.

## Names

The game looks for `wipeout3.chd` and `wipeout3.cue`, then any other `.chd` in the folder, then any other `.cue`. Keep one disc image in the folder. Use the original, unmodified image: the 60 fps patch is applied as the disc is read, and a patched image is refused unless it's exactly the one the patch makes.
