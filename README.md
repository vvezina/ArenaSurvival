# Modular Wave System

A data-driven wave spawning system built in Unreal Engine 5.7, with a custom editor tool for designing wave configurations visually.

![Wave Editor](Screenshots/WaveEditor_Gif.gif)

https://github.com/vvezina/ModularWaveSystem/raw/main/Screenshots/WaveEditor_Demo.mp4

## What This Is

I built this to show how a well-made tool can speed up designer workflows. Instead of digging through Data Asset properties to set up enemy waves, designers get a dedicated UI where they can create waves, add enemy groups, tweak timing, and test immediately — all without touching gameplay code.

## How It Works

Everything revolves around a **Wave Config Data Asset** (`DA_WaveConfig`). The editor tool exposes it through a clean interface where you can:

- Add, remove, and reorder waves
- Configure enemy entries per wave (class, count, delay, spawn tag)
- Set loop behavior and scaling
- Autosaves as you work

Spawn locations are handled through **Spawn Tags** — you place `BP_SpawnPoint` actors in your level, give them a tag, and enemy entries reference those tags to control where they appear. This keeps the data decoupled from any specific level layout.

A test arena is included with a `BP_WaveManager` already placed — just assign a Wave Config and hit Play.

## Systems Breakdown

### Wave Manager
The runtime side. `BP_WaveManager` reads a `DA_WaveConfig` and handles the full wave lifecycle — spawning enemy groups, tracking kills, advancing waves, and optionally looping with a scale multiplier.

### Wave Editor Tool
An Editor Utility Widget (`EUW_WaveEditor`) for authoring wave data visually. Supports adding, editing, and removing waves and enemy entries, with live autosave to the underlying data asset.

### Enemies & Health
- `BP_EnemyBase` — base enemy character with modular health (`BPC_Health`), AI chase behavior, and death logic
- `BP_AIC_Enemy` — simple AI controller that chases the player
- `BPC_Health` — reusable health component with damage handling and death events

### Weapons
- `BP_Weapon_HitscanBase` — fires projectiles with configurable damage
- `BP_Projectile` — visible projectile with hit detection
