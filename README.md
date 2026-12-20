# RTN browser game

A retro handheld-style browser game inspired by Road to the North. Built with Phaser 3, with maps made in Tiled.

Play: https://rtn-pakka.github.io/rtn-browser/

## Run locally

```
python3 -m http.server
```

Then open http://localhost:8000. Opening `index.html` directly doesn't work, because the browser blocks loading the map files.

## Folders

- `index.html`: the whole game
- `maps/`: Tiled maps exported as JSON (`farmyard.json`, `meadows.json`). Keep the `.tmx` source files here too.
- `tilesets/`: tileset PNGs; `tilesets/custom_sets/` has the shared `.tsx` tilesets with the `solid` markings
- `sprites/`: `hero_walk.png` (map character, 32 × 32 frames, rows south/north/west/east, columns idle + 6 walk frames), `hero_back.png` (battle), `goose.png`, `fox_walk.png` (same layout as the hero), `fox_battle.png`, `melis_<direction>.png`

## Saving

The game saves itself in the browser (localStorage key `rtn-browser-save-1`): on every map change, after battles and every 10 seconds. The bag (B / I) has **New game** to start over.

## Names the game understands in Tiled

| What | How |
| --- | --- |
| Tile layers | `ground`, `details`; `above` is drawn over the player |
| Blocking tiles | custom bool property `solid = true` on the tile in the tileset |
| Invisible walls | rectangles on an object layer `collision` |
| Tall grass (encounters) | rectangles on an object layer `grass` |
| Exits | rectangles on an object layer `exit`/`exits`, named after the target map |
| Start point | a point named `spawn` (new game starts in the farmyard) |
| Arrival point | a point named `from_<map>` (optional; otherwise next to the exit back) |
| Signs | rectangles on an object layer `signs`, string property `text` (several lines separated by `|`) |
| Roaming fox | a rectangle on an object layer `fox`: the fox wanders inside it, touching it starts a battle. An object layer `badger` works the same way for the badger |
| Berry bushes | rectangles on an object layer `berries` over solid bush tiles: face the bush and press A to pick 1–2 berries (max 10); a bush refills after 2 minutes |
| Items to find | points or rectangles on an object layer `items`; property `item` (`scrap`, `berries`, `pelts`, `feathers`; default `scrap`) and `amount` (default 1). Walk over to pick up, once per game |
| Workbench | a rectangle on an object layer `bench`: press A to craft (nail club = 5 scrap, fox fur vest = 3 pelts). An NPC with bool property `craft = true` opens the same menu after talking |
| Smoke blocking a path | a rectangle on an object layer `blocked`, string property `until` = the boss's flag (e.g. `riihitonttu`). Drifting smoke you can't walk through; it fades away the first time you arrive after the boss is beaten. Optional `text` = what the hunter is told on bumping into it |
| Sauna | a rectangle on an object layer `sauna` at the door: press A to bathe. Always heals fully; with a birch vihta, the first löyly in the area gives max HP +10 |
| Campfire | a rectangle on an object layer `campfire`: press A to roast all your capercaillie meat (roast capercaillie heals 20 HP, in battle and from the bag) |
| Boss | a point on an object layer `boss`, named `riihitonttu` (sprite `riihitonttu_<direction>.png`); optional `text` lines before the fight. Beating him opens the `forest` exit |
| NPCs | points on an object layer `npc`, named after the sprite (`melis`), property `text` with lines separated by `|`. Bool property `shop = true` (Melis has it by default) opens the shop after talking; if the last line ends in `?`, it becomes the Yes/No question |

New maps also need their name added to `MAPS` near the top of the script in `index.html`.

## Credits

Tilesets: [Ninja Adventure](https://pixel-boy.itch.io/ninja-adventure-asset-pack) by Pixel-boy and AAA (CC0). Characters and the goose: made with PixelLab.
