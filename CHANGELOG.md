# Changelog

## v1.6

- Fixed: a mistyped command (like `/shards status` or `/shards keep five`) destroyed a shard. Now only a plain
  `/shards` destroys one; anything else it doesn't know just lists the commands.
- Safer soul bag check: a bag the game doesn't report as a normal bag is now treated as a soul bag, so its shards are
  kept.
- Fixed: looting something while a shard was still being destroyed could make XNShards destroy one shard too many.
- A `/shards` macro on a key no longer says it "couldn't destroy any" right after the key press destroyed one.

## v1.5

- Shards in a soul bag are never destroyed now. The number you keep (2 by default) is for your other bags, on top of
  a full soul bag. Since 1.4 counted the fifth bag slot, a soul bag there could be emptied down to 2.
- `/shards soulbag` makes the keep number count the soul bag too (soul bag first), as before.

## v1.4

- Fixed: shards in a bag in the fifth bag slot (bag 5) weren't counted or destroyed.

## v1.3

- Fixed: with several extra shards, the first key press destroyed one and then showed an "AddOn 'XNShards' tried to
  call the protected function" error and turned the automatic mode off. Destroying straight from the bag is allowed
  once per key press, so XNShards now destroys one extra shard per key press (and per `/shards`), and says so once
  when they are all gone.

## v1.2

- Fixed: with an action bar addon that takes over the bag and action bars, bags and bars
  could stop responding to clicks after XNShards destroyed a shard. Shards are now destroyed straight from their bag
  slot, without picking them up on the cursor.
- The key press watcher only listens while you have extra shards.

## v1.1

- Destroys the extra shards on your **next key press** out of combat (moving counts): WoW: Forever only lets addons
  destroy items right after a key press, so destroying on its own when the bags change never worked.
- `/shards` destroys **all** extra shards at once instead of one per press.
- `/shards reset` tries the automatic mode again.

## v1.0

- First version: keeps 2 Soul Shards (or the number set with `/shards keep`), soul bag first, and destroys the rest
  with `/shards`. Only an item that is surely a Soul Shard is ever destroyed, never in combat.
