# Dungeon Crawly - playable demo

An unknown force is raising the dead for its own army. Somebody has to crawl down there.

This is an early demo of **Dungeon Crawly**, a 16-bit style dungeon crawler for Windows.
Make your hero, then step through the portals in your Player Lair.

## What's in the demo

- **Start menu** and **character creator**: hair styles, facial hair, skin tones, and RGB sliders for skin, jacket, pants, boots and hair.
- **The Player Lair**, a hub with 8 portals and stairs down to your Den:
  - Mini Dungeon Randomizer
  - Main Dungeons 1-4: Giant Skeleton, Giant Mech, Giant Mecha Baby, Giant Evil Necro
  - Boss Rush
  - Crawly Endurance (endless waves)
  - Touch Grass (the open wilds)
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
- **Touch Grass wilds**: an open map with forest, meadows, a lake and hills. Chop trees and mine rocks with your weapon, pick crops, hunt deer, rabbits and boars, and fish at the lake (a timing minigame). Timed treasure chests, random mini dungeon portals, and demon rifts that send Imps, Hellhounds and Demon Brutes after you until you destroy them.
- **Cooking and food buffs**: cook at a campfire, then eat (hotbar key 4) for a 4-minute buff: move speed, max health, mana regen or damage.
- **The Den**: craft furniture at the workbench (bed, table, chairs, bookshelf, rug, brazier, plants, trophy stand, storage chests, cooking fire) and place it where you like.
- **Music, sound effects and particles**, a pause menu with volume settings, and doors on every side of the dungeon rooms.
- **Levels 1-100** and **four stats**: STR (melee damage, knockback), DEX (gun and crossbow damage, crits, attack speed, faster dodge), STA (health and regen) and INT (spell damage, mana and regen). Press **C** to spend points.
- **Gear that scales with you**: drops roll STR / DEX / STA / INT and level requirements, and get stronger as you level.
- **13 abilities** learned from gear: Meteor Storm, Elemental Rain, Nova, Chain Lightning, Frost Nova, Titan Cleave, Whirlwind, Ground Stomp, Shoulder Charge, Arrow Rain, Volley, Piercing Shot and Explosive Round. Each levels up to 5 and comes in fire, ice, lightning or physical versions.
- **Element combos**: fire on frozen foes makes steam, fire near lava erupts, ice turns lava into a rock bridge, lightning electrifies puddles, frozen foes shatter.
- **Spell Book (K)** with no limit, and a **hotbar on keys 1-0** for abilities, potions and food.
- **A darker, richer look**: lit stone and brick, flowing lava with embers and bubbles, puddles that splash, glowing particles, fog and torchlight.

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
| 1 - 0 | Hotbar: abilities, potions and food (1 Focus Draught, 2 Mana Potion, 3 Healing Potion, 4 food; Shift+4 picks the next food) |
| K | Spell Book: set up the hotbar |
| C | Character: spend stat points |
| Tab or I | Inventory |
| F / G | Loot: F puts it in your bag, G equips it now |
| H | Hood on / off |
| T | Aim assist on / off |
| E | Use: portals, doors, chests, the workbench, stairs; pick crops, fish, cook |
| B | In the Den: place furniture (Q / E pick, R turn, left click place, right click pick up) |
| Esc | Pause menu: Return to Crawl, Return to Lair, Main Menu, Exit Game; music, sound and particle settings |

Your hero saves automatically (to %LOCALAPPDATA%\DungeonCrawly\Saved), including your gear, bag and chest. Dying keeps your gear.

**Updates:** when the game starts it checks this GitHub page for a newer version. If there is one, the start menu offers **Update now**, which downloads and installs it for you (your saved hero is kept).

## Notes

- This is a Development build of an early demo, so expect rough edges.
- Feedback is welcome!
