# Dungeon Crawly - playable demo

An unknown force is raising the dead for its own army. Somebody has to crawl down there.

This is an early demo of **Dungeon Crawly**, a 16-bit style dungeon crawler for Windows.
Make your hero, then step through the portals in your Player Lair.

## What's in the demo

- **Start menu** and **character creator**: hair styles, facial hair, skin tones, and RGB sliders for skin, jacket, pants, boots and hair.
- **The Player Lair**, a hub with 7 portals:
  - Mini Dungeon Randomizer
  - Main Dungeons 1-4: Giant Skeleton, Giant Mech, Giant Mecha Baby, Giant Evil Necro
  - Boss Rush
  - Crawly Endurance (endless waves)
- **Enemies**: 9 types (Skeletons, Zombies, Undead Commandos, Rangers, Wizzys, Mechs, Skeleton Dragons and more), with mini bosses and giant bosses.
- **Sword and gun combat**, dodge rolls and timed reloads that cost Mana.
- **Item drops**: weapons and armor. Chest armor changes your whole outfit (mech plate, pilot suit, wizard robes), and wizard hats show on your head.
- **Inventory** (Tab or I): a 24-slot bag, your equipped gear and stats, and tooltips that compare an item with what you are wearing. Equip, take off, drop or destroy gear.
- **Storage chest** in the Lair: 60 slots to keep gear safe, with a Sort button.
- **Workbench** in the Lair: salvage gear you do not want into scrap, or combine two matching items at the same + into one at +1 (up to +5).
- **Random room floors**: pick doors to find 4 rooms on the way to each floor's boss. Side rooms can be dead ends or monster rooms with loot chests.
- **Cover walls, mazes and lava pools** in the rooms. Walls block shots both ways; roll over lava or lose 15 HP. Enemies can fall in too.
- **Minor Healing Potions** (key 3) that recharge like the Mana Potion.
- **Auto save**: your hero, gear, bag, chest and progress save automatically. Continue on the start menu picks up where you left off.

## Install

**Option A - installer (recommended).** Download `DungeonCrawly-Setup.exe` from the Releases page and run it.
It installs for your Windows user (no admin needed) and adds a Start menu entry, an optional desktop shortcut and an uninstaller.

**Option B - zip.** Download `DungeonCrawly-Demo-Win64.zip`, unzip it anywhere, and run `DungeonCrawly.exe`.

**"Windows protected your PC"?** The demo isn't code-signed yet, so Windows SmartScreen may warn you the first time.
Click **More info**, then **Run anyway**.

Needs Windows 10 or 11 (64-bit) and a DirectX 12 graphics card.
If the game says something is missing, install the Microsoft Visual C++ Redistributable (x64).

## Controls

| Key | Action |
|---|---|
| W A S D | Move |
| Mouse | Aim |
| Left mouse | Sword (hold to keep swinging) |
| Right mouse | Gun |
| Space | Dodge roll |
| R | Reload. Press R again in the gold zone for a perfect reload |
| 1 / 2 / 3 | Focus Draught / Mana Potion / Minor Healing Potion |
| Tab or I | Inventory |
| F / G | Loot: F puts it in your bag, G equips it now |
| H | Hood on / off |
| T | Aim assist on / off |
| E | Enter a portal or door, take the exit, open a chest, use the workbench |
| Esc | In a dungeon: back to the Lair. In the Lair: menu |

Your hero saves automatically (to %LOCALAPPDATA%\DungeonCrawly\Saved), including your gear, bag and chest. Dying keeps your gear.

**Updates:** when the game starts it checks this GitHub page for a newer version. If there is one, the start menu offers **Update now**, which downloads and installs it for you (your saved hero is kept).

## Notes

- This is a Development build of an early demo, so expect rough edges.
- Feedback is welcome!
