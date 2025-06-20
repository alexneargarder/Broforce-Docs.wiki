# Mook

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [AnimateFallen](#unity-lifecycle--setup-methods-animatefallen)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [Disable](#unity-lifecycle--setup-methods-disable)
    - [OnDestroy](#unity-lifecycle--setup-methods-ondestroy)
    - [Reenable](#unity-lifecycle--setup-methods-reenable)
    - [RunFallen](#unity-lifecycle--setup-methods-runfallen)
    - [Start](#unity-lifecycle--setup-methods-start)
    - [Update](#unity-lifecycle--setup-methods-update)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [BurnInternal](#combat--damage-methods-burninternal)
    - [BurnOthers](#combat--damage-methods-burnothers)
    - [CatchFriendlyBullets](#combat--damage-methods-catchfriendlybullets)
    - [Damage](#combat--damage-methods-damage)
    - [DamageSelfOnMookCollision](#combat--damage-methods-damageselfonmookcollision)
    - [Death](#combat--damage-methods-death)
    - [Death](#combat--damage-methods-death)
    - [DischargePilotingUnit](#combat--damage-methods-dischargepilotingunit)
    - [ExplodeCorpse](#combat--damage-methods-explodecorpse)
    - [FallDamage](#combat--damage-methods-falldamage)
    - [FireWeapon](#combat--damage-methods-fireweapon)
    - [Gib](#combat--damage-methods-gib)
    - [Gib](#combat--damage-methods-gib)
    - [NotifyDeathType](#combat--damage-methods-notifydeathtype)
    - [Revive](#combat--damage-methods-revive)
    - [Unrevive](#combat--damage-methods-unrevive)
    - [UseFire](#combat--damage-methods-usefire)
  - [Fields](#combat--damage-fields)
    - [_mookDamageEffect](#combat--damage-fields-mookdamageeffect)
    - [assasinated](#combat--damage-fields-assasinated)
    - [assasinatedFrame](#combat--damage-fields-assasinatedframe)
    - [canBeAssasinated](#combat--damage-fields-canbeassasinated)
    - [catchFriendlyBullets](#combat--damage-fields-catchfriendlybullets)
    - [decapitated](#combat--damage-fields-decapitated)
    - [decapitationCounter](#combat--damage-fields-decapitationcounter)
    - [disableCatchFriendBulletsCounter](#combat--damage-fields-disablecatchfriendbulletscounter)
    - [disemboweled](#combat--damage-fields-disemboweled)
    - [disemboweledFrame](#combat--damage-fields-disemboweledframe)
    - [fallDeathThreshold](#combat--damage-fields-falldeaththreshold)
    - [firingPlayerNum](#combat--damage-fields-firingplayernum)
    - [hasCheckPostDeathEvent](#combat--damage-fields-hascheckpostdeathevent)
    - [hasDied](#combat--damage-fields-hasdied)
    - [isBeingThrown](#combat--damage-fields-isbeingthrown)
    - [lastThrewMe](#combat--damage-fields-lastthrewme)
    - [showElectrifiedFrames](#combat--damage-fields-showelectrifiedframes)
    - [takeExtraFallDamage](#combat--damage-fields-takeextrafalldamage)
    - [temporarilyCatchFriendBullets](#combat--damage-fields-temporarilycatchfriendbullets)
- [Position & Physics](#position--physics)
  - [Methods](#position--physics-methods)
    - [AddParentedDiff](#position--physics-methods-addparenteddiff)
    - [AddSpeedLeft](#position--physics-methods-addspeedleft)
    - [AddSpeedRight](#position--physics-methods-addspeedright)
    - [ApplyFallingGravity](#position--physics-methods-applyfallinggravity)
    - [BackSomersault](#position--physics-methods-backsomersault)
    - [CanBeAffectedByWind](#position--physics-methods-canbeaffectedbywind)
    - [CanPassThroughBarriers](#position--physics-methods-canpassthroughbarriers)
    - [CheckForQuicksand](#position--physics-methods-checkforquicksand)
    - [CheckForQuicksandDeath](#position--physics-methods-checkforquicksanddeath)
    - [ConstrainToFragileBarriers](#position--physics-methods-constraintofragilebarriers)
    - [ConstrainToMookBarriers](#position--physics-methods-constraintomookbarriers)
    - [DisableGravity](#position--physics-methods-disablegravity)
    - [EnableGravity](#position--physics-methods-enablegravity)
    - [FallOnFace](#position--physics-methods-fallonface)
    - [FlyDownwards](#position--physics-methods-flydownwards)
    - [FlyInDirection](#position--physics-methods-flyindirection)
    - [FlyInstant](#position--physics-methods-flyinstant)
    - [FlyLeft](#position--physics-methods-flyleft)
    - [FlyRight](#position--physics-methods-flyright)
    - [ForceClimbing](#position--physics-methods-forceclimbing)
    - [ForceJumpOutOfBike](#position--physics-methods-forcejumpoutofbike)
    - [GetEnemyMovement](#position--physics-methods-getenemymovement)
    - [GetGroundHeightGround](#position--physics-methods-getgroundheightground)
    - [IsOnGround](#position--physics-methods-isonground)
    - [Jump](#position--physics-methods-jump)
    - [Knock](#position--physics-methods-knock)
    - [Land](#position--physics-methods-land)
    - [Launch](#position--physics-methods-launch)
    - [OpenParachute](#position--physics-methods-openparachute)
    - [RollOnto](#position--physics-methods-rollonto)
    - [RunMovement](#position--physics-methods-runmovement)
    - [SetPosition](#position--physics-methods-setposition)
    - [SetPosition](#position--physics-methods-setposition)
    - [ThrowMook](#position--physics-methods-throwmook)
    - [Tumble](#position--physics-methods-tumble)
  - [Fields](#position--physics-fields)
    - [alwaysStandOnPlatformLayer](#position--physics-fields-alwaysstandonplatformlayer)
    - [backSomersaultFrames](#position--physics-fields-backsomersaultframes)
    - [backSomersaulting](#position--physics-fields-backsomersaulting)
    - [backTumbling](#position--physics-fields-backtumbling)
    - [canBackSomersault](#position--physics-fields-canbacksomersault)
    - [canBackwardTumble](#position--physics-fields-canbackwardtumble)
    - [canForwardSomersault](#position--physics-fields-canforwardsomersault)
    - [canHideInGrass](#position--physics-fields-canhideingrass)
    - [canLandOnFace](#position--physics-fields-canlandonface)
    - [canTumble](#position--physics-fields-cantumble)
    - [disableGravityTime](#position--physics-fields-disablegravitytime)
    - [fallenTime](#position--physics-fields-fallentime)
    - [frontSomersaulting](#position--physics-fields-frontsomersaulting)
    - [hasTumbled](#position--physics-fields-hastumbled)
    - [isBouncy](#position--physics-fields-isbouncy)
    - [midAirShakeTime](#position--physics-fields-midairshaketime)
    - [standOnMookPlatform](#position--physics-fields-standonmookplatform)
    - [tumbling](#position--physics-fields-tumbling)
- [Animation & Sprite Systems](#animation--sprite-systems)
  - [Methods](#animation--sprite-systems-methods)
    - [AnimateActualIdleDuckingFrames](#animation--sprite-systems-methods-animateactualidleduckingframes)
    - [AnimateActualIdleFrames](#animation--sprite-systems-methods-animateactualidleframes)
    - [AnimateActualJumpingFrames](#animation--sprite-systems-methods-animateactualjumpingframes)
    - [AnimateAssasinated](#animation--sprite-systems-methods-animateassasinated)
    - [AnimateBackSomersault](#animation--sprite-systems-methods-animatebacksomersault)
    - [AnimateBackSomersaultTumble](#animation--sprite-systems-methods-animatebacksomersaulttumble)
    - [AnimateDeath](#animation--sprite-systems-methods-animatedeath)
    - [AnimateDecapitated](#animation--sprite-systems-methods-animatedecapitated)
    - [AnimateDisemboweled](#animation--sprite-systems-methods-animatedisemboweled)
    - [AnimateFrontSomersault](#animation--sprite-systems-methods-animatefrontsomersault)
    - [AnimateFrozen](#animation--sprite-systems-methods-animatefrozen)
    - [AnimateIdle](#animation--sprite-systems-methods-animateidle)
    - [AnimateJumping](#animation--sprite-systems-methods-animatejumping)
    - [AnimateRunning](#animation--sprite-systems-methods-animaterunning)
    - [AnimateTumbling](#animation--sprite-systems-methods-animatetumbling)
    - [FadeInMysteriously](#animation--sprite-systems-methods-fadeinmysteriously)
    - [SetBackFlyingFrame](#animation--sprite-systems-methods-setbackflyingframe)
    - [SetForwardFlyingFrame](#animation--sprite-systems-methods-setforwardflyingframe)
    - [ShowDeadElectrifiedFrame](#animation--sprite-systems-methods-showdeadelectrifiedframe)
    - [SquirtDecapitatedBlood](#animation--sprite-systems-methods-squirtdecapitatedblood)
    - [StartFallingScream](#animation--sprite-systems-methods-startfallingscream)
  - [Fields](#animation--sprite-systems-fields)
    - [animatingRevealPosition](#animation--sprite-systems-fields-animatingrevealposition)
    - [flames](#animation--sprite-systems-fields-flames)
    - [frozenPose](#animation--sprite-systems-fields-frozenpose)
    - [frozenSpriteSheetFrame](#animation--sprite-systems-fields-frozenspritesheetframe)
    - [lastHidingTime](#animation--sprite-systems-fields-lasthidingtime)
    - [strungUpCounter](#animation--sprite-systems-fields-strungupcounter)
- [Character State & Effects](#character-state--effects)
  - [Methods](#character-state--effects-methods)
    - [CanAddToStatistics](#character-state--effects-methods-canaddtostatistics)
    - [CanSpeak](#character-state--effects-methods-canspeak)
    - [Freeze](#character-state--effects-methods-freeze)
    - [GetMookType](#character-state--effects-methods-getmooktype)
    - [GrowFromChestBurster](#character-state--effects-methods-growfromchestburster)
    - [IsDecapitated](#character-state--effects-methods-isdecapitated)
    - [IsHidingInGrass](#character-state--effects-methods-ishidingingrass)
    - [StartEatingCorpse](#character-state--effects-methods-starteatingcorpse)
    - [UseNormalGroundCheck](#character-state--effects-methods-usenormalgroundcheck)
  - [Properties](#character-state--effects-properties)
    - [IsParachuteActive](#character-state--effects-properties-isparachuteactive)
    - [IsStunned](#character-state--effects-properties-isstunned)
  - [Fields](#character-state--effects-fields)
    - [canBeRevived](#character-state--effects-fields-canberevived)
    - [canWilhelm](#character-state--effects-fields-canwilhelm)
    - [mookType](#character-state--effects-fields-mooktype)
- [Status Effects](#status-effects)
  - [Methods](#status-effects-methods)
    - [Blind](#status-effects-methods-blind)
    - [Blind](#status-effects-methods-blind)
    - [Inseminate](#status-effects-methods-inseminate)
    - [IsBlind](#status-effects-methods-isblind)
    - [Panic](#status-effects-methods-panic)
    - [Panic](#status-effects-methods-panic)
    - [Panic](#status-effects-methods-panic)
    - [PanicAI](#status-effects-methods-panicai)
    - [PanicAI](#status-effects-methods-panicai)
    - [RunBurning](#status-effects-methods-runburning)
    - [StopBeingBlind](#status-effects-methods-stopbeingblind)
    - [StopBeingStunned](#status-effects-methods-stopbeingstunned)
    - [StopBurning](#status-effects-methods-stopburning)
    - [Stun](#status-effects-methods-stun)
    - [TearGas](#status-effects-methods-teargas)
    - [Terrify](#status-effects-methods-terrify)
  - [Fields](#status-effects-fields)
    - [blindTime](#status-effects-fields-blindtime)
    - [canBeSetOnFire](#status-effects-fields-canbesetonfire)
    - [canBeTearGased](#status-effects-fields-canbeteargased)
    - [fireSpreadCounter](#status-effects-fields-firespreadcounter)
    - [fireSpreadRate](#status-effects-fields-firespreadrate)
    - [immuneToPlasmaShock](#status-effects-fields-immunetoplasmashock)
    - [plasmaFrame](#status-effects-fields-plasmaframe)
    - [scaredTime](#status-effects-fields-scaredtime)
    - [tearGasChoking](#status-effects-fields-teargaschoking)
    - [willPanicWhenOnFire](#status-effects-fields-willpanicwhenonfire)
- [Audio System](#audio-system)
  - [Methods](#audio-system-methods)
    - [PlayDeathGargleSound](#audio-system-methods-playdeathgarglesound)
    - [PlayPanicSound](#audio-system-methods-playpanicsound)
  - [Fields](#audio-system-fields)
    - [dischargedScreamDelay](#audio-system-fields-dischargedscreamdelay)
    - [fallingSoundSource](#audio-system-fields-fallingsoundsource)
    - [hasPlayedDeathGargle](#audio-system-fields-hasplayeddeathgargle)
    - [somersaultScreamDelay](#audio-system-fields-somersaultscreamdelay)
- [Unit Management](#unit-management)
  - [Methods](#unit-management-methods)
    - [IsExitingDoor](#unit-management-methods-isexitingdoor)
    - [ReachDoor](#unit-management-methods-reachdoor)
    - [RegisterFakeDoorExit](#unit-management-methods-registerfakedoorexit)
    - [RegisterOriginDoor](#unit-management-methods-registerorigindoor)
    - [SetSpawnState](#unit-management-methods-setspawnstate)
    - [SetSpawnStateJumping](#unit-management-methods-setspawnstatejumping)
  - [Fields](#unit-management-fields)
    - [exitDoorDirection](#unit-management-fields-exitdoordirection)
    - [exitDoorX](#unit-management-fields-exitdoorx)
    - [exitingDoor](#unit-management-fields-exitingdoor)
    - [originDoor](#unit-management-fields-origindoor)
    - [spawnTime](#unit-management-fields-spawntime)
    - [startOnGround](#unit-management-fields-startonground)
    - [summonToDirection](#unit-management-fields-summontodirection)
- [AI Awareness](#ai-awareness)
  - [Methods](#ai-awareness-methods)
    - [Alert](#ai-awareness-methods-alert)
    - [Attract](#ai-awareness-methods-attract)
    - [ForgetPlayer](#ai-awareness-methods-forgetplayer)
    - [FullyAlert](#ai-awareness-methods-fullyalert)
    - [HearSound](#ai-awareness-methods-hearsound)
    - [PerformHearSoundAnimation](#ai-awareness-methods-performhearsoundanimation)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-animatefallen"></a>
#### AnimateFallen

Handles fallen/knocked-down animation states. Sets slow frame rate (0.045),
 deactivates gun, and displays appropriate fallen sprites based on fallenTime. Shows
 frames 20-25 while falling (max 5 frames), then frames 25-31 for getting up (max 6
 frames). Transitions to running state after frame 6 with gun reactivation and
 friendly-fire flags reset.

---

<a id="unity-lifecycle--setup-methods-awake"></a>
#### Awake

Unity lifecycle method that initializes the Mook enemy. Adds a DisableWhenOffCamera
 component if not present, sets up random z-offset for visual depth, records spawn
 time, manages initial off-camera disabling, hides the stand-on platform, caches
 damage effect component, and initializes firing player tracking.

---

<a id="unity-lifecycle--setup-methods-disable"></a>
#### Disable

Disables the mook and its AI. Stops AI behavior and optionally disables the
 DisableWhenOffCamera component unless it has forceExtendDisableRangeToThisObject
 set.

---

<a id="unity-lifecycle--setup-methods-ondestroy"></a>
#### OnDestroy

Unity lifecycle cleanup that updates global mook death counters. Decrements the
 active dead mooks counter if this mook had died, and increments the total dead mooks
 in scene counter.

---

<a id="unity-lifecycle--setup-methods-reenable"></a>
#### Reenable

Re-enables the mook and its AI after being disabled. Restores AI functionality and
 enables the DisableWhenOffCamera component if present.

---

<a id="unity-lifecycle--setup-methods-runfallen"></a>
#### RunFallen

Manages fallen state physics and recovery. Decrements fallen timer and resets
 animation frame when timer expires. Stops horizontal movement if grounded (within
 0.5 units of ground height) to prevent sliding while down.

---

<a id="unity-lifecycle--setup-methods-start"></a>
#### Start

Unity lifecycle method that handles Mook initialization after scene load. For
 non-door-spawning mooks, it attempts ground placement via raycast or ceiling hanging
 if possible. Sets initial invulnerability states based on spawn conditions and
 handles parachute positioning for off-screen spawns.

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### Update

Main update loop handling plasma/shock damage timers, catch-friendly-bullets
 management, burning effects and fire spreading, blind/scared status effects with
 vocal sounds, falling scream delays, corpse explosion checks, somersault collision
 detection with units, string-up panic spreading, gravity disable timer, and
 discharged scream delays.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-burninternal"></a>
#### BurnInternal

Handles internal fire damage processing by accumulating burn damage. If not already
 burning and able to panic, initiates panic state with 0.4-2 second burn time based
 on panic success.

**Parameters:**
- **damage** (`int`): Amount of burn damage to add
- **direction** (`int`): Direction for panic behavior

---

<a id="combat--damage-methods-burnothers"></a>
#### BurnOthers

Spreads fire to nearby units and blocks when enemies spread fire is enabled.
 Raycasts horizontally to find flammable targets within range. Part of fire
 propagation system for chain reaction effects.

---

<a id="combat--damage-methods-catchfriendlybullets"></a>
#### CatchFriendlyBullets

Determines whether this mook can catch friendly bullets (typically when controlled
 by a player).

**Returns:**
- True if the mook can catch friendly bullets, false otherwise

---

<a id="combat--damage-methods-damage"></a>
#### Damage

Processes damage to the mook with special handling for various damage types. Handles
 chainsaw impaling with disembowel conversion, propane block achievement tracking,
 plasma/shock damage accumulation with stun effects, fire damage with panic
 triggering, assassination mechanics for silent kills, tumbling/somersault triggers
 from high knockback, and depleted uranium explosion effects. Notifies AI of damage
 source and manages special death states.

**Parameters:**
- **damage** (`int`): The amount of damage to apply
- **damageType** (`DamageType`): The type of damage being dealt
- **xI** (`float`): The horizontal knockback force
- **yI** (`float`): The vertical knockback force
- **direction** (`int`): The direction of the damage source (-1 or 1)
- **damageSender** (`MonoBehaviour`): The entity that caused the damage
- **hitX** (`float`): The X coordinate where the damage hit
- **hitY** (`float`): The Y coordinate where the damage hit

---

<a id="combat--damage-methods-damageselfonmookcollision"></a>
#### DamageSelfOnMookCollision

Applies self-damage when colliding with other mooks at high velocity. Deals 4 knock
 damage with velocity-based knockback forces (3.33x horizontal velocity). Used during
 tumbling/somersaulting collisions.

---

<a id="combat--damage-methods-death"></a>
#### Death

Triggers immediate death with randomized minimal knockback and default damage. Plays
 death sound and applies standard death processing.

---

<a id="combat--damage-methods-death"></a>
#### Death

Processes mook death with knockback and damage information. Handles door
 unregistration, statistics notification, enemy death events, dead mook counter
 updates, platform adjustments, hero kill attribution, state cleanup for
 tumbling/somersaulting, and damage effect death processing. Manages demonstration
 mode invulnerability.

**Parameters:**
- **xI** (`float`): The horizontal knockback force applied on death
- **yI** (`float`): The vertical knockback force applied on death
- **damage** (`DamageObject`): The damage object containing information about what killed the mook

---

<a id="combat--damage-methods-dischargepilotingunit"></a>
#### DischargePilotingUnit

Ejects the mook from a vehicle or mech, killing the mook in the process. Initiates a
 back somersault animation and sets up a delayed scream effect.

**Parameters:**
- **x** (`float`): The X position to discharge the unit at
- **y** (`float`): The Y position to discharge the unit at
- **xI** (`float`): The horizontal velocity to apply
- **yI** (`float`): The vertical velocity to apply
- **stunUnit** (`bool`): Whether to stun the unit (not used in Mook implementation)

---

<a id="combat--damage-methods-explodecorpse"></a>
#### ExplodeCorpse

Causes the mook's corpse to explode violently, dealing area damage. Creates a medium
 explosion effect, damages nearby units and terrain, and applies burn effects in the
 area.

---

<a id="combat--damage-methods-falldamage"></a>
#### FallDamage

Applies fall damage when vertical impact exceeds threshold. Deals 5 base damage
 (plus max health if extra fall damage enabled), triggers face-fall animation for
 survivors, and credits kills to the last throwing character. Updates fall death
 threshold after first impact.

**Parameters:**
- **yI** (`float`): The vertical impact velocity (negative values indicate falling)

---

<a id="combat--damage-methods-fireweapon"></a>
#### FireWeapon

Fires the mook's weapon projectile with muzzle flash effect. Sets gun animation
 frame, updates gun sprite, creates muzzle flash at specified position, spawns
 projectile, and plays attack sound.

**Parameters:**
- **x** (`float`): The X position to spawn the projectile
- **y** (`float`): The Y position to spawn the projectile
- **xSpeed** (`float`): The horizontal velocity of the projectile
- **ySpeed** (`float`): The vertical velocity of the projectile

---

<a id="combat--damage-methods-gib"></a>
#### Gib

Destroys the mook with gibbing effects and handles death notifications. Manages kill
 attribution, statistics, and door cleanup on gibbing. Ensures proper credit for
 kills and special kill types.

**Parameters:**
- **damageType** (`DamageType`): Type of damage that caused gibbing.
- **xI** (`float`): Horizontal force for gib physics.
- **yI** (`float`): Vertical force for gib physics.

---

<a id="combat--damage-methods-gib"></a>
#### Gib

Gibs the mook with default parameters and no specific force. Convenience method for
 simple gib calls without physics. Uses normal damage type with zero velocity.

---

<a id="combat--damage-methods-notifydeathtype"></a>
#### NotifyDeathType

Reports the death type to statistics system for tracking. Ensures death type is only
 reported once per mook. Part of the game's death tracking and achievement system.

---

<a id="combat--damage-methods-revive"></a>
#### Revive

Revives the mook as a zombie under player control. Resets status effects, disables
 AI, and slightly randomizes movement speed.

**Parameters:**
- **playerNum** (`int`): The player number taking control of the revived mook
- **isUnderPlayerControl** (`bool`): Whether the mook is under direct player control
- **reviveSource** (`TestVanDammeAnim`): The unit that revived this mook

**Returns:**
- True if the mook was successfully revived (requires canBeRevived to be true), false otherwise

---

<a id="combat--damage-methods-unrevive"></a>
#### Unrevive

Reverses revival effects and resets the mook to uncontrolled state. Clears player
 ownership when revival is cancelled or expires. Returns the mook to standard enemy
 configuration.

---

<a id="combat--damage-methods-usefire"></a>
#### UseFire

Handles the mook's attack action when visible and not incapacitated. Fires weapon
 with speed modifiers for demonstration mode, adds slight vertical spread, and
 disturbs nearby wildlife. Calculates firing position based on facing direction.

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-mookdamageeffect"></a>
#### _mookDamageEffect

Component handling visual damage effects for this mook. Retrieved via GetComponent
 during initialization and used to propagate damage, death, and gib events for visual
 feedback.

---

<a id="combat--damage-fields-assasinated"></a>
#### assasinated

Protected flag indicating mook is playing assassination death animation. Set to true
 when killed by assassination attack. Triggers special AnimateAssasinated() behavior.
 Cleared if mook gains velocity (knocked away) during assassination animation.

---

<a id="combat--damage-fields-assasinatedframe"></a>
#### assasinatedFrame

Specifies which sprite frame to display during assassination death animation. Used
 when mook is killed by assassination (assasinated = true) to show special death
 pose. Different mook types can have unique assassination death frames.

---

<a id="combat--damage-fields-canbeassasinated"></a>
#### canBeAssasinated

Determines if this mook type can be killed by assassination attacks. When true,
 allows special assassination death animations using assasinatedFrame. Affects how
 stealth kills and backstab attacks are processed.

---

<a id="combat--damage-fields-catchfriendlybullets"></a>
#### catchFriendlyBullets

Base flag indicating whether this mook can catch friendly bullets. Unlike
 temporarilyCatchFriendBullets, this represents a permanent ability rather than a
 temporary state.

---

<a id="combat--damage-fields-decapitated"></a>
#### decapitated

Indicates whether this mook has been decapitated. Affects death animations,
 assassination eligibility, and prevents certain visual effects like face huggers
 from appearing.

---

<a id="combat--damage-fields-decapitationcounter"></a>
#### decapitationCounter

Timer tracking time since decapitation. Used to trigger delayed effects like death
 gargles after 0.3 seconds have passed since decapitation occurred.

---

<a id="combat--damage-fields-disablecatchfriendbulletscounter"></a>
#### disableCatchFriendBulletsCounter

Cooldown timer that prevents catching friendly bullets. When greater than 0, the
 mook cannot catch bullets even if other flags allow it. Decremented each frame.

---

<a id="combat--damage-fields-disemboweled"></a>
#### disemboweled

Protected flag indicating mook is playing disemboweled death animation. Set to true
 for violent deaths. Triggers special animation state showing disemboweledFrame.
 Cleared if mook gains velocity during animation, transitioning to normal death
 physics.

---

<a id="combat--damage-fields-disemboweledframe"></a>
#### disemboweledFrame

Specifies which sprite frame to display when mook is disemboweled. Used for gruesome
 death animations when mook is killed by particularly violent attacks. Works with
 disemboweled flag to show special death state.

---

<a id="combat--damage-fields-falldeaththreshold"></a>
#### fallDeathThreshold

Velocity threshold for instant death from falling. When vertical velocity (yI) falls
 below this value (-350f default), the mook takes fatal damage. Temporarily lowered
 to -430f when hiding.

---

<a id="combat--damage-fields-firingplayernum"></a>
#### firingPlayerNum

Player number used when this mook fires projectiles. Set to the mook's playerNum
 during setup and special attacks. Default is -1, typically set to 5 for enemy
 projectiles.

---

<a id="combat--damage-fields-hascheckpostdeathevent"></a>
#### hasCheckPostDeathEvent

Flag tracking whether the post-death event check has been performed. Used to trigger
 corpse explosions 1.33 seconds after death based on random chance.

---

<a id="combat--damage-fields-hasdied"></a>
#### hasDied

Protected flag preventing multiple death processing. Set to true in Die() and
 DieAtEndOfFrame() to ensure death logic only runs once. Checked at start of death
 methods to prevent duplicate death effects, gibbing, or score updates.

---

<a id="combat--damage-fields-isbeingthrown"></a>
#### isBeingThrown

Flag indicating the mook is currently being thrown by a player. Set to true when
 thrown, enables temporary bullet catching and tracks the throwing player.

---

<a id="combat--damage-fields-lastthrewme"></a>
#### lastThrewMe

Tracks the character (TestVanDammeAnim) that last threw this mook. Used for
 attributing kills when the mook dies from falling damage after being thrown.

---

<a id="combat--damage-fields-showelectrifiedframes"></a>
#### showElectrifiedFrames

Determines if this mook type displays special electrocution animations. When true
 and mook has plasmaDamage or shockCounter > 0, shows electricity visual effects.
 Used to differentiate mooks that visually react to electrical damage from those that
 don't.

---

<a id="combat--damage-fields-takeextrafalldamage"></a>
#### takeExtraFallDamage

When true, this mook takes additional fall damage equal to their max health. Used
 for certain enemy types that are particularly vulnerable to falling damage.

---

<a id="combat--damage-fields-temporarilycatchfriendbullets"></a>
#### temporarilyCatchFriendBullets

When true, this mook will catch friendly bullets temporarily during special states.
 Used during somersaults and specific animations to prevent friendly fire damage.
 Automatically disabled after use.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-addparenteddiff"></a>
#### AddParentedDiff

Adds positional differences from parent movement with special handling for falling
 blocks. When alive and parented to a falling block with downward parent movement,
 triggers a mid-air shake effect, adds upward velocity, stops horizontal movement,
 and initiates tumbling to simulate being knocked off the falling platform.

**Parameters:**
- **xDiff** (`float`): The horizontal position difference to apply.
- **yDiff** (`float`): The vertical position difference to apply (modified for falling blocks).

---

<a id="position--physics-methods-addspeedleft"></a>
#### AddSpeedLeft

Adds leftward movement speed with reduced control during parachute/quicksand states.
 Movement is disabled while tumbling or back-somersaulting. Parachute and quicksand
 cap horizontal speed at 40% of maximum.

---

<a id="position--physics-methods-addspeedright"></a>
#### AddSpeedRight

Adds rightward movement speed with reduced control during parachute/quicksand
 states. Movement is disabled while tumbling or back-somersaulting. Parachute and
 quicksand cap horizontal speed at 40% of maximum.

---

<a id="position--physics-methods-applyfallinggravity"></a>
#### ApplyFallingGravity

Applies gravity with special conditions for quicksand and disabled gravity. Handles
 mid-air shake time that temporarily prevents gravity when units are knocked off
 falling platforms.

---

<a id="position--physics-methods-backsomersault"></a>
#### BackSomersault

Initiates back-somersault state if capable. Cancels front-somersault and tumbling,
 enables back tumbling for forced tumbles or high vertical velocity, and resets
 animation frames.

**Parameters:**
- **forceTumble** (`bool`): Forces the mook into tumbling state during somersault

---

<a id="position--physics-methods-canbeaffectedbywind"></a>
#### CanBeAffectedByWind

Determines if the mook can be affected by wind forces. Prevents wind effects when
 hiding in grass for stealth. Maintains concealment by ignoring environmental forces.

**Returns:**
- True if wind can affect the mook, false when hiding.

---

<a id="position--physics-methods-canpassthroughbarriers"></a>
#### CanPassThroughBarriers

Determines if the mook can pass through fragile barriers based on specific
 conditions. Returns true when dead, blast jumping with sufficient horizontal
 velocity, blinded, scared, or when the AI is alerted. Used by movement constraint
 methods to allow panic-driven units to break through barriers.

**Returns:**
- True if the mook should be allowed to pass through barriers, false otherwise.

---

<a id="position--physics-methods-checkforquicksand"></a>
#### CheckForQuicksand

Checks if the mook is in quicksand and handles state transitions. When entering
 quicksand or while blind/not panicking in quicksand, stops special movements,
 triggers panic, and activates standing platform if available.

---

<a id="position--physics-methods-checkforquicksanddeath"></a>
#### CheckForQuicksandDeath

Checks if the mook should die from being in quicksand. Mooks die after 0.5 seconds
 in quicksand (compared to 2 seconds for bros).

---

<a id="position--physics-methods-constraintofragilebarriers"></a>
#### ConstrainToFragileBarriers

Constrains movement against fragile barriers unless the mook can pass through them.
 When constrained, performs raycasts at waist height to detect barriers and stops
 horizontal movement upon collision. Allows passage when panicking, blind, scared, or
 alert.

**Parameters:**
- **xIT** (`out float`): Reference to horizontal movement delta that will be constrained.
- **radius** (`float`): Collision radius for barrier detection.

---

<a id="position--physics-methods-constraintomookbarriers"></a>
#### ConstrainToMookBarriers

Constrains movement against mook-specific barriers only when burning or blind. Under
 normal conditions, mooks can pass through their own barriers, but status effects
 cause them to collide with these obstacles.

**Parameters:**
- **xIT** (`out float`): Reference to horizontal movement delta that will be constrained.
- **radius** (`float`): Collision radius for barrier detection.

---

<a id="position--physics-methods-disablegravity"></a>
#### DisableGravity

Temporarily disables gravity for the mook for a specified duration. Used by special
 abilities or environmental effects that need to suspend normal physics.

**Parameters:**
- **time** (`float`): Duration in seconds to disable gravity.

---

<a id="position--physics-methods-enablegravity"></a>
#### EnableGravity

Immediately re-enables gravity by resetting the disable timer to zero. Restores
 normal physics behavior after temporary suspension.

---

<a id="position--physics-methods-fallonface"></a>
#### FallOnFace

Makes the mook fall face-first and become temporarily incapacitated. Sets fallen
 state with recovery time and appropriate animations. Used for comedic or stunning
 face-plant landings.

---

<a id="position--physics-methods-flydownwards"></a>
#### FlyDownwards

Virtual method for downward flying behavior. Base implementation is empty, meant to
 be overridden by flying enemy types.

**Parameters:**
- **time** (`float`): The duration of the flying behavior

---

<a id="position--physics-methods-flyindirection"></a>
#### FlyInDirection

Virtual method for directional flying behavior. Base implementation is empty, meant
 to be overridden by flying enemy types.

**Parameters:**
- **time** (`float`): The duration of the flying behavior
- **forceFlyingVelocity** (`Vector3`): The velocity vector for the flying direction

---

<a id="position--physics-methods-flyinstant"></a>
#### FlyInstant

Virtual method for instant flying behavior. Base implementation is empty, meant to
 be overridden by flying enemy types.

**Parameters:**
- **time** (`float`): The duration of the flying behavior

---

<a id="position--physics-methods-flyleft"></a>
#### FlyLeft

Virtual method for leftward flying behavior. Base implementation is empty, meant to
 be overridden by flying enemy types.

**Parameters:**
- **time** (`float`): The duration of the flying behavior

---

<a id="position--physics-methods-flyright"></a>
#### FlyRight

Virtual method for rightward flying behavior. Base implementation is empty, meant to
 be overridden by flying enemy types.

**Parameters:**
- **time** (`float`): The duration of the flying behavior

---

<a id="position--physics-methods-forceclimbing"></a>
#### ForceClimbing

Virtual method to force the mook into a climbing state. Base implementation is
 empty, meant to be overridden by climbing-capable enemy types.

**Parameters:**
- **leftClimb** (`bool`): Whether the mook should climb on the left side
- **rightClimb** (`bool`): Whether the mook should climb on the right side
- **topClimb** (`bool`): Whether the mook should climb on top

---

<a id="position--physics-methods-forcejumpoutofbike"></a>
#### ForceJumpOutOfBike

Forces the mook to jump out of a vehicle with increased force. Clears AI actions and
 adds a wait period after ejection. Used when mooks are ejected from destroyed
 vehicles.

---

<a id="position--physics-methods-getenemymovement"></a>
#### GetEnemyMovement

Overrides enemy movement behavior to handle special movement states. Bypasses normal
 movement when exiting doors, back somersaulting, back tumbling, or fallen. During
 door exits, moves the mook toward the exit position until reached.

---

<a id="position--physics-methods-getgroundheightground"></a>
#### GetGroundHeightGround

Calculates ground height using multiple raycasts for mook movement. Uses special
 ground checking when panicking, burning, blind, scared, or exiting doors with offset
 raycasts based on movement direction. Falls back to normal ground check for standard
 states.

**Returns:**
- The Y coordinate of the ground below the mook

---

<a id="position--physics-methods-isonground"></a>
#### IsOnGround

Checks if the mook is standing on ground, excluding back somersaulting state.
 Prevents ground-based behaviors during acrobatic maneuvers by returning false when
 performing a back somersault regardless of actual ground contact.

**Returns:**
- True if on ground and not back somersaulting, false otherwise.

---

<a id="position--physics-methods-jump"></a>
#### Jump

Initiates a jump action with special handling for animation states. Extends base
 jump functionality to reset reveal animations. Ensures proper state transitions when
 leaving ground.

**Parameters:**
- **wallJump** (`bool`): Whether this is a wall jump.

---

<a id="position--physics-methods-knock"></a>
#### Knock

Applies knockback force with potential tumbling based on impact strength. Extends
 base knockback to add tumbling for strong upward forces. Determines if the mook
 should enter tumbling state from the impact.

**Parameters:**
- **damageType** (`DamageType`): The type of damage causing knockback.
- **xI** (`float`): Horizontal knockback force.
- **yI** (`float`): Vertical knockback force.
- **forceTumble** (`bool`): Whether to force tumbling regardless of force.

---

<a id="position--physics-methods-land"></a>
#### Land

Handles landing mechanics including damage, bouncing, and state transitions. Complex
 landing logic for different movement states and impact forces. Manages sound
 effects, particle effects, and AI state updates.

---

<a id="position--physics-methods-launch"></a>
#### Launch

Launches the mook with specified velocities, setting it into a tumbling state.
 Clears AI action queue and makes the AI wait before resuming normal behavior.

**Parameters:**
- **xI** (`float`): The horizontal launch velocity
- **yI** (`float`): The vertical launch velocity

---

<a id="position--physics-methods-openparachute"></a>
#### OpenParachute

Activates the parachute if not already deployed. Simply sets the IsParachuteActive
 flag which triggers parachute physics and animation.

---

<a id="position--physics-methods-rollonto"></a>
#### RollOnto

Handles being rolled onto by boulders or heavy objects. Knocks the mook away if
 space available, otherwise crushes them. Determines survival based on adjacent
 terrain.

**Parameters:**
- **direction** (`int`): Direction of the rolling object (-1 left, 1 right).

---

<a id="position--physics-methods-runmovement"></a>
#### RunMovement

Executes physics-based movement with high-velocity wall impact detection. If moving
 faster than 300 units/second and hits a wall, triggers wall damage (15 crush damage
 in 20 unit radius), self-damage (4 knock damage), damage sound, and initiates back
 somersault. Calls base movement implementation.

---

<a id="position--physics-methods-setposition"></a>
#### SetPosition

Sets the mook's position with special handling for door-exiting state. Door-exiting
 mooks use rounded coordinates and fixed Z position of 14, while normal mooks use
 standard positioning.

**Parameters:**
- **pos** (`Vector3`): The new position vector to set

---

<a id="position--physics-methods-setposition"></a>
#### SetPosition

Updates the mook's transform position based on current X/Y coordinates. Door-exiting
 mooks use rounded positions with fixed Z of 14 plus z-offset, while normal mooks use
 standard transform updates.

---

<a id="position--physics-methods-throwmook"></a>
#### ThrowMook

Handles the mook being thrown by a player character. Clears string-up and dancing
 states, initiates back-somersault, enables friendly fire catching temporarily,
 tracks the throwing player, and reduces plasma counter for faster detonation.

**Parameters:**
- **thrownByBrommando** (`bool`): Whether the mook was thrown by Brommando (unused)
- **throwingPlayerNum** (`int`): The player number who threw this mook

---

<a id="position--physics-methods-tumble"></a>
#### Tumble

Initiates tumbling state if the mook can tumble and isn't already
 back-somersaulting. Sets tumbling flags for animation and movement handling.

---

<a id="position--physics-fields"></a>
### Fields

<a id="position--physics-fields-alwaysstandonplatformlayer"></a>
#### alwaysStandOnPlatformLayer

Forces this mook to always stand on platform layer blocks. Set to true during setup
 when the mook is positioned on a platform layer block, ensuring they maintain proper
 collision with platforms.

---

<a id="position--physics-fields-backsomersaultframes"></a>
#### backSomersaultFrames

Protected counter tracking the animation frames during backward tumbling. Reset to 0
 when initiating backward tumbling in BackSomersault() or when bouncing with
 canBackwardTumble. Used internally for animation timing.

---

<a id="position--physics-fields-backsomersaulting"></a>
#### backSomersaulting

Indicates whether the mook is currently performing a backward somersault. Set to
 true by BackSomersault() when canBackSomersault is true. Affects movement physics,
 animation state, and AI behavior. Prevents other actions while active and is cleared
 when landing or dying.

---

<a id="position--physics-fields-backtumbling"></a>
#### backTumbling

Protected flag indicating the mook is performing a continuous backward tumbling
 motion. Set to true when backSomersaulting with sufficient force (forceTumble or yI
 > 200f) and canBackwardTumble is true. Affects AI state and prevents actions
 while tumbling. Reset when landing or transitioning states.

---

<a id="position--physics-fields-canbacksomersault"></a>
#### canBackSomersault

Determines if this mook type can perform backward somersaults. When true, enables
 BackSomersault() behavior including flipping animations and altered physics. Used to
 differentiate mook capabilities between types.

---

<a id="position--physics-fields-canbackwardtumble"></a>
#### canBackwardTumble

Determines if this mook can perform continuous backward tumbling when knocked back
 with force. When true and mook is knocked back hard enough (forceTumble or yI >
 200f), sets backTumbling flag for extended tumbling animation. Also affects bouncing
 behavior when isBouncy is true.

---

<a id="position--physics-fields-canforwardsomersault"></a>
#### canForwardSomersault

Determines if this mook type can perform forward somersaults. Currently not actively
 used in code but mirrors canBackSomersault for potential forward flipping animations
 and movement behaviors.

---

<a id="position--physics-fields-canhideingrass"></a>
#### canHideInGrass

Determines if this mook type can hide in grass terrain. Currently unused in code but
 likely intended for stealth mechanics where certain mook types could conceal
 themselves in grass tiles.

---

<a id="position--physics-fields-canlandonface"></a>
#### canLandOnFace

Determines if this mook type can land face-down when falling. When true and mook
 hits ground while falling, calls FallOnFace() instead of normal landing recovery.
 When false, mook bounces up slightly (yI = 80f) and continues normally.

---

<a id="position--physics-fields-cantumble"></a>
#### canTumble

Determines if this mook type can perform forward tumbling movements. When true,
 enables tumbling behavior when knocked with sufficient vertical force (yI > 200f)
 or when Tumble() is called. Used to differentiate mook types that can tumble from
 those that cannot.

---

<a id="position--physics-fields-disablegravitytime"></a>
#### disableGravityTime

Time remaining to disable gravity for this mook. While greater than 0, gravity is
 not applied, allowing for suspension effects. Decremented each frame during movement
 calculations.

---

<a id="position--physics-fields-fallentime"></a>
#### fallenTime

Protected timer for how long the mook remains in fallen state. Set to 1f when
 FallDamage() is called. Decrements each frame and when reaching 0, likely triggers
 recovery animations or state changes. Prevents actions while greater than 0.

---

<a id="position--physics-fields-frontsomersaulting"></a>
#### frontSomersaulting

Indicates whether the mook is currently performing a forward somersault. Cleared
 when BackSomersault() is called. Used by animation system to play appropriate
 somersault animations and affects movement physics during the somersault motion.

---

<a id="position--physics-fields-hastumbled"></a>
#### hasTumbled

Protected flag set to true when Tumble() successfully initiates a tumbling state.
 Tracks whether the mook has entered tumbling at least once, potentially for
 achievement tracking or special behavior triggers.

---

<a id="position--physics-fields-isbouncy"></a>
#### isBouncy

Makes the mook bounce when hitting ground with sufficient downward velocity (yI <
 -210f). When true, reverses and dampens vertical velocity (yI = 50f - yI * 0.3f) and
 reduces horizontal velocity by 10%. Can trigger backward tumbling if
 canBackwardTumble is true and horizontal speed exceeds 90f.

---

<a id="position--physics-fields-midairshaketime"></a>
#### midAirShakeTime

Timer for mid-air screen shake effects. When greater than 0, causes screen shake
 while the mook is airborne. Decremented each frame and typically set to 0.02f during
 forceful launches.

---

<a id="position--physics-fields-standonmookplatform"></a>
#### standOnMookPlatform

Collider component that creates a platform other units can stand on when this mook
 enters certain states. Disabled during initialization, enabled when mook is in
 quicksand, and lowered by 4 units when mook dies.

---

<a id="position--physics-fields-tumbling"></a>
#### tumbling

Indicates whether the mook is currently in a forward tumbling state. Set to true
 when Tumble() is called and canTumble is true. Used by animation system to play
 tumbling animations. Cleared when landing, dying, or transitioning to other movement
 states like backSomersaulting.

---

<a id="animation--sprite-systems"></a>
## Animation & Sprite Systems

<a id="animation--sprite-systems-methods"></a>
### Methods

<a id="animation--sprite-systems-methods-animateactualidleduckingframes"></a>
#### AnimateActualIdleDuckingFrames

Handles ducking idle animations including reveal and hiding states. Shows special
 animations when emerging from or hiding in grass. Manages the transition between
 hidden and revealed states.

---

<a id="animation--sprite-systems-methods-animateactualidleframes"></a>
#### AnimateActualIdleFrames

Animates specific idle frames including special states like choking. Handles tear
 gas choking animation when stunned by gas effects. Provides visual feedback for
 status ailments during idle.

---

<a id="animation--sprite-systems-methods-animateactualjumpingframes"></a>
#### AnimateActualJumpingFrames

Handles frame animation selection during jumping states. Determines which animation
 to play based on current movement state. Prioritizes special states like tumbling
 and somersaulting over normal jumps.

---

<a id="animation--sprite-systems-methods-animateassasinated"></a>
#### AnimateAssasinated

Animates the assassination death sequence when killed by stealth attacks. Shows a
 special death animation with blood effects at specific frames. Continues until all
 15 frames are displayed or movement disrupts the animation.

---

<a id="animation--sprite-systems-methods-animatebacksomersault"></a>
#### AnimateBackSomersault

Manages back somersault death animation with tumbling variant. Deactivates weapon,
 increments somersault frame counter, and either shows directional back flying frames
 with rotation based on velocity (0.0225 frame rate) or delegates to tumbling
 animation when back tumbling flag is set.

---

<a id="animation--sprite-systems-methods-animatebacksomersaulttumble"></a>
#### AnimateBackSomersaultTumble

Displays rapid tumbling animation during back somersault. Shows frames 9-18 from
 sprite row 6 with fast frame rate (0.0225) to create spinning effect during
 uncontrolled backward tumbling motion.

---

<a id="animation--sprite-systems-methods-animatedeath"></a>
#### AnimateDeath

Complex death animation dispatcher handling multiple death types with velocity
 thresholds. Priority order: disemboweled (requires low velocity), assassinated
 (requires low velocity), tumbling, back somersault, front somersault, electrified
 (plasma/shock damage), then standard death. High velocity cancels special death
 animations in favor of physics-based animations.

---

<a id="animation--sprite-systems-methods-animatedecapitated"></a>
#### AnimateDecapitated

Handles decapitation animation showing blood spurting from neck. Deactivates weapon,
 sets frame rate to 0.044455, displays frames 21-28 on row 32. Triggers death gargle
 sound after 0.3 seconds (with impossible random check) or bleed sounds, and creates
 blood particles every 4 frames.

---

<a id="animation--sprite-systems-methods-animatedisemboweled"></a>
#### AnimateDisemboweled

Animates the disembowelment death sequence with gore effects. Similar to
 assassination but with different timing and 16 total frames. Creates dramatic blood
 effects during the animation sequence.

---

<a id="animation--sprite-systems-methods-animatefrontsomersault"></a>
#### AnimateFrontSomersault

Handles front somersault death animation. Deactivates weapon and displays forward
 flying frames with rotation based on velocity vector using 0.0225 frame rate. Part
 of the physics-based death animation system.

---

<a id="animation--sprite-systems-methods-animatefrozen"></a>
#### AnimateFrozen

Shows frozen statue animation when affected by freeze effects. Deactivates weapon,
 sets frame rate to 0.16, and displays one of three frozen poses (determined at
 freeze start) with 0-2 frame animation from the frozen sprite sheet position. Uses
 serialized frozenSpriteSheetFrame coordinates (default 15,13) for sprite location.

---

<a id="animation--sprite-systems-methods-animateidle"></a>
#### AnimateIdle

Manages idle animation states including special effect overlays. Checks for
 electrified states before falling back to normal idle. Handles visual feedback for
 status effects during idle stance.

---

<a id="animation--sprite-systems-methods-animatejumping"></a>
#### AnimateJumping

Handles jumping animation with special cases for decapitation, parachutes, and
 quicksand. Decapitated units use decapitation animation, while units with active
 parachutes or in quicksand show running animation if affected by status effects
 (burning/blind/scared) or idle animation otherwise. Falls back to base jumping
 animation for normal jumps.

---

<a id="animation--sprite-systems-methods-animaterunning"></a>
#### AnimateRunning

Manages running animation with priority for decapitation and panic states.
 Decapitated units always show decapitation animation. Units that are burning, blind,
 or scared display panic running animation using frames 21-28 with faster frame rate
 (0.044455) and deactivated weapons. Normal running uses base animation.

---

<a id="animation--sprite-systems-methods-animatetumbling"></a>
#### AnimateTumbling

Animates the tumbling motion when knocked with significant force. Shows rotating
 frames to simulate uncontrolled tumbling through the air. Used during knockback when
 tumbling state is active.

---

<a id="animation--sprite-systems-methods-fadeinmysteriously"></a>
#### FadeInMysteriously

Virtual method for mysterious fade-in effects. Base implementation is empty, meant
 to be overridden for special enemy entrance effects.

---

<a id="animation--sprite-systems-methods-setbackflyingframe"></a>
#### SetBackFlyingFrame

Sets the sprite frame for backwards flying animations based on velocity direction.
 Calculates the appropriate frame based on the angle of movement and adjusts sprite
 facing. Used during knockback and thrown animations to display directional flying
 sprites.

**Parameters:**
- **xF** (`float`): The horizontal force/velocity affecting the unit.
- **yF** (`float`): The vertical force/velocity affecting the unit.

---

<a id="animation--sprite-systems-methods-setforwardflyingframe"></a>
#### SetForwardFlyingFrame

Sets the sprite frame for forward flying animations based on velocity direction.
 Similar to SetBackFlyingFrame but uses forward-facing sprites on row 12. Used for
 forward knockback and thrown animations.

**Parameters:**
- **xF** (`float`): The horizontal force/velocity affecting the unit.
- **yF** (`float`): The vertical force/velocity affecting the unit.

---

<a id="animation--sprite-systems-methods-showdeadelectrifiedframe"></a>
#### ShowDeadElectrifiedFrame

Displays electrocution death animation frames. Increments plasma frame counter,
 deactivates weapon, sets fast frame rate (0.033). Shows airborne electrocution
 sprite (frames 15-16) when above ground or grounded electrocution sprite (frames
 17-18) when on ground, both from sprite row 4.

---

<a id="animation--sprite-systems-methods-squirtdecapitatedblood"></a>
#### SquirtDecapitatedBlood

Creates blood particle effects from decapitated neck area. Spawns 3 red blood
 particles at neck height (Y + 12) with upward velocity bias (130 units/s) and
 inherits 20% of horizontal and 50% of vertical mook velocity for realistic blood
 physics.

---

<a id="animation--sprite-systems-methods-startfallingscream"></a>
#### StartFallingScream

Initiates a delayed scream when the mook starts falling. Sets a 0.03 second delay
 before the falling scream sound plays.

---

<a id="animation--sprite-systems-fields"></a>
### Fields

<a id="animation--sprite-systems-fields-animatingrevealposition"></a>
#### animatingRevealPosition

Indicates the mook is playing a reveal animation when emerging from hiding. During
 this animation, special frame sequences play and the gun is deactivated. Animation
 completes at frame 15.

---

<a id="animation--sprite-systems-fields-flames"></a>
#### flames

Array of flame visual effects that can be spawned when this mook is on fire.
 Randomly selected from this array when creating burning effects at the mook's
 position.

---

<a id="animation--sprite-systems-fields-frozenpose"></a>
#### frozenPose

Randomly selected pose (0-2) used when displaying frozen animation. Combined with
 frozenSpriteSheetFrame to determine the specific sprite to display while frozen.

---

<a id="animation--sprite-systems-fields-frozenspritesheetframe"></a>
#### frozenSpriteSheetFrame

Base sprite sheet coordinates (15, 13) for frozen animation frames. Combined with
 frozenPose to calculate the final sprite position: x + frozenPose * 3 + frame for
 horizontal offset.

---

<a id="animation--sprite-systems-fields-lasthidingtime"></a>
#### lastHidingTime

Timestamp of when this mook was last hiding in grass or cover. Used to determine
 eligibility for forward somersaults (disabled if hidden within last 2 seconds) and
 updated during hide animations.

---

<a id="animation--sprite-systems-fields-strungupcounter"></a>
#### strungUpCounter

Animation counter for when the mook is strung up or hanging. Incremented by
 deltaTime and triggers periodic effects every 0.2 seconds (resets by subtracting 0.5
 when threshold reached).

---

<a id="character-state--effects"></a>
## Character State & Effects

<a id="character-state--effects-methods"></a>
### Methods

<a id="character-state--effects-methods-canaddtostatistics"></a>
#### CanAddToStatistics

Determines if this mook should be counted in game statistics. Always returns true
 for standard mooks, allowing kill tracking and scoring.

**Returns:**
- True indicating this mook counts for statistics

---

<a id="character-state--effects-methods-canspeak"></a>
#### CanSpeak

Checks if the mook can currently produce vocal sounds. Returns false during
 back-somersault or fallen states, otherwise allows speech and sound effects.

**Returns:**
- True if the mook can speak/vocalize

---

<a id="character-state--effects-methods-freeze"></a>
#### Freeze

Applies freeze status effect with random pose selection. Initializes a random frozen
 pose (0-2), resets animation frame and counter, sets frame rate to 0.16, then
 delegates to base freeze implementation for material effects and immobilization.

**Parameters:**
- **time** (`float`): Duration in seconds to remain frozen.

---

<a id="character-state--effects-methods-getmooktype"></a>
#### GetMookType

Returns the specific type of this mook for identification. Used by game systems to
 determine mook-specific behaviors. Part of the enemy type identification system.

**Returns:**
- The MookType enum value for this mook variant.

---

<a id="character-state--effects-methods-growfromchestburster"></a>
#### GrowFromChestBurster

Virtual method for growing from a chest burster alien. Base implementation is empty,
 meant to be overridden by appropriate enemy types.

---

<a id="character-state--effects-methods-isdecapitated"></a>
#### IsDecapitated

Checks if the mook has been decapitated. Used by animation and behavior systems to
 handle special decapitation states and prevent certain actions.

**Returns:**
- True if the mook is decapitated, false otherwise.

---

<a id="character-state--effects-methods-ishidingingrass"></a>
#### IsHidingInGrass

Checks if the mook is currently hiding in grass terrain. Queries AI state to
 determine concealment status. Used for stealth mechanics and animation selection.

**Returns:**
- True if AI mental state is Hiding, false otherwise.

---

<a id="character-state--effects-methods-starteatingcorpse"></a>
#### StartEatingCorpse

Initiates corpse eating behavior for applicable mook types. Virtual method for
 zombie-type mooks to override with eating logic. Base implementation does nothing as
 most mooks don't eat corpses.

---

<a id="character-state--effects-methods-usenormalgroundcheck"></a>
#### UseNormalGroundCheck

Determines whether to use standard ground detection. Returns false when panicking,
 burning, blind, scared, or exiting doors - these states use special offset ground
 checking for erratic movement.

**Returns:**
- True if normal ground checking should be used

---

<a id="character-state--effects-properties"></a>
### Properties

<a id="character-state--effects-properties-isparachuteactive"></a>
#### IsParachuteActive

Gets or sets the parachute active state. When activated, cancels tumbling and
 somersaulting states and reduces horizontal velocity by 40% to simulate air
 resistance.

---

<a id="character-state--effects-properties-isstunned"></a>
#### IsStunned

Gets whether the mook is currently stunned. A mook is considered stunned when the
 stun timer is greater than zero, preventing normal actions and movement.

---

<a id="character-state--effects-fields"></a>
### Fields

<a id="character-state--effects-fields-canberevived"></a>
#### canBeRevived

Indicates whether this mook can be revived after death. Checked during revival
 attempts to determine if resurrection mechanics should apply to this enemy type.

---

<a id="character-state--effects-fields-canwilhelm"></a>
#### canWilhelm

Determines if this mook can perform a Wilhelm scream. Set to false when taking
 certain damage types to prevent the iconic scream sound effect from playing.

---

<a id="character-state--effects-fields-mooktype"></a>
#### mookType

The type classification of this mook, used to identify different enemy variants and
 their behaviors.

---

<a id="status-effects"></a>
## Status Effects

<a id="status-effects-methods"></a>
### Methods

<a id="status-effects-methods-blind"></a>
#### Blind

Blinds the mook for specified duration, disorienting movement and combat. Updates
 blind timer to maximum of current and new duration, triggers AI blindness, sets
 firing player to 5 (invalid), and calculates stun vocal delay.

**Parameters:**
- **time** (`float`): Blind duration in seconds

---

<a id="status-effects-methods-blind"></a>
#### Blind

Applies permanent 9-second blindness effect. Triggers AI blind state, invalidates
 firing target (sets to player 5), and applies the effect only if alive.

---

<a id="status-effects-methods-inseminate"></a>
#### Inseminate

Handles alien face hugger insemination. Triggers panic in the direction the mook is
 facing for 5 seconds.

**Parameters:**
- **unit** (`AlienFaceHugger`): The alien face hugger performing the insemination
- **xForce** (`float`): The horizontal force applied
- **yForce** (`float`): The vertical force applied

**Returns:**
- The result from the base insemination handling

---

<a id="status-effects-methods-isblind"></a>
#### IsBlind

Checks if the mook is currently affected by blindness status effect.

**Returns:**
- True if blind time is greater than 0

---

<a id="status-effects-methods-panic"></a>
#### Panic

Initiates panic state if not restrained or tumbling and not frozen. Attempts to
 trigger AI panic behavior and sets minimum 0.1 second blind time to ensure visual
 feedback even if panic fails.

**Parameters:**
- **forgetPlayer** (`bool`): Whether to forget current player target during panic

---

<a id="status-effects-methods-panic"></a>
#### Panic

Initiates timed panic state if not restrained or tumbling and not frozen. Attempts
 AI panic and sets blind time to maximum of current blind time or specified duration
 for extended disorientation.

**Parameters:**
- **time** (`float`): Duration of panic/blind effect in seconds
- **forgetPlayer** (`bool`): Whether to forget current player target

---

<a id="status-effects-methods-panic"></a>
#### Panic

Initiates directional timed panic if not restrained or tumbling and not frozen. Only
 triggers AI panic if alive and not already blind, with direction controlling flee
 direction. Always applies blind duration.

**Parameters:**
- **direction** (`int`): Panic flee direction (-1 left, 0 random, 1 right)
- **time** (`float`): Duration of panic/blind effect in seconds
- **forgetPlayer** (`bool`): Whether to forget current player target

---

<a id="status-effects-methods-panicai"></a>
#### PanicAI

Attempts to trigger AI panic state using current walk direction if alive, not
 tumbling/somersaulting, has AI controller, and not frozen. Returns true if panic was
 successfully initiated.

**Parameters:**
- **forgetPlayer** (`bool`): Whether AI should forget player target

**Returns:**
- True if panic state was successfully triggered

---

<a id="status-effects-methods-panicai"></a>
#### PanicAI

Attempts to trigger AI panic in specific direction if alive, not
 tumbling/somersaulting, has AI controller, and not frozen. Returns success state of
 panic initiation.

**Parameters:**
- **direction** (`int`): Direction to panic (-1 left, 1 right)
- **forgetPlayer** (`bool`): Whether AI should forget player target

**Returns:**
- True if panic was successfully triggered

---

<a id="status-effects-methods-runburning"></a>
#### RunBurning

Updates the burning status effect timer, applying double time reduction when alive.
 Automatically calls StopBurning when the burn duration expires. Part of the fire
 damage over time system.

---

<a id="status-effects-methods-stopbeingblind"></a>
#### StopBeingBlind

Ends the blind status effect and restores normal AI behavior. Notifies the enemy AI
 to stop blind movement patterns, updates animation frame, stops movement, and sets
 the firing player number to own player number for targeting purposes.

---

<a id="status-effects-methods-stopbeingstunned"></a>
#### StopBeingStunned

Ends the stunned state for the mook. Clears tear gas choking effect and notifies the
 AI to stop being blind.

---

<a id="status-effects-methods-stopburning"></a>
#### StopBurning

Terminates the burning status effect and applies final burn damage. Notifies AI to
 stop panicking, resets to idle state, updates animation, and deals either full burn
 damage or reduced damage (1) if impaled. Uses fizzle damage type for the final
 damage application.

---

<a id="status-effects-methods-stun"></a>
#### Stun

Stuns the mook for specified duration, preventing all actions. Stops movement
 immediately and calculates vocal delay (0.2-0.7 seconds) for stun sound effects
 based on stun duration.

**Parameters:**
- **time** (`float`): Stun duration in seconds

---

<a id="status-effects-methods-teargas"></a>
#### TearGas

Applies tear gas effect if mook can be affected by gas. Stops movement, applies stun
 for specified time with choking flag, and blinds AI for additional 0.5 seconds
 beyond stun duration.

**Parameters:**
- **time** (`float`): Duration of tear gas effect in seconds

---

<a id="status-effects-methods-terrify"></a>
#### Terrify

Applies a 1-second fear effect that makes the mook cower in place. Sets scaredTime
 which affects movement and combat behavior.

---

<a id="status-effects-fields"></a>
### Fields

<a id="status-effects-fields-blindtime"></a>
#### blindTime

The remaining time in seconds that the mook is blinded. Affects AI behavior and
 movement capabilities.

---

<a id="status-effects-fields-canbesetonfire"></a>
#### canBeSetOnFire

Determines if this mook can be ignited by fire damage. When true and mook takes fire
 damage while alive, applies burn damage over time up to 5x the mook's health.

---

<a id="status-effects-fields-canbeteargased"></a>
#### canBeTearGased

Determines if this mook type is affected by tear gas attacks. When true, TearGas()
 method will apply stun effect, set tearGasChoking flag, and blind the mook. When
 false, mook is immune to tear gas effects.

---

<a id="status-effects-fields-firespreadcounter"></a>
#### fireSpreadCounter

Protected counter that accumulates time while mook is burning. Increments by
 deltaTime each frame while on fire. When exceeds fireSpreadRate, triggers
 BurnOthers() to spread fire to nearby units and resets by subtracting
 fireSpreadRate. Controls fire propagation timing.

---

<a id="status-effects-fields-firespreadrate"></a>
#### fireSpreadRate

Protected rate at which burning mook spreads fire to others. Default value 0.067f
 means BurnOthers() is called approximately 15 times per second (1/0.067). Lower
 values spread fire faster, higher values slower. Works with fireSpreadCounter to
 control fire propagation timing.

---

<a id="status-effects-fields-immunetoplasmashock"></a>
#### immuneToPlasmaShock

Makes this mook immune to plasma shock stun effects. When true, plasma damage still
 applies but the mook won't be stunned or stopped by electric/plasma attacks.

---

<a id="status-effects-fields-plasmaframe"></a>
#### plasmaFrame

Animation frame counter for plasma damage effects. Incremented during plasma damage
 animations and used to alternate between shock animation frames (frame % 2).

---

<a id="status-effects-fields-scaredtime"></a>
#### scaredTime

The remaining time in seconds that the mook is scared. Affects AI decision-making
 and combat behavior.

---

<a id="status-effects-fields-teargaschoking"></a>
#### tearGasChoking

Protected flag indicating mook is currently choking from tear gas. Set to true by
 TearGas() when canBeTearGased is true. Affects animation states when combined with
 stunTime > 0. Cleared by Die() method when mook is killed.

---

<a id="status-effects-fields-willpanicwhenonfire"></a>
#### willPanicWhenOnFire

Controls whether the mook enters panic state when taking fire damage. When true,
 triggers PanicAI behavior causing the mook to run away from the damage source.

---

<a id="audio-system"></a>
## Audio System

<a id="audio-system-methods"></a>
### Methods

<a id="audio-system-methods-playdeathgarglesound"></a>
#### PlayDeathGargleSound

Plays death gargling sound effect at 35% volume. Uses sound holder's death gargle
 sounds at the mook's position with standard pitch. Sets flag to prevent repeated
 playback of the death gargle sound.

---

<a id="audio-system-methods-playpanicsound"></a>
#### PlayPanicSound

Plays panic vocalization unless the mook is decapitated or has a face hugger
 attached. Decapitated units and face hugger victims cannot vocalize panic sounds.
 Delegates to base implementation for actual sound playback when conditions are met.

---

<a id="audio-system-fields"></a>
### Fields

<a id="audio-system-fields-dischargedscreamdelay"></a>
#### dischargedScreamDelay

Timer controlling when falling sound plays after being discharged from a vehicle.
 Set to 0.2f on discharge, counts down each frame, and triggers fallingSoundSource
 when reaching zero.

---

<a id="audio-system-fields-fallingsoundsource"></a>
#### fallingSoundSource

Audio source playing falling/screaming sounds during somersaults and when discharged
 from vehicles. Pooled for reuse and cleaned up when landing or dying.

---

<a id="audio-system-fields-hasplayeddeathgargle"></a>
#### hasPlayedDeathGargle

Flag preventing multiple death gargle sounds from playing. Set to true after
 PlayDeathGargleSound is called to ensure the sound only plays once during death
 animation.

---

<a id="audio-system-fields-somersaultscreamdelay"></a>
#### somersaultScreamDelay

Timer controlling delayed falling scream during somersaults. Set to 0.03 seconds
 when starting a somersault or falling. Counts down while airborne with sufficient
 downward velocity. When reaching zero, triggers fallingSoundSource to play a falling
 scream sound effect.

---

<a id="unit-management"></a>
## Unit Management

<a id="unit-management-methods"></a>
### Methods

<a id="unit-management-methods-isexitingdoor"></a>
#### IsExitingDoor

Checks if the mook is currently in the process of exiting a door. Used to prevent
 interruption of spawn animations and movement. Part of the door spawn system for
 smooth enemy entrances.

**Returns:**
- True if currently exiting a door, false otherwise.

---

<a id="unit-management-methods-reachdoor"></a>
#### ReachDoor

Notifies the mook's damage effect component that it has reached a door, typically
 for visual effects when entering/exiting doors.

---

<a id="unit-management-methods-registerfakedoorexit"></a>
#### RegisterFakeDoorExit

Registers a fake door exit position for the mook to walk toward. Sets exit door
 coordinates, enables door-exiting state, calculates movement direction, and updates
 position.

**Parameters:**
- **exitDoorX** (`float`): The X coordinate of the door to exit toward

---

<a id="unit-management-methods-registerorigindoor"></a>
#### RegisterOriginDoor

Registers the door that spawned this mook and sets up exit behavior. Handles door
 positioning offsets, random direction selection for non-sliding doors, ground
 alignment via raycast, and automatic exit movement setup.

**Parameters:**
- **mookDoor** (`MookDoor`): The door object that spawned this mook

---

<a id="unit-management-methods-setspawnstate"></a>
#### SetSpawnState

Configures mook spawn state with various initial conditions. Can apply fire damage
 (3 damage), tumbling state, parachute settings (delayed or immediate), alert state
 (faces random player), and physics parameters. Enables off-camera components and
 handles platform layer collision for special spawns.

**Parameters:**
- **_xI** (`float`): Initial horizontal velocity
- **_yI** (`float`): Initial vertical velocity
- **tumble** (`bool`): Whether to start tumbling
- **useParachuteDelay** (`bool`): Whether to enable delayed parachute deployment
- **useParachute** (`bool`): Whether to immediately open parachute
- **onFire** (`bool`): Whether to spawn on fire (takes damage)
- **isAlert** (`bool`): Whether to spawn in alert state tracking a player

---

<a id="unit-management-methods-setspawnstatejumping"></a>
#### SetSpawnStateJumping

Sets spawn state for jumping/ejected mooks with initial velocity and effects. Forces
 jump from vehicles if jumping, applies brief invulnerability (0.05s), can set on
 fire (3 damage), tumbling, alert state (tracks random player), and plays panic or
 laughter sounds. Always disables ground spawning and enables off-camera rendering.

**Parameters:**
- **_xI** (`float`): Initial horizontal velocity
- **_yI** (`float`): Initial vertical velocity
- **jumping** (`bool`): Whether mook is jumping from vehicle
- **tumble** (`bool`): Whether to start tumbling
- **onFire** (`bool`): Whether to spawn burning
- **isAlert** (`bool`): Whether to spawn alerted to players
- **panicSound** (`bool`): Whether to play panic vocalization
- **laughSound** (`bool`): Whether to play laughter sound

---

<a id="unit-management-fields"></a>
### Fields

<a id="unit-management-fields-exitdoordirection"></a>
#### exitDoorDirection

Direction the mook should move when exiting a door (-1 for left, 1 for right).
 Calculated as the sign of (exitDoorX - mook's X position) when door exit is
 initiated.

---

<a id="unit-management-fields-exitdoorx"></a>
#### exitDoorX

X-coordinate of the door this mook is exiting through. The mook will move toward
 this position when exitingDoor is true, and stops exiting once reaching it.

---

<a id="unit-management-fields-exitingdoor"></a>
#### exitingDoor

Indicates this mook is currently exiting through a door. While true, overrides
 normal movement to guide the mook toward the exit position, affects rendering layer,
 and disables certain behaviors.

---

<a id="unit-management-fields-origindoor"></a>
#### originDoor

Reference to the MookDoor that spawned this mook. Used to notify the door when the
 mook dies or is destroyed, allowing proper spawn management and cleanup.

---

<a id="unit-management-fields-spawntime"></a>
#### spawnTime

Timestamp when this mook was spawned, set to Time.time during initialization. Can be
 used to track mook age or implement time-based spawn behaviors.

---

<a id="unit-management-fields-startonground"></a>
#### startOnGround

Indicates whether this mook should start on the ground when spawned. Default is
 true, but set to false for airborne spawns or special entry animations. Affects
 initial positioning logic.

---

<a id="unit-management-fields-summontodirection"></a>
#### summonToDirection

Direction indicator used by spawning systems (like WarlockPortal) to specify which
 direction a summoned mook should face or move when spawned.

---

<a id="ai-awareness"></a>
## AI Awareness

<a id="ai-awareness-methods"></a>
### Methods

<a id="ai-awareness-methods-alert"></a>
#### Alert

Alerts this mook to a sound at the specified position if it has an AI controller, is
 alive, and not incapacitated. Passes the alert to the enemy AI's HearSound method
 for investigation behavior.

**Parameters:**
- **alertX** (`float`): X coordinate of the sound source
- **alertY** (`float`): Y coordinate of the sound source

---

<a id="ai-awareness-methods-attract"></a>
#### Attract

Attracts this mook to a specific position if it has AI, is alive, and not
 incapacitated. Used for lures and distractions to draw enemies to locations.

**Parameters:**
- **xTarget** (`float`): X coordinate of attraction point
- **yTarget** (`float`): Y coordinate of attraction point

---

<a id="ai-awareness-methods-forgetplayer"></a>
#### ForgetPlayer

Attempts to make the mook forget about a specific player, typically called when that
 player dies. Delegates to the enemy AI system if available to remove the player from
 tracking and targeting lists.

**Parameters:**
- **deadPlayerNum** (`int`): The player number to forget.

---

<a id="ai-awareness-methods-fullyalert"></a>
#### FullyAlert

Fully alerts this mook to a confirmed enemy presence if it has AI, is alive, and not
 incapacitated. Sets the AI to maximum alert state with specific player tracking.

**Parameters:**
- **x** (`float`): X coordinate of the enemy
- **y** (`float`): Y coordinate of the enemy
- **playerNum** (`int`): Player number to track (0-3)

---

<a id="ai-awareness-methods-hearsound"></a>
#### HearSound

Makes this mook hear and investigate a sound if it has AI, is alive, and not
 incapacitated. For unrevealed enemies, automatically faces toward the sound source.
 Calls the AI's HearSound method for movement behavior.

**Parameters:**
- **alertX** (`float`): X coordinate of the sound
- **alertY** (`float`): Y coordinate of the sound

---

<a id="ai-awareness-methods-performhearsoundanimation"></a>
#### PerformHearSoundAnimation

Plays an animation when the mook hears a sound while hiding. Resets the frame
 counter and sets the animatingRevealPosition flag to trigger the reveal animation
 sequence.

---
