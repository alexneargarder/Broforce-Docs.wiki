# MookDog

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Start](#unity-lifecycle--setup-methods-start)
    - [Update](#unity-lifecycle--setup-methods-update)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [CreateGibEffects](#combat--damage-methods-creategibeffects)
    - [Damage](#combat--damage-methods-damage)
    - [FallDamage](#combat--damage-methods-falldamage)
    - [Jump](#combat--damage-methods-jump)
    - [Knock](#combat--damage-methods-knock)
    - [RunFiring](#combat--damage-methods-runfiring)
  - [Fields](#combat--damage-fields)
    - [damagedDisableAttackTime](#combat--damage-fields-damageddisableattacktime)
    - [fallCount](#combat--damage-fields-fallcount)
- [Special Abilities](#special-abilities)
  - [Methods](#special-abilities-methods)
    - [PressSpecial](#special-abilities-methods-pressspecial)
    - [StartEatingCorpse](#special-abilities-methods-starteatingcorpse)
    - [TransformIntoMegaDog](#special-abilities-methods-transformintomegadog)
    - [UseSpecial](#special-abilities-methods-usespecial)
  - [Fields](#special-abilities-fields)
    - [corpseEatingCount](#special-abilities-fields-corpseeatingcount)
    - [corpseEatingSatisfactionCount](#special-abilities-fields-corpseeatingsatisfactioncount)
    - [isHowling](#special-abilities-fields-ishowling)
    - [isMegaDog](#special-abilities-fields-ismegadog)
    - [megaDogGibs](#special-abilities-fields-megadoggibs)
    - [upgradedMaterial](#special-abilities-fields-upgradedmaterial)
- [Animation & Sprite Systems](#animation--sprite-systems)
  - [Methods](#animation--sprite-systems-methods)
    - [AnimateActualIdleDuckingFrames](#animation--sprite-systems-methods-animateactualidleduckingframes)
    - [AnimateActualIdleFrames](#animation--sprite-systems-methods-animateactualidleframes)
    - [AnimateActualNewRunningFrames](#animation--sprite-systems-methods-animateactualnewrunningframes)
    - [AnimateActualUnawareRunningFrames](#animation--sprite-systems-methods-animateactualunawarerunningframes)
    - [AnimateImpaled](#animation--sprite-systems-methods-animateimpaled)
    - [AnimateRunning](#animation--sprite-systems-methods-animaterunning)
    - [AnimateSpecial](#animation--sprite-systems-methods-animatespecial)
    - [ChangeFrame](#animation--sprite-systems-methods-changeframe)
- [Character State & Effects](#character-state--effects)
  - [Methods](#character-state--effects-methods)
    - [Dance](#character-state--effects-methods-dance)
- [Input & Control](#input--control)
  - [Methods](#input--control-methods)
    - [CalculateZombieInput](#input--control-methods-calculatezombieinput)
    - [CheckInput](#input--control-methods-checkinput)
- [Environmental Interaction](#environmental-interaction)
  - [Methods](#environmental-interaction-methods)
    - [CanPassThroughBarriers](#environmental-interaction-methods-canpassthroughbarriers)
- [Audio System](#audio-system)
  - [Methods](#audio-system-methods)
    - [PlayGreetingSound](#audio-system-methods-playgreetingsound)
    - [PlayJumpSound](#audio-system-methods-playjumpsound)
- [Unit Management](#unit-management)
  - [Methods](#unit-management-methods)
    - [RegisterUnit](#unit-management-methods-registerunit)
- [AI Awareness](#ai-awareness)
  - [Methods](#ai-awareness-methods)
    - [FetchObject](#ai-awareness-methods-fetchobject)
    - [GetEnemyMovement](#ai-awareness-methods-getenemymovement)
  - [Fields](#ai-awareness-fields)
    - [awareMegaRunSpeed](#ai-awareness-fields-awaremegarunspeed)
    - [awareRunSpeed](#ai-awareness-fields-awarerunspeed)
    - [unawareMegaRunSpeed](#ai-awareness-fields-unawaremegarunspeed)
    - [unawareRunSpeed](#ai-awareness-fields-unawarerunspeed)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-start"></a>
#### `protected override void Start()`

Initializes the MookDog when spawned, handling mega dog transformation if isMegaDog
 flag is set. Ensures the transformation process starts correctly by resetting flags
 and calling TransformIntoMegaDog.

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### `protected override void Update()`

Updates the MookDog's state each frame, managing the damagedDisableAttackTime
 counter that prevents attacks after taking melee damage. Decrements the timer and
 calls base Update for standard unit behavior.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-creategibeffects"></a>
#### `public override void CreateGibEffects(DamageType damageType, float xI, float yI)`

Creates death gibbing effects, using special megaDogGibs if the dog is in mega form.
 Ensures appropriate visual effects match the current dog variant when destroyed.

**Parameters:**
- **DamageType damageType**: Type of damage that caused the gibbing
- **float xI**: Horizontal force for gib physics
- **float yI**: Vertical force for gib physics

---

<a id="combat--damage-methods-damage"></a>
#### `public override void Damage(int damage, DamageType damageType, float xI, float yI, int direction, MonoBehaviour damageSender, float hitX, float hitY)`

Processes damage taken by the MookDog, setting a 0.3 second attack disable timer
 when hit by melee, knife, knock, or blade damage types. This prevents the dog from
 immediately counter-attacking after being struck in close combat.

**Parameters:**
- **int damage**: Amount of damage to inflict
- **DamageType damageType**: Type of damage being applied
- **float xI**: Horizontal knockback force
- **float yI**: Vertical knockback force
- **int direction**: Direction of the damage source
- **MonoBehaviour damageSender**: The MonoBehaviour that caused the damage
- **float hitX**: X coordinate of the hit location
- **float hitY**: Y coordinate of the hit location

---

<a id="combat--damage-methods-falldamage"></a>
#### `protected override void FallDamage(float yI)`

Applies fall damage to the MookDog with damage reduction in hard mode. This override
 implements a special damage mitigation system where every other fall damage instance
 is ignored in hard mode, effectively halving fall damage frequency. Uses a fallCount
 counter to track the number of fall damage events and only applies damage on
 even-numbered occurrences when playing in hard mode.

**Parameters:**
- **float yI**: The vertical impact velocity used to calculate fall damage severity

---

<a id="combat--damage-methods-jump"></a>
#### `protected override void Jump(bool wallJump)`

Executes the jump action for the MookDog. This override calls the base jump
 implementation without any modifications. The method maintains the standard jumping
 behavior from the parent Mook class while allowing for potential future
 MookDog-specific jump customizations.

**Parameters:**
- **bool wallJump**: True if performing a wall jump, false for a regular ground jump

---

<a id="combat--damage-methods-knock"></a>
#### `public override void Knock(DamageType damageType, float xI, float yI, bool forceTumble)`

Applies knockback to the MookDog by calling the base Knock implementation. Maintains
 standard knockback behavior without any special modifications.

**Parameters:**
- **DamageType damageType**: Type of damage causing the knockback
- **float xI**: Horizontal knockback force
- **float yI**: Vertical knockback force
- **bool forceTumble**: Whether to force the unit into a tumbling state

---

<a id="combat--damage-methods-runfiring"></a>
#### `protected override void RunFiring()`

Executes the MookDog's melee bite attack when firing. Temporarily sets invulnerable
 during the attack, hits living units within 6 units horizontally at Y+4 offset for 3
 melee damage, and plays attack sound on successful hit.

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-damageddisableattacktime"></a>
#### `protected float damagedDisableAttackTime`

Time remaining during which the MookDog cannot perform attack actions after being
 damaged by melee attacks. Set to 0.3 seconds when hit by melee, knife, knock, or
 blade damage types. This timer prevents the dog from immediately counter-attacking
 when struck by close-range weapons, creating a brief vulnerability window.
 Decrements each frame and is checked during input processing to disable fire
 actions.

---

<a id="combat--damage-fields-fallcount"></a>
#### `protected int fallCount`

Counter tracking the number of times this MookDog has taken fall damage. Used in
 conjunction with hard mode difficulty to reduce fall damage frequency. When in hard
 mode, only even-numbered fall counts (fallCount % 2 == 0) result in actual damage
 being applied, effectively halving the fall damage rate.

---

<a id="special-abilities"></a>
## Special Abilities

<a id="special-abilities-methods"></a>
### Methods

<a id="special-abilities-methods-pressspecial"></a>
#### `protected override void PressSpecial()`

Handles special ability button press, stopping any howling animation before calling
 base special press behavior. Ensures howling doesn't interfere with other special
 actions.

---

<a id="special-abilities-methods-starteatingcorpse"></a>
#### `public override void StartEatingCorpse()`

Begins the corpse eating behavior by resetting the corpseEatingCount to 0. Called
 when the dog starts consuming a fallen unit to potentially transform into mega form.

---

<a id="special-abilities-methods-transformintomegadog"></a>
#### `public virtual void TransformIntoMegaDog()`

Transforms the regular MookDog into a powerful MegaDog variant. Increases sprite
 size to 48x48, health to 15, movement speed by 30%, jump force by 15%, and adjusts
 collision bounds. Triggers a howling animation and disturbs nearby wildlife within
 200 units.

---

<a id="special-abilities-methods-usespecial"></a>
#### `protected override void UseSpecial()`

Empty implementation that prevents any special ability usage. MookDogs don't have
 active special abilities beyond their passive corpse-eating transformation.

---

<a id="special-abilities-fields"></a>
### Fields

<a id="special-abilities-fields-corpseeatingcount"></a>
#### `protected int corpseEatingCount`

Counter tracking the number of bite actions performed while eating corpses.
 Increments with each successful bite animation frame during the corpse-eating
 special ability. When this count reaches corpseEatingSatisfactionCount (default 16),
 the MookDog transforms into a MegaDog. Resets to 0 when starting to eat a new
 corpse.

---

<a id="special-abilities-fields-corpseeatingsatisfactioncount"></a>
#### `public int corpseEatingSatisfactionCount = 16`

The number of successful corpse bites required to transform into a MegaDog. Defaults
 to 16 bites. When corpseEatingCount reaches this value during the eating animation,
 the transformation is triggered. This value can be adjusted to make transformation
 easier or harder to achieve.

---

<a id="special-abilities-fields-ishowling"></a>
#### `protected bool isHowling`

Flag indicating whether the MookDog is currently performing its howling animation.
 Set to true when transforming into a MegaDog to play the transformation howl
 sequence. During howling, the dog plays a special animation sequence and power-up
 sound. The howl completes after frame 14 of the animation sequence.

---

<a id="special-abilities-fields-ismegadog"></a>
#### `public bool isMegaDog`

Flag indicating whether this MookDog has transformed into its more powerful MegaDog
 variant. When true, the dog has increased health (15), larger size (48x48 sprites),
 faster movement speed (1.3x multiplier), and uses different death effects.
 Transformation occurs after eating enough corpses or can be set during
 initialization.

---

<a id="special-abilities-fields-megadoggibs"></a>
#### `public GibHolder megaDogGibs`

The gib holder containing death particle effects specific to the MegaDog variant.
 When a MegaDog is destroyed, this gib set is used instead of the standard dog gibs
 to create appropriately scaled death effects. The system swaps to these gibs in
 CreateGibEffects when isMegaDog is true.

---

<a id="special-abilities-fields-upgradedmaterial"></a>
#### `public Material upgradedMaterial`

The material applied to the MookDog's renderer when it transforms into a MegaDog.
 This material replaces the standard appearance to visually indicate the upgraded
 state. Applied during the TransformIntoMegaDog process along with other visual
 changes like increased sprite size.

---

<a id="animation--sprite-systems"></a>
## Animation & Sprite Systems

<a id="animation--sprite-systems-methods"></a>
### Methods

<a id="animation--sprite-systems-methods-animateactualidleduckingframes"></a>
#### `public override void AnimateActualIdleDuckingFrames()`

Animates the MookDog's idle ducking frames with special handling for hiding and
 reveal animations. When animatingRevealPosition is true, plays a 15-frame reveal
 sequence with variable frame rates. When the AI is in hiding state, plays a 12-frame
 hiding animation loop. Otherwise delegates to the base implementation for standard
 idle ducking animations. The reveal animation includes pauses at frames 4, 6, and 9
 for dramatic effect.

---

<a id="animation--sprite-systems-methods-animateactualidleframes"></a>
#### `public override void AnimateActualIdleFrames()`

Animates idle stance, with special electrified animation frames when shocked or
 under plasma effects. Uses frames 6-7 on row 5 for electrified state, otherwise
 delegates to base idle animation.

---

<a id="animation--sprite-systems-methods-animateactualnewrunningframes"></a>
#### `protected override void AnimateActualNewRunningFrames()`

Animates the MegaDog's running frames using an 8-frame cycle on sprite row 4. Used
 when the dog is in mega form and actively running.

---

<a id="animation--sprite-systems-methods-animateactualunawarerunningframes"></a>
#### `protected virtual void AnimateActualUnawareRunningFrames()`

Animates the unaware running state using an 8-frame cycle on sprite row 2. Used for
 calm movement when the dog hasn't detected enemies.

---

<a id="animation--sprite-systems-methods-animateimpaled"></a>
#### `protected override void AnimateImpaled()`

Sets the sprite position for the impaled death animation based on whether this is a
 regular MookDog or MegaDog. MegaDogs use sprite position (960, 48) while regular
 dogs use position (638, 32). This provides size-appropriate impalement sprites for
 both variants.

---

<a id="animation--sprite-systems-methods-animaterunning"></a>
#### `protected override void AnimateRunning()`

Manages running animations based on the dog's current state. Adjusts speed and frame
 rate for: burning/blind/scared (70% speed), alerted (full speed with aware
 animations), or unaware (slower casual movement). Handles both regular and mega dog
 sprite variations.

---

<a id="animation--sprite-systems-methods-animatespecial"></a>
#### `protected override void AnimateSpecial()`

Animates special actions including howling (mega transformation) and corpse eating.
 Howling uses a 14-frame intro then loops 2 frames. Corpse eating alternates between
 2 frames, dealing bite damage and creating blood effects every other frame.
 Transforms to mega dog after eating enough (determined by
 corpseEatingSatisfactionCount).

---

<a id="animation--sprite-systems-methods-changeframe"></a>
#### `protected override void ChangeFrame()`

Updates the current animation frame, switching to death animation if health drops to
 0 or below. Otherwise delegates to base frame change logic for standard animations.

---

<a id="character-state--effects"></a>
## Character State & Effects

<a id="character-state--effects-methods"></a>
### Methods

<a id="character-state--effects-methods-dance"></a>
#### `public override void Dance(float time)`

Initiates celebration dance animation, canceling any ongoing howling or corpse
 eating. Clears AI action queue and resets special ability states before calling base
 dance behavior.

**Parameters:**
- **float time**: Duration of the dance animation

---

<a id="input--control"></a>
## Input & Control

<a id="input--control-methods"></a>
### Methods

<a id="input--control-methods-calculatezombieinput"></a>
#### `protected override void CalculateZombieInput()`

Calculates AI-controlled zombie movement, making the dog jump forward when
 attempting to attack. Sets movement direction based on facing and maintains forward
 momentum during attack sequences with a 0.5 second delay.

---

<a id="input--control-methods-checkinput"></a>
#### `protected override void CheckInput()`

Processes input controls, disabling fire/attack input if damagedDisableAttackTime is
 active. Prevents the dog from attacking immediately after taking melee damage.

---

<a id="environmental-interaction"></a>
## Environmental Interaction

<a id="environmental-interaction-methods"></a>
### Methods

<a id="environmental-interaction-methods-canpassthroughbarriers"></a>
#### `protected override bool CanPassThroughBarriers()`

Determines if the dog can pass through barrier blocks. Returns true when dead,
 knocked back with sufficient force (>1 horizontal blast), blinded, or scared,
 allowing passage through normally solid barriers.

**Returns:**
- `bool`: True if the dog can pass through barriers in its current state

---

<a id="audio-system"></a>
## Audio System

<a id="audio-system-methods"></a>
### Methods

<a id="audio-system-methods-playgreetingsound"></a>
#### `public override void PlayGreetingSound()`

Plays greeting/alert sound and bothers nearby mooks within 80 horizontal and 32
 vertical units. Alerts 5 nearby enemies to the player's presence when the dog spots
 them.

---

<a id="audio-system-methods-playjumpsound"></a>
#### `protected override void PlayJumpSound()`

Plays the special2 sound effect when jumping, with randomized pitch between 0.94 and
 1.06 for variation. Creates more natural jump sound variety.

---

<a id="unit-management"></a>
## Unit Management

<a id="unit-management-methods"></a>
### Methods

<a id="unit-management-methods-registerunit"></a>
#### `public override void RegisterUnit()`

Registers this MookDog with the game's unit tracking system. Uses simplified
 registration without networking features for reliable modding compatibility.

---

<a id="ai-awareness"></a>
## AI Awareness

<a id="ai-awareness-methods"></a>
### Methods

<a id="ai-awareness-methods-fetchobject"></a>
#### `public override void FetchObject(Transform fetchObject)`

Directs the dog's AI to fetch or pursue a specific object. Delegates the fetch
 behavior to the enemyAI component if available.

**Parameters:**
- **Transform fetchObject**: The transform of the object to fetch

---

<a id="ai-awareness-methods-getenemymovement"></a>
#### `protected override void GetEnemyMovement()`

Calculates AI-driven movement patterns, disabling attack behavior if
 damagedDisableAttackTime is active. Ensures the dog retreats briefly after taking
 melee damage before resuming pursuit.

---

<a id="ai-awareness-fields"></a>
### Fields

<a id="ai-awareness-fields-awaremegarunspeed"></a>
#### `public float awareMegaRunSpeed = 135f`

Movement speed for MegaDogs when alerted to player presence. Set to 135 units per
 second. Applied when the enemy AI is alerted and useNewFrames is true (indicating
 MegaDog status). Slightly faster than regular aware speed to reflect the MegaDog's
 enhanced capabilities.

---

<a id="ai-awareness-fields-awarerunspeed"></a>
#### `public float awareRunSpeed = 130f`

Movement speed for regular MookDogs when alerted to player presence. Set to 130
 units per second. Used when the enemy AI is in an alerted state and useNewFrames is
 false. This increased speed helps the dog close distance on detected players more
 effectively than its unaware patrol speed.

---

<a id="ai-awareness-fields-unawaremegarunspeed"></a>
#### `public float unawareMegaRunSpeed = 125f`

Default patrol movement speed for MegaDogs when not alerted. Set to 125 units per
 second. Applied during patrol when useNewFrames is true but the AI isn't alerted.
 Even while unaware, MegaDogs move slightly faster than regular dogs due to their
 enhanced physical capabilities.

---

<a id="ai-awareness-fields-unawarerunspeed"></a>
#### `public float unawareRunSpeed = 120f`

Default patrol movement speed for regular MookDogs when not alerted. Set to 120
 units per second. Used during normal patrol behavior when the AI hasn't detected
 players and useNewFrames is false. This slower speed represents casual movement
 while searching for threats.

---
