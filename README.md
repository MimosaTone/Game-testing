# Meadow Defense

A relaxing 2D tower defense game built around **satisfying economic progression**. Invest in Sunpatches, upgrade your defenses, and snowball into an unstoppable meadow fortress.

Plain HTML, CSS, and JavaScript (ES modules) drawn on a canvas. No build step and no dependencies.

## Gameplay Loop

**Defeat invaders → Earn gold → Grow Sunpatches → Upgrade towers → Survive stronger waves**

The early game is generous — you can afford both defense and economy right away. Smart Sunpatch investments pay back quickly and compound over time through network bonuses and wave scaling.

## How to Play

```bash
python3 -m http.server 8080
```

Open http://localhost:8080

(ES modules need to be served over HTTP, so opening `index.html` directly from disk won't work.)

1. **Between waves** (unlimited planning time):
   - Place **Needle Posts**, **Boulder Pits**, or **Prism Spires** for defense
   - Plant **Sunpatches** for passive gold each wave — they pay back in ~2 waves
   - Build **support structures** (Village, Bank, Marketplace and more) for bonuses
   - Click structures to upgrade them
   - Press **Start Wave** when ready

2. **During waves**: towers auto-attack; kills earn gold; leaks cost lives. Game speed can be raised (1x, 2x, 4x, and higher speeds once unlocked).

3. **After each wave**: collect a harvest summary showing kill gold, Sunpatch income, and wave bonus.

Structures can be damaged by some enemies and repaired between waves.

## Economy Design

| Mechanic | Purpose |
|----------|---------|
| **Generous start** (180g, 25 lives) | Afford a tower + Sunpatch immediately |
| **Strong Sunpatch ROI** | Level 1 pays back in ~2 waves |
| **Network bonus** | +12% income per additional Sunpatch |
| **Wave scaling** | +3.5% farm income per wave survived |
| **Wave clear bonus** | 25g + 12g per wave — never feel starved |

Tune all of this in `js/config/economyConfig.js`.

## Content

All mechanics, visuals, towers, enemies, and UI are original meadow-themed designs.

### Towers

| Tower | Unlocks |
|-------|---------|
| **Needle Post** | Start |
| **Boulder Pit** | Start |
| **Prism Spire** | Start |
| **Gust Totem** | Wave 15 |
| **Thorn Launcher** | Wave 18 |
| **Frost Spire** | Wave 20 |
| **Ember Hearth** | Wave 25 |

Each tower has a **5-tier sequential upgrade path** with unique power spikes:

| Tower | Path highlights |
|-------|----------------|
| **Needle Post** | Damage → Speed → Twin shot → Pierce → Needle Storm |
| **Boulder Pit** | Damage → Splash radius → Shrapnel → Slow → Avalanche |
| **Prism Spire** | Range/damage → Speed → Slow → Chain → Prism Cascade |
| **Gust Totem** | Slow aura → Damage → Knockback pulse → Range → Tempest |
| **Ember Hearth** | Burn DPS → Damage → Long burn → Spread → Inferno |

Towers also earn **mastery XP** from kills during a run. Each mastery level gives a small damage, range, and attack speed bonus, and max mastery unlocks a unique Master Upgrade per tower type (for example, Needle Post's *Storm Needle*).

### Economy and support structures

- **Sunpatch** — passive gold each wave
- **Village** — pick an Economy, Military, or Engineering specialization
- **Bank** — store gold and earn interest each wave
- **Marketplace** — global bonus to all gold earned
- **Research Lab** — generates Research Points each wave
- **Repair Station** — repairs nearby structures
- **Forge** — global tower enhancements (Velocity, Precision, or Elemental path)
- **Crystal Extractor** — generates Crystals after the first boss

### Invaders and bosses

- **Core invaders:** Mote, Drift, Husk, Titan, Ward, Rime
- **Raiders and special units:** Bomber, Saboteur, Siege Mauler, Skyrift
- **Elites:** Ancient Rime, Legendary Titan
- **Bosses** (every 15 waves): Briar Colossus, Gale Sovereign, Mire Ancient

Waves are drawn from **factions** (Swarm, Bastion, Frostbound, Raiders, Ancients), each with its own roster and wave modifiers, so the mix of enemies changes as you progress.

## Progression

- **Research** — spend Research Points on a skill tree with Economy, Military, Defensive, Engineering, Elemental, Boss Hunter, World, Quality of Life, and Endless branches
- **Investments** — spend gold on global upgrades, economic investments, HQ upgrades, commander abilities, tower overclocks, world wonders, and extra build tiles
- **Crystals** — earned after the first boss and used for premium upgrades

## Prestige (Wave 50+)

Reset your run to earn **Bloom Shards** for permanent upgrades. Shards scale with the wave you reached (with bonuses at waves 30 and 50). A permanent upgrade tree covers Economy, Military, Engineering, Research, Boss Hunter, and World branches, including Sunpatch income, starting gold and lives, tower damage, and wave bonuses.

Each prestige also advances the **world tier**, which makes enemies tougher but rewards more:

1. Peaceful Meadows
2. Rising Threat
3. Corrupted Lands
4. Ancient Awakening
5. Endless War
6. Cataclysm

## Challenges and Custom Games

Pick a difficulty preset (**Normal, Veteran, Expert, Nightmare, Apocalypse**) or build your own in the Custom Game Editor. Modifiers cover combat (stronger or faster enemies, elites, bigger hordes), bosses, economy, structures, survival, and pace. Harder settings boost rewards.

## Options

- **Auto-start waves** — toggle to automatically begin the next wave after a short delay
- **Game speed** — cycle through the available speeds
- **Large map** — 24×15 grid with over 100 build spots, plus extra tiles you can unlock during a run
- **Save system** — auto-saves between waves and on upgrades (browser localStorage); continue or start new on launch
- **Save codes** — export your progress as a code and import it on another device or browser

## Architecture

```
js/
  config/     — Balance data (towers, enemies, factions, waves, economy, research, prestige)
  core/       — Game loop, economy, wave manager, saves, research, prestige, investments, event bus
  entities/   — Tower, Farm, Support, Enemy, Projectile, Path
  systems/    — Combat, structure combat, placement
  render/     — Canvas renderer, floating text
  ui/         — HUD, menus, and modals
css/
  style.css   — Styling
index.html    — Entry point
```

Add new content via config files — no core rewrites needed.
