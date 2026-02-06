# Combat 101

Combat skills focus on improving direct combat capabilities, attack frequency, and mastery over elemental forces. This branch includes various active skills, allowing players to call upon the powers of thunder, fire, and wraiths.

> **Note**: Some skills are mutually exclusive (e.g., **Fire Immunity** vs. **Flame Infection**). Please plan your skill path accordingly.

---

### Combat 101
* **ID**: `combat`
* **Parent**: Basics
* **Max Level**: 1
* **Cost**: 1 Point
* **Description**: Unlocks access to the Combat skill tree.

---

### Battle Instinct
* **ID**: `battle_instinct`
* **Parent**: Combat 101
* **Max Level**: 3
* **Cost**: 3 / 5 / 10 Points
* **Description**:
    * **Lv 1**: Attack Speed increased by 30%.
    * **Lv 2**: Attack Speed increased by 60%.
    * **Lv 3**: Attack Speed increased by 90%.

### Zhu Rong's Blessing
* **ID**: `zhu_rong`
* **Parent**: Battle Instinct
* **Max Level**: 4
* **Cost**: 15 / 20 / 25 / 30 Points
* **Description**:
    * **Lv 1**: Allows eating Magma Cream. Each consumed adds **2 points** of Fire Damage to the next attack. Max Stacks: 2.
    * **Lv 2**: Allows eating Magma Cream. Each consumed adds **2 points** of Fire Damage to the next attack. Max Stacks: 3.
    * **Lv 3**: Allows eating Magma Cream. Each consumed adds **2 points** of Fire Damage to the next attack. Max Stacks: 4.
    * **Lv 4**: Allows eating Magma Cream. Each consumed adds **2 points** of Fire Damage to the next attack. Max Stacks: 5.
    * *Note 1: Fire damage caused by this skill is affected by critical hit damage bonuses.*
* **Unlock Conditions**:
    * **Lv 1**: Harvest 64 Nether Wart.
    * **Lv 4**: Explore 2 different Bastion Remnants.

### Fire Resistance
* **ID**: `fire_resistance`
* **Parent**: Zhu Rong's Blessing
* **Max Level**: 2
* **Cost**: 15 / 25 Points
* **Description**:
    * **Lv 1**: Halves fire damage taken.
    * **Lv 2**: Halves fire damage taken, and extinguishes fire on self twice as fast.
* **Unlock Conditions**:
    * **Lv 1**: Take 1 Potion of Fire Resistance from a Brewing Stand.

### Flame Infection
* **ID**: `fire_infection`
* **Parent**: Fire Resistance
* **Mutex**: Fire Immunity
* **Max Level**: 1
* **Cost**: 15 Points
* **Description**:
    * **Lv 1**: When you take damage while burning, ignites the attacker.
* **Unlock Conditions**:
    * **Lv 1**: Kill 1 burning Skeleton.

### Fire Immunity
* **ID**: `fire_res`
* **Parent**: Fire Resistance
* **Mutex**: Flame Infection
* **Max Level**: 1
* **Cost**: 45 Points
* **Description**:
    * **Lv 1**: Completely ignore all fire damage.
* **Unlock Conditions**:
    * **Lv 1**: Accumulate 200 points of fire damage taken.

### Thermal Dynamo
* **ID**: `thermal_dynamo`
* **Parent**: Flame Infection OR Fire Immunity
* **Max Level**: 1
* **Cost**: 15 Points
* **Description**:
    * **Lv 1**: When burning, gain **+30%** Movement Speed and **+20%** Attack Damage.
* **Unlock Conditions**:
    * **Lv 1**: Swim 200 meters in lava.

### Dragon Flame [Active Skill]
* **ID**: `dragon_flame`
* **Parent**: Thermal Dynamo
* **Max Level**: 3
* **Cost**: 10 / 10 / 10 Points
* **Casting Materials**:
    * **Basic**: Copper Ingot
    * **Advanced**: Ghast Tear *(Doubles the number of fireballs fired)*
* **Description**:
    * **Lv 1**:
        * **Max Charges**: 1
        * **Primary Effect**: Fires **1** fireball.
            * *Primary Cooldown: 20s*
        * **Secondary Effect**: Consumes 16 Copper Ingots + 16 Fire Charges to fire **9** precise fireballs continuously.
            * *Secondary Cooldown: 60s*
    * **Lv 2**:
        * **Max Charges**: 1
        * **Primary Effect**: Fires **4** fireballs.
            * *Primary Cooldown: 20s*
        * **Secondary Effect**: Consumes 16 Copper Ingots + 16 Fire Charges to fire **13** precise fireballs continuously.
            * *Secondary Cooldown: 60s*
    * **Lv 3**:
        * **Max Charges**: 1
        * **Primary Effect**: Fires **7** fireballs.
            * *Primary Cooldown: 20s*
        * **Secondary Effect**: Consumes 16 Copper Ingots + 16 Fire Charges to fire **16** precise fireballs continuously.
            * *Secondary Cooldown: 60s*
    * *Note 1: For the primary effect, only one fireball is aimed precisely at the crosshair; others are fired at random horizontal angles following a normal distribution.*
* **Unlock Conditions**:
    * **Lv 1**: Kill a Ghast with a reflected fireball.
    * **Lv 3**: Collect 1 bottle of Dragon's Breath.

### Melancholic Personality
* **ID**: `melancholic_personality`
* **Parent**: Battle Instinct
* **Max Level**: 2
* **Cost**: 10 / 15 Points
* **Description**:
    * **Lv 1**: Regenerate half a heart every 4s and 0.5 Hunger every 6s when exposed to the sky during Rain/Thunder.
    * **Lv 2**: Regenerate half a heart every 4s and 0.5 Hunger every 6s when exposed to the sky during Rain/Thunder. Also grants **Resistance I** for 12s.
    * *Note 1: The timer resets if conditions are no longer met.*
* **Unlock Conditions**:
    * **Lv 2**: Kill 1 Charged Creeper.

### Thunder Clap [Active Skill]
* **ID**: `thunder_clap`
* **Parent**: Melancholic Personality
* **Max Level**: 3
* **Cost**: 10 / 10 / 10 Points
* **Casting Materials**:
    * **Basic**: Copper Ingot
    * **Advanced**: Diamond *(Summons 3 extra lightning bolts)*
* **Description**:
    * **Lv 1**:
        * **Max Charges**: 1
        * **Primary Effect**: Strikes **1** lightning bolt at the crosshair.
            * *Primary Cooldown: 60s*
        * **Secondary Effect**: Strikes lightning **1** time targeting yourself.
            * *Secondary Cooldown: 5s*
    * **Lv 2**:
        * **Max Charges**: 2
        * **Primary Effect**: Strikes **3** lightning bolts at the crosshair.
            * *Primary Cooldown: 60s*
        * **Secondary Effect**: Strikes lightning **1** time targeting yourself.
            * *Secondary Cooldown: 5s*
    * **Lv 3**:
        * **Max Charges**: 2
        * **Primary Effect**: Strikes **5** lightning bolts at the crosshair.
            * *Primary Cooldown: 45s*
        * **Secondary Effect**: Strikes lightning **1** time targeting yourself.
            * *Secondary Cooldown: 5s*
    * *Note 1: The max range for the primary effect is 48 meters.*
* **Unlock Conditions**:
    * **Lv 1**: Kill 1 Charged Creeper.

### Radiant Avatar [Active Skill]
* **ID**: `radiant_avatar`
* **Parent**: Thunder Clap
* **Max Level**: 2
* **Cost**: 20 / 30 Points
* **Casting Materials**:
    * **Basic**: Blaze Rod *(Primary effect consumes 3, Secondary effect consumes 1)*
* **Description**:
    * **Lv 1**:
        * **Max Charges**: 1
        * **Primary Effect**: Lasts **12s**. Body emits strong light, dealing continuous fire damage to undead mobs within 8 meters. Duration resets if an undead mob is burned to death.
            * *Primary Cooldown: 45s*
        * **Secondary Effect**: Gain **Glowing** effect for 45s.
            * *Secondary Cooldown: 45s*
    * **Lv 2**:
        * **Max Charges**: 1
        * **Primary Effect**: Lasts **12s**. Body emits strong light, dealing continuous fire damage to undead mobs within 8 meters. Duration resets if an undead mob is burned to death. Gain **6 points (3❤)** of Absorption when attacked by undead.
            * *Primary Cooldown: 45s*
        * **Secondary Effect**: Gain **Glowing** effect for 45s.
            * *Secondary Cooldown: 45s*
    * *Note 1: Damage scales with proximity. Max damage (8 dmg/0.5s) at 2m; Min damage (2 dmg/0.5s) at 8m. Damage increases exponentially, not linearly.*
    * *Note 2: Duration resets if ANY undead mob within 15m dies to fire damage (not necessarily from this skill).*
    * *Note 3: This mod implements a simple player glowing effect (based on invisible light blocks, affecting light levels). Installing Dynamic Lights mods will override this strategy with their visual-only lighting (smoother, but no actual light level change).*
* **Unlock Conditions**:
    * **Lv 1**: Kill 8 different types of undead mobs.
    * **Lv 2**: Obtain 1 Nether Star.

### Bamboo Splitter
* **ID**: `bamboo_cutting`
* **Parent**: Battle Instinct
* **Max Level**: 4
* **Cost**: 10 / 15 / 20 / 25 Points
* **Description**:
    * **Lv 1**: Sword or Axe attacks have a **10%** chance to instantly reset attack cooldown.
    * **Lv 2**: Sword or Axe attacks have a **20%** chance to instantly reset attack cooldown.
    * **Lv 3**: Sword or Axe attacks have a **27%** chance to instantly reset attack cooldown.
    * **Lv 4**: Sword or Axe attacks have a **33%** chance to instantly reset attack cooldown.
* **Unlock Conditions**:
    * **Lv 1-4**: Break 7 / 27 / 37 / 47 Bamboo respectively.

### Wraith's Wrath [Active Skill]
* **ID**: `wraith_wrath`
* **Parent**: Bamboo Splitter
* **Max Level**: 3
* **Cost**: 10 / 15 / 20 Points
* **Casting Materials**:
    * **Basic**: Copper Ingot
    * **Advanced**: Tipped Arrow *(Doubles damage dealt)*
* **Description**:
    * **Lv 1**:
        * **Max Charges**: 1
        * **Primary Effect**: Charge for 4s, then deal a total of **30❤** of magic damage to all mobs in sight (damage is split among targets).
            * *Primary Cooldown: 60s*
        * **Secondary Effect**: Instantly deal **2❤** of magic damage to the targeted mob.
            * *Secondary Cooldown: 5s*
    * **Lv 2**:
        * **Max Charges**: 1
        * **Primary Effect**: Charge for 4s, then deal a total of **40❤** of magic damage to all mobs in sight (damage is split among targets).
            * *Primary Cooldown: 60s*
        * **Secondary Effect**: Instantly deal **2❤** of magic damage to the targeted mob.
            * *Secondary Cooldown: 5s*
    * **Lv 3**:
        * **Max Charges**: 2
        * **Primary Effect**: Charge for 4s, then deal a total of **50❤** of magic damage to all mobs in sight (damage is split among targets).
            * *Primary Cooldown: 60s*
        * **Secondary Effect**: Instantly deal **2❤** of magic damage to the targeted mob.
            * *Secondary Cooldown: 5s*

---

### Rocket Boost
* **ID**: `rocket_boost`
* **Parent**: Combat 101
* **Max Level**: 2
* **Cost**: 5 / 20 Points
* **Description**:
    * **Lv 1**: Gain Double Jump ability.
    * **Lv 2**: Gain Triple Jump ability.
    * *Note 1: Multi-jumps grant a slight velocity boost in the direction you are looking.*
* **Unlock Conditions**:
    * **Lv 1**: Jump 100 times AND Kill 1 Phantom.
    * **Lv 2**: Fly 10,000 meters with Elytra.

### Charged Jump
* **ID**: `charged_jump`
* **Parent**: Rocket Boost
* **Max Level**: 2
* **Cost**: 20 / 10 Points
* **Description**:
    * **Lv 1**: Sneak and hold Jump to charge. Release to launch forward and upward.
    * **Lv 2**: Sneak and hold Jump to charge. Release to launch forward and upward. Launches higher and further.
    * *Note 1: Max charge time is 1.5 seconds.*

### Sacrificial Strike
* **ID**: `sacrificial_strike`
* **Parent**: Rocket Boost
* **Max Level**: 2
* **Cost**: 5 / 10 Points
* **Description**:
    * **Lv 1**: Attacking during multi-jump hang time grants **+20%** base damage. Damage increases closer to the ground (Max extra **+20%**).
    * **Lv 2**: Attacking during multi-jump hang time grants **+40%** base damage. Damage increases closer to the ground (Max extra **+20%**).
* **Unlock Conditions**:
    * **Lv 1**: Ascend a cumulative total of 2000 meters.
    * **Lv 2**: Kill 50 Zombies in mid-air.

---

### Pack Leader
* **ID**: `wolf_pack`
* **Parent**: Combat 101
* **Max Level**: 3
* **Cost**: 10 / 20 / 30 Points
* **Description**: Chance to summon tamed wolves to teleport and protect you when hurt. Higher damage taken increases the chance.
    * **Lv 1**: **10%** base chance, summons up to 2 wolves.
    * **Lv 2**: Summons up to 3 wolves.
    * **Lv 3**: Summons up to 4 wolves. If you have Bones in your inventory, consumes them to guarantee a summon.
    * *Note 1: Consumes 4 bones per wolf summoned.*
* **Unlock Conditions**:
    * **Lv 1**: Tame 2 Wolves.
    * **Lv 3**: Have your wolf kill 1 mob.