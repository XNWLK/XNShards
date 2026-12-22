# XNShards

**Soul Shard cleanup** for World of Warcraft: Forever. XNShards keeps the number of Soul Shards you want (2 by
default) and destroys the rest, so Drain Soul never fills your bags again. Shards in a soul bag are never
touched.

**Download it on [CurseForge](https://www.curseforge.com/wow/addons/xnshards)** (or from the
[Releases page](https://github.com/XNWLK/XNShards/releases) here).

> Built for the WoW: Forever client (interface 16001). What changed in each version: [changelog](CHANGELOG.md).

## Install

1. Install it from [CurseForge](https://www.curseforge.com/wow/addons/xnshards) (with the CurseForge app, or download
   the file there), or download `XNShards-x.y.zip` from the newest entry on the
   [Releases page](https://github.com/XNWLK/XNShards/releases).
2. Unzip it into `World of Warcraft\_forever_\Interface\AddOns`, so that there is a folder `AddOns\XNShards`.
   (The CurseForge app does this step for you.)
3. Restart the game and tick **XNShards** in the AddOns list.

## How it works

WoW: Forever only lets addons destroy items right after you press a key, so XNShards does it then:

- **Automatic:** when you have more shards than you want, **each key you press** out of combat destroys one extra
  shard (the game allows one per key press), so a few steps with WASD clear them all. The key still does its normal
  job.
- **On demand:** `/shards` (typed, or in a macro on a key) destroys one extra shard each time.

## Safe by design

- **Only Soul Shards:** XNShards checks that the bag slot really holds a Soul Shard before destroying it.
- **Never your cursor:** shards are destroyed straight from the bag, so XNShards never picks anything up.
- **Never in combat.**
- **Your soul bag is safe:** shards in a soul bag are never destroyed. The number you keep is for your other bags,
  on top of a full soul bag (`/shards soulbag` makes it count the soul bag too).

## Commands

| | |
|---|---|
| `/shards` | destroy an extra shard now |
| `/shards keep 3` | keep a different number outside your soul bag (0 or more) |
| `/shards soulbag` | let the keep number count your soul bag too (off: the soul bag is never touched) |
| `/shards auto` | turn destroying on your next key press on or off |
| `/shards reset` | try the automatic mode again if you turned it off |
| `/shards help` | list the commands |

Only a plain `/shards` destroys a shard: anything after it that XNShards doesn't know just lists the commands.

Settings are saved per account (`XNShardsDB`).

## Files

- `XNShards/`: the addon (what goes in the zip)
- `art/make-icon.js`: draws the icon (`art/icon-400.png`, `art/icon-512.png`)

## License

Copyright (c) 2026 XNWLK. This project is free software under the GNU General Public License, version 3 (GPL-3.0): you may
use, change and share it, and a version you share must come under the same license, with its source code. The full text
is in [LICENSE](LICENSE). It comes without any warranty.

Made by Xn for WoW: Forever.
