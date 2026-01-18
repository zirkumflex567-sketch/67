# 23. Datasets (WMA) - Data Pack

Data-like tables for fast import into ScriptableObjects or JSON.
ASCII-only ids.

Conventions
- ids: snake_case
- loc_key references 11_Localization_DE_EN.md
- time in seconds, range in meters, rates in per-second
- value fields are baseline tuning values

---

## Lookups

| lookup | values |
|--------|--------|
| weapon_mount | front, roof, side, rear |
| weapon_class | primary, secondary, special |
| vehicle_tier | T0, T1, T2, T3 |
| upgrade_type | Damage, FireRate, ProjectileSpeed, Movement, Boost, Armor, Shield, Health, HealthRegen, StatusEffectChance, CritChance, LootMagnetRadius, ResourceMultiplier, Custom |
| status_type | Freeze, Burn, Poison, Stun, Slow, Bleed, Amplify, Shock (alias) |
| bounty_difficulty | Easy, Medium, Hard, Brutal |
| resource_type | Scrap, Tech, Health, Shield, Upgrade, MetaXP, RunXP |
| rarity | common, uncommon, rare, epic, legendary |

---

## Meta Progression (Global, persistent)

XP is retained on death; meta points unlock global perks and shop tiers.

| account_level | xp_total | meta_points_awarded | unlocks |
|--------------|----------|---------------------|---------|
| 1 | 0 | 0 | start |
| 2 | 300 | 1 | gate_shop_tier_1 |
| 3 | 700 | 1 | gate_status_upgrades, gate_mods |
| 4 | 1300 | 1 | gate_shop_tier_2 |
| 5 | 2100 | 1 | gate_weapon_variants |
| 6 | 3000 | 1 | gate_shop_tier_3 |
| 7 | 4200 | 1 | - |
| 8 | 5600 | 1 | gate_shop_tier_4, gate_mod_slot_2 |
| 9 | 7200 | 1 | - |
| 10 | 9000 | 1 | - |

---

## Meta XP Sources

| source | xp | notes |
|--------|----|-------|
| run_complete | 120 | on death or extraction (scaled by difficulty) |
| wave_clear | 20 | per wave (scaled by difficulty) |
| elite_kill | 10 | per elite (scaled by difficulty) |
| boss_kill | 60 | per boss (scaled by difficulty) |
| bounty_complete | 40 | per bounty (scaled by difficulty) |
| event_complete | 25 | per map event (scaled by difficulty) |

---

## Run XP (In-Run, Not Meta)

Used for in-run level-ups only. Not persisted and not part of meta XP.
Scaled by difficulty via run_xp_mult.

| enemy_type | xp_min | xp_max | distribution | notes |
|------------|--------|--------|--------------|-------|
| normal | 1 | 2 | 1 (80%), 2 (20%) | mostly 1 XP, scaled by difficulty |
| elite | 5 | 8 | 5 (40%), 6 (30%), 7 (20%), 8 (10%) | heavier spikes, scaled by difficulty |
| boss | 12 | 17 | 12 (30%), 13 (25%), 14 (20%), 15 (15%), 16 (7%), 17 (3%) | big jump, scaled by difficulty |

---

## Meta Perks (Global)

| perk_id | name | max_rank | cost_per_rank | effect_per_rank | unlocks |
|---------|------|----------|---------------|-----------------|---------|
| core_plating | Core Plating | 5 | 1 | +3% max HP | - |
| armor_rivets | Armor Rivets | 5 | 1 | +1 armor | - |
| engine_tune | Engine Tune | 5 | 1 | +2% max speed | - |
| gyro_stabilizers | Gyro Stabilizers | 4 | 1 | +3% traction | - |
| weapon_calibration | Weapon Calibration | 5 | 1 | +2% weapon damage | - |
| salvage_magnet | Salvage Magnet | 5 | 1 | +5% scrap gain | - |
| tech_scavenger | Tech Scavenger | 5 | 1 | +5% tech drop | - |
| field_repairs | Field Repairs | 5 | 1 | +0.1% HP regen | - |
| status_training | Status Training | 1 | 2 | unlocks status upgrades in run pool | gate_status_upgrades |
| variant_research | Variant Research | 1 | 3 | unlocks weapon variant drops | gate_weapon_variants |
| modding_bench | Modding Bench | 1 | 2 | unlocks mod drops and mod shop | gate_mods |

---

## Global Unlock Gates

| gate_id | req_account_level | effect |
|---------|-------------------|--------|
| gate_shop_tier_1 | 2 | allows T0 quad/truck and base weapons in shop |
| gate_status_upgrades | 3 | status upgrades can be unlocked (status_training) |
| gate_mods | 3 | mods can drop and be bought (modding_bench) |
| gate_shop_tier_2 | 4 | allows T1 vehicle variants |
| gate_weapon_variants | 5 | weapon variants can drop (variant_research) |
| gate_shop_tier_3 | 6 | allows T2 vehicle variants |
| gate_shop_tier_4 | 8 | allows T3 vehicle variants |
| gate_mod_slot_2 | 8 | unlocks second mod slot per weapon |

---

## Run Start Baseline (Hard First Run)

| rule_id | value | notes |
|---------|-------|-------|
| start_upgrades | 0 | no free upgrades |
| status_upgrades_in_pool | no | unlocked at gate_status_upgrades |
| weapon_variants_drop | no | unlocked at gate_weapon_variants |
| mods_in_pool | no | unlocked at gate_mods |
| base_weapons_available | limited | MG and Shotgun only |
| shop_access | limited | default vehicles only; other weapons at shop tier 1 |
| bounty_pool | limited | req_account_level gating |

---

## Run Difficulty Tiers

Harder tiers give significantly better rewards and higher drop chances.

| difficulty_id | req_account_level | enemy_hp_mult | enemy_damage_mult | enemy_speed_mult | spawn_rate_mult | reward_scrap_mult | reward_tech_mult | meta_xp_mult | run_xp_mult | drop_chance_mult | affix_spawn_mult | boss_drop_mult | mod_drop_mult | notes |
|--------------|-------------------|---------------|-------------------|------------------|-----------------|-------------------|------------------|--------------|-------------|------------------|------------------|---------------|--------------|-------|
| normal | 1 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | baseline |
| hard | 3 | 1.20 | 1.20 | 1.05 | 1.10 | 1.30 | 1.40 | 1.30 | 1.15 | 1.25 | 1.20 | 1.25 | 1.25 | rewarding |
| brutal | 6 | 1.45 | 1.45 | 1.10 | 1.20 | 1.60 | 1.80 | 1.60 | 1.35 | 1.40 | 1.30 | 1.40 | 1.40 | very rewarding |

Run difficulty stacking
- Final enemy HP = base_hp * wave_difficulty * enemy_hp_mult.
- Final enemy damage = base_damage * wave_difficulty * enemy_damage_mult.
- Final enemy speed = base_speed * sqrt(wave_difficulty) * enemy_speed_mult.
- Spawn rate uses wave pacing * spawn_rate_mult.
Wave difficulty comes from 07_HordeDirector_Waves.md and stacks multiplicatively with the run difficulty tier.

---

## Difficulty First-Clear Rewards (Meta)

| difficulty_id | reward_scrap | reward_tech | reward_meta_points | guaranteed_drop | notes |
|--------------|--------------|-------------|--------------------|-----------------|-------|
| normal | 60 | 2 | 0 | - | first clear bonus |
| hard | 120 | 4 | 1 | 1x mod (T1) | strong milestone |
| brutal | 200 | 6 | 2 | 1x weapon variant (boss pool) | big milestone |

---

## Economy Targets (Cost Curve)

| tier | target_runs_normal | target_runs_hard | target_runs_brutal | notes |
|------|--------------------|------------------|--------------------|------|
| T1 | 3-4 | 2-3 | 2 | first upgrades |
| T2 | 6-8 | 4-5 | 3-4 | mid-game power |
| T3 | 10-12 | 7-8 | 5-6 | endgame chase |

---

## Weapons - WMA Roster (6)

Baseline values from `MK1_Weapons_Stats.md` (proto).

| weapon_id | loc_key | display_name | mount | class | fire_rate | damage | range_m | aoe | status_tags | special |
|----------|---------|--------------|-------|-------|-----------|--------|---------|-----|------------|---------|
| mg | Weapon_MG | MG | roof | primary | 12/s | 3 | 50 | none | none | MK1 proto |
| shotgun | Weapon_Shotgun | Shotgun | front | secondary | 2.5/s | 6 (per pellet) | 50 | cone | none | MK1 proto |
| cannon | Weapon_Cannon | Cannon | roof | primary | 1.5/s | 18 | 50 | splash | none | MK1 proto |
| laser | Weapon_Laser | Laser | roof | primary | 6/s | 5 | 50 | line | none | MK1 proto |
| rockets | Weapon_Rockets | Rockets | roof | secondary | 1.2/s | 14 | 50 | splash | none | MK1 proto |
| mines | Weapon_Mines | Mines | rear | special | 0.8/s | 22 | 50 | radius | none | MK1 proto |

---

## Early Balance Guardrails (Tier 0)

| rule_id | value | notes |
|---------|-------|-------|
| base_dps_band | 0.9-1.1 | single-target DPS vs baseline grunt at optimal range |
| aoe_tradeoff | -10% single-target DPS | rockets/mines trade damage for clear |
| control_tradeoff | -10% DPS | if control is added early, reduce base damage |
| range_tradeoff | long-range -5% DPS | short-range +5% DPS at close range |
| sustain_tradeoff | accuracy decay | sustained weapons lose accuracy over time |

---

## Weapon Mods

| weapon_id | mod_id | mod_name | tier | effect | tradeoff | tags | req_account_level | source |
|----------|--------|----------|------|--------|----------|------|-------------------|--------|
| mg | mg_overclock | Overclocked Rods | T1 | +20% fire rate | -10% accuracy | burst | 3 | shop_t1 |
| mg | mg_stabilizer | Stabilizer Brace | T1 | -20% spread | -10% fire rate | precision | 3 | shop_t1 |
| mg | mg_hollowcore | Hollowcore Rounds | T2 | +15% dmg vs elites/bosses | -10% dmg vs non-elites | elite, single_target | 5 | elite_drop |
| shotgun | shotgun_wide_choke | Wide Choke | T1 | +25% cone | -15% pellet dmg | aoe | 3 | shop_t1 |
| shotgun | shotgun_tight_choke | Tight Choke | T1 | +25% range | -20% cone | precision | 3 | shop_t1 |
| shotgun | shotgun_bloodshot | Bloodshot | T2 | +10% dmg to bleeding targets | -5% base dmg | status, burst | 5 | bounty_reward |
| cannon | cannon_he_shells | HE Shells | T1 | +30% splash radius | -15% direct dmg | aoe | 4 | shop_t1 |
| cannon | cannon_ap_slug | AP Slug | T2 | +25% dmg vs elites/bosses | -20% splash | elite, single_target | 5 | elite_drop |
| cannon | cannon_fast_cycle | Fast Cycle | T2 | -20% cooldown | -10% dmg | burst, tempo | 5 | boss_drop |
| laser | laser_focus_lens | Focus Lens | T1 | +15% dmg | -10% beam width | single_target | 4 | shop_t1 |
| laser | laser_splitter | Beam Splitter | T2 | +25% beam width | -15% dmg | aoe | 5 | elite_drop |
| laser | laser_capacitor | Pulse Capacitor | T2 | +20% fire rate | -10% accuracy | burst | 6 | boss_drop |
| rockets | rockets_cluster | Cluster Payload | T2 | +2 mini rockets | -25% dmg each | aoe | 6 | boss_drop |
| rockets | rockets_guided | Guided Fins | T1 | +20% accuracy | -10% projectile speed | precision | 6 | shop_t1 |
| rockets | rockets_blastgel | Blast Gel | T2 | +15% splash dmg | -10% direct dmg | aoe | 6 | elite_drop |
| mines | mines_proximity | Proximity Sensor | T1 | +25% trigger radius | -10% dmg | control | 8 | shop_t1 |
| mines | mines_shrapnel | Shrapnel Core | T2 | +15% dmg | -15% trigger radius | damage | 8 | elite_drop |
| mines | mines_sticky | Sticky Resin | T2 | mines stick on hit | +0.3s arming time | control | 8 | event_reward |

---

## Mod Sources

| source_id | description | req_gate | base_drop_chance |
|-----------|-------------|----------|------------------|
| shop_t1 | buy once, becomes selectable in runs | gate_mods | - |
| elite_drop | elites drop a random mod | gate_mods | 8% |
| boss_drop | bosses drop a random mod | gate_mods | 18% |
| bounty_reward | fixed mod reward pool | gate_mods | - |
| event_reward | fixed mod reward pool | gate_mods | - |

Mod acquisition rules
- mods only drop for unlocked base weapons
- duplicate mods convert to scrap or rank-up (optional)
- drop chances scale with run difficulty

---

## Mod Shop Costs

| mod_tier | scrap_cost | tech_cost | notes |
|----------|------------|-----------|-------|
| T1 | 180 | 5 | available at gate_mods |
| T2 | 320 | 10 | unlocked via drops or shop after gate_mods |

---

## Inventory (Hub)

Infinite capacity. Items persist across runs.

| item_type | equip_slot | stackable | salvageable | notes |
|----------|------------|-----------|-------------|-------|
| weapon_variant | weapon_slot | no | yes | equip one variant per base weapon |
| mod | mod_slot | no | yes | slot 1 default, slot 2 at gate_mod_slot_2 |
| cosmetic | cosmetic_slot | no | no | appearance only |

Inventory rules
- Items come from drops, bounties, events, or shop.
- Equipped items are reserved and cannot be salvaged.
- Salvage rolls either scrap or tech (one outcome).
- Second mod slot unlocks at account level 8 (gate_mod_slot_2).

## Hub Loadout (Pre-Run)

| slot_id | slot_type | notes |
|---------|-----------|-------|
| primary_weapon | weapon | from unlocked base weapons |
| primary_variant | weapon_variant | must match primary weapon |
| primary_mod | mod | optional |
| primary_mod_2 | mod | requires gate_mod_slot_2 |
| secondary_weapon | weapon | from unlocked base weapons |
| secondary_variant | weapon_variant | must match secondary weapon |
| secondary_mod | mod | optional |
| secondary_mod_2 | mod | requires gate_mod_slot_2 |

## Salvage Outcomes

| item_type | tier | scrap_chance | scrap_min | scrap_max | tech_chance | tech_min | tech_max | notes |
|----------|------|--------------|-----------|-----------|-------------|----------|----------|-------|
| weapon_variant | any | 70% | 25 | 60 | 30% | 1 | 2 | one outcome |
| mod | T1 | 70% | 20 | 45 | 30% | 1 | 2 | one outcome |
| mod | T2 | 60% | 35 | 70 | 40% | 2 | 3 | one outcome |

---

## Build Tags (Glossary)

| tag | meaning | examples |
|-----|---------|----------|
| aoe | area clear | rockets, mines, shotgun_wide_choke |
| burst | short high damage | cannon_fast_cycle, mg_overclock |
| control | slow/stun/space | mines_proximity, shock variants |
| dot | damage over time | burn, poison, bleed |
| elite | bonus vs elites/bosses | cannon_ap_slug, mg_hollowcore |
| mobility | speed/turn | engine_tune, motorcycles |
| precision | accuracy/range | laser_focus_lens, rockets_guided |
| sustain | survivability | core_plating, field_repairs |
| economy | scrap/tech gain | salvage_magnet, tech_scavenger |

---

## Build Tags (Primary Assignments)

| item_type | item_id | tags |
|-----------|---------|------|
| weapon | mg | burst, precision |
| weapon | shotgun | aoe, burst |
| weapon | cannon | burst, elite |
| weapon | laser | precision, burst |
| weapon | rockets | aoe, burst |
| weapon | mines | aoe, control |
| status | freeze | control |
| status | burn | dot |
| status | poison | dot, elite |
| status | shock | control |
| status | bleed | dot |
| status | amplify | burst |
| status | slow | control |
| status | stun | control |
| vehicle_class | motorcycle | mobility |
| vehicle_class | quad | mobility, control |
| vehicle_class | jeep | sustain |
| vehicle_class | truck | sustain |
| meta_perk | weapon_calibration | burst |
| meta_perk | core_plating | sustain |
| meta_perk | salvage_magnet | economy |
| meta_perk | tech_scavenger | economy |

---

## Synergy Matrix

| tag_a | tag_b | synergy | notes |
|-------|-------|---------|-------|
| aoe | dot | crowd melts faster | burn/poison spreads |
| control | burst | safe damage window | freeze/shock then cannon |
| precision | amplify | delete elites | amplify variant + laser |
| mobility | close_range | kiting uptime | motorcycle + shotgun |
| sustain | dot | safe attrition | truck + burn/poison |
| economy | aoe | faster farming | rockets + salvage_magnet |
| control | aoe | zone denial | mines + slow |
| elite | precision | boss focus | cannon_ap_slug + laser |

---

## Build Recipes (Examples)

| build_id | name | core_variant | secondary | vehicle | character | key_mods | key_upgrades | meta_perks | playstyle |
|----------|------|--------------|-----------|---------|-----------|----------|--------------|------------|-----------|
| build_shock_lock | Shock Lock | mg_shock | mines_slow | quad_vortex | rixa_chromlilie | mg_stabilizer, mines_proximity | fire_rate, movement_speed | gyro_stabilizers, weapon_calibration | control, chain stuns |
| build_burn_flood | Burn Flood | rockets_burn | shotgun_burn | truck_colossus | marek_schrottanker | rockets_cluster, shotgun_wide_choke | status_burn, damage_boost | core_plating, field_repairs | area melt, slow push |
| build_poison_breaker | Poison Breaker | cannon_poison | laser_amplify | jeep_warden | marek_schrottanker | cannon_ap_slug, laser_focus_lens | status_poison, damage_boost | armor_rivets, weapon_calibration | elite killer |
| build_freeze_glass | Freeze Glass | laser_freeze | mg_freeze | moto_needle | rixa_chromlilie | laser_focus_lens, mg_overclock | status_freeze, crit_chance | engine_tune, gyro_stabilizers | pick targets fast |
| build_bleed_blender | Bleed Blender | shotgun_bleed | mg_bleed | quad_grit | rixa_chromlilie | shotgun_bloodshot, mg_hollowcore | fire_rate, damage_boost | weapon_calibration, salvage_magnet | short range shred |
| build_amplify_beam | Amplify Beam | laser_amplify | cannon_amplify | jeep_ranger | marek_schrottanker | laser_capacitor, cannon_fast_cycle | crit_chance, damage_boost | weapon_calibration, tech_scavenger | burst elites |
| build_mine_fortress | Mine Fortress | mines_poison | rockets_poison | truck_bulkhead | marek_schrottanker | mines_sticky, rockets_blastgel | status_poison, armor | core_plating, field_repairs | zone denial |
| build_speed_crit | Speed Crit | mg_amplify | shotgun_shock | moto_ion | rixa_chromlilie | mg_overclock, shotgun_tight_choke | crit_chance, movement_speed | engine_tune, weapon_calibration | high tempo |

---

## Weapon Archetypes - WMA List (6)

| weapon_id | archetype | role_notes |
|----------|-----------|------------|
| mg | MG | sustained hitscan |
| cannon | Cannon | punchy single shots |
| shotgun | Shotgun | close clear |
| rockets | Rockets | big splash |
| laser | Laser | sustained line |
| mines | Mines | area denial |

---

## Weapon Unlocks (Meta Shop)

| weapon_id | req_account_level | shop_scrap_cost | shop_tech_cost | unlocked_default |
|-----------|-------------------|-----------------|----------------|------------------|
| mg | 1 | 0 | 0 | yes |
| shotgun | 1 | 0 | 0 | yes |
| cannon | 2 | 160 | 5 | no |
| laser | 2 | 180 | 6 | no |
| rockets | 2 | 200 | 6 | no |
| mines | 2 | 220 | 7 | no |

---

## Weapon Variants (Status)

Status variants drop from rare enemies or bosses and are not sold in shop.
All base weapons exist in all status variants (freeze, burn, poison, shock, bleed, amplify, slow, stun).

| variant_id | base_weapon_id | status_effect_id | proc_chance | stat_delta | source |
|-----------|-----------------|------------------|-------------|-----------|--------|
| mg_freeze | mg | freeze | 0.10 | -10% base damage | rare_affix_or_boss |
| mg_burn | mg | burn | 0.10 | -10% base damage | rare_affix_or_boss |
| mg_poison | mg | poison | 0.10 | -10% base damage | rare_affix_or_boss |
| mg_shock | mg | shock | 0.10 | -10% base damage | rare_affix_or_boss |
| mg_bleed | mg | bleed | 0.10 | -10% base damage | rare_affix_or_boss |
| mg_amplify | mg | amplify | 0.10 | -10% base damage | rare_affix_or_boss |
| mg_slow | mg | slow | 0.08 | -10% base damage | rare_affix_or_boss |
| mg_stun | mg | stun | 0.06 | -10% base damage | rare_affix_or_boss |
| shotgun_freeze | shotgun | freeze | 0.10 | -10% base damage | rare_affix_or_boss |
| shotgun_burn | shotgun | burn | 0.10 | -10% base damage | rare_affix_or_boss |
| shotgun_poison | shotgun | poison | 0.10 | -10% base damage | rare_affix_or_boss |
| shotgun_shock | shotgun | shock | 0.10 | -10% base damage | rare_affix_or_boss |
| shotgun_bleed | shotgun | bleed | 0.10 | -10% base damage | rare_affix_or_boss |
| shotgun_amplify | shotgun | amplify | 0.10 | -10% base damage | rare_affix_or_boss |
| shotgun_slow | shotgun | slow | 0.08 | -10% base damage | rare_affix_or_boss |
| shotgun_stun | shotgun | stun | 0.06 | -10% base damage | rare_affix_or_boss |
| cannon_freeze | cannon | freeze | 0.10 | -10% base damage | rare_affix_or_boss |
| cannon_burn | cannon | burn | 0.10 | -10% base damage | rare_affix_or_boss |
| cannon_poison | cannon | poison | 0.10 | -10% base damage | rare_affix_or_boss |
| cannon_shock | cannon | shock | 0.10 | -10% base damage | rare_affix_or_boss |
| cannon_bleed | cannon | bleed | 0.10 | -10% base damage | rare_affix_or_boss |
| cannon_amplify | cannon | amplify | 0.10 | -10% base damage | rare_affix_or_boss |
| cannon_slow | cannon | slow | 0.08 | -10% base damage | rare_affix_or_boss |
| cannon_stun | cannon | stun | 0.06 | -10% base damage | rare_affix_or_boss |
| laser_freeze | laser | freeze | 0.10 | -10% base damage | rare_affix_or_boss |
| laser_burn | laser | burn | 0.10 | -10% base damage | rare_affix_or_boss |
| laser_poison | laser | poison | 0.10 | -10% base damage | rare_affix_or_boss |
| laser_shock | laser | shock | 0.10 | -10% base damage | rare_affix_or_boss |
| laser_bleed | laser | bleed | 0.10 | -10% base damage | rare_affix_or_boss |
| laser_amplify | laser | amplify | 0.10 | -10% base damage | rare_affix_or_boss |
| laser_slow | laser | slow | 0.08 | -10% base damage | rare_affix_or_boss |
| laser_stun | laser | stun | 0.06 | -10% base damage | rare_affix_or_boss |
| rockets_freeze | rockets | freeze | 0.10 | -10% base damage | rare_affix_or_boss |
| rockets_burn | rockets | burn | 0.10 | -10% base damage | rare_affix_or_boss |
| rockets_poison | rockets | poison | 0.10 | -10% base damage | rare_affix_or_boss |
| rockets_shock | rockets | shock | 0.10 | -10% base damage | rare_affix_or_boss |
| rockets_bleed | rockets | bleed | 0.10 | -10% base damage | rare_affix_or_boss |
| rockets_amplify | rockets | amplify | 0.10 | -10% base damage | rare_affix_or_boss |
| rockets_slow | rockets | slow | 0.08 | -10% base damage | rare_affix_or_boss |
| rockets_stun | rockets | stun | 0.06 | -10% base damage | rare_affix_or_boss |
| mines_freeze | mines | freeze | 0.10 | -10% base damage | rare_affix_or_boss |
| mines_burn | mines | burn | 0.10 | -10% base damage | rare_affix_or_boss |
| mines_poison | mines | poison | 0.10 | -10% base damage | rare_affix_or_boss |
| mines_shock | mines | shock | 0.10 | -10% base damage | rare_affix_or_boss |
| mines_bleed | mines | bleed | 0.10 | -10% base damage | rare_affix_or_boss |
| mines_amplify | mines | amplify | 0.10 | -10% base damage | rare_affix_or_boss |
| mines_slow | mines | slow | 0.08 | -10% base damage | rare_affix_or_boss |
| mines_stun | mines | stun | 0.06 | -10% base damage | rare_affix_or_boss |

---

## Vehicles

Each class has multiple variants with clear pros/cons and rising shop costs.

| vehicle_id | loc_key | display_name | class | tier | req_account_level | max_speed | accel | traction | base_hp | base_armor | base_shield | boost_multiplier | boost_duration_s | boost_cooldown_s | boost_charges | perk | drawback | shop_scrap_cost | shop_tech_cost | unlocked_default |
|-----------|---------|--------------|-------|------|-------------------|-----------|-------|-----------|---------|------------|-------------|-----------------|-----------------|------------------|---------------|------|----------|-----------------|----------------|------------------|
| motorcycle | Vehicle_Motorcycle | Motorcycle | motorcycle | T0 | 1 | 26 | 110 | 1.35 | 90 | 5 | 20 | 1.6 | 1.2 | 8 | 1 | small profile | low armor | 0 | 0 | yes |
| moto_rustwind | Vehicle_Motorcycle_Rustwind | Rustwind | motorcycle | T1 | 4 | 29 | 125 | 1.30 | 88 | 5 | 22 | 1.6 | 1.2 | 8 | 1 | top speed | fragile | 320 | 9 | no |
| moto_needle | Vehicle_Motorcycle_Needle | Needle | motorcycle | T2 | 6 | 28 | 120 | 1.60 | 92 | 5 | 24 | 1.6 | 1.2 | 8 | 2 | high traction | twitchy handling | 540 | 14 | no |
| moto_ion | Vehicle_Motorcycle_Ion | Ion | motorcycle | T3 | 8 | 30 | 135 | 1.45 | 100 | 6 | 26 | 1.6 | 1.2 | 8 | 2 | best all-round speed | weapon spread +10% | 820 | 24 | no |
| quad | Vehicle_Quad | Quad | quad | T0 | 2 | 24 | 120 | 1.50 | 95 | 4 | 18 | 1.6 | 1.2 | 8 | 1 | high traction | low armor | 180 | 5 | no |
| quad_grit | Vehicle_Quad_Grit | Grit | quad | T1 | 4 | 25 | 130 | 1.45 | 105 | 5 | 22 | 1.6 | 1.2 | 8 | 1 | accel burst | lower top speed | 340 | 10 | no |
| quad_vortex | Vehicle_Quad_Vortex | Vortex | quad | T2 | 6 | 26 | 135 | 1.60 | 100 | 4 | 24 | 1.6 | 1.2 | 8 | 1 | elite handling | fragile | 560 | 15 | no |
| quad_bolt | Vehicle_Quad_Bolt | Bolt | quad | T3 | 8 | 27 | 145 | 1.55 | 110 | 5 | 26 | 1.6 | 1.2 | 8 | 2 | best quad overall | big profile | 840 | 24 | no |
| jeep | Vehicle_Jeep | Jeep | jeep | T0 | 1 | 22 | 100 | 1.20 | 110 | 8 | 30 | 1.6 | 1.2 | 8 | 1 | coop default | average speed | 0 | 0 | yes |
| jeep_sentinel | Vehicle_Jeep_Sentinel | Sentinel | jeep | T1 | 4 | 22 | 105 | 1.10 | 125 | 10 | 36 | 1.6 | 1.2 | 8 | 1 | tougher frame | low traction | 360 | 11 | no |
| jeep_ranger | Vehicle_Jeep_Ranger | Ranger | jeep | T2 | 6 | 24 | 110 | 1.30 | 120 | 9 | 34 | 1.6 | 1.2 | 8 | 2 | balanced upgrade | no standout | 600 | 16 | no |
| jeep_warden | Vehicle_Jeep_Warden | Warden | jeep | T3 | 8 | 24 | 115 | 1.20 | 140 | 12 | 42 | 1.6 | 1.2 | 8 | 2 | best durability | slow start | 880 | 26 | no |
| truck | Vehicle_Truck | Truck | truck | T0 | 2 | 18 | 85 | 0.90 | 150 | 15 | 40 | 1.6 | 1.2 | 8 | 2 | heavy push | slow | 220 | 6 | no |
| truck_bulkhead | Vehicle_Truck_Bulkhead | Bulkhead | truck | T1 | 4 | 18 | 90 | 0.85 | 175 | 18 | 50 | 1.6 | 1.2 | 8 | 2 | huge armor | sluggish | 380 | 12 | no |
| truck_anchor | Vehicle_Truck_Anchor | Anchor | truck | T2 | 6 | 19 | 95 | 0.95 | 165 | 17 | 46 | 1.6 | 1.2 | 8 | 2 | better control | less armor | 640 | 17 | no |
| truck_colossus | Vehicle_Truck_Colossus | Colossus | truck | T3 | 8 | 20 | 100 | 0.90 | 190 | 20 | 60 | 1.6 | 1.2 | 8 | 3 | best tank | very expensive | 900 | 28 | no |

---

## Characters

| character_id | loc_key | display_name | boost_bonus | status_chance_bonus | move_speed | crit | pickup_radius | signature |
|-------------|---------|--------------|---------|------------|------------|------|---------------|-----------|
| rixa_chromlilie | Character_RixaChromlilie | Rixa "Chromlilie" Voss | +25% | +6% | +10% | +5% | +10% | Bully XL (2/run) |
| marek_schrottanker | Character_MarekSchrottanker | Marek "Schrottanker" Graul | +10% | +4% | -8% | -2% | +20% | Magnetsturm (2/run) |

---

## Defense Model (Player/Vehicle)

Armor is defense; it reduces HP damage with diminishing returns (player/vehicle only).

Rules
- Damage applies to shield first. Shield ignores armor.
- Remaining damage applies to HP and is reduced by armor.
- damage_after_armor = raw_damage * (100 / (100 + armor_total))
- armor_total = base_armor (vehicle) + armor upgrades + meta perks.
- Enemies have no armor stat; elites can use hit_zone_mod for directional damage.

Armor sources
- base_armor from vehicle (flat, additive).
- upgrades and meta perks add flat armor.

---

## Boost System (Vehicle Burst)

Boost is a short speed burst for repositioning; available to all vehicles from start.

| boost_param | value | notes |
|------------|-------|-------|
| boost_multiplier | 1.6 | multiplies max_speed during boost |
| boost_duration_s | 1.2 | base duration |
| boost_cooldown_s | 8 | per charge |
| boost_charges | 1 | base charges per vehicle |

Defaults shown; vehicles override in VehicleData (see Vehicles table).

Boost scaling
- boost_bonus scales boost_multiplier and boost_duration (percent).
- boost is vehicle-based (VehicleData) and has no ammo/heat.

Status scaling
- status_chance_bonus adds flat status chance to on-hit procs.

---

## Talents

### Passive Traits

| trait_id | character_id | name | effect |
|---------|--------------|------|--------|
| chromrausch | rixa_chromlilie | Chromrausch | each buff grants +3% damage for 6s, stacks to 5 |
| schrottkern | marek_schrottanker | Schrottkern | every 5th pickup gives 5% shield, max 25% |

### Passive Skillpoints

| skill_id | character_id | stat | per_level | notes |
|---------|--------------|------|-----------|-------|
| rixa_buff_duration | rixa_chromlilie | buff_duration | +5% | additive |
| rixa_status_chance | rixa_chromlilie | status_chance | +3% | chance |
| rixa_aoe_radius | rixa_chromlilie | aoe_radius | +5% | additive |
| rixa_pickup_radius | rixa_chromlilie | pickup_radius | +5% | additive |
| rixa_crit_damage | rixa_chromlilie | crit_damage | +5% | additive |
| marek_shield_capacity | marek_schrottanker | shield_capacity | +5% | additive |
| marek_magnet_radius | marek_schrottanker | magnet_radius | +5% | additive |
| marek_drone_damage | marek_schrottanker | drone_damage | +5% | additive |
| marek_armor | marek_schrottanker | armor | +2 | flat |
| marek_hp_regen | marek_schrottanker | hp_regen | +0.2%/s | additive |

Passive skillpoints progression rules
- levels 1-2 cost 1 pt, 3-4 cost 2 pts, 5-6 cost 3 pts, cost +1 every 2 levels
- levels 1-6 full value, 7-10 at 50%, 11+ at 25%
- hardcaps per stat (additive +40%, chance +20% default)

### Skill Tree Nodes

| node_id | character_id | branch_id | tier | node_name | effect | base_value | tags |
|--------|--------------|-----------|------|-----------|--------|------------|------|
| chrom_gabe | rixa_chromlilie | chrom_alchemie | 1 | Chrom-Gabe | buffs grant damage | +12% dmg for 6s | buff, burst |
| ueberlack | rixa_chromlilie | chrom_alchemie | 2 | Ueberlack | buffs cause AoE | 20% damage as AoE | aoe, burst |
| chrom_overclock | rixa_chromlilie | chrom_alchemie | 3 | Chrom-Overclock | buff stacks add crit dmg | +15% crit dmg | crit, buff |
| glanzkoller | rixa_chromlilie | chrom_alchemie | 4 | Glanzkoller | every 5th buff shocks | 0.8s stun | control, aoe |
| secco_toast | rixa_chromlilie | secco_chaos | 1 | Secco-Toast | radius fire rate buff | +8% fire rate for 6s | tempo, buff |
| kater_ketten | rixa_chromlilie | secco_chaos | 2 | Kater-Ketten | every 3rd kill confuses | 2s confuse | control |
| hangover_herz | rixa_chromlilie | secco_chaos | 3 | Hangover-Herz | confused take more dmg | +15% dmg taken | debuff |
| party_rausch | rixa_chromlilie | secco_chaos | 4 | Party-Rausch | periodic mass charm | 0.6s charm every 12s | control, charm |
| kuschelblick | rixa_chromlilie | herzbrecherin | 1 | Kuschelblick | charm on hit | 10% chance, 2s | charm |
| giftige_liebe | rixa_chromlilie | herzbrecherin | 2 | Giftige Liebe | charm leaves DOT trail | light DOT | dot |
| eifersucht | rixa_chromlilie | herzbrecherin | 3 | Eifersucht | charm ends with taunt | 1s taunt | control |
| fataler_kuss | rixa_chromlilie | herzbrecherin | 4 | Fataler Kuss | charmed explode on death | small AoE | aoe |
| polwechsel | marek_schrottanker | magnetik | 1 | Polwechsel | periodic pull impulse | every 15s, 1m pull | control |
| metallregen | marek_schrottanker | magnetik | 2 | Metallregen | magnetfield adds loot | +10% loot | utility |
| eddy_kaefig | marek_schrottanker | magnetik | 3 | Eddy-Kaefig | slowed take more dmg | +20% dmg taken | debuff |
| schwerkraftknoten | marek_schrottanker | magnetik | 4 | Schwerkraftknoten | elites held in field | 1s hold | control |
| schrotthummeln | marek_schrottanker | drohnenwerk | 1 | Schrotthummeln | 2 drones fire | 2 drones | summon |
| akkustand | marek_schrottanker | drohnenwerk | 2 | Akkustand | drone hits charge ability | +1% per hit | utility |
| saegezahn | marek_schrottanker | drohnenwerk | 3 | Saegezahn | drones apply bleed | light DOT | dot |
| schwarmbefehl | marek_schrottanker | drohnenwerk | 4 | Schwarmbefehl | drones focus burst | burst on mark | burst |
| plattenpanzer | marek_schrottanker | bollwerk | 1 | Plattenpanzer | armor up, spread down | +10 armor, -5% spread | defense |
| rammbarriere | marek_schrottanker | bollwerk | 2 | Rammbarriere | contact taunt | 1s taunt | control |
| reparatur_fuge | marek_schrottanker | bollwerk | 3 | Reparatur-Fuge | periodic repair | +2% HP every 20s | sustain |
| eiserne_klammer | marek_schrottanker | bollwerk | 4 | Eiserne Klammer | dmg reduction at low HP | -25% dmg for 6s | defense |

---

## Upgrades

### Run Upgrade Rarity (Global + Character)

All run upgrades can roll any rarity. Rarity is rolled on each upgrade offer or reward.
Base values in tables are common baseline.

| rarity_id | weight_normal | weight_hard | weight_brutal | value_mult | notes |
|-----------|---------------|-------------|---------------|-----------|-------|
| common | 70 | 60 | 50 | 1.00 | baseline |
| uncommon | 20 | 24 | 24 | 1.15 | stronger |
| rare | 8 | 11 | 15 | 1.35 | build defining |
| epic | 2 | 4 | 7 | 1.60 | rare spike |
| legendary | 0 | 1 | 4 | 1.90 | cap 1 per run |

Rarity rules
- Roll rarity first, then upgrade from pool (respecting unlock gates).
- Multiply numeric values by value_mult (flat or percent).
- Non-numeric effects scale duration/chance/radius by value_mult when applicable.

### Common Run Upgrades

| upgrade_id | loc_key | upgrade_type | value | is_multiplier | stacking | tags | notes | rarity_pool |
|-----------|---------|--------------|-------|---------------|----------|------|-------|-------------|
| damage_boost | Upgrade_DamageBoost | Damage | +10% | yes | yes | offense | baseline damage up | all |
| fire_rate | Upgrade_FireRate | FireRate | +15% | yes | yes | offense | rate of fire up | all |
| movement_speed | Upgrade_Speed | Movement | +5% | yes | yes | mobility | move speed up | all |
| armor | Upgrade_Armor | Armor | +10 | no | yes | defense | flat armor | all |
| health | Upgrade_Health | Health | +20 | no | yes | defense | flat HP | all |
| shield | Upgrade_Shield | Shield | +20 | no | yes | defense | flat shield | all |
| health_regen | Upgrade_HealthRegen | HealthRegen | +0.3%/s | no | yes | defense | sustain | all |
| crit_chance | Upgrade_CritChance | CritChance | +6% | no | yes | offense | crit chance | all |
| loot_magnet | Upgrade_LootMagnet | LootMagnetRadius | +20% | yes | yes | utility | pickup radius | all |
| boost | Upgrade_Boost | Boost | +20% | yes | yes | mobility | boost duration + speed | all |
| status_freeze | Upgrade_Freeze | StatusEffectChance | +12% | no | yes | status_freeze | freeze proc | all |
| status_burn | Upgrade_Burn | StatusEffectChance | +12% | no | yes | status_burn | burn proc | all |
| status_poison | Upgrade_Poison | StatusEffectChance | +12% | no | yes | status_poison | poison proc | all |
| shock_burst | Upgrade_ShockBurst | Custom | on kill: 20% weapon dmg in 3m | - | yes | aoe | from sample upgrade | all |

### Upgrade Aliases / Named Variants

| alias_id | alias_name | base_upgrade_id | notes |
|---------|------------|-----------------|-------|
| rapid_fire | Rapid Fire | fire_rate | sample upgrade name |
| armor_plating | Armor Plating | armor | sample upgrade name |
| magnet_core | Magnet Core | loot_magnet | sample upgrade name |
| critical_bloom | Critical Bloom | crit_chance | sample upgrade name |
| frost_bite | Frost Bite | status_freeze | sample upgrade name |

### Character-Specific Run Upgrades

| upgrade_id | character_id | name | effect | value | synergy | rarity_pool |
|-----------|--------------|------|--------|-------|---------|-------------|
| rixa_chrom_bonbon | rixa_chromlilie | Chrom-Bonbon | buff duration longer | +20% buff duration | Chromrausch, Glanzkoller | all |
| rixa_lipstick_crit | rixa_chromlilie | Lipstick Crit | crit chance up | +6% crit chance | Chrom-Overclock | all |
| rixa_secco_pulse | rixa_chromlilie | Secco-Pulse | fire rate buff stronger | +6% fire rate during Secco-Toast | Party-Rausch | all |
| rixa_herzmagnet | rixa_chromlilie | Herzmagnet | charm chance up | +6% charm chance | Fataler Kuss | all |
| rixa_chromsplitter | rixa_chromlilie | Chromsplitter | AoE damage up | +15% AoE damage | Ueberlack | all |
| rixa_hundeleine | rixa_chromlilie | Hundeleine | Bully XL leaves blood trail | DOT 20 dmg over 3s | Giftige Liebe | all |
| marek_magnet_linse | marek_schrottanker | Magnet-Linse | magnetfield stronger | -10% enemy speed in field | Eddy-Kaefig | all |
| marek_schrottkrone | marek_schrottanker | Schrottkrone | shield capacity up | +10% max shield | Schrottkern | all |
| marek_schraubenschwarm | marek_schrottanker | Schraubenschwarm | drone fire rate up | +15% drone fire rate | Schwarmbefehl | all |
| marek_stahlfaust | marek_schrottanker | Stahlfaust | taunt longer | +0.5s taunt duration | Rammbarriere | all |
| marek_glaettung | marek_schrottanker | Glaettung | spread further reduced | -10% spread | Plattenpanzer | all |
| marek_generator_herz | marek_schrottanker | Generator-Herz | ability charge faster | +8% ability charge rate | Akkustand | all |

---

## Status Effects

| effect_id | loc_key | effect_type | duration_s | stack_rule | speed_mult | tick_damage | tick_interval_s | damage_taken_mult | disable_attack | notes |
|----------|---------|-------------|------------|------------|------------|-------------|-----------------|-------------------|----------------|-------|
| freeze | Effect_Freeze | Freeze | 5 | 2 stacks = full stop | 0.3 | - | - | - | no | blue tint, ice particles |
| burn | Effect_Burn | Burn | 8 | refresh | - | 5 | 0.5 | - | no | orange tint, flame particles |
| poison | Effect_Poison | Poison | 6 | refresh | - | 3 | 0.5 | - | no | green tint, DOT |
| stun | Effect_Stun | Stun | 0.6 | refresh | 0.0 | - | - | - | yes | full disable |
| slow | Effect_Slow | Slow | 4 | refresh | 0.6 | - | - | - | no | movement reduction |
| bleed | Effect_Bleed | Bleed | 5 | refresh | - | 3 | 0.5 | - | no | light DOT |
| amplify | Effect_Amplify | Amplify | 5 | refresh | - | - | - | 1.15 | no | extra damage taken |
| shock | Effect_Shock | Shock (alias) | 0.4 | refresh | 0.8 | - | - | - | yes | brief disable or aim drift |

---

## Status Effect Triggers (Sources)

| trigger_id | source_type | source_ref | status_effect_id | proc_chance | notes |
|------------|-------------|------------|------------------|-------------|-------|
| trigger_upgrade_freeze | upgrade | status_freeze | freeze | 0.12 | requires status_training |
| trigger_upgrade_burn | upgrade | status_burn | burn | 0.12 | requires status_training |
| trigger_upgrade_poison | upgrade | status_poison | poison | 0.12 | requires status_training |
| trigger_weapon_variants | weapon_variant | any | from variant table | from variant table | drop-only, weighted |
| trigger_affix_frostbound | enemy_affix | affix_frostbound | freeze | 1.00 | rare enemy hits apply |
| trigger_affix_emberclad | enemy_affix | affix_emberclad | burn | 1.00 | rare enemy hits apply |
| trigger_affix_toxic | enemy_affix | affix_toxic | poison | 1.00 | rare enemy hits apply |
| trigger_affix_storm | enemy_affix | affix_storm | shock | 1.00 | rare enemy hits apply |

---

## Rare Enemy Affixes (Status Carriers)

| affix_id | name | applied_to | spawn_chance | status_on_hit | drop_pool_id | notes |
|---------|------|------------|--------------|---------------|--------------|-------|
| affix_frostbound | Frostbound | T1-T3 enemies | 0.8% | freeze | drop_pool_status_common | blue glow, icy trail |
| affix_emberclad | Emberclad | T1-T3 enemies | 0.8% | burn | drop_pool_status_common | orange glow, sparks |
| affix_toxic | Toxic | T2-T3 enemies | 0.6% | poison | drop_pool_status_common | green mist |
| affix_storm | Storm | T2-T3 enemies | 0.5% | shock | drop_pool_status_common | electric arcs |

---

## Drop Pools (Weapon Variants)

| drop_pool_id | drop_type | drop_ids | drop_chance | notes |
|--------------|----------|----------|-------------|-------|
| drop_pool_status_common | weapon_variant | mg_freeze, mg_burn, mg_poison, mg_shock, mg_bleed, mg_amplify, mg_slow, mg_stun, shotgun_freeze, shotgun_burn, shotgun_poison, shotgun_shock, shotgun_bleed, shotgun_amplify, shotgun_slow, shotgun_stun, cannon_freeze, cannon_burn, cannon_poison, cannon_shock, cannon_bleed, cannon_amplify, cannon_slow, cannon_stun, laser_freeze, laser_burn, laser_poison, laser_shock, laser_bleed, laser_amplify, laser_slow, laser_stun, rockets_freeze, rockets_burn, rockets_poison, rockets_shock, rockets_bleed, rockets_amplify, rockets_slow, rockets_stun, mines_freeze, mines_burn, mines_poison, mines_shock, mines_bleed, mines_amplify, mines_slow, mines_stun | 12% | rare affix death, weighted, unlocked only, scaled by difficulty |
| drop_pool_status_boss | weapon_variant | mg_freeze, mg_burn, mg_poison, mg_shock, mg_bleed, mg_amplify, mg_slow, mg_stun, shotgun_freeze, shotgun_burn, shotgun_poison, shotgun_shock, shotgun_bleed, shotgun_amplify, shotgun_slow, shotgun_stun, cannon_freeze, cannon_burn, cannon_poison, cannon_shock, cannon_bleed, cannon_amplify, cannon_slow, cannon_stun, laser_freeze, laser_burn, laser_poison, laser_shock, laser_bleed, laser_amplify, laser_slow, laser_stun, rockets_freeze, rockets_burn, rockets_poison, rockets_shock, rockets_bleed, rockets_amplify, rockets_slow, rockets_stun, mines_freeze, mines_burn, mines_poison, mines_shock, mines_bleed, mines_amplify, mines_slow, mines_stun | 20% | boss kill, weighted, unlocked only, scaled by difficulty |

---

## Variant Drop Weights

Only rolls for unlocked base weapons and after gate_weapon_variants.

| status_effect_id | weight_common | weight_boss | notes |
|------------------|---------------|-------------|-------|
| burn | 1.0 | 1.0 | frequent |
| poison | 1.0 | 0.9 | frequent |
| freeze | 0.9 | 0.9 | common control |
| shock | 0.8 | 1.0 | boss bias |
| bleed | 0.8 | 0.8 | common |
| amplify | 0.6 | 1.2 | boss bias |
| slow | 0.6 | 0.6 | less common |
| stun | 0.4 | 0.5 | rare |

| base_weapon_id | weight | notes |
|----------------|--------|-------|
| mg | 1.0 | baseline |
| shotgun | 1.0 | baseline |
| cannon | 0.9 | unlock tier |
| laser | 0.9 | unlock tier |
| rockets | 0.8 | late unlock |
| mines | 0.8 | late unlock |

---

## Drop Protection (Pity)

| drop_pool_id | pity_counter | guarantee_on_count | notes |
|--------------|-------------|--------------------|-------|
| drop_pool_status_common | 8 | 1 | after 8 rare-affix kills without variant drop |
| drop_pool_status_boss | 3 | 1 | after 3 boss kills without variant drop |

---

## Variant Weight Difficulty Bonus

| difficulty_id | status_effect_id | weight_mult | notes |
|--------------|------------------|-------------|-------|
| hard | amplify | 1.2 | more rewarding |
| hard | stun | 1.2 | more rewarding |
| brutal | amplify | 1.4 | boss chase |
| brutal | stun | 1.4 | rare reward |
| brutal | shock | 1.2 | control reward |

---

## Boss Drops (Weapon Variants)

| boss_id | drop_pool_id | drop_chance | notes |
|--------|--------------|-------------|-------|
| ash_titan | drop_pool_status_boss | 25% | bias toward burn |
| mire_king | drop_pool_status_boss | 25% | bias toward poison |
| chrome_jugger | drop_pool_status_boss | 25% | bias toward shock/amplify |

---

## Bounties (12, machbar)

Upgrade rewards (when present) roll from the combined run-upgrade pool:
global upgrades + character-specific upgrades, run-only.

| bounty_id | title_de | objective_type | objective_detail | target | time_limit_s | req_account_level | reward_scrap | reward_tech | difficulty |
|----------|----------|----------------|------------------|--------|--------------|-------------------|--------------|-------------|------------|
| wrecking_crew | Abrisskommando | kill_count | toete Grunts oder Runner | 80 | - | 1 | 28 | 2 | Medium |
| spitter_purge | Spitter-Saeuberung | kill_count | toete Spitter (Venom Lurker oder Plague Spreader) | 20 | - | 2 | 30 | 2 | Medium |
| shock_discipline | Schockdisziplin | status_count | verursache Shock | 18 | - | 5 | 32 | 1 | Hard |
| burn_protocol | Brandprotokoll | damage_total | verursache Burn-Schaden | 400 | - | 3 | 34 | 1 | Hard |
| rapid_clear | Schnellraeumung | wave_time | 2 Wellen unter 55s | 2 | - | 2 | 35 | 2 | Hard |
| elite_eraser | Elite-Ausloescher | kill_count | toete Elites | 2 | - | 3 | 36 | 3 | Hard |
| no_hit_wave | Trefferlose Welle | no_hit | ueberlebe eine Welle ohne Schaden | 1 | - | 2 | 38 | 2 | Hard |
| scrap_sprint | Schrott-Sprint | resource_collect | sammle Scrap vor Extraktion | 90 | - | 1 | 40 | 2 | Hard |
| extraction_loaded | Beladene Extraktion | extraction_resource | erreiche Extraktion mit Scrap | 110 | - | 2 | 45 | 2 | Hard |
| team_endurance | Team-Ausdauer | team_kill_time | teamweit 140 Kills + 10 min ueberleben | 140 | 600 | 3 | 50 | 3 | Hard |
| chain_reaction | Kettenreaktion | multikill | toete 12 Gegner in 4s | 12 | 4 | 2 | 36 | 2 | Hard |
| tech_hoarder | Tech-Horter | resource_collect | sammle Tech in einer Run-Session | 6 | - | 2 | 34 | 3 | Medium |

---

## Map Events

Upgrade rewards (when present) roll from the combined run-upgrade pool:
global upgrades + character-specific upgrades, run-only.

| event_id | name_de | event_type | objective | target | time_limit_s | req_account_level | reward | notes |
|---------|---------|------------|-----------|--------|--------------|-------------------|--------|-------|
| event_sieg_letters | Buchstabenjagd S-I-E-G | collect | sammle Buchstaben S-I-E-G | 4 | 180 | 2 | 1 Upgrade + 20 Scrap | letters spawn across map |
| event_kill_timer | Kill-Rush | kill_count | toete Gegner vor Timer | 40 | 60 | 1 | 25 Scrap + 1 Tech | short burst |
| event_multikill | Mehrfach-Kill | multikill | toete Gegner in kurzer Zeit | 10 | 3 | 2 | 20 Scrap + temporary damage buff | works well with AoE |
| event_hold_beacon | Haltezone | defend | halte Beacon-Zone | 30 | 30 | 3 | 30 Scrap + 2 Tech | contested zone |
| event_elite_hunt | Elite-Jagd | kill_target | toete roamenden Elite | 1 | 90 | 4 | 35 Scrap + 2 Tech | elite spawns nearby |
| event_destroy_totems | Totem-Purge | destroy | zerstoere Korruptionstotems | 3 | 90 | 5 | 25 Scrap + status chance buff | totems are stationary |
| event_scrap_delivery | Schrott-Lieferung | deliver | bringe Kisten zur Sammelstelle | 3 | 120 | 2 | 40 Scrap | crate carry |
| event_drone_escort | Drohnen-Eskorte | escort | eskortiere Drohne zum Ziel | 1 | 60 | 3 | 1 Tech + heal pickup | drone moves slowly |
| event_checkpoint_sprint | Checkpoint-Sprint | race | fahre durch Checkpoints | 6 | 45 | 1 | 20 Scrap + speed buff | path marked on map |

---

## Enemies (Base Roster)

| enemy_id | loc_key | role | hp | speed | damage | behavior | tier |
|---------|---------|------|----|-------|--------|----------|------|
| boar_grunt | Enemy_BoarGrunt | chaser | 20 | 5 | 5 | melee | T1 |
| hyena_runner | Enemy_HyenaRunner | chaser | 10 | 8 | 3 | agile | T1 |
| raven_swooper | Enemy_RavenSwooper | disruptor | 15 | 6 | 4 | flyer | T1 |
| boar_brute | Enemy_BoarBrute | tank | 40 | 4 | 8 | charge | T2 |
| hyena_pack | Enemy_HyenaPack | chaser | 25 | 7 | 6 | swarm | T2 |
| venom_lurker | Enemy_VenomLurker | ranged | 30 | 3 | 7 | spit | T2 |
| plague_spreader | Enemy_PlagueSpreader | ranged | 50 | 5 | 9 | swarm | T3 |
| apex_predator | Enemy_ApexPredator | elite_chaser | 60 | 7 | 11 | dodge | T3 |
| goldgoblin | Enemy_Goldgoblin | flee | 5 | 10 | 0 | escape | special |

---

## Elite Variants

| elite_id | base_enemy_id | hit_zone_mod | unique_ability |
|---------|---------------|-------------|----------------|
| elite_boar_brute | boar_brute | front plating -30% dmg | double-charge |
| elite_venom_lurker | venom_lurker | back weak spot +20% dmg | poison cloud |
| elite_apex_predator | apex_predator | head plating -15% dmg | dash-through slash |

---

## Bosses

| boss_id | loc_key | theme | movement | signature_attacks | weakness |
|--------|---------|-------|----------|-------------------|----------|
| ash_titan | Boss_AshTitan | fire | slow stomp | ember ring, flame sweep | post-slam window |
| mire_king | Boss_MireKing | poison | strafe | triple spit, poison pools | back sacs |
| chrome_jugger | Boss_ChromeJugger | chrome | fast dash | dash slash, reflect | back hits |

---

## Resources

| resource_id | use | persistence | notes |
|------------|-----|-------------|-------|
| scrap | meta shop, unlocks | kept on extraction | common |
| tech | rare unlocks | kept on extraction | rarer |
| health | in-run survival | run-only | pickups |
| shield | in-run survival | run-only | pickups |
| meta_xp | account progression | persistent | earned on run end, events, bosses |

---

## Pickup Drop Chances (Health + Shield)

Both health and shield can drop from all enemies; shield drops are rarer.
Rolls are independent per kill.

| enemy_tier | health_drop_chance | shield_drop_chance | notes |
|------------|-------------------|--------------------|-------|
| T1 | 8% | 4% | early sustain |
| T2 | 10% | 6% | mid sustain |
| T3 | 12% | 8% | late sustain |
| Elite | 18% | 12% | rewarding |
| Boss | 40% | 25% | big fight reward |

---

## Pickup Values (Health + Shield)

| pickup_id | restore_value | value_type | notes |
|-----------|---------------|------------|-------|
| health_pickup | 20 | flat | cannot exceed max HP |
| shield_charge | 25 | flat | cannot exceed max shield |

---

## Run Buff Categories

| category_id | examples | notes |
|------------|----------|-------|
| offense | damage, fire_rate, crit | DPS focus |
| defense | armor, shield, health, regen | survive longer |
| mobility | move_speed, boost | kiting |
| utility | pickup_radius, loot_gain | economy |
| signature | cooldown, uses | character ability |
