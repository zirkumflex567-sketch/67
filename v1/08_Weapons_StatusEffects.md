# Weapons and Status Effects

Weapon rules
- Vehicle-mounted only
- Clear archetypes, many variants
- Each weapon has clear counterplay

Archetypes
- MG (hitscan, sustained)
- Cannon (slow, high burst)
- Shotgun (close spread)
- Rockets (splash, slow)
- Laser (beam, sustained)
- Mines (area denial)

WMA weapon list (6 total)
MG
Cannon
Shotgun
Rockets
Laser
Mines

Status effects
- Freeze: slow/stop on stacks
- Burn: damage over time
- Poison: damage over time
- Stun: brief disable
- Slow: speed reduction
- Bleed: damage over time
- Amplify: extra damage taken
- Shock: brief disable or aim drift

---

---

## 🎯 Vehicle-Mounted Weapon Roster (6)

**WMA Rule:** All weapons are vehicle-mounted, improvised, and scrap-built. No handheld weapons.

### **MG**
**Base Stats**
- Mount Position: Roof
- Weapon Class: Primary
- Fire Rate: 12 shots/sec
- Damage: 3 per hit
- Effective Range: 50m
- Area of Effect: None
- Ammo / Heat: None (continuous fire)

**Mods (examples)**
- mg_overclock: +20% fire rate, -10% accuracy.
- mg_stabilizer: -20% spread, -10% fire rate.
- mg_hollowcore: +15% dmg vs elites/bosses, -10% dmg vs non-elites.

---

### **Shotgun**
**Base Stats**
- Mount Position: Front
- Weapon Class: Secondary
- Fire Rate: 2.5 shots/sec
- Damage: 6 per pellet (cone)
- Effective Range: 50m (short effective range)
- Area of Effect: Cone
- Ammo / Heat: None (continuous fire)

**Mods (examples)**
- shotgun_wide_choke: +25% cone, -15% pellet dmg.
- shotgun_tight_choke: +25% range, -20% cone.
- shotgun_bloodshot: +10% dmg to bleeding targets, -5% base dmg.

---

### **Cannon**
**Base Stats**
- Mount Position: Roof
- Weapon Class: Primary
- Fire Rate: 1.5 shots/sec
- Damage: 18 per hit
- Effective Range: 50m
- Area of Effect: Splash
- Ammo / Heat: None (continuous fire)

**Mods (examples)**
- cannon_he_shells: +30% splash radius, -15% direct dmg.
- cannon_ap_slug: +25% dmg vs elites/bosses, -20% splash.
- cannon_fast_cycle: -20% cooldown, -10% dmg.

---

### **Laser**
**Base Stats**
- Mount Position: Roof
- Weapon Class: Primary
- Fire Rate: 6 shots/sec
- Damage: 5 per hit
- Effective Range: 50m
- Area of Effect: Line
- Ammo / Heat: None (continuous fire)

**Mods (examples)**
- laser_focus_lens: +15% dmg, -10% beam width.
- laser_splitter: +25% beam width, -15% dmg.
- laser_capacitor: +20% fire rate, -10% accuracy.

---

### **Rockets**
**Base Stats**
- Mount Position: Roof
- Weapon Class: Secondary
- Fire Rate: 1.2 shots/sec
- Damage: 14 per hit
- Effective Range: 50m
- Area of Effect: Splash
- Ammo / Heat: None (continuous fire)

**Mods (examples)**
- rockets_cluster: +2 mini rockets, -25% dmg each.
- rockets_guided: +20% accuracy, -10% projectile speed.
- rockets_blastgel: +15% splash dmg, -10% direct dmg.

---

### **Mines**
**Base Stats**
- Mount Position: Rear
- Weapon Class: Special
- Fire Rate: 0.8 shots/sec
- Damage: 22 per hit
- Effective Range: 50m
- Area of Effect: Radius
- Ammo / Heat: None (continuous fire)

**Mods (examples)**
- mines_proximity: +25% trigger radius, -10% dmg.
- mines_shrapnel: +15% dmg, -15% trigger radius.
- mines_sticky: mines stick on hit, +0.3s arming time.

---

## 🧪 Run-Buff Übersicht (WMA, grob)

**Offense**
- Damage +X%
- Fire Rate +X%
- Crit Chance +X% / Crit Damage +X%
- Projectile Count +1 (Shotgun style)
- Status Chance +X% (Freeze/Burn/Poison)

**Defense**
- Max HP +X
- Armor +X
- HP Regen +X/s
- Temporary Shield (on pickup / on kill)

**Mobility**
- Move Speed +X%
- Boost Bonus +X% (duration + speed)
- Boost Cooldown -X% (falls Boost vorhanden)

**Utility**
- Loot Magnet Radius +X
- Scrap/Tech Gain +X%
- Pickup Vacuum Speed +X%

**Signature / Skill**
- Signature Cooldown -X%
- Signature Uses +1 (selten, capped)
- Skill Tree Node Bonus (branch-spezifisch)

---

## 🧩 Beispiel-Upgrades (UPGRADE_PROMPT)

**Upgrade Name:** Rapid Fire
**Effect:** Feuerrate erhoehen
**Numeric Values:** +15% Fire Rate
**Synergies:** Secco-Toast, Shotgun

**Upgrade Name:** Armor Plating
**Effect:** Ruestung erhoehen
**Numeric Values:** +10 Armor
**Synergies:** Marek Bollwerk

**Upgrade Name:** Magnet Core
**Effect:** Pickup Radius groesser
**Numeric Values:** +20% Pickup Radius
**Synergies:** Schrottkern, Loot-Magnet

**Upgrade Name:** Critical Bloom
**Effect:** Crit Chance erhoehen
**Numeric Values:** +6% Crit Chance
**Synergies:** Chrom-Overclock

**Upgrade Name:** Frost Bite
**Effect:** Freeze Chance erhoehen
**Numeric Values:** +12% Freeze Chance
**Synergies:** Kiting, Boss-Dodge windows

**Upgrade Name:** Shock Burst
**Effect:** AoE auf Kill
**Numeric Values:** 20% Weapon Damage im 3m Radius
**Synergies:** Glanzkoller, AoE Builds

---

## ⚡ Status Effects (Optional MVP, Important Later)

### **Effect 1: Freeze**
```csharp
public class FreezeEffect : StatusEffect
{
    public float speedReduction = 0.3f;  // 70% slow
    public float duration = 5f;
    public Color tintColor = Color.cyan;
    public ParticleSystem frozenParticles;
}

// Application:
// Enemy hit by frozen projectile → Apply Freeze
// Freezes movement completely after 2 stacks
// Visual: Blue tint + ice particles
```

### **Effect 2: Burn**
```csharp
public class BurnEffect : StatusEffect
{
    public float damagePerTick = 5f;
    public float tickInterval = 0.5f;
    public float duration = 8f;
    public Color tintColor = Color.yellow;
}

// Application: Pyro weapon upgrade
// Deals damage over time
// Visual: Orange/red tint + flame particles
```

### **Effect 3: Poison**
```csharp
public class PoisonEffect : StatusEffect
{
    public float damagePerTick = 3f;
    public float tickInterval = 0.5f;
    public float duration = 6f;
    public Color tintColor = Color.green;
}

// Application: Venom Lurker projectiles (base game)
// Damage over time
// Visual: Green tint + cloud particles
```

---

## 🛠️ Weapon Data Structure (ScriptableObject)

```csharp
[CreateAssetMenu(menuName = "Game/Weapon/WeaponData")]
public class WeaponData : ScriptableObject
{
    [Header("Identity")]
    public string weaponName = "MG";
    public Sprite weaponIcon;
    public int weaponId = 0;
    public WeaponMount mount = WeaponMount.Roof;
    
    [Header("Firing")]
    public float fireRate = 10f;            // shots per second
    public float damagePerShot = 20f;
    public FireModeType fireMode = FireModeType.FullAuto;
    
    [Header("Projectile")]
    public bool isProjectile = true;
    public float projectileSpeed = 50f;
    public int projectileCount = 1;         // for shotgun
    public float projectileSpread = 0f;     // radians
    public float projectileLifetime = 5f;
    public GameObject projectilePrefab;
    
    [Header("Hitscan (if applicable)")]
    public bool useHitscan = false;
    public float hitscanRange = 100f;
    
    [Header("Effects")]
    public float screenShake = 0.3f;        // camera shake magnitude
    public float knockback = 0f;            // to player
    public VFXData muzzleFlashVFX;
    public SFXData fireSoundEffect;
    
    [Header("Status Effects")]
    public StatusEffectData statusEffectOnHit;  // optional
    public float statusEffectChance = 0f;       // 0–1
    
    [Header("Upgradeable")]
    public float damageMultiplier = 1f;     // dynamic upgrade
    public float fireRateMultiplier = 1f;   // dynamic upgrade
    
    [Header("Unlock")]
    public int metaScrapCost = 0;           // 0 = available from start
    public int metaTechCost = 0;
}

public enum FireModeType { FullAuto, SingleShot, BurstFire, Hitscan }
public enum WeaponMount { Front, Roof, Side, Rear }
```

---

## 🎯 Weapon Upgrade System

**Upgrades that affect weapons:**

```csharp
// Data-driven upgrades
public enum WeaponUpgradeType
{
    DamageBoost,        // +10% damage
    FireRateBoost,      // +15% fire rate
    ProjectileSpeed,    // +20% projectile speed
    SpreadControl,      // -10% spread
    StatusEffectChance, // +10% proc chance
    ShotgunSpread,      // +5% pellet spread (Shotgun coverage)
}

// Application example:
public class UpgradeApplier
{
    public void ApplyWeaponUpgrade(WeaponData weapon, UpgradeData upgrade)
    {
        switch(upgrade.upgradeType)
        {
            case WeaponUpgradeType.DamageBoost:
                weapon.damageMultiplier *= 1.1f;
                break;
            case WeaponUpgradeType.FireRateBoost:
                weapon.fireRateMultiplier *= 1.15f;
                break;
            case WeaponUpgradeType.SpreadControl:
                weapon.projectileSpread *= 0.9f;
                break;
            // ... etc
        }
    }
}
```

---

## 💥 Projectile System

```csharp
public class Projectile : MonoBehaviour
{
    public Vector3 velocity;
    public float damage;
    public float lifetime;
    private float spawnTime;
    
    public void Initialize(Vector3 direction, float speed, float dmg)
    {
        velocity = direction.normalized * speed;
        damage = dmg;
        spawnTime = Time.time;
    }
    
    void Update()
    {
        // Move projectile
        transform.Translate(velocity * Time.deltaTime, Space.World);
        
        // Check lifetime
        if (Time.time - spawnTime > lifetime)
            ReturnToPool();
        
        // Check collision
        if (Physics.SphereCast(transform.position, 0.1f, velocity.normalized, 
            out RaycastHit hit, velocity.magnitude * Time.deltaTime))
        {
            IDamageReceiver dmgReceiver = hit.collider.GetComponent<IDamageReceiver>();
            if (dmgReceiver != null)
            {
                dmgReceiver.TakeDamage((int)damage);
                OnHit(hit);
                ReturnToPool();
            }
        }
    }
    
    void OnHit(RaycastHit hit)
    {
        // VFX at impact
        Instantiate(impactVFX, hit.point, Quaternion.identity);
        // SFX at impact
        audioSystem.PlaySFX("impact", hit.point);
    }
    
    void ReturnToPool()
    {
        gameObject.SetActive(false);  // pooling
    }
}
```

---

## 🏗️ Architecture Integration

### **WeaponController (in VehicleController)**
```csharp
public class WeaponController : MonoBehaviour
{
    private WeaponData[] weapons = new WeaponData[2];  // Primary + Secondary
    private float[] lastFireTime = new float[2];
    
    public void Fire(int weaponSlot, Vector3 direction)
    {
        WeaponData weapon = weapons[weaponSlot];
        
        // Check fire rate
        if (Time.time - lastFireTime[weaponSlot] < 1f / (weapon.fireRate * weapon.fireRateMultiplier))
            return;
        
        lastFireTime[weaponSlot] = Time.time;
        
        if (weapon.useHitscan)
            FireHitscan(weapon, direction);
        else
            FireProjectile(weapon, direction);
        
        combatEvents.OnWeaponFired?.Invoke(weapon);
    }
    
    void FireProjectile(WeaponData weapon, Vector3 direction)
    {
        for (int i = 0; i < weapon.projectileCount; i++)
        {
            Vector3 spreadDir = Quaternion.AngleAxis(
                Random.Range(-weapon.projectileSpread, weapon.projectileSpread),
                Vector3.up
            ) * direction;
            
            Projectile proj = projectilePool.Get();
            proj.Initialize(spreadDir, weapon.projectileSpeed, 
                            weapon.damagePerShot * weapon.damageMultiplier);
        }
    }
}
```

---

## 📋 Status Effect Application

```csharp
public interface IStatusEffectTarget
{
    void ApplyStatusEffect(StatusEffectData effect);
    void RemoveStatusEffect(EffectType effectType);
}

public class Enemy : MonoBehaviour, IStatusEffectTarget
{
    private Dictionary<EffectType, float> activeEffects = new();
    
    public void ApplyStatusEffect(StatusEffectData effect)
    {
        if (activeEffects.ContainsKey(effect.type))
        {
            // Stack or reset
            activeEffects[effect.type] = effect.duration;
        }
        else
        {
            activeEffects[effect.type] = effect.duration;
            StartCoroutine(ApplyEffectOverTime(effect));
        }
    }
    
    IEnumerator ApplyEffectOverTime(StatusEffectData effect)
    {
        float elapsed = 0;
        while (elapsed < effect.duration)
        {
            // Apply stat changes
            if (effect.type == EffectType.Freeze)
                movementSpeed *= 0.3f;
            else if (effect.type == EffectType.Burn)
                health -= effect.damagePerTick;
            
            // Visual feedback
            GetComponent<Renderer>().material.color = effect.tintColor;
            
            yield return new WaitForSeconds(0.5f);
            elapsed += 0.5f;
        }
        
        // Remove effect
        activeEffects.Remove(effect.type);
        GetComponent<Renderer>().material.color = Color.white;
    }
}
```

---

## 🎵 SFX Data Structure

```csharp
[System.Serializable]
public class SFXData
{
    public AudioClip clip;
    public float volume = 1f;
    public float pitch = 1f;
    public bool useRandomPitch = true;
    public float pitchVariance = 0.1f;
}
```

---

## 📊 Weapon Balance Matrix (WMA)

| Weapon | Damage | Fire Rate / CD | Range | Resource | Role |
|--------|--------|----------------|-------|----------|------|
| **MG** | 3 | 12/sec | 50m | None (no ammo/heat) | Sustained |
| **Shotgun** | 6 per pellet | 2.5/sec | 50m | None (no ammo/heat) | Burst |
| **Cannon** | 18 | 1.5/sec | 50m | None (no ammo/heat) | Burst |
| **Laser** | 5 | 6/sec | 50m | None (no ammo/heat) | Sustained |
| **Rockets** | 14 | 1.2/sec | 50m | None (no ammo/heat) | AoE |
| **Mines** | 22 | 0.8/sec | 50m | None (no ammo/heat) | Control |

---

**Nächster Schritt:** 09_UI_UX.md (HUD, Menus, Screens)
