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
#### Awake

Unity's Awake method that initializes the unit by caching AI components. Searches
 for PolymorphicAI components both on the unit itself and recursively through its
 parent/child hierarchy.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-burninternal"></a>
#### BurnInternal

Handles internal burn damage to the unit. Base implementation is empty. Override in
 derived classes to implement burn damage effects and animations.

**Parameters:**
- **damage** (`int`): The amount of burn damage to apply.
- **direction** (`int`): The direction of the burn effect (-1 for left, 1 for right).

---

<a id="combat--damage-methods-creategibeffects"></a>
#### CreateGibEffects

Creates visual gib effects when the unit is destroyed. Base implementation is empty.
 Override in derived classes to spawn gib particles and effects.

**Parameters:**
- **damageType** (`DamageType`): The type of damage that caused the gibbing.
- **xI** (`float`): The horizontal force for gib particles.
- **yI** (`float`): The vertical force for gib particles.

---

<a id="combat--damage-methods-damage"></a>
#### Damage

Handles damage dealt to the unit. Base implementation is empty. Override in derived
 classes to implement damage processing, health reduction, and death handling.

**Parameters:**
- **damage** (`int`): The amount of damage to deal.
- **damageType** (`DamageType`): The type of damage being dealt.
- **xI** (`float`): The X impulse force from the damage.
- **yI** (`float`): The Y impulse force from the damage.
- **direction** (`int`): The direction the damage came from (-1 for left, 1 for right).
- **damageSender** (`MonoBehaviour`): The MonoBehaviour that caused the damage.
- **hitX** (`float`): The X coordinate where the damage hit.
- **hitY** (`float`): The Y coordinate where the damage hit.

---

<a id="combat--damage-methods-death"></a>
#### Death

Handles the unit's death, hiding attachments and setting the action state to Dead.
 Sends death notification via RPC if the unit is owned by the local player or is not
 a hero. Special handling for MookArmouredGuy with SelfEsteem damage.

**Parameters:**
- **xI** (`float`): The horizontal force applied at death.
- **yI** (`float`): The vertical force applied at death.
- **damage** (`DamageObject`): The damage object containing information about what killed the
 unit.

---

<a id="combat--damage-methods-deathrpc"></a>
#### DeathRPC

Remote procedure call for synchronizing death across the network. Sets the unit's
 position and triggers the Death method if the unit isn't already dead.

**Parameters:**
- **xI** (`float`): The horizontal force applied at death.
- **yI** (`float`): The vertical force applied at death.
- **_x** (`float`): The X position where death occurred.
- **_y** (`float`): The Y position where death occurred.

---

<a id="combat--damage-methods-gib"></a>
#### Gib

Protected method for gibbing the unit into pieces. Base implementation is empty.
 Override in derived classes to implement gibbing mechanics.

**Parameters:**
- **damageType** (`DamageType`): The type of damage that caused the gibbing.
- **xI** (`float`): The horizontal force of the gibbing.
- **yI** (`float`): The vertical force of the gibbing.

---

<a id="combat--damage-methods-gibnow"></a>
#### GibNow

Immediately gibs (explodes into pieces) the unit. Public wrapper that calls the
 protected Gib method.

**Parameters:**
- **damageType** (`DamageType`): The type of damage that caused the gibbing.
- **xI** (`float`): The horizontal force of the gibbing.
- **yI** (`float`): The vertical force of the gibbing.

---

<a id="combat--damage-methods-headshot"></a>
#### HeadShot

Handles headshot damage to the unit. Simply delegates to the regular Damage method
 with the same parameters. Override in derived classes to implement special headshot
 behavior.

**Parameters:**
- **damage** (`int`): The amount of damage to deal.
- **damageType** (`DamageType`): The type of damage being dealt.
- **xI** (`float`): The X impulse force from the damage.
- **yI** (`float`): The Y impulse force from the damage.
- **direction** (`int`): The direction the damage came from (-1 for left, 1 for right).
- **xHit** (`float`): The X coordinate where the headshot hit.
- **yHit** (`float`): The Y coordinate where the headshot hit.
- **damageSender** (`MonoBehaviour`): The MonoBehaviour that caused the damage.

---

<a id="combat--damage-methods-impale"></a>
#### Impale

Impales the unit on an object, attaching it to the specified transform. Base
 implementation is empty. Override in derived classes to implement impalement
 mechanics.

**Parameters:**
- **impaleTransform** (`Transform`): The transform to attach the impaled unit to.
- **direction** (`Vector3`): The direction vector of the impalement.
- **damage** (`int`): The damage dealt by the impalement.
- **xI** (`float`): The horizontal velocity imparted by the impalement.
- **yI** (`float`): The vertical velocity imparted by the impalement.
- **xOffset** (`float`): The horizontal offset from the impale transform.
- **yOffset** (`float`): The vertical offset from the impale transform.

---

<a id="combat--damage-methods-knock"></a>
#### Knock

Applies knockback force to the unit. Base implementation is empty. Override in
 derived classes to implement knockback physics and animations.

**Parameters:**
- **damageType** (`DamageType`): The type of damage causing the knockback.
- **xI** (`float`): The X knockback force.
- **yI** (`float`): The Y knockback force.
- **forceTumble** (`bool`): Whether to force the unit into a tumbling state.

---

<a id="combat--damage-methods-knocksimple"></a>
#### KnockSimple

Simplified knockback method that processes knockback from a DamageObject. Base
 implementation is empty. Override in derived classes to extract knockback parameters
 from the damage object.

**Parameters:**
- **damageObject** (`DamageObject`): The damage object containing knockback information.

---

<a id="combat--damage-methods-quietdeath"></a>
#### QuietDeath

Kills the unit quietly without visual or audio effects. Sets health to 0, action
 state to Dead, and sends RPC notification if not already sent.

---

<a id="combat--damage-methods-quietdeathrpc"></a>
#### QuietDeathRPC

Remote procedure call for synchronizing quiet death across the network. Sets the
 unit's position and triggers QuietDeath if the unit isn't already dead.

**Parameters:**
- **_x** (`float`): The X position where death occurred.
- **_y** (`float`): The Y position where death occurred.

---

<a id="combat--damage-methods-reducedeathtimer"></a>
#### ReduceDeathTimer

Reduces the unit's death timer, potentially used for revival mechanics. Base
 implementation is empty. Override in derived classes to implement death timer
 reduction.

**Parameters:**
- **playerNum** (`int`): The player number requesting the timer reduction.
- **newTime** (`float`): The new death timer value.

---

<a id="combat--damage-methods-setdeathtype"></a>
#### SetDeathType

Determines the death animation type based on damage type and remaining health. If
 health is below -10, sets to Gibbed (or Explode for Unholy/Explosion damage).
 Otherwise selects appropriate death type: Fire damage causes fire death, explosions
 cause bullet death, melee/knife causes knife death, falls cause fall death, etc.

**Parameters:**
- **damageType** (`DamageType`): The type of damage that killed the unit.
- **health** (`int`): The unit's health at time of death.

---

<a id="combat--damage-methods-setvelocity"></a>
#### SetVelocity

Sets the unit's velocity from damage or explosion effects. Base implementation is
 empty. Override in derived classes to apply velocity changes.

**Parameters:**
- **damageType** (`DamageType`): The type of damage causing the velocity change.
- **xI** (`float`): The base X velocity.
- **xIBlast** (`float`): The additional X blast velocity.
- **yIBlast** (`float`): The Y blast velocity.

---

<a id="combat--damage-methods-silentdeath"></a>
#### SilentDeath

Alias for QuietDeath that kills the unit without visual or audio effects. Simply
 calls QuietDeath internally.

---

<a id="combat--damage-methods-unimpale"></a>
#### Unimpale

Removes the unit from an impaled state and applies damage. Reduces the knockback
 velocity by 20% and applies damage at the unit's position with an 8 unit vertical
 offset.

**Parameters:**
- **damage** (`int`): The damage to apply when unimpaling.
- **damageType** (`DamageType`): The type of damage to apply.
- **xI** (`float`): The horizontal knockback force.
- **yI** (`float`): The vertical knockback force.
- **firedBy** (`MonoBehaviour`): The MonoBehaviour that caused the unimpalement.

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-diedfromoob"></a>
#### _diedFromOOB

Protected flag indicating whether this unit died from going out of bounds. Set
 during death processing to track boundary-related deaths.

---

<a id="combat--damage-fields-burncounter"></a>
#### burnCounter

Protected timer that tracks when to apply the next burn damage tick. Counts down
 between damage applications.

---

<a id="combat--damage-fields-burndamage"></a>
#### burnDamage

Protected value specifying the amount of damage dealt per burn tick. Applied
 periodically while the unit is burning.

---

<a id="combat--damage-fields-burntime"></a>
#### burnTime

The total duration in seconds that the unit will burn when set on fire. Hidden in
 Unity Inspector. Controls how long burn damage is applied.

---

<a id="combat--damage-fields-deathnotificationsent"></a>
#### deathNotificationSent

Public flag tracking whether death has been synchronized across the network.
 Prevents duplicate death RPCs in multiplayer.

---

<a id="combat--damage-fields-deathtime"></a>
#### deathTime

Protected timestamp recording when the unit died. Used for death animation timing
 and cleanup scheduling.

---

<a id="combat--damage-fields-deathtype"></a>
#### deathType

Protected enum storing how this unit died (Bullet, Explode, Fire, etc.). Used to
 select appropriate death animations and effects. Set by SetDeathType method.

---

<a id="combat--damage-fields-hasnotifieddeathtype"></a>
#### hasNotifiedDeathType

Protected flag indicating whether the death type has been reported for achievements
 or statistics. Ensures deaths are only counted once.

---

<a id="combat--damage-fields-hasreportedkill"></a>
#### hasReportedKill

Protected flag tracking whether kill credit has been given to the player who killed
 this unit. Prevents duplicate kill scoring.

---

<a id="combat--damage-fields-plasmacounter"></a>
#### plasmaCounter

Protected timer that tracks when to apply the next plasma damage tick. Counts down
 between damage applications.

---

<a id="combat--damage-fields-plasmadamage"></a>
#### plasmaDamage

Protected value specifying the amount of damage dealt per plasma damage tick.
 Applied periodically while affected by plasma.

---

<a id="combat--damage-fields-projectile"></a>
#### projectile

Reference to a projectile this unit has caught or is holding. Used by units that can
 catch and redirect projectiles. Null when not holding anything.

---

<a id="combat--damage-fields-shockcounter"></a>
#### shockCounter

Protected timer that tracks when to apply the next shock damage tick. Counts down
 between damage applications.

---

<a id="combat--damage-fields-shockdamage"></a>
#### shockDamage

Protected value specifying the amount of damage dealt per electrical shock tick.
 Applied periodically while being shocked.

---

<a id="combat--damage-fields-timeskickedbyvandammesincelanding"></a>
#### timesKickedByVanDammeSinceLanding

Tracks the number of consecutive kicks received from Van Damme (JCVD) characters
 since the unit last touched the ground. Used for multi-kick combo tracking and
 special animations. Hidden in Unity Inspector.

---

<a id="special-abilities"></a>
## Special Abilities

<a id="special-abilities-methods"></a>
### Methods

<a id="special-abilities-methods-catchfriendlybullets"></a>
#### CatchFriendlyBullets

Determines whether this unit can catch and neutralize friendly projectiles. Base
 implementation returns false. Override in units with bullet-catching abilities.

**Returns:**
- True if the unit can catch friendly bullets, false otherwise.

---

<a id="special-abilities-methods-getspecialammo"></a>
#### GetSpecialAmmo

Returns the current amount of special ammunition for this unit. Base implementation
 returns 0. Override in units with special weapons to return actual ammo count.

**Returns:**
- The amount of special ammunition available.

---

<a id="special-abilities-methods-isflexing"></a>
#### IsFlexing

Checks whether the unit is currently performing a flex animation or pose. Base
 implementation returns false. Override in units with flex animations to return
 actual state.

**Returns:**
- True if flexing, false otherwise.

---

<a id="special-abilities-methods-isinstealthmode"></a>
#### IsInStealthMode

Checks whether the unit is currently in stealth mode. Base implementation returns
 false. Override in stealth-capable units to return actual stealth state.

**Returns:**
- True if in stealth mode, false otherwise.

---

<a id="special-abilities-methods-playingsummoninganimation"></a>
#### PlayingSummoningAnimation

Checks whether the unit is currently playing any part of a summoning animation. Base
 implementation returns false. Override in summoning units to return actual animation
 state.

**Returns:**
- True if playing any summoning animation, false otherwise.

---

<a id="special-abilities-methods-playingsummoninganimationintro"></a>
#### PlayingSummoningAnimationIntro

Checks whether the unit is currently playing the intro portion of a summoning
 animation. Base implementation returns false. Override in summoning units to track
 animation state.

**Returns:**
- True if playing summoning intro animation, false otherwise.

---

<a id="special-abilities-methods-showfuelgauge"></a>
#### ShowFuelGauge

Determines whether this unit should display a fuel gauge in the UI. Base
 implementation returns false. Override in fuel-consuming units to enable fuel gauge
 display.

**Returns:**
- True if fuel gauge should be shown, false otherwise.

---

<a id="special-abilities-methods-startsummoninganimation"></a>
#### StartSummoningAnimation

Begins playing a summoning animation sequence. Base implementation is empty.
 Override in units with summoning abilities to trigger the animation.

---

<a id="special-abilities-methods-stopsummoninganimation"></a>
#### StopSummoningAnimation

Stops the currently playing summoning animation. Base implementation is empty.
 Override in units with summoning abilities to handle animation cleanup.

---

<a id="special-abilities-methods-usingjetpack"></a>
#### UsingJetpack

Checks whether the unit is currently using a jetpack. Base implementation returns
 false. Override in jetpack-equipped units to return actual jetpack usage state.

**Returns:**
- True if using jetpack, false otherwise.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-backsomersault"></a>
#### BackSomersault

Performs a backward somersault animation or movement. Base implementation is empty.
 Override in acrobatic units to implement backflip mechanics.

**Parameters:**
- **forceTumble** (`bool`): Whether to force the unit into a tumbling state.

---

<a id="position--physics-methods-candisableoffground"></a>
#### CanDisableOffGround

Determines whether this unit can be disabled when not touching the ground. Base
 implementation always returns false. Override in derived classes to allow air
 disabling.

**Returns:**
- True if the unit can be disabled while airborne, false otherwise.

---

<a id="position--physics-methods-forcefacedirection"></a>
#### ForceFaceDirection

Forces the unit to face a specific direction by flipping its transform scale.
 Negative values face left (X scale -1), positive values face right (X scale 1), and
 zero does nothing.

**Parameters:**
- **direction** (`int`): The direction to face (-1 for left, 1 for right, 0 for no
 change).

---

<a id="position--physics-methods-frontsomersault"></a>
#### FrontSomersault

Performs a forward somersault animation or movement. Base implementation is empty.
 Override in acrobatic units to implement frontflip mechanics.

---

<a id="position--physics-methods-isinquicksand"></a>
#### IsInQuicksand

Checks whether the unit is currently in quicksand. Base implementation always
 returns false. Override in derived classes to implement quicksand detection.

**Returns:**
- True if the unit is in quicksand, false otherwise.

---

<a id="position--physics-methods-isnearground"></a>
#### IsNearGround

Checks whether the unit is within a specified distance from the ground. Base
 implementation always returns true regardless of the offset parameter. Override in
 derived classes for actual distance checking.

**Parameters:**
- **maxOffset** (`float`): The maximum distance from ground to check.

**Returns:**
- True if within maxOffset distance from ground, false otherwise.

---

<a id="position--physics-methods-isonground"></a>
#### IsOnGround

Checks whether the unit is currently on the ground. Base implementation always
 returns true. Override in derived classes to implement ground detection logic.

**Returns:**
- True if the unit is on ground, false otherwise.

---

<a id="position--physics-methods-setposition"></a>
#### SetPosition

Updates the unit's world position using the X and Y coordinates with Z offset
 adjustments. If the unit is submerged in a blood pool, adds an additional 8 units to
 the Z offset to create a visual depth effect.

---

<a id="position--physics-methods-setpositionandvelocity"></a>
#### SetPositionAndVelocity

Sets both the position and velocity of the unit in one operation. Base
 implementation is empty. Override in derived classes to handle synchronized position
 and velocity updates.

**Parameters:**
- **X** (`float`): The X coordinate to set.
- **Y** (`float`): The Y coordinate to set.
- **xi** (`float`): The X velocity to set.
- **yi** (`float`): The Y velocity to set.

---

<a id="position--physics-methods-setspeed"></a>
#### SetSpeed

Sets the unit's horizontal and vertical velocity components. Overrides the base
 implementation to directly assign both velocity values.

**Parameters:**
- **xi** (`float`): The horizontal velocity to set.
- **yi** (`float`): The vertical velocity to set.

---

<a id="position--physics-properties"></a>
### Properties

<a id="position--physics-properties-isparachuteactive"></a>
#### IsParachuteActive

Gets or sets whether the unit's parachute is currently active. Base implementation
 always returns true for the getter and does nothing for the setter. Override in
 derived classes to implement actual parachute logic.

---

<a id="position--physics-properties-thecollider"></a>
#### TheCollider

Gets the cached Collider component for this unit. Lazy-loads and caches the
 component on first access for efficient physics interactions.

---

<a id="position--physics-fields"></a>
### Fields

<a id="position--physics-fields-attachedtozipline"></a>
#### attachedToZipline

Reference to the ZipLine object this unit is currently attached to. Null when not on
 a zipline. Set by AttachToZipline method.

---

<a id="position--physics-fields-collider"></a>
#### collider_

Private cached reference to the unit's Collider component. Used by the TheCollider
 property to avoid repeated GetComponent calls.

---

<a id="position--physics-fields-collumn"></a>
#### collumn

The grid column position of this unit. Used for grid-based positioning systems in
 certain game modes or enemy formations. Note: Field name is misspelled.

---

<a id="position--physics-fields-headheight"></a>
#### headHeight

The height of the unit's head hitbox for headshot detection in game units. Defaults
 to 15 units. Hidden in Unity Inspector.

---

<a id="position--physics-fields-height"></a>
#### height

The height of the unit's collision bounds in game units. Defaults to 8 units. Used
 for physics collision detection and spatial calculations.

---

<a id="position--physics-fields-lastwallattachdirection"></a>
#### lastWallAttachDirection

Protected storage of the previous wall attachment direction. Used to detect
 direction changes during wall climbing transitions.

---

<a id="position--physics-fields-rope"></a>
#### rope

Protected reference to a PredabroRope object for general rope interactions.
 Different from strungUpBy which specifically handles trap suspension. Used for
 climbing or other rope mechanics.

---

<a id="position--physics-fields-row"></a>
#### row

The grid row position of this unit. Used for grid-based positioning systems in
 certain game modes or enemy formations.

---

<a id="position--physics-fields-slidingonzipline"></a>
#### slidingOnZipline

Flag indicating whether the unit is actively sliding along a zipline. True during
 zipline traversal, false when stationary or not on zipline.

---

<a id="position--physics-fields-strungupby"></a>
#### strungUpBy

Reference to the PredabroRope that has trapped and suspended this unit. Used by
 Predator-style rope trap mechanics. Null when not trapped.

---

<a id="position--physics-fields-strungupx"></a>
#### strungUpX

The X coordinate where this unit is suspended when caught in a rope trap. Used with
 Predator-style rope trap mechanics. Hidden in Unity Inspector.

---

<a id="position--physics-fields-strungupy"></a>
#### strungUpY

The Y coordinate where this unit is suspended when caught in a rope trap. Paired
 with strungUpX for complete position storage during rope suspension. Hidden in Unity
 Inspector.

---

<a id="position--physics-fields-suspendfromrope"></a>
#### suspendFromRope

Flag indicating whether this unit should be suspended from a rope trap. Controls
 whether the SuspendFromRope method will create a rope trap for this unit.

---

<a id="position--physics-fields-t"></a>
#### t

Protected time value used for frame-independent calculations. Defaults to 0.1f. When
 set to 0, the T property returns clamped delta time instead of this value.

---

<a id="position--physics-fields-wallattachdirection"></a>
#### wallAttachDirection

The current direction this unit is attached to a wall. Uses DirectionEnum (Up, Down,
 Left, Right, Any) to track wall climbing orientation.

---

<a id="position--physics-fields-width"></a>
#### width

The width of the unit's collision bounds in game units. Defaults to 8 units. Used
 for physics collision detection and spatial calculations.

---

<a id="position--physics-fields-zoffset"></a>
#### zOffset

The Z-axis offset for this unit's position. Used for depth sorting and visual
 layering. Modified when submerged in blood pools or for special effects.

---

<a id="character-state--effects"></a>
## Character State & Effects

<a id="character-state--effects-properties"></a>
### Properties

<a id="character-state--effects-properties-actionstate"></a>
#### actionState

Gets or sets the current action state of the unit, such as Dead or other states that
 define what the unit is currently doing.

---

<a id="character-state--effects-properties-candisembowel"></a>
#### CanDisembowel

Gets whether this unit can be disemboweled for gruesome death animations. Returns
 true if the canDisembowel field is set. Special handling for MookRiotShield units
 which also checks if their shield is not present.

---

<a id="character-state--effects-properties-canhear"></a>
#### CanHear

Gets or sets whether this unit can detect sounds and noise from other units. Only
 returns true if both the internal canHear flag is true AND the GameObject is active
 in the hierarchy. Used for AI awareness and detection systems.

---

<a id="character-state--effects-properties-canhearfriendlies"></a>
#### CanHearFriendlies

Gets whether this unit can hear sounds from friendly units. Base implementation
 always returns false, but can be overridden in derived classes to allow friendly
 unit detection.

---

<a id="character-state--effects-properties-frame"></a>
#### frame

Gets or sets the current animation frame number for this unit. Used to track which
 frame of animation is currently being displayed.

---

<a id="character-state--effects-properties-invulnerable"></a>
#### invulnerable

Gets or sets whether the unit is invulnerable to damage. Returns true if the
 Invulnerable field is set, the GameObject is inactive, or if force invulnerability
 is enabled and the unit is a hero. Setting this property directly modifies the
 Invulnerable field.

---

<a id="character-state--effects-properties-t"></a>
#### T

Gets the frame-independent time value used for animations and movement calculations.
 If the internal time field is 0, returns the current delta time clamped to a maximum
 of 0.03334f (30 FPS). Otherwise returns the stored time value.

---

<a id="character-state--effects-fields"></a>
### Fields

<a id="character-state--effects-fields-actionstate"></a>
#### _actionState

Public backing field for the actionState property. Stores the current action state
 (e.g., Dead, Idle) of the unit. Part of the main state machine system.

---

<a id="character-state--effects-fields-frame"></a>
#### _frame

Protected backing field for the frame property. Stores the current animation frame
 number for this unit.

---

<a id="character-state--effects-fields-bloodcolor"></a>
#### bloodColor

The color of blood particles emitted when this unit takes damage. Enum values
 include Red (default), Green (alien), Oil (mechanical), Ash (fire), and Blue_Flash
 (special).

---

<a id="character-state--effects-fields-candisembowel"></a>
#### canDisembowel

Flag determining whether this unit can be disemboweled for gruesome death
 animations. Used by the CanDisembowel property which adds special handling for
 shielded units.

---

<a id="character-state--effects-fields-flash"></a>
#### flash

Controls whether the unit should flash white when taking damage. Used for visual
 feedback to indicate the unit has been hit.

---

<a id="character-state--effects-fields-invulnerable"></a>
#### Invulnerable

Private backing field for the invulnerable property. Controls whether the unit can
 take damage. Used in conjunction with other invulnerability conditions.

---

<a id="character-state--effects-fields-ishellenemy"></a>
#### isHellEnemy

Flag marking this unit as a Hell-themed enemy. Affects enemy behavior, scoring
 systems, and potentially damage resistances or special abilities.

---

<a id="character-state--effects-fields-iszombie"></a>
#### isZombie

Protected flag indicating whether this unit is an undead/zombie type. Affects AI
 behavior and potentially damage resistance or animation sets.

---

<a id="character-state--effects-fields-skinnedprefab"></a>
#### skinnedPrefab

Reference to an alternate "skinned" version of this unit prefab. Used to spawn a
 flayed variant when the unit dies from specific damage types or conditions.

---

<a id="character-state--effects-fields-useimpaledframes"></a>
#### useImpaledFrames

Determines whether the unit should use special impaled animation frames when impaled
 on spikes or other objects. Enables death-specific animations.

---

<a id="input--control"></a>
## Input & Control

<a id="input--control-methods"></a>
### Methods

<a id="input--control-methods-anyinput"></a>
#### AnyInput

Checks whether the unit is receiving any input from a controller or AI. Base
 implementation always returns false. Override in derived classes to detect input.

**Returns:**
- True if any input is detected, false otherwise.

---

<a id="input--control-methods-ispressingdown"></a>
#### IsPressingDown

Checks whether the unit is pressing the down input direction. Base implementation
 returns false. Override in controllable units to check actual input state.

**Returns:**
- True if pressing down, false otherwise.

---

<a id="input--control-methods-ispressingleftorright"></a>
#### IsPressingLeftOrRight

Checks whether the unit is pressing left or right directional input. Base
 implementation returns false. Override in controllable units to check actual
 horizontal input state.

**Returns:**
- True if pressing left or right, false otherwise.

---

<a id="environmental-interaction"></a>
## Environmental Interaction

<a id="environmental-interaction-methods"></a>
### Methods

<a id="environmental-interaction-methods-attachtozipline"></a>
#### AttachToZipline

Attaches the unit to a zipline for traversal. Sets the attachedToZipline field to
 the provided zipline reference.

**Parameters:**
- **zipLine** (`ZipLine`): The zipline to attach to.

---

<a id="environmental-interaction-methods-issubmergedinpool"></a>
#### IsSubmergedInPool

Checks whether the unit is currently standing in a blood pool. Returns true if the
 block the unit is standing on has a blood pool above it.

**Returns:**
- True if submerged in a blood pool, false otherwise.

---

<a id="environmental-interaction-methods-rollonto"></a>
#### RollOnto

Handles the unit being rolled onto by another object. Base implementation is empty.
 Override in derived classes to implement crushing or rolling interactions.

**Parameters:**
- **direction** (`int`): The direction of the rolling object (-1 for left, 1 for right).

---

<a id="environmental-interaction-methods-suspendfromrope"></a>
#### SuspendFromRope

Suspends the unit from a rope by instantiating a PredabroRope object from the Map's
 prefab and setting it up with this unit.

---

<a id="environmental-interaction-fields"></a>
### Fields

<a id="environmental-interaction-fields-barbedwirewithin"></a>
#### barbedWireWithin

Protected reference to barbed wire (Spikes object) that the unit is currently in
 contact with. Used for environmental damage and movement restriction from barbed
 wire hazards.

---

<a id="environmental-interaction-fields-blockcurrentlystandingon"></a>
#### blockCurrentlyStandingOn

Reference to the terrain Block that this unit is currently standing on. Used for
 ground detection and environmental hazard checks like blood pools.

---

<a id="environmental-interaction-fields-submergedinpool"></a>
#### submergedInPool

Protected flag tracking whether the unit is currently standing in a blood pool. Set
 based on the block the unit is standing on having a blood pool above it.

---

<a id="environmental-interaction-fields-submergedoffset"></a>
#### submergedOffset

The Z-axis offset applied when the unit is submerged in a blood pool. Defaults to 8
 units. Creates a visual depth effect by adjusting the unit's rendering layer.

---

<a id="status-effects"></a>
## Status Effects

<a id="status-effects-methods"></a>
### Methods

<a id="status-effects-methods-blind"></a>
#### Blind

Applies a blind status effect to the unit for the specified duration. Base
 implementation is empty. Override in derived classes to implement vision impairment
 effects.

**Parameters:**
- **time** (`float`): The duration of the blind effect in seconds.

---

<a id="status-effects-methods-blind"></a>
#### Blind

Applies a blind status effect to the unit with a default duration. Base
 implementation is empty. Override in derived classes to implement vision impairment
 effects.

---

<a id="status-effects-methods-canfreeze"></a>
#### CanFreeze

Checks whether this unit can be affected by freeze effects. Base implementation
 returns false, providing freeze immunity by default. Override to allow freezing.

**Returns:**
- True if the unit can be frozen, false otherwise.

---

<a id="status-effects-methods-dance"></a>
#### Dance

Forces the unit to dance for the specified duration as a crowd control effect. Base
 implementation is empty. Override in derived classes to implement dancing animations
 and behavior.

**Parameters:**
- **time** (`float`): The duration of the dance effect in seconds.

---

<a id="status-effects-methods-freeze"></a>
#### Freeze

Applies a freeze status effect to the unit for the specified duration. Base
 implementation is empty. Override in derived classes to implement freezing mechanics
 and visuals.

**Parameters:**
- **time** (`float`): The duration of the freeze effect in seconds.

---

<a id="status-effects-methods-isblind"></a>
#### IsBlind

Checks whether the unit is currently affected by a blind status effect. Base
 implementation always returns false. Override in derived classes to return actual
 blind state.

**Returns:**
- True if the unit is blinded, false otherwise.

---

<a id="status-effects-methods-isincapacitated"></a>
#### IsIncapacitated

Checks whether the unit is currently incapacitated and unable to act. Base
 implementation always returns false. Override in derived classes to implement
 incapacitation logic.

**Returns:**
- True if incapacitated, false otherwise.

---

<a id="status-effects-methods-panic"></a>
#### Panic

Causes the unit to panic, affecting its AI behavior. Base implementation is empty.
 Override in derived classes to implement panic behavior.

**Parameters:**
- **forgetPlayer** (`bool`): Whether the unit should forget its current target player.

---

<a id="status-effects-methods-panic"></a>
#### Panic

Causes the unit to panic for a specified duration. Base implementation is empty.
 Override in derived classes to implement timed panic behavior.

**Parameters:**
- **time** (`float`): The duration of the panic effect in seconds.
- **forgetPlayer** (`bool`): Whether the unit should forget its current target player.

---

<a id="status-effects-methods-panic"></a>
#### Panic

Causes the unit to panic in a specific direction for a specified duration. Base
 implementation is empty. Override in derived classes to implement directional panic
 behavior.

**Parameters:**
- **direction** (`int`): The direction to panic in (-1 for left, 1 for right).
- **time** (`float`): The duration of the panic effect in seconds.
- **forgetPlayer** (`bool`): Whether the unit should forget its current target player.

---

<a id="status-effects-methods-recoverfrominsemination"></a>
#### RecoverFromInsemination

Allows the unit to recover from alien insemination status. Base implementation is
 empty. Override in units that can be inseminated to implement recovery logic.

---

<a id="status-effects-methods-stun"></a>
#### Stun

Applies a stun status effect to the unit for the specified duration, preventing
 actions. Base implementation is empty. Override in derived classes to implement stun
 behavior.

**Parameters:**
- **time** (`float`): The duration of the stun effect in seconds.

---

<a id="status-effects-methods-stun"></a>
#### Stun

Applies a stun status effect to the unit with a default duration. Base
 implementation is empty. Override in derived classes to implement stun behavior.

---

<a id="status-effects-methods-teargas"></a>
#### TearGas

Applies a tear gas status effect to the unit for the specified duration. Base
 implementation is empty. Override in derived classes to implement tear gas effects
 like impaired vision and movement.

**Parameters:**
- **time** (`float`): The duration of the tear gas effect in seconds.

---

<a id="status-effects-methods-terrify"></a>
#### Terrify

Applies a terrify effect to the unit, likely more intense than panic. Base
 implementation is empty. Override in derived classes to implement terror behavior.

---

<a id="unit-management"></a>
## Unit Management

<a id="unit-management-methods"></a>
### Methods

<a id="unit-management-methods-activate"></a>
#### Activate

Activates the unit, enabling its functionality. Base implementation always returns
 true indicating success. Override to implement activation logic.

**Returns:**
- True if activation was successful, false otherwise.

---

<a id="unit-management-methods-canbethrown"></a>
#### CanBeThrown

Determines whether this unit can be thrown by other units. Returns the inverse of
 IsHeavy() - units that are not heavy can be thrown.

**Returns:**
- True if the unit can be thrown, false if too heavy.

---

<a id="unit-management-methods-canheadshot"></a>
#### CanHeadShot

Determines whether this unit can receive headshot damage. Base implementation
 returns true. Override to disable headshot vulnerability for specific units.

**Returns:**
- True if the unit can be headshot, false otherwise.

---

<a id="unit-management-methods-canpilotunit"></a>
#### CanPilotUnit

Determines whether this unit can pilot another unit (such as vehicles or mechs).
 Base implementation returns false. Override in units capable of piloting to
 implement eligibility checks.

**Parameters:**
- **newPlayerNum** (`int`): The player number attempting to pilot.

**Returns:**
- True if this unit can pilot other units, false otherwise.

---

<a id="unit-management-methods-checkdestroyed"></a>
#### CheckDestroyed

Checks whether the unit should be destroyed or removed from the game. Base
 implementation is empty. Override in derived classes to implement destruction
 conditions.

---

<a id="unit-management-methods-deactivate"></a>
#### Deactivate

Deactivates the unit, disabling its functionality. Base implementation always
 returns true indicating success. Override to implement deactivation logic.

**Returns:**
- True if deactivation was successful, false otherwise.

---

<a id="unit-management-methods-destroycharacter"></a>
#### DestroyCharacter

Destroys this unit's game object, removing it from the game. Can be overridden to
 implement custom destruction behavior or cleanup.

---

<a id="unit-management-methods-dischargepilotingunit"></a>
#### DischargePilotingUnit

Ejects the pilot from this unit at the specified position and velocity. Base
 implementation is empty. Override in pilotable units to implement pilot ejection
 mechanics.

**Parameters:**
- **x** (`float`): The X position where the pilot should be ejected.
- **y** (`float`): The Y position where the pilot should be ejected.
- **xI** (`float`): The horizontal velocity to apply to the ejected pilot.
- **yI** (`float`): The vertical velocity to apply to the ejected pilot.
- **stunUnit** (`bool`): Whether to stun the pilot upon ejection.

---

<a id="unit-management-methods-getfuel"></a>
#### GetFuel

Returns the current fuel level of the unit. Base implementation returns 0. Override
 in fuel-consuming units like vehicles or jetpack units to return actual fuel amount.

**Returns:**
- The current fuel level as a float value.

---

<a id="unit-management-methods-getfuelwarning"></a>
#### GetFuelWarning

Checks whether the unit's fuel is low enough to display a warning. Base
 implementation returns false. Override in fuel-consuming units to implement low fuel
 detection.

**Returns:**
- True if fuel is critically low, false otherwise.

---

<a id="unit-management-methods-getmooktype"></a>
#### GetMookType

Returns the type of mook (enemy) this unit represents. Base implementation returns
 MookType.None. Override in enemy units to return specific mook type.

**Returns:**
- The MookType enum value for this unit.

---

<a id="unit-management-methods-getpilottedunit"></a>
#### GetPilottedUnit

Returns the unit currently being piloted by this unit. Base implementation returns
 null. Override in pilot-capable units to return the actual piloted unit reference.

**Returns:**
- The piloted unit, or null if not piloting anything.

---

<a id="unit-management-methods-isdecapitated"></a>
#### IsDecapitated

Checks whether the unit has been decapitated (head removed). Base implementation
 returns false. Override in units that can be decapitated to track headless state.

**Returns:**
- True if decapitated, false otherwise.

---

<a id="unit-management-methods-isevil"></a>
#### IsEvil

Determines whether this unit is an evil/enemy character. Base implementation returns
 false. Override in enemy units to return true.

**Returns:**
- True if the unit is evil, false otherwise.

---

<a id="unit-management-methods-isheavy"></a>
#### IsHeavy

Determines whether this unit is too heavy for certain interactions like throwing.
 Base implementation returns false. Override in heavy units to return true.

**Returns:**
- True if the unit is heavy, false otherwise.

---

<a id="unit-management-methods-openparachute"></a>
#### OpenParachute

Opens the unit's parachute for controlled descent. Base implementation is empty.
 Override in derived classes to implement parachute deployment.

---

<a id="unit-management-methods-pilotunit"></a>
#### PilotUnit

Initiates the piloting of this unit by another unit. Only processes if the piloting
 unit belongs to the local player and sends RPC to synchronize the piloting state
 across all players.

**Parameters:**
- **pilotUnit** (`Unit`): The unit that will pilot this unit.

---

<a id="unit-management-methods-pilotunitrpc"></a>
#### PilotUnitRPC

Remote procedure call handler for synchronizing pilot unit changes across the
 network. Base implementation is empty. Override in pilotable units to handle the
 pilot assignment.

**Parameters:**
- **newPilotUnit** (`Unit`): The new pilot unit to assign.

---

<a id="unit-management-methods-revive"></a>
#### Revive

Attempts to revive this unit from death or incapacitation. Base implementation
 returns false. Override in revivable units to implement revival mechanics.

**Parameters:**
- **playerNum** (`int`): The player number who will control the revived unit.
- **isUnderPlayerControl** (`bool`): Whether the revived unit will be under player
 control.
- **reviveSource** (`TestVanDammeAnim`): The unit performing the revival.

**Returns:**
- True if revival was successful, false otherwise.

---

<a id="unit-management-methods-reviverpc"></a>
#### ReviveRPC

Remote procedure call for synchronizing unit revival across the network. Calls the
 local Revive method with the provided parameters.

**Parameters:**
- **playerNum** (`int`): The player number who will control the revived unit.
- **isUnderPlayerControl** (`bool`): Whether the revived unit will be under player
 control.
- **reviveSource** (`TestVanDammeAnim`): The unit performing the revival.

---

<a id="unit-management-methods-setcanparachute"></a>
#### SetCanParachute

Enables the unit's ability to use a parachute. Calls SetCanParachute(true)
 internally.

---

<a id="unit-management-methods-setcanparachute"></a>
#### SetCanParachute

Sets whether the unit can use a parachute. Base implementation is empty. Override in
 derived classes to implement parachute capability toggling.

**Parameters:**
- **canParachute** (`bool`): True to enable parachute capability, false to disable.

---

<a id="unit-management-methods-setfriendlyexplosion"></a>
#### SetFriendlyExplosion

Marks explosions created by this unit as friendly, preventing them from damaging
 allies. Base implementation is empty. Override to implement friendly fire
 prevention.

---

<a id="unit-management-methods-setimmunetooutofbounds"></a>
#### SetImmuneToOutOfBounds

Makes the unit immune to out-of-bounds death. Base implementation is empty. Override
 to implement immunity to boundary-based destruction.

---

<a id="unit-management-methods-startpilotingunit"></a>
#### StartPilotingUnit

Called when this unit begins piloting another unit. Base implementation is empty.
 Override in units that can pilot to implement pilot initialization logic.

**Parameters:**
- **pilottedUnit** (`Unit`): The unit that this unit is starting to pilot.

---

<a id="unit-management-methods-tryconnecthighfive"></a>
#### TryConnectHighFive

Attempts to connect a high-five with another unit. Base implementation always
 returns false. Override in player units to enable high-five connections.

**Returns:**
- True if high-five was successful, false otherwise.

---

<a id="unit-management-methods-wheredididie"></a>
#### WhereDidIDie

Returns the position where this unit died. Base implementation returns the current
 transform position. Override to return a stored death location if needed.

**Returns:**
- The 3D position where the unit died.

---

<a id="unit-management-properties"></a>
### Properties

<a id="unit-management-properties-isnotreplicanthero"></a>
#### IsNotReplicantHero

Gets whether this unit is not a replicated hero from another player. Returns true if
 the unit belongs to the local player or if it's not a hero unit. Used for network
 replication logic.

---

<a id="unit-management-fields"></a>
### Fields

<a id="unit-management-fields-beingcontrolledbytriggeraction"></a>
#### beingControlledByTriggerAction

Flag indicating this unit is under scripted control from a trigger action. When
 true, normal AI behavior is suspended.

---

<a id="unit-management-fields-controllingtriggeraction"></a>
#### controllingTriggerAction

Reference to the CharacterAction that is currently controlling this unit through
 scripted sequences. Null when under normal AI control.

---

<a id="ai-awareness"></a>
## AI Awareness

<a id="ai-awareness-methods"></a>
### Methods

<a id="ai-awareness-methods-alert"></a>
#### Alert

Alerts the unit to activity at specific coordinates, raising its awareness level.
 Base implementation is empty. Override in derived classes to implement alert
 behavior.

**Parameters:**
- **alertX** (`float`): The X coordinate of the alert source.
- **alertY** (`float`): The Y coordinate of the alert source.

---

<a id="ai-awareness-methods-attract"></a>
#### Attract

Attracts the unit's attention to specific coordinates, affecting AI targeting and
 movement. Base implementation is empty. Override in derived classes to implement
 attraction behavior.

**Parameters:**
- **xTarget** (`float`): The X coordinate to be attracted to.
- **yTarget** (`float`): The Y coordinate to be attracted to.

---

<a id="ai-awareness-methods-fetchobject"></a>
#### FetchObject

Allows the unit to fetch or pick up an object. Base implementation is empty.
 Override in derived classes to implement object fetching behavior.

**Parameters:**
- **fetchObject** (`Transform`): The transform of the object to fetch.

---

<a id="ai-awareness-methods-forgetplayer"></a>
#### ForgetPlayer

Removes a dead player from the unit's memory and targeting system. Base
 implementation is empty. Override in derived classes to implement AI memory
 management.

**Parameters:**
- **deadPlayerNum** (`int`): The player number to forget.

---

<a id="ai-awareness-methods-fullyalert"></a>
#### FullyAlert

Fully alerts the unit to a specific player's presence at given coordinates,
 maximizing awareness. Base implementation is empty. Override in derived classes to
 implement full alert behavior.

**Parameters:**
- **x** (`float`): The X coordinate of the player.
- **y** (`float`): The Y coordinate of the player.
- **playerNum** (`int`): The player number that triggered the full alert.

---

<a id="ai-awareness-methods-hearsound"></a>
#### HearSound

Allows the unit to respond to sounds at specific coordinates. Base implementation is
 empty. Override in derived classes to implement sound-based AI awareness.

**Parameters:**
- **alertX** (`float`): The X coordinate of the sound source.
- **alertY** (`float`): The Y coordinate of the sound source.

---

<a id="ai-awareness-methods-runwarning"></a>
#### RunWarning

Provides warning to the unit about an incoming explosion. Base implementation is
 empty. Override in derived classes to implement evasion or protective behavior.

**Parameters:**
- **t** (`float`): The current time or progress value.
- **explosionTime** (`float`): The time until the explosion occurs.

---

<a id="ai-awareness-methods-settargetplayernum"></a>
#### SetTargetPlayerNum

Sets the target player number and position for AI targeting. Base implementation is
 empty. Override in AI-controlled units to implement targeting behavior.

**Parameters:**
- **pN** (`int`): The player number to target.
- **TargetPosition** (`Vector3`): The 3D position of the target.

---

<a id="ai-awareness-fields"></a>
### Fields

<a id="ai-awareness-fields-canhear"></a>
#### canHear

Master toggle for the unit's hearing ability. Defaults to true. When false, the unit
 ignores all sound-based alerts regardless of range.

---

<a id="ai-awareness-fields-hearingrangex"></a>
#### hearingRangeX

The horizontal range in game units within which this unit can hear sounds and become
 alerted. Defaults to 300 units. Used by the AI detection system.

---

<a id="ai-awareness-fields-hearingrangey"></a>
#### hearingRangeY

The vertical range in game units within which this unit can hear sounds and become
 alerted. Defaults to 200 units. Used by the AI detection system.

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-fields"></a>
### Fields

<a id="helper--utility-fields-showdebuginfoforthisenemy"></a>
#### showDebugInfoForThisEnemy

Controls whether debug information is displayed for this specific unit. Defaults to
 true. Useful for debugging individual unit behavior.

---

<a id="alien-infection-system"></a>
## Alien Infection System

<a id="alien-infection-system-methods"></a>
### Methods

<a id="alien-infection-system-methods-caninseminate"></a>
#### CanInseminate

Checks whether this unit can be inseminated by an alien facehugger at the given
 velocity. Base implementation returns false. Override in units that can be infected
 to implement eligibility checks.

**Parameters:**
- **xI** (`float`): The horizontal velocity of the insemination attempt.
- **yI** (`float`): The vertical velocity of the insemination attempt.

**Returns:**
- True if the unit can be inseminated, false otherwise.

---

<a id="alien-infection-system-methods-inseminate"></a>
#### Inseminate

Attempts to inseminate this unit with an alien facehugger. Base implementation
 returns false. Override in units that can be infected to implement insemination
 mechanics.

**Parameters:**
- **unit** (`AlienFaceHugger`): The AlienFaceHugger attempting to inseminate.
- **xForce** (`float`): The horizontal force applied during insemination.
- **yForce** (`float`): The vertical force applied during insemination.

**Returns:**
- True if insemination was successful, false otherwise.

---

<a id="acid-coverage-system"></a>
## Acid Coverage System

<a id="acid-coverage-system-methods"></a>
### Methods

<a id="acid-coverage-system-methods-hasbeencoveredinacid"></a>
#### HasBeenCoveredInAcid

Checks whether the unit has been covered in acid and has the acid status effect.
 Base implementation returns false. Override in units that can be affected by acid.

**Returns:**
- True if covered in acid, false otherwise.

---

<a id="acid-coverage-system-methods-removeacid"></a>
#### RemoveAcid

Removes the acid status effect from the unit. Base implementation is empty. Override
 in units that can be affected by acid to implement acid removal logic.

---
