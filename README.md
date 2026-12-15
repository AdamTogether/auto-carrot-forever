# AutoCarrot Forever

Automatically equips Carrot on a Stick and other mount, swim and zone-speed gear when it helps, then puts your normal gear back.

A fork of **[AutoCarrot](https://www.curseforge.com/members/kebabstorm/projects) 3.01 by kebabstorm**, rebuilt for **WoW: Forever** (1.60.1, interface 16001).

## Features

- **Automatic swaps.** Speed gear goes on when you mount, swim, dive, or enter a zone where it works. Your normal gear goes back on afterwards, into the same slots.
- **Combat-aware.**
  - Armor can't be changed in combat, so swaps wait. Your normal gear returns as soon as the fight ends, even if you were knocked off your mount.
  - Weapons are swapped back the moment combat starts.
- **Speed bonuses stack in Forever.** By default the two best speed trinkets are worn together. You can limit this to one.
- **Argent Dawn trinkets stay on in the Plaguelands.** In Eastern and Western Plaguelands, Stratholme and Scholomance, an equipped Argent Dawn Commission, Seal of the Dawn or Rune of the Dawn is never swapped out for a speed trinket. If one was swapped out before you arrived, it goes back on. This is on by default and can be turned off in options.
- **Gentle on trinket cooldowns.** It swaps out the trinket that costs you least: passive trinkets first, or on-use trinkets already on a long cooldown. You can pick a preferred trinket slot, lock trinket and ring slots (for example to keep a PvP trinket on), or never swap out on-use trinkets at all.
- **No flapping.** Optional restore delays (mounted, swimming, underwater) wait a moment before putting your normal gear back, so remounting after gathering or bobbing at the water surface doesn't swap anything. Swimming and underwater default to 1 second.
- **Turn off inside.** Optionally turn AutoCarrot off in dungeons, raids, battlegrounds, arenas or scenarios. It turns back on when you leave.
- **Zone-aware.** Items such as The Desert Rose only work in certain zones. Zone groups (for example *Desert areas*) can be edited in game as players discover which zones count.
- **Your own items.**
  - Add any armor, ring, trinket, cloak or weapon, any item carrying a given enchant, or a whole set.
  - Choose when it's worn: mounted, **on foot** (for gear that doesn't work on a mount), swimming, underwater, resting, or **Always**, meaning whenever AutoCarrot is turned on. Optionally add **except when** conditions, such as *Always, except Swimming*. Also choose which slot it goes in and which zones it works in.
  - Each item also has a **priority** (higher wins when two items want the same slot), an **outside instances only** box, and an **allow binding** box for Bind on Equip items. Without it, AutoCarrot never equips an item that would become soulbound.
  - Custom items are shared by all your characters by default. Tick **Character specific** in the item editor to give one character its own list (it starts as a copy of the shared one).
- **Speed-item suggestions.** Items in your bags whose tooltip mentions mount, swim or movement speed are suggested, with **[Add]** links in chat.
- **Live speed readout.** Hover the minimap or toggle button to see your current, mounted or run, and swim speed. It updates every 0.5 seconds, and only while hovered.

## Built-in items

| Item | Effect | When it's worn |
|---|---|---|
| Carrot on a Stick | +3% mount speed | Mounted |
| The Desert Rose | +7% mount speed | Mounted, in *Desert areas* |
| Wintersaber Hide Lined Gloves | +6% while mounted | Mounted, in Winterspring |
| Riding Skill glove enchant (#930), Mithril Spurs boot enchant (#464) | Mount speed | Mounted. Matched by **enchant**, so Forever's plain "Riding Gloves" item (no speed) is never used |
| Azure Silk Belt | +15% swim speed | While swimming. Bind on Equip: wear it once so AutoCarrot can swap it |
| Cloak of Hermitic Bliss | +33% swim speed (and −25% movement speed on land) | While swimming only, so the land penalty never applies |
| Spry Boots | Minor run and swim speed | **On foot** (run speed doesn't apply to mounts) |
| Hyjal Postal Clasp | +5% run and swim speed | **On foot**. While you ride, the Carrot or Desert Rose take over; on foot it uses a trinket slot even in combat. Untick it in options or lock a trinket slot if you'd rather not |
| Agamaggan's Clutch | +3% movement speed | Whenever AutoCarrot is on, in The Barrens, Thousand Needles, Razorfen Kraul and Razorfen Downs |
| Blessing of Kalimdor set (any 2 pieces) | +5% movement speed | Whenever AutoCarrot is on, in The Barrens and Stonetalon Mountains |
| Rider of the Plaguelands set (any 2 pieces) | +5% while mounted | Mounted, in Eastern and Western Plaguelands. The ring and cloak are preferred over the sword |
| Staff of Westfall, Forsaken Greataxe, Gnarled Necromancer's Staff | +2% movement speed | Whenever AutoCarrot is on, in their zones. **Off by default**: putting your real weapon back at the start of a fight costs a global cooldown |

**Desert areas** defaults to the zones players have confirmed: Tanaris, Silithus, Desolace, Thousand Needles, The Barrens, Durotar, Orgrimmar, Badlands, Blasted Lands and the Zul'Farrak dungeon, plus Westfall. Blizzard doesn't publish the list, so add or remove zones in the options as you test them.

3.01's Riding Crop, Skybreaker Whip and swim helm don't exist in Forever, and Forever has no flying mounts.

## Install

- **CurseForge:** install with the CurseForge app.
- **Manually:** copy the `AutoCarrotForever` folder into `World of Warcraft\_forever_\Interface\AddOns\`. If your Forever install folder has a different name, use that one. The folder must be named `AutoCarrotForever`, matching the `.toc` file, or the game won't load it.

## Use

- **Options:** Esc → Options → AddOns → **AutoCarrot Forever**. All settings, including the zone groups, are on one page.
- **`/ac`** (or `/acf`, `/autocarrot`) opens the custom item editor. `/ac help` lists every command. Useful ones:
  - `/ac on`, `/ac off`, `/ac toggle`
  - `/ac add <link> [triggers] [slot]`: add an item. Triggers are `mounted`, `onfoot`, `swimming`, `submerged`, `resting` and `always`, separated by commas; prefix with `!` for *except when*, e.g. `/ac add <link> always,!swimming`
  - `/ac addenchant <link> [triggers]`: match any item carrying that item's enchant
  - `/ac addset 2 <link> <link> …`: add a set rule
  - `/ac remove <link|id|rule#>`, `/ac list`: manage your rules
  - `/ac check <link>`: explains why an item is or isn't swapped (enchant ID, binding, matching rules)
  - `/ac scan`: look for speed items in your bags again
  - `/ac restore`: clears failed-swap and manual-change flags and re-syncs your gear, if something got stuck
  - `/ac lock <slot>`, `/ac unlock <slot>`: never swap a slot
  - `/ac speed`: your current speed, for testing zone items
  - `/ac zone`: your zone and the zone groups
  - `/ac debug 1`: explains every swap decision in chat
- **Minimap button:**
  - left-click turns the addon on or off
  - right-click opens the item editor
  - Shift-click opens the options
  - drag to move it around the minimap
- **Key binding:** set a key to turn AutoCarrot on or off on the options page, or under Esc → Options → Keybindings → AddOns.
- **Toggle button** (shown by default): the carrot button turns AutoCarrot on (green) or off (red). Turning it off puts your normal gear back, including items set to Always. Right-click opens the editor, Shift-click opens the options. Hovering it (or the minimap button) shows your speed and your toggle key. Hold **Alt** and drag to move it; its position is remembered without Edit Mode. Hide it in the options or with `/ac button 0`.

## Development

- Addon source: [AutoCarrotForever/](AutoCarrotForever/)
- Design document: [docs/DESIGN.md](docs/DESIGN.md)
- Original addon, for reference: [AutoCarrot-3.01/](AutoCarrot-3.01/)
- Planner unit tests (plain Lua 5.1+, run from the repo root): `lua tests/test_planner.lua`
- **Release zips:** the zip must contain the `AutoCarrotForever/` folder at its top level. Bump `## Version` in the `.toc` first. `AutoCarrotForever-<version>.zip` in the repo root is the current release; `dist/` is ignored by git.

## Credits

- **Original addon:** [AutoCarrot](https://www.curseforge.com/members/kebabstorm/projects) by **kebabstorm**. AutoCarrot Forever builds on their original design and code. Please support the original author.
- **This fork:** AdamTogether, made with the help of AI (Anthropic's Claude). I designed, tested and directed the work; AI assisted with research and writing code.
- Not affiliated with Blizzard Entertainment.

## License

[MIT](LICENSE), the same license as the original AutoCarrot. The original copyright notice is kept alongside the fork's.
