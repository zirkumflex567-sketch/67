# AI Master Checklist - WMA MVP

Ziel
- Diese Datei ist die Single Source of Truth fuer die KI. Jede Zeile ist checkbar.
- DevSuite ist explizit nicht erforderlich.
- Alles, was fuer den MVP benoetigt wird, ist hier dokumentiert.

Status Legende
- [ ] offen
- [x] erledigt

1) Toolchain und Setup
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

2) Unity Projekt Basis
- [x] Neues Unity Projekt angelegt (URP Template)
- [x] Project Settings: Version Control = Visible Meta Files
- [x] Project Settings: Asset Serialization = Force Text
- [x] Input System aktiv (Project Settings > Player)
- [ ] .gitignore fuer Unity gesetzt
- [ ] .gitattributes mit LFS Regeln gesetzt (fbx, png, wav, psd, blend)
- [x] Assembly Definitions angelegt (Core, Systems, Entities, UI, Utilities)
- [x] Ordnerstruktur angelegt (Scripts, Data, Scenes, Prefabs, Materials, Textures, Models, Audio, VFX, Animations, Shaders, Fonts)

3) Pflicht-Pakete (Unity UPM)
- [x] URP (com.unity.render-pipelines.universal)
- [x] Input System (com.unity.inputsystem)
- [x] Localization (com.unity.localization)
- [ ] TextMeshPro (com.unity.textmeshpro)
- [x] Cinemachine (com.unity.cinemachine) - optional
- [ ] Addressables (com.unity.addressables) - optional
- [x] AI Navigation (com.unity.ai.navigation) - optional
- [x] Test Framework (com.unity.test-framework)
- [ ] UGS Core (com.unity.services.core) - optional
- [ ] UGS Cloud Save (com.unity.services.cloudsave) - optional
- [ ] UGS Cloud Code (com.unity.services.cloudcode) - optional

4) Open-Source Pakete
- [x] DI Framework ausgewaehlt: Zenject ODER VContainer
- [x] UniTask installiert (async/await)
- [ ] DOTween installiert (optional)
- [x] NaughtyAttributes installiert (Editor UX)

5) Unity MCP / AI Tooling (optional, aber empfohlen)
- [ ] Unity MCP installiert (OpenUPM oder unitypackage)
- [ ] Unity AI Animation installiert (optional)
- [ ] Unity AI ProBuilder installiert (optional)
- [ ] MCP Client konfiguriert (Cursor/Claude/etc)

6) Szenen und Bootstrap
- [x] Szene: Bootstrap erstellt
- [x] Szene: MainMenu erstellt
- [x] Szene: Arena erstellt
- [x] Szene: Hub erstellt (optional)
- [x] Szene: _Loading erstellt
- [ ] Bootstrap laedt Scenes asynchron
- [ ] GameManager / Composition Root vorhanden
- [ ] DI Container gebunden (Installer)

7) Input und Player
- [x] Input Action Asset erstellt (Gameplay + UI Map)
- [ ] Movement, Aim, Fire, Interact, Pause gebunden (Keyboard + Gamepad)
- [ ] PlayerInput Component eingerichtet
- [ ] Vehicle Controller (Movement + Rotation + Boost)
- [ ] Aim System (Mouse oder Stick)
- [ ] Primary Fire System
- [ ] Secondary Fire System (optional)

8) Gegner und Horde
- [ ] Enemy Datenmodelle (ScriptableObjects)
- [x] Enemy Spawner
- [ ] Wave / Horde Director
- [ ] Difficulty Scaling ueber Zeit oder Wellen
- [ ] Enemy Pooling aktiviert

9) Combat, Weapons, Status
- [ ] Waffen Datenmodelle (Damage, Rate, Spread, Range)
- [x] Projectile System oder Hitscan
- [x] Treffer / Damage Pipeline
- [ ] Status Effects: Burn, Freeze, Poison (mind. 2)
- [ ] VFX und SFX an Combat gekoppelt

10) Loot und Progression
- [ ] Loot Drops (Credits, Upgrades)
- [ ] Meta Progression (Run -> Meta Currency)
- [ ] Upgrade System (Damage, FireRate, HP)
- [ ] Save System (local JSON oder PlayerPrefs)

11) UI / UX
- [ ] HUD: Health, Ammo, Timer, Wave
- [ ] Damage Feedback (screen tint / vignette)
- [ ] Pause Menu
- [ ] Game Over Screen
- [ ] Main Menu (Play, Options, Quit)
- [ ] Localization Table (DE/EN) mit Placeholder Text

12) Audio (SFX + Music)
- [ ] SFX Liste final
- [ ] SFX erstellt via Suno (siehe `22_Audio_Suno_Prompts.md`)
- [ ] Audio Mixer erstellt (Music, SFX, UI)
- [ ] Lautstaerke Optionen im Menu
- [ ] Keine Voiceover (MVP)

13) Assets (Free-First)
- [ ] Fahrzeuge: Quaternius Pack (Space Kit) als Hovercraft Ersatz importiert
- [ ] Enemies: Quaternius Animated Animals importiert
- [ ] Environment: Quaternius Zombie Apocalypse Kit (Scrap Props) importiert
- [ ] Nature/Env: Kenney Nature Kit importiert
- [ ] UI: Kenney UI Pack importiert
- [ ] Icons: Kenney Game Icons importiert
- [x] Textures/Decals: Poly Haven (optional)
- [ ] Alle Assets skaliert (1 Unity Unit = 1 Meter)
- [ ] Materialien vereinheitlicht (URP Lit)

14) VFX
- [ ] Muzzle Flash (simple)
- [ ] Hit Impact (metal/flesh)
- [ ] Explosion (optional)
- [ ] Status FX (Freeze/Burn)

15) Performance
- [ ] LODs fuer Props/Enemies
- [ ] Batching/Instancing aktiviert
- [ ] Pooling fuer Projectiles/Enemies/VFX
- [ ] Target: 60 FPS @ 1440p (PC)

16) Builds und QA
- [ ] Milestone Build erzeugt (MVP)
- [ ] Smoke Test (Controls, Spawn, Combat, UI)
- [ ] Framerate/GC gecheckt

17) Licensing und Credits
- [ ] Asset Ledger gefuehrt (Quelle, Lizenz, Link)
- [ ] Attribution in Credits/Settings

18) Dokumentation
- [ ] Links gepflegt in `setup/links_downloads.md`
- [ ] Projektstruktur dokumentiert
- [ ] Bekannte Risiken dokumentiert
- [ ] Prototyp-Shortcuts als TODOs dokumentiert (vor M5 bereinigen)
