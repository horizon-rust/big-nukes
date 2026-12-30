# Big Nukes

**Nuclear bombs whose shockwaves roll across the land — from a demolition charge to the Sunbreaker, which tears a hole straight through bedrock.**
A native mod for [Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.4.1 in Rust).

![A mushroom cloud rising beside the setting sun over a scorched horizon](docs/images/cloud-sunset.jpg)

## Features

- **Four tiers of explosives**: Demolition Charge, Tactical Warhead, Atomic Bomb, and the multiblock **Sunbreaker** (radius up to 1000 blocks, breaking bedrock into the void).
- **Physical blast waves & visuals**: visible far beyond render distance — flash, rising fireball and mushroom cloud, and a dust shockwave rolling out at 50 blocks/s with delayed sound and camera shake. Chain-detonates other bombs and finishes unloaded chunks as they load.
- **Multiple delivery & detonation methods**: fuse, PIN keypad, cross-dimension remote receiver, underground missile silo with live follow-camera, and high-altitude strike bomber.
- **Uranium processing & assembly**: mine uranium ore, enrich it in a centrifuge, and assemble parts on the assembly table.
- **Radiation & decontamination**: persistent fallout zones, Geiger counter, Hazmat suit, Anti-Rad, Iodine Tablets, and fuel-powered Decontaminators that cleanse radiation and restore grass.
- **Bunkers & sealed rooms**: Reinforced Concrete, Armored Concrete, multilayer Lead Shield + Blast Damper walls, Hermetic Doors, Fuel Generators, Air Filters, Bunker Lamps, and Rations.
- **In-game guide & localization**: craft the **Big Nukes Guide** (or run `/bignukes guide`) for recipes and chapters in English and Russian.
- **Single-file distribution**: textures, models, sounds, text, and recipes are bundled inside `big_nukes_native`.

![The atomic bomb, the tactical warhead, the demolition charge, the centrifuge, the assembly table and the decontaminator in a row](docs/images/bombs.jpg)

## Installing

### Via Horizon Launcher (recommended)

1. Open the **Horizon Launcher** (or browse [playhorizon.dev/mods](https://playhorizon.dev/mods)).
2. Go to the **Mods** page for your instance and search for **Big Nukes**.
3. Click **Install**, enable it, and let the launcher build the native mod for your instance.

### Manual `.hmod` install

1. Download the latest `.hmod` package from [Releases](https://github.com/horizon-rust/big-nukes/releases).
2. Place the `.hmod` file into your instance's `horizon-native-mods/` folder (open the game folder from the launcher's instance menu).
3. Enable the mod in the launcher (or add `mod.big_nukes_native:true` to `horizon-mods.txt`) and launch so the launcher compiles it against your Horizon build.

> [!NOTE]
> Every player needs the mod installed. Because Big Nukes is a native mod, it targets a pinned Horizon revision (see `compatibility.json` and `mixins/big_nukes_native/horizon-mixin.toml`) and runs with your account's permissions.

## Usage, Recipes & Commands

### Getting started

1. **Mine uranium** below `y=16` in stone or deepslate using an iron pickaxe or better.
2. **Enrich it** in a **Centrifuge** (raw uranium in the top slot, fuel in the bottom).
3. **Assemble** components and bombs on the **Assembly Table** (place parts anywhere in the grid and click Assemble).
4. **Place** a bomb and right-click it with a detonator.
5. **Detonate** and get clear (at least 400 blocks from an Atomic Bomb).

Craft the **Big Nukes Guide** (Book + Raw Uranium) or run `/bignukes guide` for in-game documentation.

### Bombs

| Bomb | Radius | Effect |
|---|---|---|
| Demolition Charge | 16 | Crater, no radiation; fuse detonator only |
| Tactical Warhead | 50 | Crater, scorched ground, weak radiation that decays away |
| Atomic Bomb | 250 | Wasteland and persistent radioactive zone |
| Sunbreaker | 600–1000 | Built in-world; at radius 1000 breaks through bedrock into the void |

![A tactical warhead's cloud over its fresh crater on a cape, fires on the ring of ash, debris in the air](docs/images/crater-cloud.jpg)

![The same crater a few minutes later: the bowl, the scorched ring and the sea running in](docs/images/crater.jpg)

### Detonators

- **Fuse**: light with flint and steel (4-second fuse; burns only while its chunk is loaded).
- **Keypad**: right-click with an empty hand to set a 3–8 digit PIN. The right code triggers a 5-second countdown; three wrong attempts lock it for 30 seconds.
- **Receiver + Remote**: right-click the bomb with a Remote to link them, then aim at the sky and right-click from any distance or dimension.

### Missile silo & bomber

- **Missile**: place a **Launch Pad** at the bottom of a shaft with at least 6 blocks of air above it and a **Silo Hatch** at the top under open sky. Load a Missile and a Tactical Warhead or Atomic Bomb into the pad, place a **Launch Console** within 8 blocks, enter target X/Z (100–4096 blocks away) and a 3–8 digit code (`Tab` switches fields, `Enter` launches). A 5-second countdown opens the hatch and a follow-camera tracks the missile (toggle with the Camera button).
- **Bomber**: place a **Strike Beacon** and right-click it with a Tactical Warhead or Atomic Bomb. After 30 seconds a bomber flies over at 120 blocks up and drops the payload (break the beacon early to recover the bomb).

![A missile climbing out of its silo in smoke, the open hatch and the launch console beside it](docs/images/silo.jpg)

### The Sunbreaker

Build the Sunbreaker in-world:

1. Place the **Sunbreaker Core**.
2. Surround it with 26 **Implosion Shells** (a full 3×3×3 cube around the core — gives radius 600; required to detonate).
3. Wrap the outside with up to 98 **Neutron Reflectors** (the 5×5×5 shell — scales radius up to 1000).

Right-click any block of the structure to attach a detonator or inspect its shell, reflector count, and radius (sneak to place blocks against it). Its fuse burns for 15 seconds with an alarm over the last 5. Missiles and bombers cannot carry it.

![The Sunbreaker cut open: its core inside the implosion shell, inside the neutron reflectors](docs/images/sunbreaker.jpg)

### Radiation & decontamination

Tactical Warheads and larger bombs leave radioactive zones (20% wider than the blast):

| Dose | Effect |
|---|---|
| 100 rad | Weak and hungry |
| 300 rad | Sick |
| 600 rad | Very sick |
| 1000 rad | Death |

Outside a zone, dose decays by 0.5 rad/s. Tactical Warhead zones halve every 10 minutes and fade out; larger zones halve every 40 minutes.

- **Geiger Counter**: hold to hear clicks and read background radiation and dose.
- **Hazmat Suit**: blocks 95% of radiation when complete (helmet 25%, jacket 30%, pants 25%, boots 15%); wears down in zones.
- **Anti-Rad**: removes 300 rad from your dose.
- **Iodine Tablets**: halves incoming radiation for 5 minutes (stacks with Hazmat).
- **Shelter**: being underground or under a roof halves background radiation.
- **Decontaminator**: burns furnace fuel 4× faster to expand a clean zone (up to radius 48, turning ash back to grass; stays clean once fuel runs out). Supports hoppers.

### Bunkers

![A bunker of armored concrete dug into a cliff, its hermetic door at the end of a gravel path](docs/images/bunker-outside.jpg)

| Wall | Withstands |
|---|---|
| Reinforced Concrete | Demolition Charge anywhere; Tactical Warhead at crater edge |
| Armored Concrete | Atomic Bomb away from crater centre |
| Multilayer wall | Sunbreaker away from crater centre |

A **multilayer wall** is four blocks deep from the blast side: Concrete (Reinforced or Armored) → **Lead Shield** → **Blast Damper** → Concrete (works for roofs top-down too). TNT and creepers cannot break bunker walls.

- **Hermetic Door**: matches Armored Concrete resistance; opens by hand or redstone.
- **Fuel Generator**: burns fuel 2× longer than a furnace; powers Air Filters and Bunker Lamps within 16 blocks.
- **Air Filter**: scans enclosed rooms (up to 4096 air blocks, sealed from open sky and air-passing blocks) every 5 seconds to block 95% of radiation.
- **Bunker Lamp** & **Ration**: powered bunker lighting and fast-eating food.

![Inside a bunker: lamps lit by the generators, air filters, a decontaminator, beds and supplies](docs/images/bunker-inside.jpg)

### Crafting recipes

**Crafting table:**

- **Centrifuge**: 1 Furnace, 5 Iron Ingots, 1 Glass, 2 Redstone.
- **Assembly Table**: 1 Crafting Table ringed with 8 Iron Ingots.
- **Big Nukes Guide**: 1 Book + 1 Raw Uranium.
- **Fuse Detonator**: 1 Iron Ingot between 2 Gunpowder, String above and below.
- **Keypad Detonator**: 3 Stone Buttons, 5 Iron Ingots, 1 Redstone.
- **Receiver Detonator**: 1 Redstone Torch, 5 Iron Ingots, 1 Redstone.
- **Remote Detonator**: 1 Ender Pearl, 4 Iron Ingots, 1 Stone Button, 1 Redstone.
- **Geiger Counter**: 6 Iron Ingots, 1 Glass, 1 Redstone, 1 Raw Uranium.
- **Hazmat Suit**: Yellow Wool in standard armour shapes (helmet uses a Glass Pane).
- **Anti-Rad**: 1 Glass Bottle, 1 Golden Carrot, 1 Redstone.
- **Iodine Tablets (2)**: 3 Dried Kelp + 1 Sugar.
- **Launch Pad**: 4 Blocks of Iron, 4 Obsidian, 1 Block of Redstone.
- **Silo Hatch**: 8 Iron Trapdoors around 1 Redstone.
- **Launch Console**: 5 Iron Ingots, 1 Glass Pane, 2 Redstone, 1 Comparator.

**Assembly Table** (shapeless):

| Output | Ingredients |
|---|---|
| Nuclear Charge | 1 Enriched Uranium, 4 TNT |
| Bomb Casing | 4 Blocks of Iron, 4 Redstone |
| Demolition Charge | 4 TNT, 4 Iron Ingots, 1 Redstone |
| Tactical Warhead | 1 Nuclear Charge, 1 Bomb Casing, 6 Iron Ingots, 1 Redstone |
| Atomic Bomb | 4 Nuclear Charges, 4 Bomb Casings, 1 Block of Redstone |
| Missile | 2 Bomb Casings, 3 Blocks of Iron, 4 Blaze Powder |
| Strike Beacon | 4 Iron Ingots, 4 Redstone, 1 Compass |
| Sunbreaker Core | 4 Weapons-Grade Uranium, 4 Nuclear Charges, 1 Block of Diamond |
| Implosion Shell | 4 TNT, 2 Blocks of Iron, 2 Redstone |
| Neutron Reflector (4) | 4 Blocks of Iron, 1 Enriched Uranium |
| Decontaminator | 4 Blocks of Iron, 2 Water Buckets, 1 Sponge, 2 Redstone |
| Reinforced Concrete (4) | 4 Gray Concrete, 4 Iron Ingots, 1 Gravel |
| Armored Concrete (4) | 4 Reinforced Concrete, 4 Blocks of Iron, 1 Netherite Ingot |
| Lead Shield (4) | 4 Iron Ingots, 4 Clay Balls, 1 Enriched Uranium |
| Blast Damper (4) | 4 White Wool, 2 Slimeballs, 2 Iron Ingots |
| Hermetic Door | 6 Armored Concrete, 2 Blocks of Iron, 1 Redstone |
| Fuel Generator | 4 Blocks of Iron, 1 Furnace, 2 Redstone, 2 Copper Ingots |
| Air Filter | 4 Iron Ingots, 2 Coal, 2 Paper, 1 Enriched Uranium |
| Bunker Lamp (4) | 1 Block of Copper, 2 Glowstone, 1 Redstone |
| Ration (4) | 2 Raw Beef, 2 Potatoes, 1 Iron Ingot |

**Centrifuge**: 1 Raw Uranium → 1 Enriched Uranium (20 s); 4 Enriched Uranium → 1 Weapons-Grade Uranium (60 s). Hopper-compatible.

### Commands

| Command | Description |
|---|---|
| `/bignukes guide` | Open the Big Nukes Guide (any player) |
| `/bignukes blast <radius> [x y z]` | Trigger a blast of radius 8–1024 at your position or coordinates (operators) |
| `/bignukes maxpower` | Show the world's maximum allowed blast radius (operators) |
| `/bignukes maxpower <16\|50\|250\|1000\|1024>` | Set the world's maximum blast radius (operators; stored in `<world>/horizon-big-nukes/waves.json`) |

### Good to know

- Blasts work in the Overworld, the Nether (craters stop beneath the Nether roof), and the End.
- A remote detonates an unloaded Sunbreaker using the radius its core last read; approach a newly built Sunbreaker once before remote-detonating it.
- All art and sounds are original; no Minecraft code or assets are included.

## Building from source

Install `cargo-horizon-mod` from the Horizon SDK:

```sh
cargo install --locked --git https://github.com/horizon-rust/horizon cargo-horizon-mod
```

Run the pure-Rust rule/WGSL tests, type-check against Horizon, or package the mod (Linux or WSL):

```sh
cargo test                # Run core rules and WGSL shader validation tests
tools/build.sh check      # Apply the native bundle to Horizon and run cargo check
tools/build.sh package    # Build content/ (.hmod) and package the native mod into dist/
```

Asset generators (`tools/make_textures.py`, `tools/make_sounds.py`, `tools/make_assets.py`, `tools/make_icon.py`) and end-to-end test scripts live in `tools/`.

## License & Links

Licensed under the [MIT License](LICENSE).

- [Horizon Website](https://playhorizon.dev)
- [Horizon Mods Registry](https://playhorizon.dev/mods)
- [Horizon on GitHub](https://github.com/horizon-rust/horizon)
- [Big Nukes Releases](https://github.com/horizon-rust/big-nukes/releases)
