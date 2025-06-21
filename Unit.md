# Unit

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [BurnInternal](#combat--damage-methods-burninternal)
    - [CreateGibEffects](#combat--damage-methods-creategibeffects)
    - [Damage](#combat--damage-methods-damage)
    - [Death](#combat--damage-methods-death)
    - [DeathRPC](#combat--damage-methods-deathrpc)
    - [Gib](#combat--damage-methods-gib)
    - [GibNow](#combat--damage-methods-gibnow)
    - [HeadShot](#combat--damage-methods-headshot)
    - [Impale](#combat--damage-methods-impale)
    - [Knock](#combat--damage-methods-knock)
    - [KnockSimple](#combat--damage-methods-knocksimple)
    - [QuietDeath](#combat--damage-methods-quietdeath)
    - [QuietDeathRPC](#combat--damage-methods-quietdeathrpc)
    - [ReduceDeathTimer](#combat--damage-methods-reducedeathtimer)
    - [SetDeathType](#combat--damage-methods-setdeathtype)
    - [SetVelocity](#combat--damage-methods-setvelocity)
    - [SilentDeath](#combat--damage-methods-silentdeath)
    - [Unimpale](#combat--damage-methods-unimpale)
  - [Fields](#combat--damage-fields)
    - [_diedFromOOB](#combat--damage-fields-diedfromoob)
    - [burnCounter](#combat--damage-fields-burncounter)
    - [burnDamage](#combat--damage-fields-burndamage)
    - [burnTime](#combat--damage-fields-burntime)
    - [deathNotificationSent](#combat--damage-fields-deathnotificationsent)
    - [deathTime](#combat--damage-fields-deathtime)
    - [deathType](#combat--damage-fields-deathtype)
    - [hasNotifiedDeathType](#combat--damage-fields-hasnotifieddeathtype)
    - [hasReportedKill](#combat--damage-fields-hasreportedkill)
    - [plasmaCounter](#combat--damage-fields-plasmacounter)
    - [plasmaDamage](#combat--damage-fields-plasmadamage)
    - [projectile](#combat--damage-fields-projectile)
    - [shockCounter](#combat--damage-fields-shockcounter)
    - [shockDamage](#combat--damage-fields-shockdamage)
    - [timesKickedByVanDammeSinceLanding](#combat--damage-fields-timeskickedbyvandammesincelanding)
- [Special Abilities](#special-abilities)
  - [Methods](#special-abilities-methods)
    - [CatchFriendlyBullets](#special-abilities-methods-catchfriendlybullets)
    - [GetSpecialAmmo](#special-abilities-methods-getspecialammo)
    - [IsFlexing](#special-abilities-methods-isflexing)
    - [IsInStealthMode](#special-abilities-methods-isinstealthmode)
    - [PlayingSummoningAnimation](#special-abilities-methods-playingsummoninganimation)
    - [PlayingSummoningAnimationIntro](#special-abilities-methods-playingsummoninganimationintro)
    - [ShowFuelGauge](#special-abilities-methods-showfuelgauge)
    - [StartSummoningAnimation](#special-abilities-methods-startsummoninganimation)
    - [StopSummoningAnimation](#special-abilities-methods-stopsummoninganimation)
    - [UsingJetpack](#special-abilities-methods-usingjetpack)
- [Position & Physics](#position--physics)
  - [Methods](#position--physics-methods)
    - [BackSomersault](#position--physics-methods-backsomersault)
    - [CanDisableOffGround](#position--physics-methods-candisableoffground)
    - [ForceFaceDirection](#position--physics-methods-forcefacedirection)
    - [FrontSomersault](#position--physics-methods-frontsomersault)
    - [IsInQuicksand](#position--physics-methods-isinquicksand)
    - [IsNearGround](#position--physics-methods-isnearground)
    - [IsOnGround](#position--physics-methods-isonground)
    - [SetPosition](#position--physics-methods-setposition)
    - [SetPositionAndVelocity](#position--physics-methods-setpositionandvelocity)
    - [SetSpeed](#position--physics-methods-setspeed)
  - [Properties](#position--physics-properties)
    - [IsParachuteActive](#position--physics-properties-isparachuteactive)
    - [TheCollider](#position--physics-properties-thecollider)
  - [Fields](#position--physics-fields)
    - [attachedToZipline](#position--physics-fields-attachedtozipline)
    - [collider_](#position--physics-fields-collider)
    - [collumn](#position--physics-fields-collumn)
    - [headHeight](#position--physics-fields-headheight)
    - [height](#position--physics-fields-height)
    - [lastWallAttachDirection](#position--physics-fields-lastwallattachdirection)
    - [rope](#position--physics-fields-rope)
    - [row](#position--physics-fields-row)
    - [slidingOnZipline](#position--physics-fields-slidingonzipline)
    - [strungUpBy](#position--physics-fields-strungupby)
    - [strungUpX](#position--physics-fields-strungupx)
    - [strungUpY](#position--physics-fields-strungupy)
    - [suspendFromRope](#position--physics-fields-suspendfromrope)
    - [t](#position--physics-fields-t)
    - [wallAttachDirection](#position--physics-fields-wallattachdirection)
    - [width](#position--physics-fields-width)
    - [zOffset](#position--physics-fields-zoffset)
- [Character State & Effects](#character-state--effects)
  - [Properties](#character-state--effects-properties)
    - [actionState](#character-state--effects-properties-actionstate)
    - [CanDisembowel](#character-state--effects-properties-candisembowel)
    - [CanHear](#character-state--effects-properties-canhear)
    - [CanHearFriendlies](#character-state--effects-properties-canhearfriendlies)
    - [frame](#character-state--effects-properties-frame)
    - [invulnerable](#character-state--effects-properties-invulnerable)
    - [T](#character-state--effects-properties-t)
  - [Fields](#character-state--effects-fields)
    - [_actionState](#character-state--effects-fields-actionstate)
    - [_frame](#character-state--effects-fields-frame)
    - [bloodColor](#character-state--effects-fields-bloodcolor)
    - [canDisembowel](#character-state--effects-fields-candisembowel)
    - [flash](#character-state--effects-fields-flash)
    - [Invulnerable](#character-state--effects-fields-invulnerable)
    - [isHellEnemy](#character-state--effects-fields-ishellenemy)
    - [isZombie](#character-state--effects-fields-iszombie)
    - [skinnedPrefab](#character-state--effects-fields-skinnedprefab)
    - [useImpaledFrames](#character-state--effects-fields-useimpaledframes)
- [Input & Control](#input--control)
  - [Methods](#input--control-methods)
    - [AnyInput](#input--control-methods-anyinput)
    - [IsPressingDown](#input--control-methods-ispressingdown)
    - [IsPressingLeftOrRight](#input--control-methods-ispressingleftorright)
- [Environmental Interaction](#environmental-interaction)
  - [Methods](#environmental-interaction-methods)
    - [AttachToZipline](#environmental-interaction-methods-attachtozipline)
    - [IsSubmergedInPool](#environmental-interaction-methods-issubmergedinpool)
    - [RollOnto](#environmental-interaction-methods-rollonto)
    - [SuspendFromRope](#environmental-interaction-methods-suspendfromrope)
  - [Fields](#environmental-interaction-fields)
    - [barbedWireWithin](#environmental-interaction-fields-barbedwirewithin)
    - [blockCurrentlyStandingOn](#environmental-interaction-fields-blockcurrentlystandingon)
    - [submergedInPool](#environmental-interaction-fields-submergedinpool)
    - [submergedOffset](#environmental-interaction-fields-submergedoffset)
- [Status Effects](#status-effects)
  - [Methods](#status-effects-methods)
    - [Blind](#status-effects-methods-blind)
    - [Blind](#status-effects-methods-blind)
    - [CanFreeze](#status-effects-methods-canfreeze)
    - [Dance](#status-effects-methods-dance)
    - [Freeze](#status-effects-methods-freeze)
    - [IsBlind](#status-effects-methods-isblind)
    - [IsIncapacitated](#status-effects-methods-isincapacitated)
    - [Panic](#status-effects-methods-panic)
    - [Panic](#status-effects-methods-panic)
    - [Panic](#status-effects-methods-panic)
    - [RecoverFromInsemination](#status-effects-methods-recoverfrominsemination)
    - [Stun](#status-effects-methods-stun)
    - [Stun](#status-effects-methods-stun)
    - [TearGas](#status-effects-methods-teargas)
    - [Terrify](#status-effects-methods-terrify)
- [Unit Management](#unit-management)
  - [Methods](#unit-management-methods)
    - [Activate](#unit-management-methods-activate)
    - [CanBeThrown](#unit-management-methods-canbethrown)
    - [CanHeadShot](#unit-management-methods-canheadshot)
    - [CanPilotUnit](#unit-management-methods-canpilotunit)
    - [CheckDestroyed](#unit-management-methods-checkdestroyed)
    - [Deactivate](#unit-management-methods-deactivate)
    - [DestroyCharacter](#unit-management-methods-destroycharacter)
    - [DischargePilotingUnit](#unit-management-methods-dischargepilotingunit)
    - [GetFuel](#unit-management-methods-getfuel)
    - [GetFuelWarning](#unit-management-methods-getfuelwarning)
    - [GetMookType](#unit-management-methods-getmooktype)
    - [GetPilottedUnit](#unit-management-methods-getpilottedunit)
    - [IsDecapitated](#unit-management-methods-isdecapitated)
    - [IsEvil](#unit-management-methods-isevil)
    - [IsHeavy](#unit-management-methods-isheavy)
    - [OpenParachute](#unit-management-methods-openparachute)
    - [PilotUnit](#unit-management-methods-pilotunit)
    - [PilotUnitRPC](#unit-management-methods-pilotunitrpc)
    - [Revive](#unit-management-methods-revive)
    - [ReviveRPC](#unit-management-methods-reviverpc)
    - [SetCanParachute](#unit-management-methods-setcanparachute)
    - [SetCanParachute](#unit-management-methods-setcanparachute)
    - [SetFriendlyExplosion](#unit-management-methods-setfriendlyexplosion)
    - [SetImmuneToOutOfBounds](#unit-management-methods-setimmunetooutofbounds)
    - [StartPilotingUnit](#unit-management-methods-startpilotingunit)
    - [TryConnectHighFive](#unit-management-methods-tryconnecthighfive)
    - [WhereDidIDie](#unit-management-methods-wheredididie)
  - [Properties](#unit-management-properties)
    - [IsNotReplicantHero](#unit-management-properties-isnotreplicanthero)
  - [Fields](#unit-management-fields)
    - [beingControlledByTriggerAction](#unit-management-fields-beingcontrolledbytriggeraction)
    - [controllingTriggerAction](#unit-management-fields-controllingtriggeraction)
- [AI Awareness](#ai-awareness)
  - [Methods](#ai-awareness-methods)
    - [Alert](#ai-awareness-methods-alert)
    - [Attract](#ai-awareness-methods-attract)
    - [FetchObject](#ai-awareness-methods-fetchobject)
    - [ForgetPlayer](#ai-awareness-methods-forgetplayer)
    - [FullyAlert](#ai-awareness-methods-fullyalert)
    - [HearSound](#ai-awareness-methods-hearsound)
    - [RunWarning](#ai-awareness-methods-runwarning)
    - [SetTargetPlayerNum](#ai-awareness-methods-settargetplayernum)
  - [Fields](#ai-awareness-fields)
    - [canHear](#ai-awareness-fields-canhear)
    - [hearingRangeX](#ai-awareness-fields-hearingrangex)
    - [hearingRangeY](#ai-awareness-fields-hearingrangey)
- [Helper & Utility](#helper--utility)
  - [Fields](#helper--utility-fields)
    - [showDebugInfoForThisEnemy](#helper--utility-fields-showdebuginfoforthisenemy)
- [Alien Infection System](#alien-infection-system)
  - [Methods](#alien-infection-system-methods)
    - [CanInseminate](#alien-infection-system-methods-caninseminate)
    - [Inseminate](#alien-infection-system-methods-inseminate)
- [Acid Coverage System](#acid-coverage-system)
  - [Methods](#acid-coverage-system-methods)
    - [HasBeenCoveredInAcid](#acid-coverage-system-methods-hasbeencoveredinacid)
    - [RemoveAcid](#acid-coverage-system-methods-removeacid)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### `protected override void Awake()`

Unity's Awake method that initializes the unit by caching AI components. Searches
 for PolymorphicAI components both on the unit itself and recursively through its
 parent/child hierarchy.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-burninternal"></a>
#### `public virtual void BurnInternal(int damage, int direction)`

Handles internal burn damage to the unit. Base implementation is empty. Override in
 derived classes to implement burn damage effects and animations.

**Parameters:**
- **int damage**: The amount of burn damage to apply.
- **int direction**: The direction of the burn effect (-1 for left, 1 for right).

---

<a id="combat--damage-methods-creategibeffects"></a>
#### `public virtual void CreateGibEffects(DamageType damageType, float xI, float yI)`

Creates visual gib effects when the unit is destroyed. Base implementation is empty.
 Override in derived classes to spawn gib particles and effects.

**Parameters:**
- **DamageType damageType**: The type of damage that caused the gibbing.
- **float xI**: The horizontal force for gib particles.
- **float yI**: The vertical force for gib particles.

---

<a id="combat--damage-methods-damage"></a>
#### `public virtual void Damage(int damage, DamageType damageType, float xI, float yI, int direction, MonoBehaviour damageSender, float hitX, float hitY)`

Handles damage dealt to the unit. Base implementation is empty. Override in derived
 classes to implement damage processing, health reduction, and death handling.

**Parameters:**
- **int damage**: The amount of damage to deal.
- **DamageType damageType**: The type of damage being dealt.
- **float xI**: The X impulse force from the damage.
- **float yI**: The Y impulse force from the damage.
- **int direction**: The direction the damage came from (-1 for left, 1 for right).
- **MonoBehaviour damageSender**: The MonoBehaviour that caused the damage.
- **float hitX**: The X coordinate where the damage hit.
- **float hitY**: The Y coordinate where the damage hit.

---

<a id="combat--damage-methods-death"></a>
#### `public virtual void Death(float xI, float yI, DamageObject damage)`

Handles the unit's death, hiding attachments and setting the action state to Dead.
 Sends death notification via RPC if the unit is owned by the local player or is not
 a hero. Special handling for MookArmouredGuy with SelfEsteem damage.

**Parameters:**
- **float xI**: The horizontal force applied at death.
- **float yI**: The vertical force applied at death.
- **DamageObject damage**: The damage object containing information about what killed the unit.

---

<a id="combat--damage-methods-deathrpc"></a>
#### `public void DeathRPC(float xI, float yI, float _x, float _y)`

Remote procedure call for synchronizing death across the network. Sets the unit's
 position and triggers the Death method if the unit isn't already dead.

**Parameters:**
- **float xI**: The horizontal force applied at death.
- **float yI**: The vertical force applied at death.
- **float _x**: The X position where death occurred.
- **float _y**: The Y position where death occurred.

---

<a id="combat--damage-methods-gib"></a>
#### `protected virtual void Gib(DamageType damageType, float xI, float yI)`

Protected method for gibbing the unit into pieces. Base implementation is empty.
 Override in derived classes to implement gibbing mechanics.

**Parameters:**
- **DamageType damageType**: The type of damage that caused the gibbing.
- **float xI**: The horizontal force of the gibbing.
- **float yI**: The vertical force of the gibbing.

---

<a id="combat--damage-methods-gibnow"></a>
#### `public virtual void GibNow(DamageType damageType, float xI, float yI)`

Immediately gibs (explodes into pieces) the unit. Public wrapper that calls the
 protected Gib method.

**Parameters:**
- **DamageType damageType**: The type of damage that caused the gibbing.
- **float xI**: The horizontal force of the gibbing.
- **float yI**: The vertical force of the gibbing.

---

<a id="combat--damage-methods-headshot"></a>
#### `public virtual void HeadShot(int damage, DamageType damageType, float xI, float yI, int direction, float xHit, float yHit, MonoBehaviour damageSender)`

Handles headshot damage to the unit. Simply delegates to the regular Damage method
 with the same parameters. Override in derived classes to implement special headshot
 behavior.

**Parameters:**
- **int damage**: The amount of damage to deal.
- **DamageType damageType**: The type of damage being dealt.
- **float xI**: The X impulse force from the damage.
- **float yI**: The Y impulse force from the damage.
- **int direction**: The direction the damage came from (-1 for left, 1 for right).
- **float xHit**: The X coordinate where the headshot hit.
- **float yHit**: The Y coordinate where the headshot hit.
- **MonoBehaviour damageSender**: The MonoBehaviour that caused the damage.

---

<a id="combat--damage-methods-impale"></a>
#### `public virtual void Impale(Transform impaleTransform, Vector3 direction, int damage, float xI, float yI, float xOffset, float yOffset)`

Impales the unit on an object, attaching it to the specified transform. Base
 implementation is empty. Override in derived classes to implement impalement
 mechanics.

**Parameters:**
- **Transform impaleTransform**: The transform to attach the impaled unit to.
- **Vector3 direction**: The direction vector of the impalement.
- **int damage**: The damage dealt by the impalement.
- **float xI**: The horizontal velocity imparted by the impalement.
- **float yI**: The vertical velocity imparted by the impalement.
- **float xOffset**: The horizontal offset from the impale transform.
- **float yOffset**: The vertical offset from the impale transform.

---

<a id="combat--damage-methods-knock"></a>
#### `public virtual void Knock(DamageType damageType, float xI, float yI, bool forceTumble)`

Applies knockback force to the unit. Base implementation is empty. Override in
 derived classes to implement knockback physics and animations.

**Parameters:**
- **DamageType damageType**: The type of damage causing the knockback.
- **float xI**: The X knockback force.
- **float yI**: The Y knockback force.
- **bool forceTumble**: Whether to force the unit into a tumbling state.

---

<a id="combat--damage-methods-knocksimple"></a>
#### `public virtual void KnockSimple(DamageObject damageObject)`

Simplified knockback method that processes knockback from a DamageObject. Base
 implementation is empty. Override in derived classes to extract knockback parameters
 from the damage object.

**Parameters:**
- **DamageObject damageObject**: The damage object containing knockback information.

---

<a id="combat--damage-methods-quietdeath"></a>
#### `public virtual void QuietDeath()`

Kills the unit quietly without visual or audio effects. Sets health to 0, action
 state to Dead, and sends RPC notification if not already sent.

---

<a id="combat--damage-methods-quietdeathrpc"></a>
#### `public void QuietDeathRPC(float _x, float _y)`

Remote procedure call for synchronizing quiet death across the network. Sets the
 unit's position and triggers QuietDeath if the unit isn't already dead.

**Parameters:**
- **float _x**: The X position where death occurred.
- **float _y**: The Y position where death occurred.

---

<a id="combat--damage-methods-reducedeathtimer"></a>
#### `public virtual void ReduceDeathTimer(int playerNum, float newTime)`

Reduces the unit's death timer, potentially used for revival mechanics. Base
 implementation is empty. Override in derived classes to implement death timer
 reduction.

**Parameters:**
- **int playerNum**: The player number requesting the timer reduction.
- **float newTime**: The new death timer value.

---

<a id="combat--damage-methods-setdeathtype"></a>
#### `protected virtual void SetDeathType(DamageType damageType, int health)`

Determines the death animation type based on damage type and remaining health. If
 health is below -10, sets to Gibbed (or Explode for Unholy/Explosion damage).
 Otherwise selects appropriate death type: Fire damage causes fire death, explosions
 cause bullet death, melee/knife causes knife death, falls cause fall death, etc.

**Parameters:**
- **DamageType damageType**: The type of damage that killed the unit.
- **int health**: The unit's health at time of death.

---

<a id="combat--damage-methods-setvelocity"></a>
#### `public virtual void SetVelocity(DamageType damageType, float xI, float xIBlast, float yIBlast)`

Sets the unit's velocity from damage or explosion effects. Base implementation is
 empty. Override in derived classes to apply velocity changes.

**Parameters:**
- **DamageType damageType**: The type of damage causing the velocity change.
- **float xI**: The base X velocity.
- **float xIBlast**: The additional X blast velocity.
- **float yIBlast**: The Y blast velocity.

---

<a id="combat--damage-methods-silentdeath"></a>
#### `public virtual void SilentDeath()`

Alias for QuietDeath that kills the unit without visual or audio effects. Simply
 calls QuietDeath internally.

---

<a id="combat--damage-methods-unimpale"></a>
#### `public virtual void Unimpale(int damage, DamageType damageType, float xI, float yI, MonoBehaviour firedBy)`

Removes the unit from an impaled state and applies damage. Reduces the knockback
 velocity by 20% and applies damage at the unit's position with an 8 unit vertical
 offset.

**Parameters:**
- **int damage**: The damage to apply when unimpaling.
- **DamageType damageType**: The type of damage to apply.
- **float xI**: The horizontal knockback force.
- **float yI**: The vertical knockback force.
- **MonoBehaviour firedBy**: The MonoBehaviour that caused the unimpalement.

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-diedfromoob"></a>
#### `protected bool _diedFromOOB`

Protected flag indicating whether this unit died from going out of bounds. Set
 during death processing to track boundary-related deaths.

---

<a id="combat--damage-fields-burncounter"></a>
#### `protected float burnCounter`

Protected timer that tracks when to apply the next burn damage tick. Counts down
 between damage applications.

---

<a id="combat--damage-fields-burndamage"></a>
#### `protected int burnDamage`

Protected value specifying the amount of damage dealt per burn tick. Applied
 periodically while the unit is burning.

---

<a id="combat--damage-fields-burntime"></a>
#### `public float burnTime`

The total duration in seconds that the unit will burn when set on fire. Hidden in
 Unity Inspector. Controls how long burn damage is applied.

---

<a id="combat--damage-fields-deathnotificationsent"></a>
#### `public bool deathNotificationSent`

Public flag tracking whether death has been synchronized across the network.
 Prevents duplicate death RPCs in multiplayer.

---

<a id="combat--damage-fields-deathtime"></a>
#### `protected float deathTime`

Protected timestamp recording when the unit died. Used for death animation timing
 and cleanup scheduling.

---

<a id="combat--damage-fields-deathtype"></a>
#### `protected DeathType deathType`

Protected enum storing how this unit died (Bullet, Explode, Fire, etc.). Used to
 select appropriate death animations and effects. Set by SetDeathType method.

---

<a id="combat--damage-fields-hasnotifieddeathtype"></a>
#### `protected bool hasNotifiedDeathType`

Protected flag indicating whether the death type has been reported for achievements
 or statistics. Ensures deaths are only counted once.

---

<a id="combat--damage-fields-hasreportedkill"></a>
#### `protected bool hasReportedKill`

Protected flag tracking whether kill credit has been given to the player who killed
 this unit. Prevents duplicate kill scoring.

---

<a id="combat--damage-fields-plasmacounter"></a>
#### `protected float plasmaCounter`

Protected timer that tracks when to apply the next plasma damage tick. Counts down
 between damage applications.

---

<a id="combat--damage-fields-plasmadamage"></a>
#### `protected int plasmaDamage`

Protected value specifying the amount of damage dealt per plasma damage tick.
 Applied periodically while affected by plasma.

---

<a id="combat--damage-fields-projectile"></a>
#### `public Projectile projectile`

Reference to a projectile this unit has caught or is holding. Used by units that can
 catch and redirect projectiles. Null when not holding anything.

---

<a id="combat--damage-fields-shockcounter"></a>
#### `protected float shockCounter`

Protected timer that tracks when to apply the next shock damage tick. Counts down
 between damage applications.

---

<a id="combat--damage-fields-shockdamage"></a>
#### `protected int shockDamage`

Protected value specifying the amount of damage dealt per electrical shock tick.
 Applied periodically while being shocked.

---

<a id="combat--damage-fields-timeskickedbyvandammesincelanding"></a>
#### `public int timesKickedByVanDammeSinceLanding`

Tracks the number of consecutive kicks received from Van Damme (JCVD) characters
 since the unit last touched the ground. Used for multi-kick combo tracking and
 special animations. Hidden in Unity Inspector.

---

<a id="special-abilities"></a>
## Special Abilities

<a id="special-abilities-methods"></a>
### Methods

<a id="special-abilities-methods-catchfriendlybullets"></a>
#### `public virtual bool CatchFriendlyBullets()`

Determines whether this unit can catch and neutralize friendly projectiles. Base
 implementation returns false. Override in units with bullet-catching abilities.

**Returns:**
- `bool`: True if the unit can catch friendly bullets, false otherwise.

---

<a id="special-abilities-methods-getspecialammo"></a>
#### `public virtual int GetSpecialAmmo()`

Returns the current amount of special ammunition for this unit. Base implementation
 returns 0. Override in units with special weapons to return actual ammo count.

**Returns:**
- `int`: The amount of special ammunition available.

---

<a id="special-abilities-methods-isflexing"></a>
#### `public virtual bool IsFlexing()`

Checks whether the unit is currently performing a flex animation or pose. Base
 implementation returns false. Override in units with flex animations to return
 actual state.

**Returns:**
- `bool`: True if flexing, false otherwise.

---

<a id="special-abilities-methods-isinstealthmode"></a>
#### `public virtual bool IsInStealthMode()`

Checks whether the unit is currently in stealth mode. Base implementation returns
 false. Override in stealth-capable units to return actual stealth state.

**Returns:**
- `bool`: True if in stealth mode, false otherwise.

---

<a id="special-abilities-methods-playingsummoninganimation"></a>
#### `public virtual bool PlayingSummoningAnimation()`

Checks whether the unit is currently playing any part of a summoning animation. Base
 implementation returns false. Override in summoning units to return actual animation
 state.

**Returns:**
- `bool`: True if playing any summoning animation, false otherwise.

---

<a id="special-abilities-methods-playingsummoninganimationintro"></a>
#### `public virtual bool PlayingSummoningAnimationIntro()`

Checks whether the unit is currently playing the intro portion of a summoning
 animation. Base implementation returns false. Override in summoning units to track
 animation state.

**Returns:**
- `bool`: True if playing summoning intro animation, false otherwise.

---

<a id="special-abilities-methods-showfuelgauge"></a>
#### `public virtual bool ShowFuelGauge()`

Determines whether this unit should display a fuel gauge in the UI. Base
 implementation returns false. Override in fuel-consuming units to enable fuel gauge
 display.

**Returns:**
- `bool`: True if fuel gauge should be shown, false otherwise.

---

<a id="special-abilities-methods-startsummoninganimation"></a>
#### `public virtual void StartSummoningAnimation()`

Begins playing a summoning animation sequence. Base implementation is empty.
 Override in units with summoning abilities to trigger the animation.

---

<a id="special-abilities-methods-stopsummoninganimation"></a>
#### `public virtual void StopSummoningAnimation()`

Stops the currently playing summoning animation. Base implementation is empty.
 Override in units with summoning abilities to handle animation cleanup.

---

<a id="special-abilities-methods-usingjetpack"></a>
#### `public virtual bool UsingJetpack()`

Checks whether the unit is currently using a jetpack. Base implementation returns
 false. Override in jetpack-equipped units to return actual jetpack usage state.

**Returns:**
- `bool`: True if using jetpack, false otherwise.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-backsomersault"></a>
#### `public virtual void BackSomersault(bool forceTumble)`

Performs a backward somersault animation or movement. Base implementation is empty.
 Override in acrobatic units to implement backflip mechanics.

**Parameters:**
- **bool forceTumble**: Whether to force the unit into a tumbling state.

---

<a id="position--physics-methods-candisableoffground"></a>
#### `public virtual bool CanDisableOffGround()`

Determines whether this unit can be disabled when not touching the ground. Base
 implementation always returns false. Override in derived classes to allow air
 disabling.

**Returns:**
- `bool`: True if the unit can be disabled while airborne, false otherwise.

---

<a id="position--physics-methods-forcefacedirection"></a>
#### `public virtual void ForceFaceDirection(int direction)`

Forces the unit to face a specific direction by flipping its transform scale.
 Negative values face left (X scale -1), positive values face right (X scale 1), and
 zero does nothing.

**Parameters:**
- **int direction**: The direction to face (-1 for left, 1 for right, 0 for no change).

---

<a id="position--physics-methods-frontsomersault"></a>
#### `public virtual void FrontSomersault()`

Performs a forward somersault animation or movement. Base implementation is empty.
 Override in acrobatic units to implement frontflip mechanics.

---

<a id="position--physics-methods-isinquicksand"></a>
#### `public virtual bool IsInQuicksand()`

Checks whether the unit is currently in quicksand. Base implementation always
 returns false. Override in derived classes to implement quicksand detection.

**Returns:**
- `bool`: True if the unit is in quicksand, false otherwise.

---

<a id="position--physics-methods-isnearground"></a>
#### `public virtual bool IsNearGround(float maxOffset)`

Checks whether the unit is within a specified distance from the ground. Base
 implementation always returns true regardless of the offset parameter. Override in
 derived classes for actual distance checking.

**Parameters:**
- **float maxOffset**: The maximum distance from ground to check.

**Returns:**
- `bool`: True if within maxOffset distance from ground, false otherwise.

---

<a id="position--physics-methods-isonground"></a>
#### `public virtual bool IsOnGround()`

Checks whether the unit is currently on the ground. Base implementation always
 returns true. Override in derived classes to implement ground detection logic.

**Returns:**
- `bool`: True if the unit is on ground, false otherwise.

---

<a id="position--physics-methods-setposition"></a>
#### `public virtual void SetPosition()`

Updates the unit's world position using the X and Y coordinates with Z offset
 adjustments. If the unit is submerged in a blood pool, adds an additional 8 units to
 the Z offset to create a visual depth effect.

---

<a id="position--physics-methods-setpositionandvelocity"></a>
#### `public virtual void SetPositionAndVelocity(float X, float Y, float xi, float yi)`

Sets both the position and velocity of the unit in one operation. Base
 implementation is empty. Override in derived classes to handle synchronized position
 and velocity updates.

**Parameters:**
- **float X**: The X coordinate to set.
- **float Y**: The Y coordinate to set.
- **float xi**: The X velocity to set.
- **float yi**: The Y velocity to set.

---

<a id="position--physics-methods-setspeed"></a>
#### `public override void SetSpeed(float xi, float yi)`

Sets the unit's horizontal and vertical velocity components. Overrides the base
 implementation to directly assign both velocity values.

**Parameters:**
- **float xi**: The horizontal velocity to set.
- **float yi**: The vertical velocity to set.

---

<a id="position--physics-properties"></a>
### Properties

<a id="position--physics-properties-isparachuteactive"></a>
#### `public virtual bool IsParachuteActive { get; set; }`

Gets or sets whether the unit's parachute is currently active. Base implementation
 always returns true for the getter and does nothing for the setter. Override in
 derived classes to implement actual parachute logic.

---

<a id="position--physics-properties-thecollider"></a>
#### `public Collider TheCollider { get; set; }`

Gets the cached Collider component for this unit. Lazy-loads and caches the
 component on first access for efficient physics interactions.

---

<a id="position--physics-fields"></a>
### Fields

<a id="position--physics-fields-attachedtozipline"></a>
#### `public ZipLine attachedToZipline`

Reference to the ZipLine object this unit is currently attached to. Null when not on
 a zipline. Set by AttachToZipline method.

---

<a id="position--physics-fields-collider"></a>
#### `private Collider collider_`

Private cached reference to the unit's Collider component. Used by the TheCollider
 property to avoid repeated GetComponent calls.

---

<a id="position--physics-fields-collumn"></a>
#### `public int collumn`

The grid column position of this unit. Used for grid-based positioning systems in
 certain game modes or enemy formations. Note: Field name is misspelled.

---

<a id="position--physics-fields-headheight"></a>
#### `public float headHeight = 15f`

The height of the unit's head hitbox for headshot detection in game units. Defaults
 to 15 units. Hidden in Unity Inspector.

---

<a id="position--physics-fields-height"></a>
#### `public float height = 8f`

The height of the unit's collision bounds in game units. Defaults to 8 units. Used
 for physics collision detection and spatial calculations.

---

<a id="position--physics-fields-lastwallattachdirection"></a>
#### `protected DirectionEnum lastWallAttachDirection`

Protected storage of the previous wall attachment direction. Used to detect
 direction changes during wall climbing transitions.

---

<a id="position--physics-fields-rope"></a>
#### `protected PredabroRope rope`

Protected reference to a PredabroRope object for general rope interactions.
 Different from strungUpBy which specifically handles trap suspension. Used for
 climbing or other rope mechanics.

---

<a id="position--physics-fields-row"></a>
#### `public int row`

The grid row position of this unit. Used for grid-based positioning systems in
 certain game modes or enemy formations.

---

<a id="position--physics-fields-slidingonzipline"></a>
#### `public bool slidingOnZipline`

Flag indicating whether the unit is actively sliding along a zipline. True during
 zipline traversal, false when stationary or not on zipline.

---

<a id="position--physics-fields-strungupby"></a>
#### `public PredabroRope strungUpBy`

Reference to the PredabroRope that has trapped and suspended this unit. Used by
 Predator-style rope trap mechanics. Null when not trapped.

---

<a id="position--physics-fields-strungupx"></a>
#### `public float strungUpX`

The X coordinate where this unit is suspended when caught in a rope trap. Used with
 Predator-style rope trap mechanics. Hidden in Unity Inspector.

---

<a id="position--physics-fields-strungupy"></a>
#### `public float strungUpY`

The Y coordinate where this unit is suspended when caught in a rope trap. Paired
 with strungUpX for complete position storage during rope suspension. Hidden in Unity
 Inspector.

---

<a id="position--physics-fields-suspendfromrope"></a>
#### `public bool suspendFromRope`

Flag indicating whether this unit should be suspended from a rope trap. Controls
 whether the SuspendFromRope method will create a rope trap for this unit.

---

<a id="position--physics-fields-t"></a>
#### `protected float t = 0.1f`

Protected time value used for frame-independent calculations. Defaults to 0.1f. When
 set to 0, the T property returns clamped delta time instead of this value.

---

<a id="position--physics-fields-wallattachdirection"></a>
#### `public DirectionEnum wallAttachDirection`

The current direction this unit is attached to a wall. Uses DirectionEnum (Up, Down,
 Left, Right, Any) to track wall climbing orientation.

---

<a id="position--physics-fields-width"></a>
#### `public float width = 8f`

The width of the unit's collision bounds in game units. Defaults to 8 units. Used
 for physics collision detection and spatial calculations.

---

<a id="position--physics-fields-zoffset"></a>
#### `public float zOffset`

The Z-axis offset for this unit's position. Used for depth sorting and visual
 layering. Modified when submerged in blood pools or for special effects.

---

<a id="character-state--effects"></a>
## Character State & Effects

<a id="character-state--effects-properties"></a>
### Properties

<a id="character-state--effects-properties-actionstate"></a>
#### `public ActionState actionState { get; set; }`

Gets or sets the current action state of the unit, such as Dead or other states that
 define what the unit is currently doing.

---

<a id="character-state--effects-properties-candisembowel"></a>
#### `public bool CanDisembowel { get; set; }`

Gets whether this unit can be disemboweled for gruesome death animations. Returns
 true if the canDisembowel field is set. Special handling for MookRiotShield units
 which also checks if their shield is not present.

---

<a id="character-state--effects-properties-canhear"></a>
#### `public bool CanHear { get; set; }`

Gets or sets whether this unit can detect sounds and noise from other units. Only
 returns true if both the internal canHear flag is true AND the GameObject is active
 in the hierarchy. Used for AI awareness and detection systems.

---

<a id="character-state--effects-properties-canhearfriendlies"></a>
#### `public virtual bool CanHearFriendlies { get; set; }`

Gets whether this unit can hear sounds from friendly units. Base implementation
 always returns false, but can be overridden in derived classes to allow friendly
 unit detection.

---

<a id="character-state--effects-properties-frame"></a>
#### `public int frame { get; set; }`

Gets or sets the current animation frame number for this unit. Used to track which
 frame of animation is currently being displayed.

---

<a id="character-state--effects-properties-invulnerable"></a>
#### `public virtual bool invulnerable { get; set; }`

Gets or sets whether the unit is invulnerable to damage. Returns true if the
 Invulnerable field is set, the GameObject is inactive, or if force invulnerability
 is enabled and the unit is a hero. Setting this property directly modifies the
 Invulnerable field.

---

<a id="character-state--effects-properties-t"></a>
#### `public float T { get; set; }`

Gets the frame-independent time value used for animations and movement calculations.
 If the internal time field is 0, returns the current delta time clamped to a maximum
 of 0.03334f (30 FPS). Otherwise returns the stored time value.

---

<a id="character-state--effects-fields"></a>
### Fields

<a id="character-state--effects-fields-actionstate"></a>
#### `public ActionState _actionState`

Public backing field for the actionState property. Stores the current action state
 (e.g., Dead, Idle) of the unit. Part of the main state machine system.

---

<a id="character-state--effects-fields-frame"></a>
#### `protected int _frame`

Protected backing field for the frame property. Stores the current animation frame
 number for this unit.

---

<a id="character-state--effects-fields-bloodcolor"></a>
#### `public BloodColor bloodColor`

The color of blood particles emitted when this unit takes damage. Enum values
 include Red (default), Green (alien), Oil (mechanical), Ash (fire), and Blue_Flash
 (special).

---

<a id="character-state--effects-fields-candisembowel"></a>
#### `public bool canDisembowel`

Flag determining whether this unit can be disemboweled for gruesome death
 animations. Used by the CanDisembowel property which adds special handling for
 shielded units.

---

<a id="character-state--effects-fields-flash"></a>
#### `public bool flash`

Controls whether the unit should flash white when taking damage. Used for visual
 feedback to indicate the unit has been hit.

---

<a id="character-state--effects-fields-invulnerable"></a>
#### `private bool Invulnerable`

Private backing field for the invulnerable property. Controls whether the unit can
 take damage. Used in conjunction with other invulnerability conditions.

---

<a id="character-state--effects-fields-ishellenemy"></a>
#### `public bool isHellEnemy`

Flag marking this unit as a Hell-themed enemy. Affects enemy behavior, scoring
 systems, and potentially damage resistances or special abilities.

---

<a id="character-state--effects-fields-iszombie"></a>
#### `protected bool isZombie`

Protected flag indicating whether this unit is an undead/zombie type. Affects AI
 behavior and potentially damage resistance or animation sets.

---

<a id="character-state--effects-fields-skinnedprefab"></a>
#### `public Unit skinnedPrefab`

Reference to an alternate "skinned" version of this unit prefab. Used to spawn a
 flayed variant when the unit dies from specific damage types or conditions.

---

<a id="character-state--effects-fields-useimpaledframes"></a>
#### `public bool useImpaledFrames`

Determines whether the unit should use special impaled animation frames when impaled
 on spikes or other objects. Enables death-specific animations.

---

<a id="input--control"></a>
## Input & Control

<a id="input--control-methods"></a>
### Methods

<a id="input--control-methods-anyinput"></a>
#### `public virtual bool AnyInput()`

Checks whether the unit is receiving any input from a controller or AI. Base
 implementation always returns false. Override in derived classes to detect input.

**Returns:**
- `bool`: True if any input is detected, false otherwise.

---

<a id="input--control-methods-ispressingdown"></a>
#### `public virtual bool IsPressingDown()`

Checks whether the unit is pressing the down input direction. Base implementation
 returns false. Override in controllable units to check actual input state.

**Returns:**
- `bool`: True if pressing down, false otherwise.

---

<a id="input--control-methods-ispressingleftorright"></a>
#### `public virtual bool IsPressingLeftOrRight()`

Checks whether the unit is pressing left or right directional input. Base
 implementation returns false. Override in controllable units to check actual
 horizontal input state.

**Returns:**
- `bool`: True if pressing left or right, false otherwise.

---

<a id="environmental-interaction"></a>
## Environmental Interaction

<a id="environmental-interaction-methods"></a>
### Methods

<a id="environmental-interaction-methods-attachtozipline"></a>
#### `public virtual void AttachToZipline(ZipLine zipLine)`

Attaches the unit to a zipline for traversal. Sets the attachedToZipline field to
 the provided zipline reference.

**Parameters:**
- **ZipLine zipLine**: The zipline to attach to.

---

<a id="environmental-interaction-methods-issubmergedinpool"></a>
#### `protected virtual bool IsSubmergedInPool()`

Checks whether the unit is currently standing in a blood pool. Returns true if the
 block the unit is standing on has a blood pool above it.

**Returns:**
- `bool`: True if submerged in a blood pool, false otherwise.

---

<a id="environmental-interaction-methods-rollonto"></a>
#### `public virtual void RollOnto(int direction)`

Handles the unit being rolled onto by another object. Base implementation is empty.
 Override in derived classes to implement crushing or rolling interactions.

**Parameters:**
- **int direction**: The direction of the rolling object (-1 for left, 1 for right).

---

<a id="environmental-interaction-methods-suspendfromrope"></a>
#### `public void SuspendFromRope()`

Suspends the unit from a rope by instantiating a PredabroRope object from the Map's
 prefab and setting it up with this unit.

---

<a id="environmental-interaction-fields"></a>
### Fields

<a id="environmental-interaction-fields-barbedwirewithin"></a>
#### `protected Spikes barbedWireWithin`

Protected reference to barbed wire (Spikes object) that the unit is currently in
 contact with. Used for environmental damage and movement restriction from barbed
 wire hazards.

---

<a id="environmental-interaction-fields-blockcurrentlystandingon"></a>
#### `public Block blockCurrentlyStandingOn`

Reference to the terrain Block that this unit is currently standing on. Used for
 ground detection and environmental hazard checks like blood pools.

---

<a id="environmental-interaction-fields-submergedinpool"></a>
#### `protected bool submergedInPool`

Protected flag tracking whether the unit is currently standing in a blood pool. Set
 based on the block the unit is standing on having a blood pool above it.

---

<a id="environmental-interaction-fields-submergedoffset"></a>
#### `public float submergedOffset = 8f`

The Z-axis offset applied when the unit is submerged in a blood pool. Defaults to 8
 units. Creates a visual depth effect by adjusting the unit's rendering layer.

---

<a id="status-effects"></a>
## Status Effects

<a id="status-effects-methods"></a>
### Methods

<a id="status-effects-methods-blind"></a>
#### `public virtual void Blind()`

Applies a blind status effect to the unit for the specified duration. Base
 implementation is empty. Override in derived classes to implement vision impairment
 effects.

**Parameters:**
- **float time**: The duration of the blind effect in seconds.

---

<a id="status-effects-methods-blind"></a>
#### `public virtual void Blind()`

Applies a blind status effect to the unit with a default duration. Base
 implementation is empty. Override in derived classes to implement vision impairment
 effects.

---

<a id="status-effects-methods-canfreeze"></a>
#### `public virtual bool CanFreeze()`

Checks whether this unit can be affected by freeze effects. Base implementation
 returns false, providing freeze immunity by default. Override to allow freezing.

**Returns:**
- `bool`: True if the unit can be frozen, false otherwise.

---

<a id="status-effects-methods-dance"></a>
#### `public virtual void Dance(float time)`

Forces the unit to dance for the specified duration as a crowd control effect. Base
 implementation is empty. Override in derived classes to implement dancing animations
 and behavior.

**Parameters:**
- **float time**: The duration of the dance effect in seconds.

---

<a id="status-effects-methods-freeze"></a>
#### `public virtual void Freeze(float time)`

Applies a freeze status effect to the unit for the specified duration. Base
 implementation is empty. Override in derived classes to implement freezing mechanics
 and visuals.

**Parameters:**
- **float time**: The duration of the freeze effect in seconds.

---

<a id="status-effects-methods-isblind"></a>
#### `public virtual bool IsBlind()`

Checks whether the unit is currently affected by a blind status effect. Base
 implementation always returns false. Override in derived classes to return actual
 blind state.

**Returns:**
- `bool`: True if the unit is blinded, false otherwise.

---

<a id="status-effects-methods-isincapacitated"></a>
#### `public virtual bool IsIncapacitated()`

Checks whether the unit is currently incapacitated and unable to act. Base
 implementation always returns false. Override in derived classes to implement
 incapacitation logic.

**Returns:**
- `bool`: True if incapacitated, false otherwise.

---

<a id="status-effects-methods-panic"></a>
#### `public virtual void Panic(int direction, float time, bool forgetPlayer)`

Causes the unit to panic, affecting its AI behavior. Base implementation is empty.
 Override in derived classes to implement panic behavior.

**Parameters:**
- **bool forgetPlayer**: Whether the unit should forget its current target player.

---

<a id="status-effects-methods-panic"></a>
#### `public virtual void Panic(int direction, float time, bool forgetPlayer)`

Causes the unit to panic for a specified duration. Base implementation is empty.
 Override in derived classes to implement timed panic behavior.

**Parameters:**
- **float time**: The duration of the panic effect in seconds.
- **bool forgetPlayer**: Whether the unit should forget its current target player.

---

<a id="status-effects-methods-panic"></a>
#### `public virtual void Panic(int direction, float time, bool forgetPlayer)`

Causes the unit to panic in a specific direction for a specified duration. Base
 implementation is empty. Override in derived classes to implement directional panic
 behavior.

**Parameters:**
- **int direction**: The direction to panic in (-1 for left, 1 for right).
- **float time**: The duration of the panic effect in seconds.
- **bool forgetPlayer**: Whether the unit should forget its current target player.

---

<a id="status-effects-methods-recoverfrominsemination"></a>
#### `public virtual void RecoverFromInsemination()`

Allows the unit to recover from alien insemination status. Base implementation is
 empty. Override in units that can be inseminated to implement recovery logic.

---

<a id="status-effects-methods-stun"></a>
#### `public virtual void Stun()`

Applies a stun status effect to the unit for the specified duration, preventing
 actions. Base implementation is empty. Override in derived classes to implement stun
 behavior.

**Parameters:**
- **float time**: The duration of the stun effect in seconds.

---

<a id="status-effects-methods-stun"></a>
#### `public virtual void Stun()`

Applies a stun status effect to the unit with a default duration. Base
 implementation is empty. Override in derived classes to implement stun behavior.

---

<a id="status-effects-methods-teargas"></a>
#### `public virtual void TearGas(float time)`

Applies a tear gas status effect to the unit for the specified duration. Base
 implementation is empty. Override in derived classes to implement tear gas effects
 like impaired vision and movement.

**Parameters:**
- **float time**: The duration of the tear gas effect in seconds.

---

<a id="status-effects-methods-terrify"></a>
#### `public virtual void Terrify()`

Applies a terrify effect to the unit, likely more intense than panic. Base
 implementation is empty. Override in derived classes to implement terror behavior.

---

<a id="unit-management"></a>
## Unit Management

<a id="unit-management-methods"></a>
### Methods

<a id="unit-management-methods-activate"></a>
#### `public virtual bool Activate()`

Activates the unit, enabling its functionality. Base implementation always returns
 true indicating success. Override to implement activation logic.

**Returns:**
- `bool`: True if activation was successful, false otherwise.

---

<a id="unit-management-methods-canbethrown"></a>
#### `public virtual bool CanBeThrown()`

Determines whether this unit can be thrown by other units. Returns the inverse of
 IsHeavy() - units that are not heavy can be thrown.

**Returns:**
- `bool`: True if the unit can be thrown, false if too heavy.

---

<a id="unit-management-methods-canheadshot"></a>
#### `public virtual bool CanHeadShot()`

Determines whether this unit can receive headshot damage. Base implementation
 returns true. Override to disable headshot vulnerability for specific units.

**Returns:**
- `bool`: True if the unit can be headshot, false otherwise.

---

<a id="unit-management-methods-canpilotunit"></a>
#### `public virtual bool CanPilotUnit(int newPlayerNum)`

Determines whether this unit can pilot another unit (such as vehicles or mechs).
 Base implementation returns false. Override in units capable of piloting to
 implement eligibility checks.

**Parameters:**
- **int newPlayerNum**: The player number attempting to pilot.

**Returns:**
- `bool`: True if this unit can pilot other units, false otherwise.

---

<a id="unit-management-methods-checkdestroyed"></a>
#### `public virtual void CheckDestroyed()`

Checks whether the unit should be destroyed or removed from the game. Base
 implementation is empty. Override in derived classes to implement destruction
 conditions.

---

<a id="unit-management-methods-deactivate"></a>
#### `public virtual bool Deactivate()`

Deactivates the unit, disabling its functionality. Base implementation always
 returns true indicating success. Override to implement deactivation logic.

**Returns:**
- `bool`: True if deactivation was successful, false otherwise.

---

<a id="unit-management-methods-destroycharacter"></a>
#### `public virtual void DestroyCharacter()`

Destroys this unit's game object, removing it from the game. Can be overridden to
 implement custom destruction behavior or cleanup.

---

<a id="unit-management-methods-dischargepilotingunit"></a>
#### `public virtual void DischargePilotingUnit(float x, float y, float xI, float yI, bool stunUnit)`

Ejects the pilot from this unit at the specified position and velocity. Base
 implementation is empty. Override in pilotable units to implement pilot ejection
 mechanics.

**Parameters:**
- **float x**: The X position where the pilot should be ejected.
- **float y**: The Y position where the pilot should be ejected.
- **float xI**: The horizontal velocity to apply to the ejected pilot.
- **float yI**: The vertical velocity to apply to the ejected pilot.
- **bool stunUnit**: Whether to stun the pilot upon ejection.

---

<a id="unit-management-methods-getfuel"></a>
#### `public virtual float GetFuel()`

Returns the current fuel level of the unit. Base implementation returns 0. Override
 in fuel-consuming units like vehicles or jetpack units to return actual fuel amount.

**Returns:**
- `float`: The current fuel level as a float value.

---

<a id="unit-management-methods-getfuelwarning"></a>
#### `public virtual bool GetFuelWarning()`

Checks whether the unit's fuel is low enough to display a warning. Base
 implementation returns false. Override in fuel-consuming units to implement low fuel
 detection.

**Returns:**
- `bool`: True if fuel is critically low, false otherwise.

---

<a id="unit-management-methods-getmooktype"></a>
#### `public virtual MookType GetMookType()`

Returns the type of mook (enemy) this unit represents. Base implementation returns
 MookType.None. Override in enemy units to return specific mook type.

**Returns:**
- `MookType`: The MookType enum value for this unit.

---

<a id="unit-management-methods-getpilottedunit"></a>
#### `public virtual Unit GetPilottedUnit()`

Returns the unit currently being piloted by this unit. Base implementation returns
 null. Override in pilot-capable units to return the actual piloted unit reference.

**Returns:**
- `Unit`: The piloted unit, or null if not piloting anything.

---

<a id="unit-management-methods-isdecapitated"></a>
#### `public virtual bool IsDecapitated()`

Checks whether the unit has been decapitated (head removed). Base implementation
 returns false. Override in units that can be decapitated to track headless state.

**Returns:**
- `bool`: True if decapitated, false otherwise.

---

<a id="unit-management-methods-isevil"></a>
#### `public virtual bool IsEvil()`

Determines whether this unit is an evil/enemy character. Base implementation returns
 false. Override in enemy units to return true.

**Returns:**
- `bool`: True if the unit is evil, false otherwise.

---

<a id="unit-management-methods-isheavy"></a>
#### `public virtual bool IsHeavy()`

Determines whether this unit is too heavy for certain interactions like throwing.
 Base implementation returns false. Override in heavy units to return true.

**Returns:**
- `bool`: True if the unit is heavy, false otherwise.

---

<a id="unit-management-methods-openparachute"></a>
#### `public virtual void OpenParachute()`

Opens the unit's parachute for controlled descent. Base implementation is empty.
 Override in derived classes to implement parachute deployment.

---

<a id="unit-management-methods-pilotunit"></a>
#### `public virtual void PilotUnit(Unit pilotUnit)`

Initiates the piloting of this unit by another unit. Only processes if the piloting
 unit belongs to the local player and sends RPC to synchronize the piloting state
 across all players.

**Parameters:**
- **Unit pilotUnit**: The unit that will pilot this unit.

---

<a id="unit-management-methods-pilotunitrpc"></a>
#### `public virtual void PilotUnitRPC(Unit newPilotUnit)`

Remote procedure call handler for synchronizing pilot unit changes across the
 network. Base implementation is empty. Override in pilotable units to handle the
 pilot assignment.

**Parameters:**
- **Unit newPilotUnit**: The new pilot unit to assign.

---

<a id="unit-management-methods-revive"></a>
#### `public virtual bool Revive(int playerNum, bool isUnderPlayerControl, TestVanDammeAnim reviveSource)`

Attempts to revive this unit from death or incapacitation. Base implementation
 returns false. Override in revivable units to implement revival mechanics.

**Parameters:**
- **int playerNum**: The player number who will control the revived unit.
- **bool isUnderPlayerControl**: Whether the revived unit will be under player control.
- **TestVanDammeAnim reviveSource**: The unit performing the revival.

**Returns:**
- `bool`: True if revival was successful, false otherwise.

---

<a id="unit-management-methods-reviverpc"></a>
#### `public virtual void ReviveRPC(int playerNum, bool isUnderPlayerControl, TestVanDammeAnim reviveSource)`

Remote procedure call for synchronizing unit revival across the network. Calls the
 local Revive method with the provided parameters.

**Parameters:**
- **int playerNum**: The player number who will control the revived unit.
- **bool isUnderPlayerControl**: Whether the revived unit will be under player control.
- **TestVanDammeAnim reviveSource**: The unit performing the revival.

---

<a id="unit-management-methods-setcanparachute"></a>
#### `public virtual void SetCanParachute(bool canParachute)`

Enables the unit's ability to use a parachute. Calls SetCanParachute(true)
 internally.

---

<a id="unit-management-methods-setcanparachute"></a>
#### `public virtual void SetCanParachute(bool canParachute)`

Sets whether the unit can use a parachute. Base implementation is empty. Override in
 derived classes to implement parachute capability toggling.

**Parameters:**
- **bool canParachute**: True to enable parachute capability, false to disable.

---

<a id="unit-management-methods-setfriendlyexplosion"></a>
#### `public virtual void SetFriendlyExplosion()`

Marks explosions created by this unit as friendly, preventing them from damaging
 allies. Base implementation is empty. Override to implement friendly fire
 prevention.

---

<a id="unit-management-methods-setimmunetooutofbounds"></a>
#### `public virtual void SetImmuneToOutOfBounds()`

Makes the unit immune to out-of-bounds death. Base implementation is empty. Override
 to implement immunity to boundary-based destruction.

---

<a id="unit-management-methods-startpilotingunit"></a>
#### `public virtual void StartPilotingUnit(Unit pilottedUnit)`

Called when this unit begins piloting another unit. Base implementation is empty.
 Override in units that can pilot to implement pilot initialization logic.

**Parameters:**
- **Unit pilottedUnit**: The unit that this unit is starting to pilot.

---

<a id="unit-management-methods-tryconnecthighfive"></a>
#### `public virtual bool TryConnectHighFive()`

Attempts to connect a high-five with another unit. Base implementation always
 returns false. Override in player units to enable high-five connections.

**Returns:**
- `bool`: True if high-five was successful, false otherwise.

---

<a id="unit-management-methods-wheredididie"></a>
#### `public virtual Vector3 WhereDidIDie()`

Returns the position where this unit died. Base implementation returns the current
 transform position. Override to return a stored death location if needed.

**Returns:**
- `Vector3`: The 3D position where the unit died.

---

<a id="unit-management-properties"></a>
### Properties

<a id="unit-management-properties-isnotreplicanthero"></a>
#### `public bool IsNotReplicantHero { get; set; }`

Gets whether this unit is not a replicated hero from another player. Returns true if
 the unit belongs to the local player or if it's not a hero unit. Used for network
 replication logic.

---

<a id="unit-management-fields"></a>
### Fields

<a id="unit-management-fields-beingcontrolledbytriggeraction"></a>
#### `public bool beingControlledByTriggerAction`

Flag indicating this unit is under scripted control from a trigger action. When
 true, normal AI behavior is suspended.

---

<a id="unit-management-fields-controllingtriggeraction"></a>
#### `public CharacterAction controllingTriggerAction`

Reference to the CharacterAction that is currently controlling this unit through
 scripted sequences. Null when under normal AI control.

---

<a id="ai-awareness"></a>
## AI Awareness

<a id="ai-awareness-methods"></a>
### Methods

<a id="ai-awareness-methods-alert"></a>
#### `public virtual void Alert(float alertX, float alertY)`

Alerts the unit to activity at specific coordinates, raising its awareness level.
 Base implementation is empty. Override in derived classes to implement alert
 behavior.

**Parameters:**
- **float alertX**: The X coordinate of the alert source.
- **float alertY**: The Y coordinate of the alert source.

---

<a id="ai-awareness-methods-attract"></a>
#### `public virtual void Attract(float xTarget, float yTarget)`

Attracts the unit's attention to specific coordinates, affecting AI targeting and
 movement. Base implementation is empty. Override in derived classes to implement
 attraction behavior.

**Parameters:**
- **float xTarget**: The X coordinate to be attracted to.
- **float yTarget**: The Y coordinate to be attracted to.

---

<a id="ai-awareness-methods-fetchobject"></a>
#### `public virtual void FetchObject(Transform fetchObject)`

Allows the unit to fetch or pick up an object. Base implementation is empty.
 Override in derived classes to implement object fetching behavior.

**Parameters:**
- **Transform fetchObject**: The transform of the object to fetch.

---

<a id="ai-awareness-methods-forgetplayer"></a>
#### `public virtual void ForgetPlayer(int deadPlayerNum)`

Removes a dead player from the unit's memory and targeting system. Base
 implementation is empty. Override in derived classes to implement AI memory
 management.

**Parameters:**
- **int deadPlayerNum**: The player number to forget.

---

<a id="ai-awareness-methods-fullyalert"></a>
#### `public virtual void FullyAlert(float x, float y, int playerNum)`

Fully alerts the unit to a specific player's presence at given coordinates,
 maximizing awareness. Base implementation is empty. Override in derived classes to
 implement full alert behavior.

**Parameters:**
- **float x**: The X coordinate of the player.
- **float y**: The Y coordinate of the player.
- **int playerNum**: The player number that triggered the full alert.

---

<a id="ai-awareness-methods-hearsound"></a>
#### `public virtual void HearSound(float alertX, float alertY)`

Allows the unit to respond to sounds at specific coordinates. Base implementation is
 empty. Override in derived classes to implement sound-based AI awareness.

**Parameters:**
- **float alertX**: The X coordinate of the sound source.
- **float alertY**: The Y coordinate of the sound source.

---

<a id="ai-awareness-methods-runwarning"></a>
#### `public virtual void RunWarning(float t, float explosionTime)`

Provides warning to the unit about an incoming explosion. Base implementation is
 empty. Override in derived classes to implement evasion or protective behavior.

**Parameters:**
- **float t**: The current time or progress value.
- **float explosionTime**: The time until the explosion occurs.

---

<a id="ai-awareness-methods-settargetplayernum"></a>
#### `public virtual void SetTargetPlayerNum(int pN, Vector3 TargetPosition)`

Sets the target player number and position for AI targeting. Base implementation is
 empty. Override in AI-controlled units to implement targeting behavior.

**Parameters:**
- **int pN**: The player number to target.
- **Vector3 TargetPosition**: The 3D position of the target.

---

<a id="ai-awareness-fields"></a>
### Fields

<a id="ai-awareness-fields-canhear"></a>
#### `public bool canHear = true`

Master toggle for the unit's hearing ability. Defaults to true. When false, the unit
 ignores all sound-based alerts regardless of range.

---

<a id="ai-awareness-fields-hearingrangex"></a>
#### `public float hearingRangeX = 300f`

The horizontal range in game units within which this unit can hear sounds and become
 alerted. Defaults to 300 units. Used by the AI detection system.

---

<a id="ai-awareness-fields-hearingrangey"></a>
#### `public float hearingRangeY = 200f`

The vertical range in game units within which this unit can hear sounds and become
 alerted. Defaults to 200 units. Used by the AI detection system.

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-fields"></a>
### Fields

<a id="helper--utility-fields-showdebuginfoforthisenemy"></a>
#### `public bool showDebugInfoForThisEnemy = true`

Controls whether debug information is displayed for this specific unit. Defaults to
 true. Useful for debugging individual unit behavior.

---

<a id="alien-infection-system"></a>
## Alien Infection System

<a id="alien-infection-system-methods"></a>
### Methods

<a id="alien-infection-system-methods-caninseminate"></a>
#### `public virtual bool CanInseminate(float xI, float yI)`

Checks whether this unit can be inseminated by an alien facehugger at the given
 velocity. Base implementation returns false. Override in units that can be infected
 to implement eligibility checks.

**Parameters:**
- **float xI**: The horizontal velocity of the insemination attempt.
- **float yI**: The vertical velocity of the insemination attempt.

**Returns:**
- `bool`: True if the unit can be inseminated, false otherwise.

---

<a id="alien-infection-system-methods-inseminate"></a>
#### `public virtual bool Inseminate(AlienFaceHugger unit, float xForce, float yForce)`

Attempts to inseminate this unit with an alien facehugger. Base implementation
 returns false. Override in units that can be infected to implement insemination
 mechanics.

**Parameters:**
- **AlienFaceHugger unit**: The AlienFaceHugger attempting to inseminate.
- **float xForce**: The horizontal force applied during insemination.
- **float yForce**: The vertical force applied during insemination.

**Returns:**
- `bool`: True if insemination was successful, false otherwise.

---

<a id="acid-coverage-system"></a>
## Acid Coverage System

<a id="acid-coverage-system-methods"></a>
### Methods

<a id="acid-coverage-system-methods-hasbeencoveredinacid"></a>
#### `public virtual bool HasBeenCoveredInAcid()`

Checks whether the unit has been covered in acid and has the acid status effect.
 Base implementation returns false. Override in units that can be affected by acid.

**Returns:**
- `bool`: True if covered in acid, false otherwise.

---

<a id="acid-coverage-system-methods-removeacid"></a>
#### `public virtual void RemoveAcid()`

Removes the acid status effect from the unit. Base implementation is empty. Override
 in units that can be affected by acid to implement acid removal logic.

---
