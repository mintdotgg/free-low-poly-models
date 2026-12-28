# Free low-poly 3D models (GLB, CC0)

272 low-poly 3D models for games, websites and prototypes, each one a single GLB file with its colors inside. People made all of them: 125 are by [Quaternius](https://quaternius.com) and 147
by [Kenney](https://kenney.nl), who gave them away under CC0. You may use and change them, also in commercial work, without naming anybody.

<p>
  <img src="thumbs/low-poly-knight-character.jpg" width="112" alt="Low-Poly Knight Character">
  <img src="thumbs/fantasy-treasure-chest.jpg" width="112" alt="Fantasy Treasure Chest">
  <img src="thumbs/low-poly-t-rex-dinosaur.jpg" width="112" alt="Low-Poly T-Rex Dinosaur">
  <img src="thumbs/low-poly-woolly-sheep.jpg" width="112" alt="Low-Poly Woolly Sheep">
  <img src="thumbs/low-poly-red-barn.jpg" width="112" alt="Low-Poly Red Barn">
  <img src="thumbs/front-loader-tractor.jpg" width="112" alt="Front Loader Tractor">
  <img src="thumbs/low-poly-game-oak-tree.jpg" width="112" alt="Low-Poly Game Oak Tree">
</p>

They are plain glTF 2.0 with PNG pictures and without compression, so that three.js, React Three Fiber, Babylon.js, Godot, Blender, Unreal Engine and Unity (with glTFast) can read them. All 272 pass the glTF validator of the Khronos Group without an error, and 246 are smaller than 256 KB.

## Get them

All files, 33 MB:

```bash
git clone --depth 1 https://github.com/mintdotgg/free-low-poly-models
```

One file, straight into three.js:

```js
const { scene: sheep } = await new GLTFLoader().loadAsync("https://raw.githubusercontent.com/mintdotgg/free-low-poly-models/main/glb/low-poly-woolly-sheep.glb");
```

For a published page, copy the file into your project instead of loading it from GitHub.

[models.json](models.json) lists every model with its maker, category, number of triangles and size. Press a picture below to turn the model in 3D in your browser, or to take it as FBX, OBJ, STL or USDZ.

**Set the size.** Many files are scaled to 1.9 m on their longest side, a cookie as well as a barn. `sizeInFile` in models.json is the width, height and depth of the file, so the factor is the real height divided by the second number.

**Set it on the floor.** The origin is often in the middle: raise the model until its lowest point is at 0. **Figures stand still:** no file has a skeleton. For figures that walk there are
[five free animated characters](https://github.com/mintdotgg/free-animated-3d-characters).

## With Claude and other coding agents

The free plugin [mint-threejs](https://github.com/mintdotgg/mint-threejs-skills/tree/main/plugins/mint-threejs) lets Claude build three.js games with these models, [like these](https://mintdotgg.github.io/mint-threejs-skills/).
Sandboxes that reach nothing but GitHub, such as the one in Claude's chat, can clone this repository.

### Search them from your agent, without an account

The MCP server `https://mcp.mint.gg/mcp/library` searches these 272 models and 449 more: 351 realistic ones by [Poly Haven](https://polyhaven.com) and 98 museum scans of the
[Smithsonian Institution](https://3d.si.edu). All of them are CC0, and people made or scanned every one.

```bash
claude mcp add --transport http mint-library https://mcp.mint.gg/mcp/library   # Claude Code
codex mcp add mint-library --url https://mcp.mint.gg/mcp/library               # Codex
```

VS Code, in `.vscode/mcp.json`:

```json
{ "servers": { "mint-library": { "type": "http", "url": "https://mcp.mint.gg/mcp/library" } } }
```

| Tool | What it gives |
| --- | --- |
| `search_free_3d_models` | The closest models for one or two plain words, such as "pine tree": who made them, style, triangles, size in meters, a picture, the page and a direct link to the GLB |
| `show_free_3d_model` | One model in a 3D viewer, in apps that can show one |

The server belongs to [Mint](https://mint.gg/free-3d-models), like this repository. It asks for no name, key or sign-in and counts calls under a random session number.

## All models

[Medieval and fantasy props and weapons](#medieval-and-fantasy-props-and-weapons) (38) · [Characters, robots and creatures](#characters-robots-and-creatures) (33) · [Buildings and architecture](#buildings-and-architecture) (27) · [Food and drinks](#food-and-drinks) (17) · [Sea life](#sea-life) (13) · [Christmas and winter holiday](#christmas-and-winter-holiday) (12) · [Trees](#trees) (12) · [Trains and public transport](#trains-and-public-transport) (11) · [Cars and road vehicles](#cars-and-road-vehicles) (10) · [Kitchen and tableware](#kitchen-and-tableware) (10) · [Street and city props](#street-and-city-props) (10) · [Farm animals](#farm-animals) (8) · [Hand and power tools](#hand-and-power-tools) (8) · [Toys and games](#toys-and-games) (8) · [Dinosaurs and prehistoric animals](#dinosaurs-and-prehistoric-animals) (7) · [Wild animals](#wild-animals) (6) · [Sports equipment](#sports-equipment) (5) · [Boats and ships](#boats-and-ships) (4) · [Camping and survival gear](#camping-and-survival-gear) (4) · [Construction and industrial](#construction-and-industrial) (4) · [Electronics and gadgets](#electronics-and-gadgets) (4) · [Pets](#pets) (4) · [Space and astronomy](#space-and-astronomy) (4) · [Medical and science lab](#medical-and-science-lab) (3) · [Bathroom and household items](#bathroom-and-household-items) (2) · [Furniture](#furniture) (2) · [Seasonal and celebration props](#seasonal-and-celebration-props) (2) · [Birds](#birds) (1) · [Insects and bugs](#insects-and-bugs) (1) · [Rocks and nature props](#rocks-and-nature-props) (1) · [Sci-fi props](#sci-fi-props) (1)

### Medieval and fantasy props and weapons

<a href="https://mint.gg/free-3d-models/blacksmith-anvil-workbench?ref=github-low-poly"><img src="thumbs/blacksmith-anvil-workbench.jpg" width="112" alt="Blacksmith Anvil Workbench" title="Blacksmith Anvil Workbench, 298 triangles, glb/blacksmith-anvil-workbench.glb"></a>
<a href="https://mint.gg/free-3d-models/cannonball?ref=github-low-poly"><img src="thumbs/cannonball.jpg" width="112" alt="Cannonball" title="Cannonball, 48 triangles, glb/cannonball.glb"></a>
<a href="https://mint.gg/free-3d-models/fantasy-treasure-chest?ref=github-low-poly"><img src="thumbs/fantasy-treasure-chest.jpg" width="112" alt="Fantasy Treasure Chest" title="Fantasy Treasure Chest, 1,696 triangles, glb/fantasy-treasure-chest.glb"></a>
<a href="https://mint.gg/free-3d-models/fantasy-war-hammer?ref=github-low-poly"><img src="thumbs/fantasy-war-hammer.jpg" width="112" alt="Fantasy War Hammer" title="Fantasy War Hammer, 1,918 triangles, glb/fantasy-war-hammer.glb"></a>
<a href="https://mint.gg/free-3d-models/golden-knight-armor?ref=github-low-poly"><img src="thumbs/golden-knight-armor.jpg" width="112" alt="Golden Knight Armor" title="Golden Knight Armor, 1,040 triangles, glb/golden-knight-armor.glb"></a>
<a href="https://mint.gg/free-3d-models/grindstone?ref=github-low-poly"><img src="thumbs/grindstone.jpg" width="112" alt="Grindstone" title="Grindstone, 232 triangles, glb/grindstone.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-blue-imp?ref=github-low-poly"><img src="thumbs/low-poly-blue-imp.jpg" width="112" alt="Low-Poly Blue Imp Monster" title="Low-Poly Blue Imp Monster, 5,798 triangles, glb/low-poly-blue-imp.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-fantasy-dragon?ref=github-low-poly"><img src="thumbs/low-poly-fantasy-dragon.jpg" width="112" alt="Low-Poly Fantasy Dragon" title="Low-Poly Fantasy Dragon, 1,344 triangles, glb/low-poly-fantasy-dragon.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-fantasy-slime?ref=github-low-poly"><img src="thumbs/low-poly-fantasy-slime.jpg" width="112" alt="Low-Poly Fantasy Slime" title="Low-Poly Fantasy Slime, 1,440 triangles, glb/low-poly-fantasy-slime.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-green-gargoyle?ref=github-low-poly"><img src="thumbs/low-poly-green-gargoyle.jpg" width="112" alt="Low-Poly Green Gargoyle" title="Low-Poly Green Gargoyle, 3,696 triangles, glb/low-poly-green-gargoyle.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-ninja-slime?ref=github-low-poly"><img src="thumbs/low-poly-ninja-slime.jpg" width="112" alt="Low-Poly Ninja Blob Monster" title="Low-Poly Ninja Blob Monster, 2,160 triangles, glb/low-poly-ninja-slime.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-orange-dragon?ref=github-low-poly"><img src="thumbs/low-poly-orange-dragon.jpg" width="112" alt="Low-Poly Orange Dragon" title="Low-Poly Orange Dragon, 7,438 triangles, glb/low-poly-orange-dragon.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-pink-dragon-imp?ref=github-low-poly"><img src="thumbs/low-poly-pink-dragon-imp.jpg" width="112" alt="Low-Poly Pink Winged Imp" title="Low-Poly Pink Winged Imp, 4,880 triangles, glb/low-poly-pink-dragon-imp.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-pink-slime?ref=github-low-poly"><img src="thumbs/low-poly-pink-slime.jpg" width="112" alt="Low-Poly Pink Slime" title="Low-Poly Pink Slime, 1,030 triangles, glb/low-poly-pink-slime.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-pirate-cannon?ref=github-low-poly"><img src="thumbs/low-poly-pirate-cannon.jpg" width="112" alt="Low-Poly Pirate Cannon" title="Low-Poly Pirate Cannon, 232 triangles, glb/low-poly-pirate-cannon.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-red-devil-imp?ref=github-low-poly"><img src="thumbs/low-poly-red-devil-imp.jpg" width="112" alt="Low-Poly Red Devil Imp" title="Low-Poly Red Devil Imp, 6,712 triangles, glb/low-poly-red-devil-imp.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-shadow-imp?ref=github-low-poly"><img src="thumbs/low-poly-shadow-imp.jpg" width="112" alt="Low-Poly Shadow Imp" title="Low-Poly Shadow Imp, 3,192 triangles, glb/low-poly-shadow-imp.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-skeleton-warrior?ref=github-low-poly"><img src="thumbs/low-poly-skeleton-warrior.jpg" width="112" alt="Low-Poly Skeleton" title="Low-Poly Skeleton, 1,810 triangles, glb/low-poly-skeleton-warrior.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-skull-phantom?ref=github-low-poly"><img src="thumbs/low-poly-skull-phantom.jpg" width="112" alt="Low-Poly Skull Phantom" title="Low-Poly Skull Phantom, 3,144 triangles, glb/low-poly-skull-phantom.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-spiky-slime?ref=github-low-poly"><img src="thumbs/low-poly-spiky-slime.jpg" width="112" alt="Low-Poly Spiky Slime" title="Low-Poly Spiky Slime, 4,888 triangles, glb/low-poly-spiky-slime.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-tiki-monster?ref=github-low-poly"><img src="thumbs/low-poly-tiki-monster.jpg" width="112" alt="Low-Poly Tribal Mask Monster" title="Low-Poly Tribal Mask Monster, 5,252 triangles, glb/low-poly-tiki-monster.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-wizard-slime?ref=github-low-poly"><img src="thumbs/low-poly-wizard-slime.jpg" width="112" alt="Low-Poly Wizard Hat Monster" title="Low-Poly Wizard Hat Monster, 1,674 triangles, glb/low-poly-wizard-slime.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-market-stand?ref=github-low-poly"><img src="thumbs/medieval-market-stand.jpg" width="112" alt="Medieval Market Stand" title="Medieval Market Stand, 1,548 triangles, glb/medieval-market-stand.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-siege-catapult?ref=github-low-poly"><img src="thumbs/medieval-siege-catapult.jpg" width="112" alt="Medieval Siege Catapult" title="Medieval Siege Catapult, 928 triangles, glb/medieval-siege-catapult.glb"></a>
<a href="https://mint.gg/free-3d-models/pirate-boarding-axe?ref=github-low-poly"><img src="thumbs/pirate-boarding-axe.jpg" width="112" alt="Pirate Boarding Axe" title="Pirate Boarding Axe, 1,436 triangles, glb/pirate-boarding-axe.glb"></a>
<a href="https://mint.gg/free-3d-models/pirate-dagger?ref=github-low-poly"><img src="thumbs/pirate-dagger.jpg" width="112" alt="Pirate Dagger" title="Pirate Dagger, 494 triangles, glb/pirate-dagger.glb"></a>
<a href="https://mint.gg/free-3d-models/pirate-deck-cannon?ref=github-low-poly"><img src="thumbs/pirate-deck-cannon.jpg" width="112" alt="Pirate Deck Cannon" title="Pirate Deck Cannon, 2,362 triangles, glb/pirate-deck-cannon.glb"></a>
<a href="https://mint.gg/free-3d-models/pirate-flag?ref=github-low-poly"><img src="thumbs/pirate-flag.jpg" width="112" alt="Pirate Flag" title="Pirate Flag, 144 triangles, glb/pirate-flag.glb"></a>
<a href="https://mint.gg/free-3d-models/pirate-gold-chest?ref=github-low-poly"><img src="thumbs/pirate-gold-chest.jpg" width="112" alt="Pirate Gold Treasure Chest" title="Pirate Gold Treasure Chest, 7,368 triangles, glb/pirate-gold-chest.glb"></a>
<a href="https://mint.gg/free-3d-models/siege-tower?ref=github-low-poly"><img src="thumbs/siege-tower.jpg" width="112" alt="Medieval Siege Tower" title="Medieval Siege Tower, 1,598 triangles, glb/siege-tower.glb"></a>
<a href="https://mint.gg/free-3d-models/spike-trap?ref=github-low-poly"><img src="thumbs/spike-trap.jpg" width="112" alt="Floor Spike Trap" title="Floor Spike Trap, 168 triangles, glb/spike-trap.glb"></a>
<a href="https://mint.gg/free-3d-models/stone-altar?ref=github-low-poly"><img src="thumbs/stone-altar.jpg" width="112" alt="Stone Altar" title="Stone Altar, 166 triangles, glb/stone-altar.glb"></a>
<a href="https://mint.gg/free-3d-models/stone-graveyard-altar?ref=github-low-poly"><img src="thumbs/stone-graveyard-altar.jpg" width="112" alt="Stone Graveyard Altar" title="Stone Graveyard Altar, 166 triangles, glb/stone-graveyard-altar.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-flaming-torch?ref=github-low-poly"><img src="thumbs/survival-flaming-torch.jpg" width="112" alt="Low-Poly Wooden Torch" title="Low-Poly Wooden Torch, 448 triangles, glb/survival-flaming-torch.glb"></a>
<a href="https://mint.gg/free-3d-models/wagon-wheel?ref=github-low-poly"><img src="thumbs/wagon-wheel.jpg" width="112" alt="Wooden Wagon Wheel" title="Wooden Wagon Wheel, 192 triangles, glb/wagon-wheel.glb"></a>
<a href="https://mint.gg/free-3d-models/weapon-rack?ref=github-low-poly"><img src="thumbs/weapon-rack.jpg" width="112" alt="Wooden Weapon Rack" title="Wooden Weapon Rack, 212 triangles, glb/weapon-rack.glb"></a>
<a href="https://mint.gg/free-3d-models/wheeled-pirate-cannon?ref=github-low-poly"><img src="thumbs/wheeled-pirate-cannon.jpg" width="112" alt="Wheeled Pirate Cannon" title="Wheeled Pirate Cannon, 472 triangles, glb/wheeled-pirate-cannon.glb"></a>
<a href="https://mint.gg/free-3d-models/wooden-waterwheel?ref=github-low-poly"><img src="thumbs/wooden-waterwheel.jpg" width="112" alt="Wooden Waterwheel" title="Wooden Waterwheel, 600 triangles, glb/wooden-waterwheel.glb"></a>

### Characters, robots and creatures

<a href="https://mint.gg/free-3d-models/arcade-employee-character?ref=github-low-poly"><img src="thumbs/arcade-employee-character.jpg" width="112" alt="Arcade Employee Character" title="Arcade Employee Character, 524 triangles, glb/arcade-employee-character.glb"></a>
<a href="https://mint.gg/free-3d-models/arcade-gamer-character?ref=github-low-poly"><img src="thumbs/arcade-gamer-character.jpg" width="112" alt="Arcade Gamer Character" title="Arcade Gamer Character, 477 triangles, glb/arcade-gamer-character.glb"></a>
<a href="https://mint.gg/free-3d-models/arena-soldier-character?ref=github-low-poly"><img src="thumbs/arena-soldier-character.jpg" width="112" alt="Arena Soldier Character" title="Arena Soldier Character, 513 triangles, glb/arena-soldier-character.glb"></a>
<a href="https://mint.gg/free-3d-models/cactus-monster?ref=github-low-poly"><img src="thumbs/cactus-monster.jpg" width="112" alt="Cactus Monster" title="Cactus Monster, 2,388 triangles, glb/cactus-monster.glb"></a>
<a href="https://mint.gg/free-3d-models/flamingo-astronaut?ref=github-low-poly"><img src="thumbs/flamingo-astronaut.jpg" width="112" alt="Flamingo Astronaut" title="Flamingo Astronaut, 7,938 triangles, glb/flamingo-astronaut.glb"></a>
<a href="https://mint.gg/free-3d-models/gravedigger-character?ref=github-low-poly"><img src="thumbs/gravedigger-character.jpg" width="112" alt="Gravedigger Character" title="Gravedigger Character, 1,141 triangles, glb/gravedigger-character.glb"></a>
<a href="https://mint.gg/free-3d-models/graveyard-keeper-character?ref=github-low-poly"><img src="thumbs/graveyard-keeper-character.jpg" width="112" alt="Graveyard Keeper Character" title="Graveyard Keeper Character, 1,141 triangles, glb/graveyard-keeper-character.glb"></a>
<a href="https://mint.gg/free-3d-models/hazmat-suit-worker?ref=github-low-poly"><img src="thumbs/hazmat-suit-worker.jpg" width="112" alt="Hazmat Suit Worker" title="Hazmat Suit Worker, 19,458 triangles, glb/hazmat-suit-worker.glb"></a>
<a href="https://mint.gg/free-3d-models/kraken-tentacle?ref=github-low-poly"><img src="thumbs/kraken-tentacle.jpg" width="112" alt="Kraken Tentacle" title="Kraken Tentacle, 3,874 triangles, glb/kraken-tentacle.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-adventurer-character?ref=github-low-poly"><img src="thumbs/low-poly-adventurer-character.jpg" width="112" alt="Low-Poly Adventurer Character" title="Low-Poly Adventurer Character, 10,198 triangles, glb/low-poly-adventurer-character.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-beach-character?ref=github-low-poly"><img src="thumbs/low-poly-beach-character.jpg" width="112" alt="Low-Poly Beach Character" title="Low-Poly Beach Character, 6,574 triangles, glb/low-poly-beach-character.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-businessman-character?ref=github-low-poly"><img src="thumbs/low-poly-businessman-character.jpg" width="112" alt="Low-Poly Businessman Character" title="Low-Poly Businessman Character, 6,634 triangles, glb/low-poly-businessman-character.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-farmer-character?ref=github-low-poly"><img src="thumbs/low-poly-farmer-character.jpg" width="112" alt="Low-Poly Farmer Character" title="Low-Poly Farmer Character, 5,476 triangles, glb/low-poly-farmer-character.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-ghost-character?ref=github-low-poly"><img src="thumbs/low-poly-ghost-character.jpg" width="112" alt="Low-Poly Ghost Character" title="Low-Poly Ghost Character, 413 triangles, glb/low-poly-ghost-character.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-hoodie-character?ref=github-low-poly"><img src="thumbs/low-poly-hoodie-character.jpg" width="112" alt="Low-Poly Hoodie Character" title="Low-Poly Hoodie Character, 6,206 triangles, glb/low-poly-hoodie-character.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-humanoid-robot?ref=github-low-poly"><img src="thumbs/low-poly-humanoid-robot.jpg" width="112" alt="Low-Poly Humanoid Robot" title="Low-Poly Humanoid Robot, 870 triangles, glb/low-poly-humanoid-robot.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-knight-character?ref=github-low-poly"><img src="thumbs/low-poly-knight-character.jpg" width="112" alt="Low-Poly Knight Character" title="Low-Poly Knight Character, 780 triangles, glb/low-poly-knight-character.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-medieval-king?ref=github-low-poly"><img src="thumbs/low-poly-medieval-king.jpg" width="112" alt="Low-Poly Medieval King" title="Low-Poly Medieval King, 11,100 triangles, glb/low-poly-medieval-king.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-orc-raider?ref=github-low-poly"><img src="thumbs/low-poly-orc-raider.jpg" width="112" alt="Low-Poly Orc Monster" title="Low-Poly Orc Monster, 2,296 triangles, glb/low-poly-orc-raider.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-orc-warrior?ref=github-low-poly"><img src="thumbs/low-poly-orc-warrior.jpg" width="112" alt="Low-Poly Orc Warrior" title="Low-Poly Orc Warrior, 7,344 triangles, glb/low-poly-orc-warrior.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-skeleton-character?ref=github-low-poly"><img src="thumbs/low-poly-skeleton-character.jpg" width="112" alt="Low-Poly Skeleton Character" title="Low-Poly Skeleton Character, 382 triangles, glb/low-poly-skeleton-character.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-space-astronaut?ref=github-low-poly"><img src="thumbs/low-poly-space-astronaut.jpg" width="112" alt="Low-Poly Space Astronaut" title="Low-Poly Space Astronaut, 10,558 triangles, glb/low-poly-space-astronaut.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-swat-officer?ref=github-low-poly"><img src="thumbs/low-poly-swat-officer.jpg" width="112" alt="Low-Poly Tactical Officer" title="Low-Poly Tactical Officer, 7,752 triangles, glb/low-poly-swat-officer.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-vampire-character?ref=github-low-poly"><img src="thumbs/low-poly-vampire-character.jpg" width="112" alt="Low-Poly Vampire Character" title="Low-Poly Vampire Character, 1,100 triangles, glb/low-poly-vampire-character.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-zombie-character?ref=github-low-poly"><img src="thumbs/low-poly-zombie-character.jpg" width="112" alt="Low-Poly Zombie Character" title="Low-Poly Zombie Character, 1,078 triangles, glb/low-poly-zombie-character.glb"></a>
<a href="https://mint.gg/free-3d-models/mushroom-king?ref=github-low-poly"><img src="thumbs/mushroom-king.jpg" width="112" alt="Mushroom King" title="Mushroom King, 6,044 triangles, glb/mushroom-king.glb"></a>
<a href="https://mint.gg/free-3d-models/pirate-shark-warrior?ref=github-low-poly"><img src="thumbs/pirate-shark-warrior.jpg" width="112" alt="Pirate Shark Warrior" title="Pirate Shark Warrior, 13,170 triangles, glb/pirate-shark-warrior.glb"></a>
<a href="https://mint.gg/free-3d-models/pirate-skeleton-character?ref=github-low-poly"><img src="thumbs/pirate-skeleton-character.jpg" width="112" alt="Headless Pirate Skeleton" title="Headless Pirate Skeleton, 11,668 triangles, glb/pirate-skeleton-character.glb"></a>
<a href="https://mint.gg/free-3d-models/punk-rocker-man?ref=github-low-poly"><img src="thumbs/punk-rocker-man.jpg" width="112" alt="Punk Rocker Man" title="Punk Rocker Man, 5,500 triangles, glb/punk-rocker-man.glb"></a>
<a href="https://mint.gg/free-3d-models/punk-rocker-woman?ref=github-low-poly"><img src="thumbs/punk-rocker-woman.jpg" width="112" alt="Punk Rocker Woman" title="Punk Rocker Woman, 5,956 triangles, glb/punk-rocker-woman.glb"></a>
<a href="https://mint.gg/free-3d-models/raider-character?ref=github-low-poly"><img src="thumbs/raider-character.jpg" width="112" alt="Raider Character" title="Raider Character, 880 triangles, glb/raider-character.glb"></a>
<a href="https://mint.gg/free-3d-models/shark-pirate?ref=github-low-poly"><img src="thumbs/shark-pirate.jpg" width="112" alt="Shark Pirate" title="Shark Pirate, 14,594 triangles, glb/shark-pirate.glb"></a>
<a href="https://mint.gg/free-3d-models/yeti?ref=github-low-poly"><img src="thumbs/yeti.jpg" width="112" alt="Yeti Monster" title="Yeti Monster, 2,136 triangles, glb/yeti.glb"></a>

### Buildings and architecture

<a href="https://mint.gg/free-3d-models/amusement-park-entrance-gate?ref=github-low-poly"><img src="thumbs/amusement-park-entrance-gate.jpg" width="112" alt="Amusement Park Entrance Gate" title="Amusement Park Entrance Gate, 942 triangles, glb/amusement-park-entrance-gate.glb"></a>
<a href="https://mint.gg/free-3d-models/cooling-tower?ref=github-low-poly"><img src="thumbs/cooling-tower.jpg" width="112" alt="Industrial Cooling Tower" title="Industrial Cooling Tower, 218 triangles, glb/cooling-tower.glb"></a>
<a href="https://mint.gg/free-3d-models/fantasy-town-center?ref=github-low-poly"><img src="thumbs/fantasy-town-center.jpg" width="112" alt="Fantasy Town Square Monument" title="Fantasy Town Square Monument, 5,408 triangles, glb/fantasy-town-center.glb"></a>
<a href="https://mint.gg/free-3d-models/geodesic-dome?ref=github-low-poly"><img src="thumbs/geodesic-dome.jpg" width="112" alt="Geodesic Dome" title="Geodesic Dome, 1,432 triangles, glb/geodesic-dome.glb"></a>
<a href="https://mint.gg/free-3d-models/grandstand?ref=github-low-poly"><img src="thumbs/grandstand.jpg" width="112" alt="Racing Grandstand" title="Racing Grandstand, 128 triangles, glb/grandstand.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-chicken-coop?ref=github-low-poly"><img src="thumbs/low-poly-chicken-coop.jpg" width="112" alt="Low-Poly Chicken Coop" title="Low-Poly Chicken Coop, 948 triangles, glb/low-poly-chicken-coop.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-farm-silo?ref=github-low-poly"><img src="thumbs/low-poly-farm-silo.jpg" width="112" alt="Low-Poly Grain Silo" title="Low-Poly Grain Silo, 1,592 triangles, glb/low-poly-farm-silo.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-farm-windmill?ref=github-low-poly"><img src="thumbs/low-poly-farm-windmill.jpg" width="112" alt="Low-Poly Farm Windmill" title="Low-Poly Farm Windmill, 7,827 triangles, glb/low-poly-farm-windmill.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-open-barn?ref=github-low-poly"><img src="thumbs/low-poly-open-barn.jpg" width="112" alt="Low-Poly Open Hay Barn" title="Low-Poly Open Hay Barn, 1,612 triangles, glb/low-poly-open-barn.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-red-barn?ref=github-low-poly"><img src="thumbs/low-poly-red-barn.jpg" width="112" alt="Low-Poly Red Barn" title="Low-Poly Red Barn, 4,220 triangles, glb/low-poly-red-barn.glb"></a>
<a href="https://mint.gg/free-3d-models/mausoleum?ref=github-low-poly"><img src="thumbs/mausoleum.jpg" width="112" alt="Stone Mausoleum" title="Stone Mausoleum, 252 triangles, glb/mausoleum.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-archery-range?ref=github-low-poly"><img src="thumbs/medieval-archery-range.jpg" width="112" alt="Medieval Archery Range" title="Medieval Archery Range, 4,496 triangles, glb/medieval-archery-range.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-barracks?ref=github-low-poly"><img src="thumbs/medieval-barracks.jpg" width="112" alt="Medieval Barracks" title="Medieval Barracks, 4,668 triangles, glb/medieval-barracks.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-bell-tower?ref=github-low-poly"><img src="thumbs/medieval-bell-tower.jpg" width="112" alt="Medieval Bell Tower" title="Medieval Bell Tower, 11,799 triangles, glb/medieval-bell-tower.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-blacksmith-shop?ref=github-low-poly"><img src="thumbs/medieval-blacksmith-shop.jpg" width="112" alt="Medieval Blacksmith Shop" title="Medieval Blacksmith Shop, 7,659 triangles, glb/medieval-blacksmith-shop.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-castle-fortress?ref=github-low-poly"><img src="thumbs/medieval-castle-fortress.jpg" width="112" alt="Medieval Castle Fortress" title="Medieval Castle Fortress, 9,678 triangles, glb/medieval-castle-fortress.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-castle-gate?ref=github-low-poly"><img src="thumbs/medieval-castle-gate.jpg" width="112" alt="Medieval Castle Gate" title="Medieval Castle Gate, 2,040 triangles, glb/medieval-castle-gate.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-fantasy-inn?ref=github-low-poly"><img src="thumbs/medieval-fantasy-inn.jpg" width="112" alt="Medieval Fantasy Inn" title="Medieval Fantasy Inn, 7,756 triangles, glb/medieval-fantasy-inn.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-farmstead?ref=github-low-poly"><img src="thumbs/medieval-farmstead.jpg" width="112" alt="Medieval Farmstead" title="Medieval Farmstead, 4,162 triangles, glb/medieval-farmstead.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-gold-mine?ref=github-low-poly"><img src="thumbs/medieval-gold-mine.jpg" width="112" alt="Medieval Gold Mine" title="Medieval Gold Mine, 2,294 triangles, glb/medieval-gold-mine.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-harbor-port?ref=github-low-poly"><img src="thumbs/medieval-harbor-port.jpg" width="112" alt="Medieval Harbor Port" title="Medieval Harbor Port, 3,364 triangles, glb/medieval-harbor-port.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-horse-stable?ref=github-low-poly"><img src="thumbs/medieval-horse-stable.jpg" width="112" alt="Medieval Horse Stable" title="Medieval Horse Stable, 6,246 triangles, glb/medieval-horse-stable.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-sawmill?ref=github-low-poly"><img src="thumbs/medieval-sawmill.jpg" width="112" alt="Medieval Sawmill" title="Medieval Sawmill, 4,335 triangles, glb/medieval-sawmill.glb"></a>
<a href="https://mint.gg/free-3d-models/medieval-wooden-gazebo?ref=github-low-poly"><img src="thumbs/medieval-wooden-gazebo.jpg" width="112" alt="Medieval Wooden Gazebo" title="Medieval Wooden Gazebo, 698 triangles, glb/medieval-wooden-gazebo.glb"></a>
<a href="https://mint.gg/free-3d-models/park-restroom-kiosk?ref=github-low-poly"><img src="thumbs/park-restroom-kiosk.jpg" width="112" alt="Park Restroom Kiosk" title="Park Restroom Kiosk, 211 triangles, glb/park-restroom-kiosk.glb"></a>
<a href="https://mint.gg/free-3d-models/round-spaceport-hangar?ref=github-low-poly"><img src="thumbs/round-spaceport-hangar.jpg" width="112" alt="Round Spaceport Hangar" title="Round Spaceport Hangar, 166 triangles, glb/round-spaceport-hangar.glb"></a>
<a href="https://mint.gg/free-3d-models/spaceport-hangar?ref=github-low-poly"><img src="thumbs/spaceport-hangar.jpg" width="112" alt="Spaceport Hangar" title="Spaceport Hangar, 280 triangles, glb/spaceport-hangar.glb"></a>

### Food and drinks

<a href="https://mint.gg/free-3d-models/baguette?ref=github-low-poly"><img src="thumbs/baguette.jpg" width="112" alt="Baguette" title="Baguette, 122 triangles, glb/baguette.glb"></a>
<a href="https://mint.gg/free-3d-models/burger-patty?ref=github-low-poly"><img src="thumbs/burger-patty.jpg" width="112" alt="Burger Patty" title="Burger Patty, 104 triangles, glb/burger-patty.glb"></a>
<a href="https://mint.gg/free-3d-models/chinese-takeout-box?ref=github-low-poly"><img src="thumbs/chinese-takeout-box.jpg" width="112" alt="Chinese Takeout Box" title="Chinese Takeout Box, 162 triangles, glb/chinese-takeout-box.glb"></a>
<a href="https://mint.gg/free-3d-models/cocktail?ref=github-low-poly"><img src="thumbs/cocktail.jpg" width="112" alt="Cocktail" title="Cocktail, 144 triangles, glb/cocktail.glb"></a>
<a href="https://mint.gg/free-3d-models/cooking-oil-bottle?ref=github-low-poly"><img src="thumbs/cooking-oil-bottle.jpg" width="112" alt="Cooking Oil Bottle" title="Cooking Oil Bottle, 96 triangles, glb/cooking-oil-bottle.glb"></a>
<a href="https://mint.gg/free-3d-models/corn-dog?ref=github-low-poly"><img src="thumbs/corn-dog.jpg" width="112" alt="Corn Dog" title="Corn Dog, 64 triangles, glb/corn-dog.glb"></a>
<a href="https://mint.gg/free-3d-models/dango-skewer?ref=github-low-poly"><img src="thumbs/dango-skewer.jpg" width="112" alt="Dango Skewers" title="Dango Skewers, 1,956 triangles, glb/dango-skewer.glb"></a>
<a href="https://mint.gg/free-3d-models/foam-takeout-container?ref=github-low-poly"><img src="thumbs/foam-takeout-container.jpg" width="112" alt="Foam Takeout Container" title="Foam Takeout Container, 152 triangles, glb/foam-takeout-container.glb"></a>
<a href="https://mint.gg/free-3d-models/glass-condiment-bottle?ref=github-low-poly"><img src="thumbs/glass-condiment-bottle.jpg" width="112" alt="Glass Condiment Bottle" title="Glass Condiment Bottle, 100 triangles, glb/glass-condiment-bottle.glb"></a>
<a href="https://mint.gg/free-3d-models/gyoza-dumplings?ref=github-low-poly"><img src="thumbs/gyoza-dumplings.jpg" width="112" alt="Gyoza Dumpling" title="Gyoza Dumpling, 832 triangles, glb/gyoza-dumplings.glb"></a>
<a href="https://mint.gg/free-3d-models/iced-coffee-frappe?ref=github-low-poly"><img src="thumbs/iced-coffee-frappe.jpg" width="112" alt="Iced Coffee Frappe" title="Iced Coffee Frappe, 320 triangles, glb/iced-coffee-frappe.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-chocolate-bar?ref=github-low-poly"><img src="thumbs/low-poly-chocolate-bar.jpg" width="112" alt="Low-Poly Chocolate Bar" title="Low-Poly Chocolate Bar, 436 triangles, glb/low-poly-chocolate-bar.glb"></a>
<a href="https://mint.gg/free-3d-models/onigiri-rice-ball?ref=github-low-poly"><img src="thumbs/onigiri-rice-ball.jpg" width="112" alt="Onigiri Rice Ball" title="Onigiri Rice Ball, 104 triangles, glb/onigiri-rice-ball.glb"></a>
<a href="https://mint.gg/free-3d-models/soy-sauce-dish?ref=github-low-poly"><img src="thumbs/soy-sauce-dish.jpg" width="112" alt="Soy Sauce Dish" title="Soy Sauce Dish, 68 triangles, glb/soy-sauce-dish.glb"></a>
<a href="https://mint.gg/free-3d-models/taco?ref=github-low-poly"><img src="thumbs/taco.jpg" width="112" alt="Taco" title="Taco, 174 triangles, glb/taco.glb"></a>
<a href="https://mint.gg/free-3d-models/udon-noodle-bowl?ref=github-low-poly"><img src="thumbs/udon-noodle-bowl.jpg" width="112" alt="Udon Noodle Bowl" title="Udon Noodle Bowl, 4,244 triangles, glb/udon-noodle-bowl.glb"></a>
<a href="https://mint.gg/free-3d-models/whipped-cream-dollop?ref=github-low-poly"><img src="thumbs/whipped-cream-dollop.jpg" width="112" alt="Whipped Cream Dollop" title="Whipped Cream Dollop, 80 triangles, glb/whipped-cream-dollop.glb"></a>

### Sea life

<a href="https://mint.gg/free-3d-models/armored-catfish?ref=github-low-poly"><img src="thumbs/armored-catfish.jpg" width="112" alt="Armored Catfish" title="Armored Catfish, 1,466 triangles, glb/armored-catfish.glb"></a>
<a href="https://mint.gg/free-3d-models/blobfish?ref=github-low-poly"><img src="thumbs/blobfish.jpg" width="112" alt="Blobfish" title="Blobfish, 1,316 triangles, glb/blobfish.glb"></a>
<a href="https://mint.gg/free-3d-models/cardinalfish?ref=github-low-poly"><img src="thumbs/cardinalfish.jpg" width="112" alt="Cardinalfish" title="Cardinalfish, 1,388 triangles, glb/cardinalfish.glb"></a>
<a href="https://mint.gg/free-3d-models/coral-grouper?ref=github-low-poly"><img src="thumbs/coral-grouper.jpg" width="112" alt="Coral Grouper" title="Coral Grouper, 1,588 triangles, glb/coral-grouper.glb"></a>
<a href="https://mint.gg/free-3d-models/cowfish?ref=github-low-poly"><img src="thumbs/cowfish.jpg" width="112" alt="Longhorn Cowfish" title="Longhorn Cowfish, 1,390 triangles, glb/cowfish.glb"></a>
<a href="https://mint.gg/free-3d-models/flowerhorn-cichlid?ref=github-low-poly"><img src="thumbs/flowerhorn-cichlid.jpg" width="112" alt="Flowerhorn Cichlid" title="Flowerhorn Cichlid, 1,490 triangles, glb/flowerhorn-cichlid.glb"></a>
<a href="https://mint.gg/free-3d-models/humphead-wrasse?ref=github-low-poly"><img src="thumbs/humphead-wrasse.jpg" width="112" alt="Humphead Wrasse" title="Humphead Wrasse, 1,410 triangles, glb/humphead-wrasse.glb"></a>
<a href="https://mint.gg/free-3d-models/mandarinfish?ref=github-low-poly"><img src="thumbs/mandarinfish.jpg" width="112" alt="Mandarinfish" title="Mandarinfish, 1,378 triangles, glb/mandarinfish.glb"></a>
<a href="https://mint.gg/free-3d-models/ocean-sunfish?ref=github-low-poly"><img src="thumbs/ocean-sunfish.jpg" width="112" alt="Ocean Sunfish" title="Ocean Sunfish, 1,430 triangles, glb/ocean-sunfish.glb"></a>
<a href="https://mint.gg/free-3d-models/pirate-fish-bucket?ref=github-low-poly"><img src="thumbs/pirate-fish-bucket.jpg" width="112" alt="Wooden Fish Bucket" title="Wooden Fish Bucket, 3,860 triangles, glb/pirate-fish-bucket.glb"></a>
<a href="https://mint.gg/free-3d-models/royal-gramma?ref=github-low-poly"><img src="thumbs/royal-gramma.jpg" width="112" alt="Royal Gramma" title="Royal Gramma, 1,378 triangles, glb/royal-gramma.glb"></a>
<a href="https://mint.gg/free-3d-models/turbot?ref=github-low-poly"><img src="thumbs/turbot.jpg" width="112" alt="Turbot Fish" title="Turbot Fish, 1,626 triangles, glb/turbot.glb"></a>
<a href="https://mint.gg/free-3d-models/yellow-tang?ref=github-low-poly"><img src="thumbs/yellow-tang.jpg" width="112" alt="Yellow Tang" title="Yellow Tang, 1,342 triangles, glb/yellow-tang.glb"></a>

### Christmas and winter holiday

<a href="https://mint.gg/free-3d-models/christmas-advent-wreath?ref=github-low-poly"><img src="thumbs/christmas-advent-wreath.jpg" width="112" alt="Christmas Advent Wreath" title="Christmas Advent Wreath, 828 triangles, glb/christmas-advent-wreath.glb"></a>
<a href="https://mint.gg/free-3d-models/christmas-pine-wreath?ref=github-low-poly"><img src="thumbs/christmas-pine-wreath.jpg" width="112" alt="Christmas Pine Wreath" title="Christmas Pine Wreath, 288 triangles, glb/christmas-pine-wreath.glb"></a>
<a href="https://mint.gg/free-3d-models/christmas-reindeer-figure?ref=github-low-poly"><img src="thumbs/christmas-reindeer-figure.jpg" width="112" alt="Christmas Reindeer Figure" title="Christmas Reindeer Figure, 870 triangles, glb/christmas-reindeer-figure.glb"></a>
<a href="https://mint.gg/free-3d-models/christmas-stocking-candy-cane?ref=github-low-poly"><img src="thumbs/christmas-stocking-candy-cane.jpg" width="112" alt="Christmas Stocking with Candy Cane" title="Christmas Stocking with Candy Cane, 252 triangles, glb/christmas-stocking-candy-cane.glb"></a>
<a href="https://mint.gg/free-3d-models/festivus-pole?ref=github-low-poly"><img src="thumbs/festivus-pole.jpg" width="112" alt="Festivus Pole" title="Festivus Pole, 62 triangles, glb/festivus-pole.glb"></a>
<a href="https://mint.gg/free-3d-models/gingerbread-woman-cookie?ref=github-low-poly"><img src="thumbs/gingerbread-woman-cookie.jpg" width="112" alt="Gingerbread Woman Cookie" title="Gingerbread Woman Cookie, 220 triangles, glb/gingerbread-woman-cookie.glb"></a>
<a href="https://mint.gg/free-3d-models/hanukkah-dreidel?ref=github-low-poly"><img src="thumbs/hanukkah-dreidel.jpg" width="112" alt="Hanukkah Dreidel" title="Hanukkah Dreidel, 44 triangles, glb/hanukkah-dreidel.glb"></a>
<a href="https://mint.gg/free-3d-models/holiday-nutcracker-soldier?ref=github-low-poly"><img src="thumbs/holiday-nutcracker-soldier.jpg" width="112" alt="Holiday Nutcracker Soldier" title="Holiday Nutcracker Soldier, 812 triangles, glb/holiday-nutcracker-soldier.glb"></a>
<a href="https://mint.gg/free-3d-models/kwanzaa-kinara-candelabra?ref=github-low-poly"><img src="thumbs/kwanzaa-kinara-candelabra.jpg" width="112" alt="Kwanzaa Kinara Candelabra" title="Kwanzaa Kinara Candelabra, 838 triangles, glb/kwanzaa-kinara-candelabra.glb"></a>
<a href="https://mint.gg/free-3d-models/snowman-with-top-hat?ref=github-low-poly"><img src="thumbs/snowman-with-top-hat.jpg" width="112" alt="Snowman with Top Hat" title="Snowman with Top Hat, 555 triangles, glb/snowman-with-top-hat.glb"></a>
<a href="https://mint.gg/free-3d-models/snowy-decorated-christmas-tree?ref=github-low-poly"><img src="thumbs/snowy-decorated-christmas-tree.jpg" width="112" alt="Snowy Decorated Christmas Tree" title="Snowy Decorated Christmas Tree, 810 triangles, glb/snowy-decorated-christmas-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/wooden-winter-sled?ref=github-low-poly"><img src="thumbs/wooden-winter-sled.jpg" width="112" alt="Wooden Winter Sled" title="Wooden Winter Sled, 204 triangles, glb/wooden-winter-sled.glb"></a>

### Trees

<a href="https://mint.gg/free-3d-models/alien-tree?ref=github-low-poly"><img src="thumbs/alien-tree.jpg" width="112" alt="Alien Tree" title="Alien Tree, 2,428 triangles, glb/alien-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-autumn-forest-tree?ref=github-low-poly"><img src="thumbs/low-poly-autumn-forest-tree.jpg" width="112" alt="Low-Poly Autumn Forest Tree" title="Low-Poly Autumn Forest Tree, 402 triangles, glb/low-poly-autumn-forest-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-autumn-oak-tree?ref=github-low-poly"><img src="thumbs/low-poly-autumn-oak-tree.jpg" width="112" alt="Low-Poly Autumn Oak Tree" title="Low-Poly Autumn Oak Tree, 196 triangles, glb/low-poly-autumn-oak-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-conifer-cone-tree?ref=github-low-poly"><img src="thumbs/low-poly-conifer-cone-tree.jpg" width="112" alt="Low-Poly Conifer Cone Tree" title="Low-Poly Conifer Cone Tree, 132 triangles, glb/low-poly-conifer-cone-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-curved-palm-tree?ref=github-low-poly"><img src="thumbs/low-poly-curved-palm-tree.jpg" width="112" alt="Low-Poly Curved Palm Tree" title="Low-Poly Curved Palm Tree, 200 triangles, glb/low-poly-curved-palm-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-game-oak-tree?ref=github-low-poly"><img src="thumbs/low-poly-game-oak-tree.jpg" width="112" alt="Low-Poly Game Oak Tree" title="Low-Poly Game Oak Tree, 196 triangles, glb/low-poly-game-oak-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-game-pine-tree?ref=github-low-poly"><img src="thumbs/low-poly-game-pine-tree.jpg" width="112" alt="Low-Poly Game Pine Tree" title="Low-Poly Game Pine Tree, 230 triangles, glb/low-poly-game-pine-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-round-pine-tree?ref=github-low-poly"><img src="thumbs/low-poly-round-pine-tree.jpg" width="112" alt="Low-Poly Round Pine Tree" title="Low-Poly Round Pine Tree, 204 triangles, glb/low-poly-round-pine-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-savanna-acacia-tree?ref=github-low-poly"><img src="thumbs/low-poly-savanna-acacia-tree.jpg" width="112" alt="Low-Poly Savanna Acacia Tree" title="Low-Poly Savanna Acacia Tree, 215 triangles, glb/low-poly-savanna-acacia-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-tall-palm-tree?ref=github-low-poly"><img src="thumbs/low-poly-tall-palm-tree.jpg" width="112" alt="Low-Poly Tall Palm Tree" title="Low-Poly Tall Palm Tree, 336 triangles, glb/low-poly-tall-palm-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-tall-pine-tree?ref=github-low-poly"><img src="thumbs/low-poly-tall-pine-tree.jpg" width="112" alt="Low-Poly Tall Pine Tree" title="Low-Poly Tall Pine Tree, 134 triangles, glb/low-poly-tall-pine-tree.glb"></a>
<a href="https://mint.gg/free-3d-models/twisted-tree?ref=github-low-poly"><img src="thumbs/twisted-tree.jpg" width="112" alt="Twisted Tree" title="Twisted Tree, 9,564 triangles, glb/twisted-tree.glb"></a>

### Trains and public transport

<a href="https://mint.gg/free-3d-models/classic-streetcar-tram?ref=github-low-poly"><img src="thumbs/classic-streetcar-tram.jpg" width="112" alt="Classic Streetcar Tram" title="Classic Streetcar Tram, 1,648 triangles, glb/classic-streetcar-tram.glb"></a>
<a href="https://mint.gg/free-3d-models/diesel-freight-locomotive?ref=github-low-poly"><img src="thumbs/diesel-freight-locomotive.jpg" width="112" alt="Diesel Freight Locomotive" title="Diesel Freight Locomotive, 1,742 triangles, glb/diesel-freight-locomotive.glb"></a>
<a href="https://mint.gg/free-3d-models/electric-bullet-train?ref=github-low-poly"><img src="thumbs/electric-bullet-train.jpg" width="112" alt="Electric Bullet Train" title="Electric Bullet Train, 1,261 triangles, glb/electric-bullet-train.glb"></a>
<a href="https://mint.gg/free-3d-models/gondola-rail-car?ref=github-low-poly"><img src="thumbs/gondola-rail-car.jpg" width="112" alt="Ore Gondola Rail Car" title="Ore Gondola Rail Car, 1,184 triangles, glb/gondola-rail-car.glb"></a>
<a href="https://mint.gg/free-3d-models/holiday-steam-locomotive?ref=github-low-poly"><img src="thumbs/holiday-steam-locomotive.jpg" width="112" alt="Holiday Steam Locomotive Train" title="Holiday Steam Locomotive Train, 740 triangles, glb/holiday-steam-locomotive.glb"></a>
<a href="https://mint.gg/free-3d-models/modern-city-tram?ref=github-low-poly"><img src="thumbs/modern-city-tram.jpg" width="112" alt="Modern City Tram" title="Modern City Tram, 1,498 triangles, glb/modern-city-tram.glb"></a>
<a href="https://mint.gg/free-3d-models/rail-coal-car?ref=github-low-poly"><img src="thumbs/rail-coal-car.jpg" width="112" alt="Rail Coal Car" title="Rail Coal Car, 1,184 triangles, glb/rail-coal-car.glb"></a>
<a href="https://mint.gg/free-3d-models/rail-tank-car?ref=github-low-poly"><img src="thumbs/rail-tank-car.jpg" width="112" alt="Rail Tank Car" title="Rail Tank Car, 1,146 triangles, glb/rail-tank-car.glb"></a>
<a href="https://mint.gg/free-3d-models/steam-locomotive-train?ref=github-low-poly"><img src="thumbs/steam-locomotive-train.jpg" width="112" alt="Steam Locomotive Train" title="Steam Locomotive Train, 1,666 triangles, glb/steam-locomotive-train.glb"></a>
<a href="https://mint.gg/free-3d-models/steam-train-coal-tender?ref=github-low-poly"><img src="thumbs/steam-train-coal-tender.jpg" width="112" alt="Steam Train Coal Tender" title="Steam Train Coal Tender, 320 triangles, glb/steam-train-coal-tender.glb"></a>
<a href="https://mint.gg/free-3d-models/vintage-steam-locomotive?ref=github-low-poly"><img src="thumbs/vintage-steam-locomotive.jpg" width="112" alt="Vintage Steam Locomotive" title="Vintage Steam Locomotive, 1,542 triangles, glb/vintage-steam-locomotive.glb"></a>

### Cars and road vehicles

<a href="https://mint.gg/free-3d-models/driver-go-kart?ref=github-low-poly"><img src="thumbs/driver-go-kart.jpg" width="112" alt="Go-Kart with Driver" title="Go-Kart with Driver, 2,884 triangles, glb/driver-go-kart.glb"></a>
<a href="https://mint.gg/free-3d-models/flatbed-delivery-van?ref=github-low-poly"><img src="thumbs/flatbed-delivery-van.jpg" width="112" alt="Flatbed Delivery Van" title="Flatbed Delivery Van, 2,574 triangles, glb/flatbed-delivery-van.glb"></a>
<a href="https://mint.gg/free-3d-models/flatbed-hauler?ref=github-low-poly"><img src="thumbs/flatbed-hauler.jpg" width="112" alt="Flatbed Hauler" title="Flatbed Hauler, 2,488 triangles, glb/flatbed-hauler.glb"></a>
<a href="https://mint.gg/free-3d-models/front-loader-tractor?ref=github-low-poly"><img src="thumbs/front-loader-tractor.jpg" width="112" alt="Front Loader Tractor" title="Front Loader Tractor, 2,646 triangles, glb/front-loader-tractor.glb"></a>
<a href="https://mint.gg/free-3d-models/futuristic-track-car?ref=github-low-poly"><img src="thumbs/futuristic-track-car.jpg" width="112" alt="Futuristic Track Car" title="Futuristic Track Car, 2,068 triangles, glb/futuristic-track-car.glb"></a>
<a href="https://mint.gg/free-3d-models/luxury-suv?ref=github-low-poly"><img src="thumbs/luxury-suv.jpg" width="112" alt="Luxury SUV" title="Luxury SUV, 2,086 triangles, glb/luxury-suv.glb"></a>
<a href="https://mint.gg/free-3d-models/open-wheel-race-car?ref=github-low-poly"><img src="thumbs/open-wheel-race-car.jpg" width="112" alt="Open Wheel Race Car" title="Open Wheel Race Car, 1,952 triangles, glb/open-wheel-race-car.glb"></a>
<a href="https://mint.gg/free-3d-models/refuse-collection-truck?ref=github-low-poly"><img src="thumbs/refuse-collection-truck.jpg" width="112" alt="Refuse Collection Truck" title="Refuse Collection Truck, 3,124 triangles, glb/refuse-collection-truck.glb"></a>
<a href="https://mint.gg/free-3d-models/spoiler-sport-sedan?ref=github-low-poly"><img src="thumbs/spoiler-sport-sedan.jpg" width="112" alt="Sport Sedan with Spoiler" title="Sport Sedan with Spoiler, 2,088 triangles, glb/spoiler-sport-sedan.glb"></a>
<a href="https://mint.gg/free-3d-models/sport-hatchback?ref=github-low-poly"><img src="thumbs/sport-hatchback.jpg" width="112" alt="Sport Hatchback" title="Sport Hatchback, 2,088 triangles, glb/sport-hatchback.glb"></a>

### Kitchen and tableware

<a href="https://mint.gg/free-3d-models/bamboo-steamer?ref=github-low-poly"><img src="thumbs/bamboo-steamer.jpg" width="112" alt="Bamboo Steamer Basket" title="Bamboo Steamer Basket, 492 triangles, glb/bamboo-steamer.glb"></a>
<a href="https://mint.gg/free-3d-models/cake-server?ref=github-low-poly"><img src="thumbs/cake-server.jpg" width="112" alt="Cake Server Spatula" title="Cake Server Spatula, 36 triangles, glb/cake-server.glb"></a>
<a href="https://mint.gg/free-3d-models/carving-fork?ref=github-low-poly"><img src="thumbs/carving-fork.jpg" width="112" alt="Two-Prong Carving Fork" title="Two-Prong Carving Fork, 36 triangles, glb/carving-fork.glb"></a>
<a href="https://mint.gg/free-3d-models/cheese-slicer?ref=github-low-poly"><img src="thumbs/cheese-slicer.jpg" width="112" alt="Kitchen Cheese Slicer" title="Kitchen Cheese Slicer, 44 triangles, glb/cheese-slicer.glb"></a>
<a href="https://mint.gg/free-3d-models/cookie-cutter?ref=github-low-poly"><img src="thumbs/cookie-cutter.jpg" width="112" alt="Star Cookie Cutter" title="Star Cookie Cutter, 136 triangles, glb/cookie-cutter.glb"></a>
<a href="https://mint.gg/free-3d-models/egg-cup?ref=github-low-poly"><img src="thumbs/egg-cup.jpg" width="112" alt="Ceramic Egg Cup" title="Ceramic Egg Cup, 84 triangles, glb/egg-cup.glb"></a>
<a href="https://mint.gg/free-3d-models/meat-tenderizer?ref=github-low-poly"><img src="thumbs/meat-tenderizer.jpg" width="112" alt="Meat Tenderizer Mallet" title="Meat Tenderizer Mallet, 322 triangles, glb/meat-tenderizer.glb"></a>
<a href="https://mint.gg/free-3d-models/pizza-cutter?ref=github-low-poly"><img src="thumbs/pizza-cutter.jpg" width="112" alt="Pizza Cutter" title="Pizza Cutter, 96 triangles, glb/pizza-cutter.glb"></a>
<a href="https://mint.gg/free-3d-models/soy-sauce-dipping-dish?ref=github-low-poly"><img src="thumbs/soy-sauce-dipping-dish.jpg" width="112" alt="Soy Sauce Dipping Dish" title="Soy Sauce Dipping Dish, 68 triangles, glb/soy-sauce-dipping-dish.glb"></a>
<a href="https://mint.gg/free-3d-models/spice-shaker-jar?ref=github-low-poly"><img src="thumbs/spice-shaker-jar.jpg" width="112" alt="Spice Shaker Jar" title="Spice Shaker Jar, 116 triangles, glb/spice-shaker-jar.glb"></a>

### Street and city props

<a href="https://mint.gg/free-3d-models/hanging-traffic-light?ref=github-low-poly"><img src="thumbs/hanging-traffic-light.jpg" width="112" alt="Hanging Traffic Light" title="Hanging Traffic Light, 230 triangles, glb/hanging-traffic-light.glb"></a>
<a href="https://mint.gg/free-3d-models/highway-sign?ref=github-low-poly"><img src="thumbs/highway-sign.jpg" width="112" alt="Highway Sign" title="Highway Sign, 180 triangles, glb/highway-sign.glb"></a>
<a href="https://mint.gg/free-3d-models/hot-dog-stand?ref=github-low-poly"><img src="thumbs/hot-dog-stand.jpg" width="112" alt="Hot Dog Stand" title="Hot Dog Stand, 380 triangles, glb/hot-dog-stand.glb"></a>
<a href="https://mint.gg/free-3d-models/information-booth?ref=github-low-poly"><img src="thumbs/information-booth.jpg" width="112" alt="Information Booth" title="Information Booth, 212 triangles, glb/information-booth.glb"></a>
<a href="https://mint.gg/free-3d-models/shopping-basket?ref=github-low-poly"><img src="thumbs/shopping-basket.jpg" width="112" alt="Shopping Basket" title="Shopping Basket, 296 triangles, glb/shopping-basket.glb"></a>
<a href="https://mint.gg/free-3d-models/street-name-sign?ref=github-low-poly"><img src="thumbs/street-name-sign.jpg" width="112" alt="Street Name Sign" title="Street Name Sign, 154 triangles, glb/street-name-sign.glb"></a>
<a href="https://mint.gg/free-3d-models/street-traffic-light?ref=github-low-poly"><img src="thumbs/street-traffic-light.jpg" width="112" alt="Street Traffic Light" title="Street Traffic Light, 212 triangles, glb/street-traffic-light.glb"></a>
<a href="https://mint.gg/free-3d-models/utility-pole?ref=github-low-poly"><img src="thumbs/utility-pole.jpg" width="112" alt="Utility Pole" title="Utility Pole, 416 triangles, glb/utility-pole.glb"></a>
<a href="https://mint.gg/free-3d-models/warning-road-sign?ref=github-low-poly"><img src="thumbs/warning-road-sign.jpg" width="112" alt="Warning Road Sign" title="Warning Road Sign, 104 triangles, glb/warning-road-sign.glb"></a>
<a href="https://mint.gg/free-3d-models/wooden-signpost?ref=github-low-poly"><img src="thumbs/wooden-signpost.jpg" width="112" alt="Wooden Directional Signpost" title="Wooden Directional Signpost, 44 triangles, glb/wooden-signpost.glb"></a>

### Farm animals

<a href="https://mint.gg/free-3d-models/low-poly-alpaca?ref=github-low-poly"><img src="thumbs/low-poly-alpaca.jpg" width="112" alt="Low-Poly Alpaca" title="Low-Poly Alpaca, 2,060 triangles, glb/low-poly-alpaca.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-dairy-cow?ref=github-low-poly"><img src="thumbs/low-poly-dairy-cow.jpg" width="112" alt="Low-Poly Brown Cow" title="Low-Poly Brown Cow, 2,450 triangles, glb/low-poly-dairy-cow.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-donkey?ref=github-low-poly"><img src="thumbs/low-poly-donkey.jpg" width="112" alt="Low-Poly Donkey" title="Low-Poly Donkey, 2,000 triangles, glb/low-poly-donkey.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-farm-bull?ref=github-low-poly"><img src="thumbs/low-poly-farm-bull.jpg" width="112" alt="Low-Poly Farm Bull" title="Low-Poly Farm Bull, 2,418 triangles, glb/low-poly-farm-bull.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-farm-pig?ref=github-low-poly"><img src="thumbs/low-poly-farm-pig.jpg" width="112" alt="Low-Poly Farm Pig" title="Low-Poly Farm Pig, 562 triangles, glb/low-poly-farm-pig.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-llama?ref=github-low-poly"><img src="thumbs/low-poly-llama.jpg" width="112" alt="Low-Poly Llama" title="Low-Poly Llama, 661 triangles, glb/low-poly-llama.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-white-horse?ref=github-low-poly"><img src="thumbs/low-poly-white-horse.jpg" width="112" alt="Low-Poly White Horse" title="Low-Poly White Horse, 2,182 triangles, glb/low-poly-white-horse.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-woolly-sheep?ref=github-low-poly"><img src="thumbs/low-poly-woolly-sheep.jpg" width="112" alt="Low-Poly Woolly Sheep" title="Low-Poly Woolly Sheep, 610 triangles, glb/low-poly-woolly-sheep.glb"></a>

### Hand and power tools

<a href="https://mint.gg/free-3d-models/gear-cog?ref=github-low-poly"><img src="thumbs/gear-cog.jpg" width="112" alt="Mechanical Gear Cog" title="Mechanical Gear Cog, 160 triangles, glb/gear-cog.glb"></a>
<a href="https://mint.gg/free-3d-models/saw-blade?ref=github-low-poly"><img src="thumbs/saw-blade.jpg" width="112" alt="Circular Saw Blade" title="Circular Saw Blade, 128 triangles, glb/saw-blade.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-camp-axe?ref=github-low-poly"><img src="thumbs/survival-camp-axe.jpg" width="112" alt="Low-Poly Camp Axe" title="Low-Poly Camp Axe, 236 triangles, glb/survival-camp-axe.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-camping-shovel?ref=github-low-poly"><img src="thumbs/survival-camping-shovel.jpg" width="112" alt="Low-Poly Camping Shovel" title="Low-Poly Camping Shovel, 322 triangles, glb/survival-camping-shovel.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-flashlight?ref=github-low-poly"><img src="thumbs/survival-flashlight.jpg" width="112" alt="Low-Poly Camping Flashlight" title="Low-Poly Camping Flashlight, 610 triangles, glb/survival-flashlight.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-gas-can?ref=github-low-poly"><img src="thumbs/survival-gas-can.jpg" width="112" alt="Low-Poly Red Gas Can" title="Low-Poly Red Gas Can, 788 triangles, glb/survival-gas-can.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-pocket-compass?ref=github-low-poly"><img src="thumbs/survival-pocket-compass.jpg" width="112" alt="Low-Poly Pocket Compass" title="Low-Poly Pocket Compass, 656 triangles, glb/survival-pocket-compass.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-utility-knife?ref=github-low-poly"><img src="thumbs/survival-utility-knife.jpg" width="112" alt="Low-Poly Survival Knife" title="Low-Poly Survival Knife, 450 triangles, glb/survival-utility-knife.glb"></a>

### Toys and games

<a href="https://mint.gg/free-3d-models/arcade-basketball-game?ref=github-low-poly"><img src="thumbs/arcade-basketball-game.jpg" width="112" alt="Arcade Basketball Game" title="Arcade Basketball Game, 526 triangles, glb/arcade-basketball-game.glb"></a>
<a href="https://mint.gg/free-3d-models/arcade-cabinet?ref=github-low-poly"><img src="thumbs/arcade-cabinet.jpg" width="112" alt="Arcade Machine" title="Arcade Machine, 392 triangles, glb/arcade-cabinet.glb"></a>
<a href="https://mint.gg/free-3d-models/arcade-dance-machine?ref=github-low-poly"><img src="thumbs/arcade-dance-machine.jpg" width="112" alt="Arcade Dance Machine" title="Arcade Dance Machine, 654 triangles, glb/arcade-dance-machine.glb"></a>
<a href="https://mint.gg/free-3d-models/arcade-slot-machine?ref=github-low-poly"><img src="thumbs/arcade-slot-machine.jpg" width="112" alt="Arcade Slot Machine" title="Arcade Slot Machine, 626 triangles, glb/arcade-slot-machine.glb"></a>
<a href="https://mint.gg/free-3d-models/arcade-ticket-machine?ref=github-low-poly"><img src="thumbs/arcade-ticket-machine.jpg" width="112" alt="Arcade Ticket Machine" title="Arcade Ticket Machine, 277 triangles, glb/arcade-ticket-machine.glb"></a>
<a href="https://mint.gg/free-3d-models/capsule-toy-machine?ref=github-low-poly"><img src="thumbs/capsule-toy-machine.jpg" width="112" alt="Capsule Toy Machine" title="Capsule Toy Machine, 744 triangles, glb/capsule-toy-machine.glb"></a>
<a href="https://mint.gg/free-3d-models/carnival-prize-wheel?ref=github-low-poly"><img src="thumbs/carnival-prize-wheel.jpg" width="112" alt="Carnival Prize Wheel" title="Carnival Prize Wheel, 224 triangles, glb/carnival-prize-wheel.glb"></a>
<a href="https://mint.gg/free-3d-models/prize-wheel?ref=github-low-poly"><img src="thumbs/prize-wheel.jpg" width="112" alt="Prize Wheel" title="Prize Wheel, 224 triangles, glb/prize-wheel.glb"></a>

### Dinosaurs and prehistoric animals

<a href="https://mint.gg/free-3d-models/cute-low-poly-dinosaur?ref=github-low-poly"><img src="thumbs/cute-low-poly-dinosaur.jpg" width="112" alt="Cute Horned Dino Monster" title="Cute Horned Dino Monster, 5,414 triangles, glb/cute-low-poly-dinosaur.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-apatosaurus-dinosaur?ref=github-low-poly"><img src="thumbs/low-poly-apatosaurus-dinosaur.jpg" width="112" alt="Low-Poly Apatosaurus Dinosaur" title="Low-Poly Apatosaurus Dinosaur, 1,438 triangles, glb/low-poly-apatosaurus-dinosaur.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-parasaurolophus?ref=github-low-poly"><img src="thumbs/low-poly-parasaurolophus.jpg" width="112" alt="Low-Poly Parasaurolophus" title="Low-Poly Parasaurolophus, 1,412 triangles, glb/low-poly-parasaurolophus.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-stegosaurus-dinosaur?ref=github-low-poly"><img src="thumbs/low-poly-stegosaurus-dinosaur.jpg" width="112" alt="Low-Poly Stegosaurus Dinosaur" title="Low-Poly Stegosaurus Dinosaur, 2,282 triangles, glb/low-poly-stegosaurus-dinosaur.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-t-rex-dinosaur?ref=github-low-poly"><img src="thumbs/low-poly-t-rex-dinosaur.jpg" width="112" alt="Low-Poly T-Rex Dinosaur" title="Low-Poly T-Rex Dinosaur, 1,820 triangles, glb/low-poly-t-rex-dinosaur.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-triceratops-dinosaur?ref=github-low-poly"><img src="thumbs/low-poly-triceratops-dinosaur.jpg" width="112" alt="Low-Poly Triceratops Dinosaur" title="Low-Poly Triceratops Dinosaur, 1,332 triangles, glb/low-poly-triceratops-dinosaur.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-velociraptor-dinosaur?ref=github-low-poly"><img src="thumbs/low-poly-velociraptor-dinosaur.jpg" width="112" alt="Low-Poly Velociraptor Dinosaur" title="Low-Poly Velociraptor Dinosaur, 1,248 triangles, glb/low-poly-velociraptor-dinosaur.glb"></a>

### Wild animals

<a href="https://mint.gg/free-3d-models/low-poly-cave-bat?ref=github-low-poly"><img src="thumbs/low-poly-cave-bat.jpg" width="112" alt="Low-Poly Cave Bat" title="Low-Poly Cave Bat, 1,046 triangles, glb/low-poly-cave-bat.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-deer-doe?ref=github-low-poly"><img src="thumbs/low-poly-deer-doe.jpg" width="112" alt="Low-Poly Deer" title="Low-Poly Deer, 2,096 triangles, glb/low-poly-deer-doe.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-gray-wolf?ref=github-low-poly"><img src="thumbs/low-poly-gray-wolf.jpg" width="112" alt="Low-Poly Gray Wolf" title="Low-Poly Gray Wolf, 1,962 triangles, glb/low-poly-gray-wolf.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-poison-dart-frog?ref=github-low-poly"><img src="thumbs/low-poly-poison-dart-frog.jpg" width="112" alt="Low-Poly Yellow Poison Dart Frog" title="Low-Poly Yellow Poison Dart Frog, 5,016 triangles, glb/low-poly-poison-dart-frog.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-red-fox?ref=github-low-poly"><img src="thumbs/low-poly-red-fox.jpg" width="112" alt="Low-Poly Red Fox" title="Low-Poly Red Fox, 1,848 triangles, glb/low-poly-red-fox.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-zebra?ref=github-low-poly"><img src="thumbs/low-poly-zebra.jpg" width="112" alt="Low-Poly Zebra" title="Low-Poly Zebra, 1,354 triangles, glb/low-poly-zebra.glb"></a>

### Sports equipment

<a href="https://mint.gg/free-3d-models/basketball-arcade-machine?ref=github-low-poly"><img src="thumbs/basketball-arcade-machine.jpg" width="112" alt="Basketball Arcade Machine" title="Basketball Arcade Machine, 526 triangles, glb/basketball-arcade-machine.glb"></a>
<a href="https://mint.gg/free-3d-models/checkered-flag?ref=github-low-poly"><img src="thumbs/checkered-flag.jpg" width="112" alt="Racing Checkered Flag" title="Racing Checkered Flag, 184 triangles, glb/checkered-flag.glb"></a>
<a href="https://mint.gg/free-3d-models/golf-putter?ref=github-low-poly"><img src="thumbs/golf-putter.jpg" width="112" alt="Golf Putter" title="Golf Putter, 112 triangles, glb/golf-putter.glb"></a>
<a href="https://mint.gg/free-3d-models/skateboard-grind-rail?ref=github-low-poly"><img src="thumbs/skateboard-grind-rail.jpg" width="112" alt="Skateboard Grind Rail" title="Skateboard Grind Rail, 150 triangles, glb/skateboard-grind-rail.glb"></a>
<a href="https://mint.gg/free-3d-models/skateboard-pyramid-ramp?ref=github-low-poly"><img src="thumbs/skateboard-pyramid-ramp.jpg" width="112" alt="Skateboard Pyramid Ramp" title="Skateboard Pyramid Ramp, 124 triangles, glb/skateboard-pyramid-ramp.glb"></a>

### Boats and ships

<a href="https://mint.gg/free-3d-models/log-flume-boat?ref=github-low-poly"><img src="thumbs/log-flume-boat.jpg" width="112" alt="Log Flume Boat" title="Log Flume Boat, 219 triangles, glb/log-flume-boat.glb"></a>
<a href="https://mint.gg/free-3d-models/pirate-rowboat?ref=github-low-poly"><img src="thumbs/pirate-rowboat.jpg" width="112" alt="Pirate Rowboat" title="Pirate Rowboat, 174 triangles, glb/pirate-rowboat.glb"></a>
<a href="https://mint.gg/free-3d-models/shipwreck?ref=github-low-poly"><img src="thumbs/shipwreck.jpg" width="112" alt="Shipwreck" title="Shipwreck, 2,282 triangles, glb/shipwreck.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-wooden-raft?ref=github-low-poly"><img src="thumbs/survival-wooden-raft.jpg" width="112" alt="Low-Poly Inflatable Raft" title="Low-Poly Inflatable Raft, 1,036 triangles, glb/survival-wooden-raft.glb"></a>

### Camping and survival gear

<a href="https://mint.gg/free-3d-models/bear-trap?ref=github-low-poly"><img src="thumbs/bear-trap.jpg" width="112" alt="Bear Trap" title="Bear Trap, 608 triangles, glb/bear-trap.glb"></a>
<a href="https://mint.gg/free-3d-models/flare-gun?ref=github-low-poly"><img src="thumbs/flare-gun.jpg" width="112" alt="Survival Flare Gun" title="Survival Flare Gun, 540 triangles, glb/flare-gun.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-camping-tent?ref=github-low-poly"><img src="thumbs/survival-camping-tent.jpg" width="112" alt="Low-Poly Camping Tent" title="Low-Poly Camping Tent, 784 triangles, glb/survival-camping-tent.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-hiking-backpack?ref=github-low-poly"><img src="thumbs/survival-hiking-backpack.jpg" width="112" alt="Low-Poly Hiking Backpack" title="Low-Poly Hiking Backpack, 1,748 triangles, glb/survival-hiking-backpack.glb"></a>

### Construction and industrial

<a href="https://mint.gg/free-3d-models/factory-smokestack?ref=github-low-poly"><img src="thumbs/factory-smokestack.jpg" width="112" alt="Factory Smokestack" title="Factory Smokestack, 160 triangles, glb/factory-smokestack.glb"></a>
<a href="https://mint.gg/free-3d-models/industrial-robotic-arm?ref=github-low-poly"><img src="thumbs/industrial-robotic-arm.jpg" width="112" alt="Industrial Robotic Arm" title="Industrial Robotic Arm, 472 triangles, glb/industrial-robotic-arm.glb"></a>
<a href="https://mint.gg/free-3d-models/industrial-storage-tank?ref=github-low-poly"><img src="thumbs/industrial-storage-tank.jpg" width="112" alt="Industrial Storage Tank" title="Industrial Storage Tank, 566 triangles, glb/industrial-storage-tank.glb"></a>
<a href="https://mint.gg/free-3d-models/industrial-warning-beacon?ref=github-low-poly"><img src="thumbs/industrial-warning-beacon.jpg" width="112" alt="Industrial Warning Beacon" title="Industrial Warning Beacon, 154 triangles, glb/industrial-warning-beacon.glb"></a>

### Electronics and gadgets

<a href="https://mint.gg/free-3d-models/bottle-return-machine?ref=github-low-poly"><img src="thumbs/bottle-return-machine.jpg" width="112" alt="Bottle Return Machine" title="Bottle Return Machine, 350 triangles, glb/bottle-return-machine.glb"></a>
<a href="https://mint.gg/free-3d-models/dance-arcade-machine?ref=github-low-poly"><img src="thumbs/dance-arcade-machine.jpg" width="112" alt="Dance Arcade Machine" title="Dance Arcade Machine, 654 triangles, glb/dance-arcade-machine.glb"></a>
<a href="https://mint.gg/free-3d-models/self-checkout-machine?ref=github-low-poly"><img src="thumbs/self-checkout-machine.jpg" width="112" alt="Self-Checkout Machine" title="Self-Checkout Machine, 512 triangles, glb/self-checkout-machine.glb"></a>
<a href="https://mint.gg/free-3d-models/survival-walkie-talkie?ref=github-low-poly"><img src="thumbs/survival-walkie-talkie.jpg" width="112" alt="Low-Poly Portable Radio" title="Low-Poly Portable Radio, 481 triangles, glb/survival-walkie-talkie.glb"></a>

### Pets

<a href="https://mint.gg/free-3d-models/low-poly-pug-dog?ref=github-low-poly"><img src="thumbs/low-poly-pug-dog.jpg" width="112" alt="Low-Poly Pug Dog" title="Low-Poly Pug Dog, 644 triangles, glb/low-poly-pug-dog.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-shiba-inu?ref=github-low-poly"><img src="thumbs/low-poly-shiba-inu.jpg" width="112" alt="Low-Poly Shiba Inu" title="Low-Poly Shiba Inu, 1,950 triangles, glb/low-poly-shiba-inu.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-siberian-husky?ref=github-low-poly"><img src="thumbs/low-poly-siberian-husky.jpg" width="112" alt="Low-Poly Siberian Husky" title="Low-Poly Siberian Husky, 1,920 triangles, glb/low-poly-siberian-husky.glb"></a>
<a href="https://mint.gg/free-3d-models/low-poly-tabby-cat-monster?ref=github-low-poly"><img src="thumbs/low-poly-tabby-cat-monster.jpg" width="112" alt="Low-Poly Cartoon Cat Monster" title="Low-Poly Cartoon Cat Monster, 1,772 triangles, glb/low-poly-tabby-cat-monster.glb"></a>

### Space and astronomy

<a href="https://mint.gg/free-3d-models/space-cargo-craft?ref=github-low-poly"><img src="thumbs/space-cargo-craft.jpg" width="112" alt="Space Cargo Craft" title="Space Cargo Craft, 264 triangles, glb/space-cargo-craft.glb"></a>
<a href="https://mint.gg/free-3d-models/space-mining-craft?ref=github-low-poly"><img src="thumbs/space-mining-craft.jpg" width="112" alt="Space Mining Craft" title="Space Mining Craft, 384 triangles, glb/space-mining-craft.glb"></a>
<a href="https://mint.gg/free-3d-models/space-racer-craft?ref=github-low-poly"><img src="thumbs/space-racer-craft.jpg" width="112" alt="Space Racer Craft" title="Space Racer Craft, 280 triangles, glb/space-racer-craft.glb"></a>
<a href="https://mint.gg/free-3d-models/space-speeder-craft?ref=github-low-poly"><img src="thumbs/space-speeder-craft.jpg" width="112" alt="Space Speeder Craft" title="Space Speeder Craft, 280 triangles, glb/space-speeder-craft.glb"></a>

### Medical and science lab

<a href="https://mint.gg/free-3d-models/medical-forearm-crutch?ref=github-low-poly"><img src="thumbs/medical-forearm-crutch.jpg" width="112" alt="Medical Forearm Crutch" title="Medical Forearm Crutch, 144 triangles, glb/medical-forearm-crutch.glb"></a>
<a href="https://mint.gg/free-3d-models/powered-electric-wheelchair?ref=github-low-poly"><img src="thumbs/powered-electric-wheelchair.jpg" width="112" alt="Powered Electric Wheelchair" title="Powered Electric Wheelchair, 880 triangles, glb/powered-electric-wheelchair.glb"></a>
<a href="https://mint.gg/free-3d-models/quaternius-first-aid-kit?ref=github-low-poly"><img src="thumbs/quaternius-first-aid-kit.jpg" width="112" alt="Low-Poly First Aid Kit" title="Low-Poly First Aid Kit, 754 triangles, glb/quaternius-first-aid-kit.glb"></a>

### Bathroom and household items

<a href="https://mint.gg/free-3d-models/clothes-dryer?ref=github-low-poly"><img src="thumbs/clothes-dryer.jpg" width="112" alt="Clothes Dryer" title="Clothes Dryer, 262 triangles, glb/clothes-dryer.glb"></a>
<a href="https://mint.gg/free-3d-models/shower-stall?ref=github-low-poly"><img src="thumbs/shower-stall.jpg" width="112" alt="Corner Shower Stall" title="Corner Shower Stall, 810 triangles, glb/shower-stall.glb"></a>

### Furniture

<a href="https://mint.gg/free-3d-models/area-rug?ref=github-low-poly"><img src="thumbs/area-rug.jpg" width="112" alt="Area Rug" title="Area Rug, 28 triangles, glb/area-rug.glb"></a>
<a href="https://mint.gg/free-3d-models/checkout-counter?ref=github-low-poly"><img src="thumbs/checkout-counter.jpg" width="112" alt="Checkout Counter" title="Checkout Counter, 340 triangles, glb/checkout-counter.glb"></a>

### Seasonal and celebration props

<a href="https://mint.gg/free-3d-models/funeral-urn?ref=github-low-poly"><img src="thumbs/funeral-urn.jpg" width="112" alt="Funeral Urn" title="Funeral Urn, 230 triangles, glb/funeral-urn.glb"></a>
<a href="https://mint.gg/free-3d-models/wooden-graveyard-coffin?ref=github-low-poly"><img src="thumbs/wooden-graveyard-coffin.jpg" width="112" alt="Wooden Graveyard Coffin" title="Wooden Graveyard Coffin, 256 triangles, glb/wooden-graveyard-coffin.glb"></a>

### Birds

<a href="https://mint.gg/free-3d-models/low-poly-purple-bird?ref=github-low-poly"><img src="thumbs/low-poly-purple-bird.jpg" width="112" alt="Low-Poly Purple Cartoon Bird" title="Low-Poly Purple Cartoon Bird, 2,184 triangles, glb/low-poly-purple-bird.glb"></a>

### Insects and bugs

<a href="https://mint.gg/free-3d-models/low-poly-cartoon-bumblebee?ref=github-low-poly"><img src="thumbs/low-poly-cartoon-bumblebee.jpg" width="112" alt="Low-Poly Cartoon Bumblebee" title="Low-Poly Cartoon Bumblebee, 2,280 triangles, glb/low-poly-cartoon-bumblebee.glb"></a>

### Rocks and nature props

<a href="https://mint.gg/free-3d-models/stone-pedestal-column?ref=github-low-poly"><img src="thumbs/stone-pedestal-column.jpg" width="112" alt="Stone Pedestal Column" title="Stone Pedestal Column, 122 triangles, glb/stone-pedestal-column.glb"></a>

### Sci-fi props

<a href="https://mint.gg/free-3d-models/sci-fi-grenade-launcher?ref=github-low-poly"><img src="thumbs/sci-fi-grenade-launcher.jpg" width="112" alt="Sci-Fi Grenade Launcher" title="Sci-Fi Grenade Launcher, 1,979 triangles, glb/sci-fi-grenade-launcher.glb"></a>

## Where they come from

Quaternius: [Animated Dinosaurs](https://quaternius.com/packs/animateddinosaurs.html), [Animated Monsters](https://quaternius.com/packs/animatedmonster.html), [Cute Fish](https://quaternius.com/packs/cutefish.html), [Cute Monsters](https://quaternius.com/packs/cutemonsters.html), [Farm Animals](https://quaternius.com/packs/farmanimal.html), [Farm Buildings](https://quaternius.com/packs/farmbuildings.html), [Junk Food](https://quaternius.com/packs/junkfood.html), [Medieval Village](https://quaternius.com/packs/medievalvillage.html), [Pirate Kit](https://quaternius.com/packs/piratekit.html), [Sci-Fi Modular Guns](https://quaternius.com/packs/scifimodularguns.html), [Stylized Nature MegaKit](https://quaternius.com/packs/stylizednaturemegakit.html), [Survival](https://quaternius.com/packs/survival.html), [Sushi Restaurant Kit](https://quaternius.com/packs/sushirestaurantkit.html), [Toon Shooter Game Kit](https://quaternius.com/packs/toonshootergamekit.html), [Ultimate Animated Animals](https://quaternius.com/packs/ultimateanimatedanimals.html), [Ultimate Fantasy RTS](https://quaternius.com/packs/ultimatefantasyrts.html), [Ultimate Modular Characters](https://quaternius.com/packs/ultimatemodularcharacters.html), [Ultimate Modular Women](https://quaternius.com/packs/ultimatemodularwomen.html), [Ultimate Monsters](https://quaternius.com/packs/ultimatemonsters.html), [Ultimate RPG](https://quaternius.com/packs/ultimaterpg.html), [Ultimate Space Kit](https://quaternius.com/packs/ultimatespacekit.html).

Kenney: [Car Kit](https://kenney.nl/assets/car-kit), [Castle Kit](https://kenney.nl/assets/castle-kit), [City Kit Industrial](https://kenney.nl/assets/city-kit-industrial), [City Kit Roads](https://kenney.nl/assets/city-kit-roads), [Coaster Kit](https://kenney.nl/assets/coaster-kit), [Factory Kit](https://kenney.nl/assets/factory-kit), [Fantasy Town Kit](https://kenney.nl/assets/fantasy-town-kit), [Food Kit](https://kenney.nl/assets/food-kit), [Furniture Kit](https://kenney.nl/assets/furniture-kit), [Graveyard Kit](https://kenney.nl/assets/graveyard-kit), [Holiday Kit](https://kenney.nl/assets/holiday-kit), [Mini Arcade](https://kenney.nl/assets/mini-arcade), [Mini Arena](https://kenney.nl/assets/mini-arena), [Mini Characters](https://kenney.nl/assets/mini-characters), [Mini Shop](https://kenney.nl/assets/mini-shop), [Mini Skate](https://kenney.nl/assets/mini-skate), [Minigolf Kit](https://kenney.nl/assets/minigolf-kit), [Nature Kit](https://kenney.nl/assets/nature-kit), [Pirate Kit](https://kenney.nl/assets/pirate-kit), [Platformer Kit](https://kenney.nl/assets/platformer-kit), [Racing Kit](https://kenney.nl/assets/racing-kit), [Space Kit](https://kenney.nl/assets/space-kit), [Survival Kit](https://kenney.nl/assets/survival-kit), [Train Kit](https://kenney.nl/assets/train-kit).

The files come from the [free library of Mint](https://mint.gg/free-low-poly-3d-models?ref=github-low-poly), which put each model into one GLB file and rendered the pictures. It also has realistic models and museum scans. Thank you,
Kenney and Quaternius: if these models help you, look at their packs, and support them there.
