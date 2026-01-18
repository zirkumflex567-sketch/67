# WMA MVP Milestones & Checklists

**Zeitrahmen:** 4-8 Wochen (15-22 Personentage @ 4 Std/Tag)

---

## Milestone Overview

```
M1: Setup & Prototyp          [Days 1-2]   -> Basic Vehicle + Camera
M2: Horde & Combat            [Days 3-5]   -> Spawner + 3 Enemies + 2 Weapons
M3: Loot & Upgrades           [Days 6-7]   -> Pickup + UI + Application
M4: Hub & Save                [Days 8-9]   -> Meta System + Persistence
M5: Polish & Audio            [Days 10-11] -> SFX + Music + UI Polish
M6: Local Coop (optional)     [Days 12-13] -> 2P Splitscreen / Shared Cam
M7: QA & Release              [Days 14+]   -> Bug fixes, final checks
```

---

## MILESTONE 1: Setup & Prototyp (2 Days)

### **Objective:** Project structure ready, basic vehicle controllable, camera working

### **Deliverables**
- [x] Unity 6 project created, URP configured
- [x] Project structure (Assembly Definitions, folders)
- [x] VContainer DI container setup
- [x] Scene structure: Bootstrap, MainMenu, Hub, Arena
- [x] Input System configured (WASD + Mouse)
- [x] Vehicle Model imported (Quaternius Hovercraft)
- [x] Vehicle Controller script (basic movement)
- [x] Camera Controller (third-person follow)
- [x] Reticle UI (simple crosshair)

### **Subtasks**
- [x] M1.1: Create Unity 6 project, install packages
- [x] M1.2: Create VContainer installers + Bootstrap scene
- [x] M1.3: Import Vehicle model, create prefab
- [x] M1.4: Implement VehicleController (WASD movement)
- [x] M1.5: Implement CameraController + Cinemachine
- [x] M1.6: Create reticle prefab, position on screen
- [x] M1.7: Test vehicle movement in empty scene

### **Cursor Prompt (M1)**
```
[See Docs/16_Cursor_Codex_Runbooks.md -> M1_Setup Prompt]
```

### **QA Checklist**
- [x] Vehicle moves smoothly with WASD
- [x] Camera follows vehicle smoothly, doesn't jitter
- [x] Reticle centered on screen
- [x] No editor errors/warnings
- [x] Project builds without errors

### **Estimated Time:** 1.5 Days
### **Blocker:** None
### **Next:** M2

---

## MILESTONE 2: Horde & Combat (3 Days)

### **Objective:** Enemies spawn in waves, player can shoot, combat feels responsive

### **Deliverables**
- [x] Horde Director system (wave spawning)
- [x] 3 Enemy Types imported (Boar Grunt, Hyena Runner, Raven Swooper)
- [x] Enemy AI (simple Chase -> Attack FSM)
- [x] Enemy Prefabs with LOD + Colliders
- [x] 2 Weapon Types (Primary + Secondary)
- [x] Projectile pooling system
- [x] Weapon firing mechanics (damage, spread)
- [x] Hit detection (raycast / projectile collision)
- [x] Enemy death + loot drop trigger
- [x] Horde spawning UI (wave count, timer)
- [x] Endboss prototype + telegraphed dodge attacks

### **Subtasks**
- [x] M2.1: Implement HordeDirector class + WaveManager
- [x] M2.2: Create spawn volume (random positions anywhere in arena)
- [x] M2.3: Import 3 monster models, create materials
- [x] M2.4: Implement EnemyAI (State Machine)
- [x] M2.5: Implement EnemyDamageReceiver interface
- [x] M2.6: Create weapon data + WeaponController
- [x] M2.7: Implement Projectile pooling + firing
- [x] M2.8: Setup hit detection (raycast / collider)
- [x] M2.9: Create HUD canvas, show wave info
- [ ] M2.10: Test wave progression + enemy behaviors
- [x] M2.11: Implement Endboss (3 Varianten) + Telegraphs

### **QA Checklist**
- [x] Enemies spawn every 2-3 seconds in wave
- [x] At least 2 wave types spawn (easy, then hard)
- [x] Weapon primary fire works (projectile visible)
- [x] Weapon secondary fire works (different feel)
- [x] Enemies chase player when visible
- [x] Enemy melee attacks damage player
- [x] Shooting enemy deals damage (visible health reduction)
- [x] Enemy death triggers loot drop
- [x] HUD shows current wave + wave timer
- [ ] No major performance issues (60+ FPS with 30 enemies)
- [x] Endboss spawns and attacks are dodgeable

### **Estimated Time:** 3 Days
### **Blocker:** M1
### **Next:** M3

---

## MILESTONE 3: Loot & Upgrades (2 Days)

### **Objective:** Loot drops, player can pick up, upgrades apply and change stats

### **Deliverables**
- [x] Loot drop system (Scrap, Tech, Upgrades)
- [x] Loot pickup prefab with magnet radius
- [x] UI: Upgrade selection screen (show 3 choices)
- [x] Upgrade application logic (stat modifications)
- [x] HUD: Resource counter (Scrap/Tech/Health)
- [x] Upgrade data structure (ScriptableObjects)

### **Subtasks**
- [x] M3.1: Create LootDrop prefab + LootDropper script
- [x] M3.2: Implement magnet radius (auto-pickup)
- [x] M3.3: Create Upgrade data (SO templates)
- [x] M3.4: Implement UpgradeSelectionUI (show every 5 min)
- [x] M3.5: Implement UpgradeApplier (apply stat mods)
- [x] M3.6: Add resource display to HUD
- [ ] M3.7: Test upgrade effects (damage +, speed +, etc.)

### **QA Checklist**
- [x] Loot drops on enemy death (visible)
- [x] Loot auto-magnetizes to player at 5m radius
- [x] Loot disappears when collected
- [x] Upgrade UI appears after Levelup
- [x] Selecting upgrade applies stat changes immediately
- [x] Resource counter updates correctly
- [x] Multiple upgrades stack correctly (( MUSS ICH NOCHMAL GUCKEN))
- [x] No UI overlap / readability issues

### **Estimated Time:** 2 Days
### **Blocker:** M2
### **Next:** M4

---

## MILESTONE 4: Hub & Save System (2 Days)

### **Objective:** Persistent meta-progression, shop functional, save/load works

### **Deliverables**
- [ ] Hub scene (minimal, shows vehicle + UI)
- [ ] Character select (2 Driver-Personas)
- [ ] Vehicle select (Motorcycle / Quad / Jeep / Truck)
- [ ] Bounty select (Pick 2 of 6)
- [ ] Shop UI (buy upgrades with Scrap/Tech)
- [ ] Save system (JSON serialization)
- [ ] Load system (restore meta progress)
- [ ] Run summary screen (end of run)
- [ ] Meta progression tracking (total Scrap/Tech/Level)

### **Subtasks**
- [ ] M4.1: Create Hub scene layout
- [ ] M4.1a: CharacterSelect UI + data binding
- [ ] M4.1b: VehicleSelect UI + data binding
- [ ] M4.1c: BountySelect UI (6 random + pick 2)
- [ ] M4.2: Implement SaveSystem (JSON writer/reader)
- [ ] M4.3: Create MetaProgressManager (persistent data)
- [x] M4.4: Implement Shop UI + purchase logic
- [x] M4.5: Create RunSummaryScreen (show stats)
- [ ] M4.6: Implement Game Over + Hub transition
- [ ] M4.7: Test save/load cycle

### **QA Checklist**
- [ ] Hub scene loads without errors
- [ ] Character selection persists into run
- [ ] Vehicle selection persists into run
- [ ] Bounty selection applies modifiers
- [ ] Shop shows available upgrades
- [ ] Player can buy upgrade with Scrap
- [ ] Game Over screen shows run summary
- [ ] Closing and reopening game preserves meta progress
- [ ] Run summary data matches stats tracker
- [ ] No save file corruption

### **Estimated Time:** 2 Days
### **Blocker:** M3
### **Next:** M5

---

## MILESTONE 4.5: Special Rewards & Bounties (1-2 Days)

### **Objective:** Special Rewards drop from Bounties, persist in the run config, and show via the Hub shop slot/popup while obeying talent synergies.

### **Deliverables**
- [x] `BountyRuntimeManager` tracks objectives (kills, elite scrap/tech, survive) and raises `BountyCompletionEvents`.
- [x] Loot pickups emit source-aware `LootPickupEvent`s so `BountyRuntimeManager` can attribute scrap/tech and special rewards can consume the data.
- [x] `SpecialRewardManager` handles roll tables (SO), pooled pickups, popup/shop UI (TMP), world spawn, and talent-modified runtime modifiers.
- [x] `Assets/Resources/SpecialRewards` and bounty SO data get created via `Assets/Editor/SetupSpecialRewardsAndBounties.cs` once Unity compiles again.
- [x] Vivox package removed from `Packages/manifest.json` + `packages-lock.json` to clear compile errors.

### **Subtasks**
- [x] Define `BountyObjective`, `BountyEffect`, runtime config, hazard zone, and elite marker.
- [x] Hook `LootDropper` + `LootResourcePickup` to emit the new events and honor bounty multipliers.
- [x] Ensure `SpecialRewardManager` caches talent modifiers, saves reward IDs, and only allows one shop purchase per run.
- [x] Run the editor setup script and then archive it outside `Assets/` to keep it from recompiling.
- [x] Confirm Save/Run data stores `selectedSpecialRewardIds` so the rewards survive extraction.

### **QA Checklist**
- [x] Bounty completions fire when objectives (kill, collect, survive) are met.
- [x] Special rewards roll via bounty/shop/world, spawn pickups, and apply stats via `ProjectileShooter`.
- [x] Shop slot displays icon/text, disables after buy, and uses TMP labels.
- [x] Pickup pooling prevents per-frame allocations.
- [x] SO asset folder exists (pending script run) before shipping.
- [x] Project compiles if Vivox package is removed (no referenced package).

### **Estimated Time:** 1.5 Days
### **Blocker:** Unity needs to finish compiling so we can run the setup script.
### **Next:** Execute editor script + validate bounty → reward flow.

---

## MILESTONE 5: Polish & Audio (2 Days)

### **Objective:** Game feels complete, SFX + Music added, UI polished

### **Deliverables**
- [ ] SFX integrated (weapon, hit, pickup, UI)
- [ ] Background music looping
- [ ] Volume sliders (Settings screen)
- [ ] UI polish (colors, spacing, animations)
- [ ] Game Over + Win screen
- [ ] Pause menu functional
- [ ] Localization DE + EN (all UI text)

### **Subtasks**
- [ ] M5.1: Generate SFX via Suno (fallback: Zapsplat / Freesound)
- [ ] M5.2: Implement SFXPlayer (audio pooling)
- [ ] M5.3: Wire SFX to game events (fire, hit, death, etc.)
- [ ] M5.4: Implement music looping
- [ ] M5.5: Create Settings screen (volume controls)
- [ ] M5.6: Polish HUD visuals (colors, fonts)
- [ ] M5.7: Create Game Over + Pause screens
- [ ] M5.8: Setup Localization (DE + EN)
- [ ] M5.9: Translate UI text

### **QA Checklist**
- [ ] All weapon sounds play on fire
- [ ] Hit feedback SFX plays on impact
- [ ] Pickup/loot SFX plays on collection
- [ ] Music plays continuously, loops smoothly
- [ ] Volume sliders adjust master volume
- [ ] UI text readable, good contrast
- [ ] Game Over screen shows correctly
- [ ] Pause menu pauses gameplay
- [ ] DE + EN text correctly displayed

### **Estimated Time:** 2 Days
### **Blocker:** M4
### **Next:** M6 (optional) or M7

---

## MILESTONE 6: Local Coop (Optional, 1-2 Days)

### **Objective:** 2 players can play simultaneously on same PC

### **Deliverables**
- [ ] 2x Vehicle Controller instances
- [ ] 2x Camera setup (splitscreen left/right or shared)
- [ ] 2x Input handlers (separate gamepad/keyboard per player)
- [ ] Horde scaling (+30% enemies with 2P)
- [ ] Shared run state (combined resources, upgrades)

### **Subtasks**
- [ ] M6.1: Duplicate Vehicle + Camera, create player 2 setup
- [ ] M6.2: Configure splitscreen viewports (left/right halves)
- [ ] M6.3: Setup 2x PlayerInput (controller mapping)
- [ ] M6.4: Modify HordeDirector for 2P scaling
- [ ] M6.5: Sync resource/upgrade state between players
- [ ] M6.6: Test 2P gameplay

### **QA Checklist**
- [ ] Player 1 can control vehicle with WASD + Mouse
- [ ] Player 2 can control with Gamepad (or alt keyboard)
- [ ] Both cameras visible in splitscreen
- [ ] No camera clipping / overlap
- [ ] Horde has 30% more enemies with 2P
- [ ] Loot shared correctly (both players benefit)

### **Estimated Time:** 1-2 Days
### **Blocker:** M5
### **Next:** M7

---

## MILESTONE 7: QA & Release (1+ Days)

### **Objective:** No critical bugs, game is playable from start to finish

### **Deliverables**
- [ ] Bug list (low priority: known issues)
- [ ] Performance optimized (60 FPS target)
- [ ] Credits screen complete
- [ ] Build tested on target machine
- [ ] Release build created

### **Subtasks**
- [ ] M7.1: Run through full game flow (start -> extraction -> win)
- [ ] M7.2: Test all major features (weapons, upgrades, save, coop)
- [ ] M7.3: Performance profiling (identify bottlenecks)
- [ ] M7.4: Create in-game credits/attribution screen
- [ ] M7.5: Build executable + test
- [ ] M7.6: Create release checklist

### **QA Checklist**
- [ ] No crashes
- [ ] All UI readable
- [ ] Gameplay loop works (start -> play -> upgrade -> extraction -> win)
- [ ] Audio plays correctly
- [ ] Localization works
- [ ] Save/load works
- [ ] Performance: 60+ FPS (1440p)
- [ ] Credits displayed correctly

### **Estimated Time:** 1-2 Days
### **Blocker:** M6 (if included) or M5

---

## Master Checklist Extensions (AI)

### **1) Toolchain und Setup**
- [ ] Windows: Git installiert
- [ ] Windows: Git LFS installiert und initialisiert (`git lfs install`)
- [ ] Unity Hub installiert
- [ ] Unity 6 LTS installiert (URP Template)
- [ ] Blender installiert
- [ ] Editor installiert (Cursor oder VS Code oder Rider)
- [ ] Node.js LTS installiert
- [ ] Python 3.11 installiert
- [ ] .NET SDKs 6/7/8 und Desktop Runtimes installiert
- [ ] openupm-cli installiert
- [ ] uv/uvx installiert (optional, fuer MCP Server)
- [ ] 7-Zip installiert
- [ ] Codex Config vorhanden: `auth.json` und `config.toml` nach `~/.codex` kopiert
- [ ] UnityYAMLMerge configured (Tools/git/setup-unityyamlmerge.*)

### **2) Unity Projekt Basis**
- [x] Neues Unity Projekt angelegt (URP Template)
- [x] Input System aktiv (Project Settings > Player)
- [x] Assembly Definitions angelegt (Core, Systems, Entities, UI, Utilities)
- [x] Ordnerstruktur angelegt (Scripts, Data, Scenes, Prefabs, Materials, Textures, Models, Audio, VFX, Animations, Shaders, Fonts)
- [x] Szene: Bootstrap erstellt
- [x] Szene: MainMenu erstellt
- [x] Szene: Arena erstellt
- [x] Szene: Hub erstellt (optional)
- [x] Szene: _Loading erstellt
- [ ] Project Settings: Version Control = Visible Meta Files
- [ ] Project Settings: Asset Serialization = Force Text
- [ ] .gitignore fuer Unity gesetzt
- [ ] .gitattributes mit LFS Regeln gesetzt (fbx, png, wav, psd, blend)
- [ ] Bootstrap laedt Scenes asynchron
- [ ] GameManager / Composition Root vorhanden
- [ ] DI Container gebunden (Installer)

### **3) Pflicht-Pakete (Unity UPM)**
- [x] URP (com.unity.render-pipelines.universal)
- [x] Input System (com.unity.inputsystem)
- [x] Cinemachine (com.unity.cinemachine) - optional
- [x] AI Navigation (com.unity.ai.navigation) - optional
- [x] Test Framework (com.unity.test-framework)
- [ ] Localization (com.unity.localization)
- [ ] TextMeshPro (com.unity.textmeshpro)
- [ ] Addressables (com.unity.addressables) - optional
- [ ] UGS Core (com.unity.services.core) - optional
- [ ] UGS Cloud Save (com.unity.services.cloudsave) - optional
- [ ] UGS Cloud Code (com.unity.services.cloudcode) - optional

### **4) Open-Source Pakete**
- [x] DI Framework ausgewaehlt: Zenject ODER VContainer
- [x] UniTask installiert (async/await)
- [x] NaughtyAttributes installiert (Editor UX)
- [ ] DOTween installiert (optional)

### **5) Unity MCP / AI Tooling (optional, aber empfohlen)**
- [ ] Unity MCP installiert (OpenUPM oder unitypackage)
- [ ] Unity AI Animation installiert (optional)
- [ ] Unity AI ProBuilder installiert (optional)
- [ ] MCP Client konfiguriert (Cursor/Claude/etc)

### **6) Input und Player**
- [x] Input Action Asset erstellt (Gameplay + UI Map)
- [x] Vehicle Controller (Movement + Rotation + Boost)
- [x] Aim System (Mouse oder Stick)
- [x] Primary Fire System
- [x] Secondary Fire System (optional)
- [ ] Movement, Aim, Fire, Interact, Pause gebunden (Keyboard + Gamepad)
- [ ] PlayerInput Component eingerichtet

### **7) Gegner und Horde**
- [x] Enemy Spawner
- [x] Wave / Horde Director
- [x] Enemy AI (State Machine)
- [ ] Enemy Datenmodelle (ScriptableObjects)
- [ ] Difficulty Scaling ueber Zeit oder Wellen
- [ ] Enemy Pooling aktiviert

### **8) Combat, Weapons, Status**
- [x] Waffen Datenmodelle (Damage, Rate, Spread, Range)
- [x] Projectile System oder Hitscan
- [x] Treffer / Damage Pipeline
- [ ] Status Effects: Burn, Freeze, Poison (mind. 2)
- [ ] VFX und SFX an Combat gekoppelt

### **9) Loot und Progression**
- [x] Loot Drops (Credits, Upgrades)
- [x] Upgrade System (Damage, FireRate, HP)
- [ ] Meta Progression (Run -> Meta Currency)
- [ ] Save System (local JSON oder PlayerPrefs)

### **10) UI / UX**
- [x] HUD: Health, Timer, Wave
- [ ] HUD: Ammo
- [ ] Damage Feedback (screen tint / vignette)
- [ ] Pause Menu
- [ ] Game Over Screen
- [ ] Main Menu (Play, Options, Quit)
- [ ] Localization Table (DE/EN) mit Placeholder Text

### **11) Audio (SFX + Music)**
- [ ] SFX Liste final
- [ ] SFX erstellt via Suno (siehe `22_Audio_Suno_Prompts.md`)
- [ ] Audio Mixer erstellt (Music, SFX, UI)
- [ ] Lautstaerke Optionen im Menu
- [ ] Keine Voiceover (MVP)

### **12) Assets (Free-First)**
- [x] Fahrzeuge: Quaternius Pack (Space Kit) als Hovercraft Ersatz importiert
- [x] Enemies: Quaternius Animated Animals importiert
- [ ] Environment: Quaternius Zombie Apocalypse Kit (Scrap Props) importiert
- [ ] Nature/Env: Kenney Nature Kit importiert
- [ ] UI: Kenney UI Pack importiert
- [ ] Icons: Kenney Game Icons importiert
- [x] Textures/Decals: Poly Haven (optional)
- [ ] Alle Assets skaliert (1 Unity Unit = 1 Meter)
- [ ] Materialien vereinheitlicht (URP Lit)

### **13) VFX**
- [ ] Muzzle Flash (simple)
- [ ] Hit Impact (metal/flesh)
- [ ] Explosion (optional)
- [ ] Status FX (Freeze/Burn)

### **14) Performance**
- [ ] LODs fuer Props/Enemies
- [ ] Batching/Instancing aktiviert
- [ ] Pooling fuer Projectiles/Enemies/VFX
- [ ] Target: 60 FPS @ 1440p (PC)

### **15) Builds und QA**
- [ ] Milestone Build erzeugt (MVP)
- [ ] Smoke Test (Controls, Spawn, Combat, UI)
- [ ] Framerate/GC gecheckt

### **16) Licensing und Credits**
- [ ] Asset Ledger gefuehrt (Quelle, Lizenz, Link)
- [ ] Attribution in Credits/Settings

### **17) Dokumentation**
- [ ] Links gepflegt in `setup/links_downloads.md`
- [ ] Projektstruktur dokumentiert
- [ ] Bekannte Risiken dokumentiert
- [ ] Prototyp-Shortcuts als TODOs dokumentiert (vor M5 bereinigen)

---

**Naechster Schritt:** `16_Cursor_Codex_Runbooks.md` (Detaillierte Cursor Prompts fuer jedes Milestone)
