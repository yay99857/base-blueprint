<p align="center"><img src="src/main/resources/baseblueprint_logo.png" width="128" alt="Base Blueprint"></p>

# Base Blueprint

A mod for **Minecraft 1.21.1 (NeoForge)**. An early-game item that builds your base in one go:
a round, square, octagonal or hexagonal floor, with optional walls, door, roof or dome, at
whatever size you choose, using blocks from your inventory, your backpack and nearby chests. The circle follows the same rule as pixel circle generators
(such as the donatstudios PixelCircleGenerator).

## Images
| | |
|---|---|
| ![Four bases: dome, octagon, hexagon and foundation](docs/screenshots/overview.jpg) | ![Menu with a pixel preview](docs/screenshots/menu.jpg) |
| ![In-world preview before building](docs/screenshots/preview.jpg) | ![Round base with a dome and a door](docs/screenshots/dome.jpg) |
| ![Inside the dome](docs/screenshots/inside.jpg) | ![Foundation on a slope](docs/screenshots/foundation.jpg) |
| ![Octagon with a flat roof](docs/screenshots/octagon.jpg) | ![Hexagon without a roof](docs/screenshots/hexagon.jpg) |
| ![4-storey tower with a dome](docs/screenshots/tower.jpg) | ![Second storey of the tower, with the stairwell hole](docs/screenshots/tower_inside.jpg) |

## Recipe
Shapeless: **Crafting Table + 3 Paper**.

Each blueprint builds **8 bases** and then wears out (undo does not give the use back). It doesn't wear out in Creative.
Repair it on an anvil with paper.

## How to use
| Action | What it does |
|---|---|
| Right-click in the air or the **N** key | Opens the menu: shape (circle, square, octagon, hexagon), width, length, floor (filled / outline only / no floor), wall height, **storeys**, door, roof (none / flat / dome), foundation, and what Shift-click picks (floor or walls). It has a pixel preview. Shift on the +/- buttons changes values in steps of 5 |
| Shift + right-click a block | Picks that block as the material for **the floor** or for **the walls and roof**, depending on the menu's "Shift-click" option. With no wall material, the walls use the floor's |
| Block in the off hand | Takes priority and is used for everything |
| Hold the blueprint and aim at a block | Shows the base's outline in the world (green = enough blocks, red = some missing) and the count below the crosshair |
| Right-click a block | Builds the base centred there |
| Shift + right-click in the air | Undoes the last base and gives the blocks back |
| **Built by: Bubie** (in the menu, with the Bubie mod) | Right-clicking a block, with the same preview (now in amber), hands the blueprint to your nearest Bubie (up to 32 blocks away), which builds the base there, block by block, with the blocks from its chest. Uses no blueprint charge |

- **Storeys:** stack as many storeys as you like (up to 16), each one wall-height tall with a floor between them, with a
  1×1 hole by the wall opposite the door for you to put a ladder in. The roof or dome goes on top. You can build towers.
- **Door:** opens a 1×2 gap in the middle of the wall facing you, on the ground floor only.
- **Roof:** flat (covers the whole base one layer above the walls) or **dome** (a hollow half-sphere over the base; circle only, other shapes get a flat roof instead). Needs walls.
- **Foundation:** on lower ground, fills in under the floor down to the ground with the floor material (up to `maxFoundation` blocks).
- Blocks come from your **inventory**, from **backpacks and other containers you carry**, and from **chests within `containerRadius` blocks** that you can open. If anything is missing, nothing is built and the message says how many are missing. Free in Creative.
- It only fills empty or replaceable spaces (air, tall grass, snow). If any spot is taken (a log, leaves, higher ground), the base **is not built**: those spots show in red in the preview so you can clear them or move. The server can allow partial builds with `allowPartial`.
- Respects spawn protection and claim mods (every block fires the placement event).
- Anyone standing in the area is lifted on top of the floor.
- Undo is saved with the world: it keeps working after you leave or restart the server.

## Configuration (`world/serverconfig/baseblueprint-server.toml`)
- `maxSize` (default 64): largest width/length.
- `maxWallHeight` (default 16): tallest wall.
- `allowUndo` (default true).
- `allowPartial` (default false): builds even with occupied spots, leaving holes there.
- `containerRadius` (default 8): how far away chests can supply blocks; 0 = inventory only.
- `maxFoundation` (default 8): maximum foundation depth.

## Build
```
./gradlew runShots             # builds sample bases and takes the docs/screenshots images (run/screenshots)
./gradlew build                # jar in build/libs/baseblueprint-<version>.jar
./gradlew runGameTestServer    # in-game tests
./gradlew runClient            # development client
```
The texture can be edited in Pontilha: `art-src/base_blueprint.pontilha`.

## Changes
### 1.4.0
- **Built by: You / Bubie** in the menu, replacing the "Build with Bubie" button. With Bubie selected, you aim at a
  block, see the base preview in amber and click: the Bubie builds exactly there. Before, the button was inside the menu, which
  only opens by clicking in the air, so the base ended up on the block you were standing on, with no preview.

### 1.3.1
- Spanish translation (es_es and the Latin American variants).

### 1.3.0
- **Build with Bubie** button in the menu when the Bubie mod is installed: the Builder Bubie raises the base where you
  are looking. For other mods: the `com.baseblueprint.api.HelperBuildEvent` event (on the NeoForge bus) receives the
  request; whoever accepts it calls `accept(message)`.

### 1.2.1
- Menu with a **3D preview** of the base using the chosen materials: drag to rotate, scroll to zoom. The 2D/3D button switches back to the pixel plan.
- "Walls" became **"Height"** (the height of each storey). With more than 1 storey the minimum height is 2, and going from 1 to 2 storeys
  turns a height below 2 into 4.
- The in-world outline uses its own buffer: a fix so it shows up with Sodium and Iris (still to be confirmed in the pack).

### 1.2.0
- **Storeys:** walls, a floor between storeys and a hole for the ladder; roof or dome on top. Builds towers.
- The blueprint has **8 uses**: each base built uses one; it doesn't wear out in Creative. Repair it on an anvil with paper.
  The item tooltip shows the remaining uses.

### 1.1.2
- Recipe: crafting table + 3 paper (before: crafting table + stick).

### 1.1.1
- Menu: the "Shift-click" button no longer cuts off its text; in Creative, the material line just says "(creative)".

### 1.1.0
- Separate materials for the floor and for the walls and roof ("Shift-click" option in the menu).
- Automatic door in the wall facing the player.
- Flat roof or dome (hollow half-sphere, circle only).
- New shapes: octagon and hexagon.
- Foundation on uneven ground: fills in under the floor down to the ground.
- Blocks also come from backpacks and nearby chests (`containerRadius`).
- Undo is saved with the world.
