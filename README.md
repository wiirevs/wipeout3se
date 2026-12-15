# Wipeout 3: Special Edition for Wii

Wipeout 3: Special Edition (Psygnosis, 2000, PlayStation), ported to the Nintendo Wii by [WiiRevs](https://wiirevs.com).

This is a native port, not an emulator: the game's own program runs as native Wii code, at 60 frames a second.

## Download

Get `wipeout3se.zip` from [Releases](../../releases/latest).

## Bring your own disc

WiiRevs doesn't include or link to any game files. You need a disc image of Wipeout 3: Special Edition (Europe), made from a disc you own. [ROMS.md](ROMS.md) lists it with its checksums.

## Install

1. You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) and a FAT32 SD card. [Wii Hacks Guide](https://wii.hacks.guide) explains how.
2. Unzip `wipeout3se.zip` to the root of the SD card. That gives you `apps/wipeout3se/`.
3. Copy your disc image into `sd:/wiirevs/wipeout3se/`: the `.cue` with all its `.bin` files (the music is on the audio tracks), or a CHD of it.
4. Start Wipeout 3: Special Edition from the Homebrew Channel.

No room on the card? The game's folder can go on a USB drive instead, as `usb1:/wiirevs/wipeout3se/` (the app stays on the SD card). When both have it, the SD card's is used.

If the disc image is missing or isn't this game, the game says so when it starts.

## Controls

Hold the Wii Remote sideways and tilt it to steer: 1 accelerates, 2 fires, A is the airbrake on the side you're steering; on the D-pad, left and right are the airbrakes, up is hyperthrust and down is rear view; - changes the view and + is Start. With a Nunchuk: the stick steers, A accelerates, B fires, Z and C are the airbrakes, 1 changes the view and 2 drops your weapon. A Classic Controller is laid out like the PlayStation pad: the left stick steers, b accelerates, a fires, x changes the view, y drops your weapon, L and R are the airbrakes, ZL and ZR are rear view and hyperthrust. A GameCube controller: the stick steers, A accelerates, X fires, B changes the view, Y drops your weapon, L and R are the airbrakes, the C-stick is rear view and hyperthrust. Two players race split screen: player 2 is Wii Remote 2 or the GameCube controller in port 2.

HOME (Z+Start on the GameCube controller) opens the menu: tilt steering, rumble, widescreen, dynamic lighting, sound. Quit returns to the Homebrew Channel.

Memory card saves are kept in the game's folder.

## 60 fps

The game runs at 60 frames a second with a patch applied as the disc is read, so use your original, unmodified disc image. The 60 fps patch is [hueponik's wip3out patches](https://codeberg.org/hueponik/wip3out-patches).

## Don't redistribute or repackage

Only download WiiRevs releases from this repo's [Releases](../../releases/latest) page or via the [WiiRevs Pit Lane](https://github.com/wiirevs/pitlane) app. The files can't be redistributed or repackaged, so don't share copies, put them in other packs, collections or channel/forwarder injects, or modify the release. We can only help with official releases installed as described above, and a copy from elsewhere may be an old release whose bugs are fixed in the latest release.

## Feedback

Found a problem or have a question? Use [Issues](../../issues) or [Discussions](../../discussions).

## More

All the games: [wiirevs.com](https://wiirevs.com)

Wipeout is a trademark of Sony Interactive Entertainment. PlayStation is a trademark of Sony Interactive Entertainment. Nintendo and Wii are trademarks of Nintendo. WiiRevs isn't affiliated with or endorsed by any of them.
