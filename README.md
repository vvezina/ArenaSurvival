# Arena Survival

Wave-based arena survival game built in Unreal Engine 5.7. Data-driven wave system where tools create data and gameplay systems consume it.

**Status:** Work in Progress

## Systems

### Wave Manager
Data-driven wave spawning system. Reads wave configurations from Data Assets and spawns enemies accordingly.

- **BP_WaveManager** — orchestrates wave progression, enemy spawning, and wave completion
- **DA_WaveConfig** — Data Asset defining wave list, enemy groups, spawn delays, and loop settings
- **BP_SpawnPoint** — level-placed actors with SpawnTag for controlling spawn locations
- **S_EnemySpawnEntry / S_WaveDefinition** — structs defining enemy groups and wave compositions

### Health System
Modular health component reusable on any actor.

- **BPC_Health** — ActorComponent handling damage, death events, and health tracking

### Enemy System
- **BP_EnemyBase** — base enemy character with health, AI chase behavior, and death logic
- **BP_AIC_Enemy** — AI Controller that chases the player

### Weapon System
- **BP_Weapon_HitscanBase** — spawns projectiles with configurable damage
- **BP_Projectile** — visible projectile with hit detection

## Project Structure
```
Content/ArenaSurvival/
  Blueprints/
    Core/           — GameMode, PlayerController
    Player/         — Player character, camera
    Components/     — BPC_Health
    Enemies/        — BP_EnemyBase, AI Controller
    Weapons/        — Weapon base, Projectile
    WaveSystem/     — Wave manager, spawn points, structs, enums
  DataAssets/
    Waves/          — Wave configurations
  Maps/             — Arena level
```
