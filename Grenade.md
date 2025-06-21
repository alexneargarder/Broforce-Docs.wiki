# Grenade

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [RegisterGrenade](#unity-lifecycle--setup-methods-registergrenade)
    - [SetToDisable](#unity-lifecycle--setup-methods-settodisable)
    - [SetupGrenade](#unity-lifecycle--setup-methods-setupgrenade)
    - [Start](#unity-lifecycle--setup-methods-start)
  - [Fields](#unity-lifecycle--setup-fields)
    - [disabledAtStart](#unity-lifecycle--setup-fields-disabledatstart)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [Death](#combat--damage-methods-death)
    - [DestroyGrenade](#combat--damage-methods-destroygrenade)
    - [Knock](#combat--damage-methods-knock)
  - [Fields](#combat--damage-fields)
    - [blastForce](#combat--damage-fields-blastforce)
    - [damage](#combat--damage-fields-damage)
    - [damageType](#combat--damage-fields-damagetype)
    - [firedBy](#combat--damage-fields-firedby)
    - [friendlyFire](#combat--damage-fields-friendlyfire)
    - [panicCounter](#combat--damage-fields-paniccounter)
    - [playerNum](#combat--damage-fields-playernum)
    - [range](#combat--damage-fields-range)
    - [shootable](#combat--damage-fields-shootable)
- [Special Abilities](#special-abilities)
  - [Methods](#special-abilities-methods)
    - [GiveBrotatoAchievementOnKill](#special-abilities-methods-givebrotatoachievementonkill)
  - [Fields](#special-abilities-fields)
    - [giveBrotatoAwardIfIKillAMook](#special-abilities-fields-givebrotatoawardifikillamook)
    - [giveMartiniAchievement](#special-abilities-fields-givemartiniachievement)
- [Position & Physics](#position--physics)
  - [Methods](#position--physics-methods)
    - [Bounce](#position--physics-methods-bounce)
    - [BounceOffEnemies](#position--physics-methods-bounceoffenemies)
    - [CanBounceOnEnemies](#position--physics-methods-canbounceonenemies)
    - [HitFragile](#position--physics-methods-hitfragile)
    - [Launch](#position--physics-methods-launch)
    - [ReduceLife](#position--physics-methods-reducelife)
    - [RunMovement](#position--physics-methods-runmovement)
    - [SetMinLife](#position--physics-methods-setminlife)
    - [SetPosition](#position--physics-methods-setposition)
    - [ThrowGrenade](#position--physics-methods-throwgrenade)
  - [Properties](#position--physics-properties)
    - [ShouldTimeslice](#position--physics-properties-shouldtimeslice)
  - [Fields](#position--physics-fields)
    - [alreadyBouncedOffUnits](#position--physics-fields-alreadybouncedoffunits)
    - [angularFrictionM](#position--physics-fields-angularfrictionm)
    - [bounceOffEnemies](#position--physics-fields-bounceoffenemies)
    - [bounceOffEnemiesMultiple](#position--physics-fields-bounceoffenemiesmultiple)
    - [bounceYOffset](#position--physics-fields-bounceyoffset)
    - [fragileLayer](#position--physics-fields-fragilelayer)
    - [useAngularFriction](#position--physics-fields-useangularfriction)
    - [weight](#position--physics-fields-weight)
- [Animation & Sprite Systems](#animation--sprite-systems)
  - [Methods](#animation--sprite-systems-methods)
    - [CreateWarningEffect](#animation--sprite-systems-methods-createwarningeffect)
    - [MakeEffects](#animation--sprite-systems-methods-makeeffects)
    - [ResetTrail](#animation--sprite-systems-methods-resettrail)
    - [RunTrail](#animation--sprite-systems-methods-runtrail)
    - [RunWarnings](#animation--sprite-systems-methods-runwarnings)
  - [Fields](#animation--sprite-systems-fields)
    - [createdTrail](#animation--sprite-systems-fields-createdtrail)
    - [dontMakeEffects](#animation--sprite-systems-fields-dontmakeeffects)
    - [explosion](#animation--sprite-systems-fields-explosion)
    - [explosionBig](#animation--sprite-systems-fields-explosionbig)
    - [fire1](#animation--sprite-systems-fields-fire1)
    - [fire2](#animation--sprite-systems-fields-fire2)
    - [fire3](#animation--sprite-systems-fields-fire3)
    - [flickerCounter](#animation--sprite-systems-fields-flickercounter)
    - [hasHeroTrail](#animation--sprite-systems-fields-hasherotrail)
    - [hugeExplosion](#animation--sprite-systems-fields-hugeexplosion)
    - [hugeExplosionLowPassM](#animation--sprite-systems-fields-hugeexplosionlowpassm)
    - [largeWarning](#animation--sprite-systems-fields-largewarning)
    - [lastTrailAlphaM](#animation--sprite-systems-fields-lasttrailalpham)
    - [lastTrailX](#animation--sprite-systems-fields-lasttrailx)
    - [lastTrailY](#animation--sprite-systems-fields-lasttraily)
    - [mainMaterial](#animation--sprite-systems-fields-mainmaterial)
    - [mainMaterialShowing](#animation--sprite-systems-fields-mainmaterialshowing)
    - [otherMaterial](#animation--sprite-systems-fields-othermaterial)
    - [pulseCount](#animation--sprite-systems-fields-pulsecount)
    - [shrapnel](#animation--sprite-systems-fields-shrapnel)
    - [smoke1](#animation--sprite-systems-fields-smoke1)
    - [smoke2](#animation--sprite-systems-fields-smoke2)
    - [trailDrawDelay](#animation--sprite-systems-fields-traildrawdelay)
    - [trailRenderer](#animation--sprite-systems-fields-trailrenderer)
    - [trailType](#animation--sprite-systems-fields-trailtype)
- [Audio System](#audio-system)
  - [Methods](#audio-system-methods)
    - [PlayDeathSound](#audio-system-methods-playdeathsound)
    - [PlayDeathSound](#audio-system-methods-playdeathsound)
    - [PlaySpecialSound](#audio-system-methods-playspecialsound)
  - [Fields](#audio-system-fields)
    - [maxVelocityBounceVolume](#audio-system-fields-maxvelocitybouncevolume)
    - [minVelocityBounceSound](#audio-system-fields-minvelocitybouncesound)
    - [sound](#audio-system-fields-sound)
    - [soundHolder](#audio-system-fields-soundholder)
- [Networking & RPC](#networking--rpc)
  - [Methods](#networking--rpc-methods)
    - [PackState](#networking--rpc-methods-packstate)
    - [UnpackState](#networking--rpc-methods-unpackstate)
  - [Properties](#networking--rpc-properties)
    - [FiredLocally](#networking--rpc-properties-firedlocally)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [RunUpdate](#helper--utility-methods-runupdate)
    - [Update](#helper--utility-methods-update)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### `protected override void Awake()`

Initializes the grenade when the GameObject is created. Sets up the fragile
 collision layer for detecting breakable objects and initializes the bounce tracking
 list if needed.

---

<a id="unity-lifecycle--setup-methods-registergrenade"></a>
#### `protected virtual void RegisterGrenade()`

Registers this grenade with the Map's tracking systems. If the grenade is marked as
 shootable, it's added to the shootable grenades list for AI targeting. All grenades
 are added to the general grenade tracking list.

---

<a id="unity-lifecycle--setup-methods-settodisable"></a>
#### `public void SetToDisable(bool disabledAtStart)`

Sets whether this grenade should start in a disabled state. Used for pre-placed
 grenades in levels that shouldn't be active immediately.

**Parameters:**
- **bool disabledAtStart**: True to start disabled, false for normal behavior

---

<a id="unity-lifecycle--setup-methods-setupgrenade"></a>
#### `public void SetupGrenade(int newSeed, int pNum, MonoBehaviour _FiredBy)`

Initializes grenade ownership and visual properties. Sets the player number, random
 seed, and who fired the grenade. Configures trail renderer colors based on the
 player number, using player-specific colors for players 0-3 and red/yellow for
 others.

**Parameters:**
- **int newSeed**: Random seed for consistent behavior
- **int pNum**: Player number who owns this grenade
- **MonoBehaviour _FiredBy**: The unit that launched this grenade

---

<a id="unity-lifecycle--setup-methods-start"></a>
#### `protected override void Start()`

Completes grenade initialization after all Awake calls. Caches the main material,
 sets up the ground collision layer, registers the grenade with game systems, and
 handles special disabled spawn states for pre-placed grenades.

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-disabledatstart"></a>
#### `protected bool disabledAtStart`

When true, the grenade starts in a disabled state. Used for pre-placed grenades in
 levels that shouldn't be active until triggered. Set via SetToDisable method.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-death"></a>
#### `public override void Death()`

Handles the grenade explosion. Damages terrain, creates visual effects, and damages
 units within the blast radius. Only the local player's grenades calculate unit
 damage to prevent networking issues. Awards achievements for special kills and
 triggers explosion effects.

---

<a id="combat--damage-methods-destroygrenade"></a>
#### `protected virtual void DestroyGrenade()`

Removes the grenade from all tracking systems and destroys the GameObject. Called
 after the explosion effects have been created.

---

<a id="combat--damage-methods-knock"></a>
#### `public virtual void Knock(float xDiff, float yDiff, float xI, float yI)`

Applies knockback force to the grenade from explosions or other impacts. Adjusts
 velocity based on the impact force and grenade weight, adds rotational spin, and
 plays a defend sound.

**Parameters:**
- **float xDiff**: Horizontal position difference from impact source
- **float yDiff**: Vertical position difference from impact source
- **float xI**: Incoming horizontal velocity of the impact
- **float yI**: Incoming vertical velocity of the impact

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-blastforce"></a>
#### `public float blastForce = 50f`

Physics knockback force applied to units caught in the explosion. Determines how far
 units are pushed away from the blast center. Defaults to 50 force units.

---

<a id="combat--damage-fields-damage"></a>
#### `public int damage = 5`

Base explosion damage dealt to units, terrain, and destructibles. Applied through
 various multipliers for different explosion zones. Defaults to 5 damage.

---

<a id="combat--damage-fields-damagetype"></a>
#### `public DamageType damageType`

Type of damage this grenade inflicts, determining how units resist or react to the
 explosion. Also used when damaging fragile objects during flight.

---

<a id="combat--damage-fields-firedby"></a>
#### `public MonoBehaviour firedBy`

Reference to the unit that launched this grenade. Used for damage attribution,
 achievement tracking, and determining local ownership for networking. Set during
 initialization.

---

<a id="combat--damage-fields-friendlyfire"></a>
#### `public bool friendlyFire = true`

Determines if this grenade damages units on the same team as the thrower. When true,
 explosion damages all units. When false, only damages enemies. Defaults to true.

---

<a id="combat--damage-fields-paniccounter"></a>
#### `protected float panicCounter`

Timer controlling when to trigger panic in nearby AI units. Decrements each frame
 when life is below 0.5 seconds, triggering Map.PanicUnits every 0.045 seconds to
 make enemies flee.

---

<a id="combat--damage-fields-playernum"></a>
#### `public int playerNum = -1`

Identifies which player threw this grenade for damage attribution and scoring. Also
 determines trail color for players 0-3. Defaults to -1 for non-player grenades.

---

<a id="combat--damage-fields-range"></a>
#### `public float range = 48f`

Explosion radius in world units. Controls the area of effect for damage to units,
 terrain, and doodads. Also scales visual explosion effects. Defaults to 48 units.

---

<a id="combat--damage-fields-shootable"></a>
#### `public bool shootable`

When true, this grenade can be targeted and detonated by projectiles. Registers with
 Map.RegisterShootableGrenade for AI targeting systems.

---

<a id="special-abilities"></a>
## Special Abilities

<a id="special-abilities-methods"></a>
### Methods

<a id="special-abilities-methods-givebrotatoachievementonkill"></a>
#### `internal void GiveBrotatoAchievementOnKill()`

Marks this grenade to award the Hot Brotato achievement if it kills a mook. Called
 by special abilities or power-ups that enable achievement-granting grenades.

---

<a id="special-abilities-fields"></a>
### Fields

<a id="special-abilities-fields-givebrotatoawardifikillamook"></a>
#### `protected bool giveBrotatoAwardIfIKillAMook`

When true, awards the Hot Brotato achievement if this grenade kills a mook enemy.
 Checked during explosion damage and enemy bounce kills. Set via
 GiveBrotatoAchievementOnKill method by special abilities or power-ups.

---

<a id="special-abilities-fields-givemartiniachievement"></a>
#### `protected bool giveMartiniAchievement`

When true, awards the Martini achievement when this grenade kills enemies by
 bouncing off them. Only triggers during successful enemy bounce kills, not regular
 explosions.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-bounce"></a>
#### `protected override void Bounce(bool bounceX, bool bounceY)`

Handles physics response when the grenade hits surfaces. Reduces velocities, applies
 angular friction for realistic rolling, interacts with doors, triggers ground
 effects like mines, and plays impact sounds based on collision force.

**Parameters:**
- **bool bounceX**: True if bouncing on the X axis (hit vertical surface)
- **bool bounceY**: True if bouncing on the Y axis (hit horizontal surface)

---

<a id="position--physics-methods-bounceoffenemies"></a>
#### `protected virtual void BounceOffEnemies()`

Processes bouncing off enemy units when the grenade hits them from above. Checks if
 the grenade has sufficient downward velocity, then attempts to hit units below.
 Supports both single and multiple bounce modes. Applies upward velocity based on
 weight and reduces horizontal speed. Awards achievements for special bounce kills.

---

<a id="position--physics-methods-canbounceonenemies"></a>
#### `protected virtual bool CanBounceOnEnemies()`

Determines if the grenade has sufficient downward velocity to bounce off enemies.
 Prevents slow-moving grenades from triggering enemy bounces.

**Returns:**
- `bool`: True if downward velocity exceeds 120 units/second

---

<a id="position--physics-methods-hitfragile"></a>
#### `protected virtual void HitFragile()`

Detects and damages fragile objects in the grenade's path during flight. Uses
 velocity direction to check ahead for breakable objects on the fragile layer.
 Creates visual puff effects on impact and either bounces off doors or sends damage
 messages to other fragile objects like glass.

---

<a id="position--physics-methods-launch"></a>
#### `public override void Launch(float newX, float newY, float xI, float yI)`

Primary method for spawning and launching grenades into the world. Handles complex
 wall collision detection to prevent grenades from spawning inside terrain. Registers
 the grenade as a fetchable object for AI awareness and initializes trail tracking.

**Parameters:**
- **float newX**: Initial X position
- **float newY**: Initial Y position
- **float xI**: Initial horizontal velocity
- **float yI**: Initial vertical velocity

---

<a id="position--physics-methods-reducelife"></a>
#### `public void ReduceLife(float launchLifeM)`

Multiplies the grenade's remaining fuse time by the specified factor. Used to create
 shorter fuses for special grenade types or launch methods. Ensures a minimum life of
 0.01 seconds to prevent instant detonation.

**Parameters:**
- **float launchLifeM**: Multiplier for the remaining life (0-1 reduces, >1 extends)

---

<a id="position--physics-methods-runmovement"></a>
#### `protected override void RunMovement()`

Updates grenade physics each frame. Checks for collisions with fragile objects,
 handles bouncing off enemies if enabled, and processes base movement physics.

---

<a id="position--physics-methods-setminlife"></a>
#### `public void SetMinLife(float amount)`

Ensures the grenade has at least the specified fuse time remaining. Used to prevent
 instant explosions when grenades are thrown or knocked.

**Parameters:**
- **float amount**: Minimum life time in seconds

---

<a id="position--physics-methods-setposition"></a>
#### `public override void SetPosition()`

Updates the grenade's transform position. Simple override that calls the base
 implementation to maintain position synchronization.

---

<a id="position--physics-methods-throwgrenade"></a>
#### `public virtual void ThrowGrenade(float XI, float YI, float newX, float newY, int _playerNum)`

Launches a grenade that was previously held by a unit. Unparents the grenade, sets
 its position and velocity, resets visual effects, and ensures a minimum fuse time of
 0.7 seconds.

**Parameters:**
- **float XI**: Horizontal throw velocity
- **float YI**: Vertical throw velocity
- **float newX**: Release X position
- **float newY**: Release Y position
- **int _playerNum**: Player number who threw the grenade

---

<a id="position--physics-properties"></a>
### Properties

<a id="position--physics-properties-shouldtimeslice"></a>
#### `public override bool ShouldTimeslice { get; set; }`

Indicates that grenades should not participate in time-slicing optimization. Always
 returns false to ensure grenades update every frame for accurate physics and timing.

---

<a id="position--physics-fields"></a>
### Fields

<a id="position--physics-fields-alreadybouncedoffunits"></a>
#### `protected List<Unit> alreadyBouncedOffUnits`

Tracks units this grenade has bounced off when bounceOffEnemiesMultiple is false.
 Prevents the same unit from being hit multiple times. List is populated during
 BounceOffEnemies calls.

---

<a id="position--physics-fields-angularfrictionm"></a>
#### `public float angularFrictionM = 1f`

Multiplier for angular velocity calculations when useAngularFriction is enabled.
 Higher values create more spin from movement and impacts. Defaults to 1.0.

---

<a id="position--physics-fields-bounceoffenemies"></a>
#### `public bool bounceOffEnemies`

Enables the grenade to bounce off enemy units when falling from above. Checked each
 frame during movement updates to trigger bounce detection.

---

<a id="position--physics-fields-bounceoffenemiesmultiple"></a>
#### `public bool bounceOffEnemiesMultiple`

When true, allows bouncing off the same enemy multiple times. When false, uses
 alreadyBouncedOffUnits list to track and prevent repeated bounces.

---

<a id="position--physics-fields-bounceyoffset"></a>
#### `protected float bounceYOffset = 2f`

Vertical offset applied during enemy bounce detection. Adjusts the collision check
 position relative to the grenade center. Defaults to 2 units upward.

---

<a id="position--physics-fields-fragilelayer"></a>
#### `protected LayerMask fragileLayer`

Layer mask for detecting breakable objects like glass during flight. Set to
 "DirtyHippie" layer during initialization. Used by HitFragile method for collision
 detection.

---

<a id="position--physics-fields-useangularfriction"></a>
#### `public bool useAngularFriction`

Enables realistic rotation physics when bouncing. When true, horizontal movement
 creates rotation and impacts affect spin based on the angularFrictionM multiplier.

---

<a id="position--physics-fields-weight"></a>
#### `public float weight = 1f`

Mass factor affecting physics calculations. Higher weight reduces knockback effects
 and bounce height. Used in velocity calculations for both throwing and impact
 responses. Defaults to 1.0.

---

<a id="animation--sprite-systems"></a>
## Animation & Sprite Systems

<a id="animation--sprite-systems-methods"></a>
### Methods

<a id="animation--sprite-systems-methods-createwarningeffect"></a>
#### `private void CreateWarningEffect()`

Spawns a red warning diamond effect at the grenade's position. Creates either a
 normal or large warning indicator based on the largeWarning flag setting.

---

<a id="animation--sprite-systems-methods-makeeffects"></a>
#### `protected virtual void MakeEffects()`

Creates explosion visual and audio effects when the grenade detonates. Spawns either
 a huge or normal explosion based on the hugeExplosion flag, plays the death sound,
 and damages nearby destructible doodads.

---

<a id="animation--sprite-systems-methods-resettrail"></a>
#### `public void ResetTrail()`

Resets trail effect tracking to the current position. Prevents visual artifacts when
 the grenade is teleported or initially thrown by clearing the trail history.

---

<a id="animation--sprite-systems-methods-runtrail"></a>
#### `protected virtual void RunTrail()`

Updates the grenade's visual trail effect each frame. Supports two trail types:
 FireTrail creates spark particles along the path, while ColorTrail creates a colored
 line based on the throwing player's color and grenade velocity. Includes
 optimization to prevent excessive trail length.

---

<a id="animation--sprite-systems-methods-runwarnings"></a>
#### `protected virtual void RunWarnings()`

Creates visual and audio warnings before explosion. Increases warning intensity as
 the fuse burns down, with faster flickering and higher pitch beeps when life drops
 below 0.5 seconds. Alternates grenade material and creates warning diamonds. Also
 triggers AI unit panic reactions.

---

<a id="animation--sprite-systems-fields"></a>
### Fields

<a id="animation--sprite-systems-fields-createdtrail"></a>
#### `protected ProjectileTrail createdTrail`

Reference to the active ProjectileTrail effect instance. Created when the grenade
 has sufficient velocity and destroyed when velocity drops too low. Used for
 ColorTrail type.

---

<a id="animation--sprite-systems-fields-dontmakeeffects"></a>
#### `public bool dontMakeEffects`

When true, skips creating visual explosion effects in the Death method. Used for
 silent explosions or when effects are handled externally.

---

<a id="animation--sprite-systems-fields-explosion"></a>
#### `public Puff explosion`

Standard explosion visual effect component. Assigned in Unity Inspector and likely
 triggered during the Death method for normal-sized explosions.

---

<a id="animation--sprite-systems-fields-explosionbig"></a>
#### `public Puff explosionBig`

Large explosion visual effect component. Assigned in Unity Inspector and likely
 triggered for grenades with enhanced explosion visuals.

---

<a id="animation--sprite-systems-fields-fire1"></a>
#### `public FlickerFader fire1`

Visual fire effect component slot 1. Assigned in Unity Inspector for grenades with
 burning or fire trail effects. Controlled by FlickerFader component behavior.

---

<a id="animation--sprite-systems-fields-fire2"></a>
#### `public FlickerFader fire2`

Visual fire effect component slot 2. Assigned in Unity Inspector for grenades with
 burning or fire trail effects. Controlled by FlickerFader component behavior.

---

<a id="animation--sprite-systems-fields-fire3"></a>
#### `public FlickerFader fire3`

Visual fire effect component slot 3. Assigned in Unity Inspector for grenades with
 burning or fire trail effects. Controlled by FlickerFader component behavior.

---

<a id="animation--sprite-systems-fields-flickercounter"></a>
#### `protected float flickerCounter`

Timer controlling the material swap rate for warning flashes. Increments each frame
 and triggers flashes at 0.0667 second intervals when life is below 0.5 seconds, or
 0.133 second intervals otherwise.

---

<a id="animation--sprite-systems-fields-hasherotrail"></a>
#### `public bool hasHeroTrail`

Flag indicating this grenade should display a hero-colored trail. Currently unused
 in base class but available for derived grenade types.

---

<a id="animation--sprite-systems-fields-hugeexplosion"></a>
#### `public bool hugeExplosion`

When true, creates an enhanced explosion effect with additional visual elements and
 low-pass audio filtering. Used for special high-powered grenades.

---

<a id="animation--sprite-systems-fields-hugeexplosionlowpassm"></a>
#### `public float hugeExplosionLowPassM = 0.1f`

Audio low-pass filter multiplier applied to huge explosion sound effects. Lower
 values create more muffled, bass-heavy explosion sounds. Used when hugeExplosion is
 true. Defaults to 0.1 for deep, rumbling explosions.

---

<a id="animation--sprite-systems-fields-largewarning"></a>
#### `public bool largeWarning`

When true, displays a larger warning diamond effect during countdown. Used for
 grenades with larger blast radius or special importance. Standard grenades use the
 normal size.

---

<a id="animation--sprite-systems-fields-lasttrailalpham"></a>
#### `protected float lastTrailAlphaM = 0.1f`

Alpha transparency multiplier for trail effects. Set to 0.5 when trail is reset,
 though current implementation doesn't actively use this value. Defaults to 0.1.
 Reserved for future trail fading effects.

---

<a id="animation--sprite-systems-fields-lasttrailx"></a>
#### `protected float lastTrailX`

Stores the X coordinate where the last trail segment was drawn. Used to calculate
 distance between trail points and prevent excessive trail length. Updated
 continuously during trail rendering.

---

<a id="animation--sprite-systems-fields-lasttraily"></a>
#### `protected float lastTrailY`

Stores the Y coordinate where the last trail segment was drawn. Works with
 lastTrailX to track trail continuity and calculate segment distances for
 optimization.

---

<a id="animation--sprite-systems-fields-mainmaterial"></a>
#### `protected Material mainMaterial`

The grenade's default visual material cached from the renderer at startup. Used for
 material swapping during warning flashes before explosion.

---

<a id="animation--sprite-systems-fields-mainmaterialshowing"></a>
#### `protected bool mainMaterialShowing = true`

Tracks which material is currently displayed during warning flashes. Toggles between
 true (main material) and false (other material) to create the flickering countdown
 effect before explosion. Defaults to true.

---

<a id="animation--sprite-systems-fields-othermaterial"></a>
#### `public Material otherMaterial`

Alternate material for visual warning effects. Swapped with mainMaterial during the
 countdown phase to create a flashing warning effect before detonation.

---

<a id="animation--sprite-systems-fields-pulsecount"></a>
#### `protected int pulseCount`

Counts the number of warning flashes during countdown. Used to trigger warning
 effects and beep sounds on odd-numbered pulses, creating a rhythmic warning pattern.

---

<a id="animation--sprite-systems-fields-shrapnel"></a>
#### `public Shrapnel shrapnel`

Reference to shrapnel projectile prefab. Assigned in Unity Inspector for grenades
 that spawn shrapnel on explosion. Used by derived grenade types.

---

<a id="animation--sprite-systems-fields-smoke1"></a>
#### `public Puff smoke1`

Smoke visual effect component slot 1. Assigned in Unity Inspector for smoke trails
 or explosion smoke. Likely triggered on explosion or during flight.

---

<a id="animation--sprite-systems-fields-smoke2"></a>
#### `public Puff smoke2`

Smoke visual effect component slot 2. Assigned in Unity Inspector for smoke trails
 or explosion smoke. Likely triggered on explosion or during flight.

---

<a id="animation--sprite-systems-fields-traildrawdelay"></a>
#### `private int trailDrawDelay`

Frame counter that delays trail drawing after launch. Set to 2 frames on launch to
 prevent trail artifacts at spawn point. Decrements each frame until reaching 0.

---

<a id="animation--sprite-systems-fields-trailrenderer"></a>
#### `public CustomLineRenderer trailRenderer`

Line renderer component for drawing colored trails. Configured in SetupGrenade to
 match the throwing player's color. Null for grenades without colored trails.

---

<a id="animation--sprite-systems-fields-trailtype"></a>
#### `public TrailType trailType`

Determines the visual trail style for this grenade. FireTrail creates spark
 particles along the flight path, while ColorTrail creates a colored line based on
 the throwing player.

---

<a id="audio-system"></a>
## Audio System

<a id="audio-system-methods"></a>
### Methods

<a id="audio-system-methods-playdeathsound"></a>
#### `protected virtual void PlayDeathSound(float v)`

Plays the grenade explosion sound effect at the default volume of 0.7.

---

<a id="audio-system-methods-playdeathsound"></a>
#### `protected virtual void PlayDeathSound(float v)`

Plays the grenade explosion sound effect at the specified volume level.

**Parameters:**
- **float v**: Volume level for the explosion sound (0.0 to 1.0)

---

<a id="audio-system-methods-playspecialsound"></a>
#### `protected virtual void PlaySpecialSound(float v)`

Plays special grenade sound effects positioned between the grenade and camera for
 better audibility. Used for unique grenade effects like cluster bomb separations.

**Parameters:**
- **float v**: Volume level for the special sound (0.0 to 1.0)

---

<a id="audio-system-fields"></a>
### Fields

<a id="audio-system-fields-maxvelocitybouncevolume"></a>
#### `public float maxVelocityBounceVolume = 210f`

Impact velocity at which bounce sounds reach maximum volume. Used to scale volume
 between minimum and maximum based on impact force. Defaults to 210 units per second.

---

<a id="audio-system-fields-minvelocitybouncesound"></a>
#### `public float minVelocityBounceSound = 33f`

Minimum impact velocity required to play bounce sound effects. Prevents sounds from
 playing on gentle contacts. Defaults to 33 units per second.

---

<a id="audio-system-fields-sound"></a>
#### `protected Sound sound`

Cached reference to the global Sound instance. Lazily initialized when first playing
 death sounds to avoid repeated GetInstance() calls. Used for performance
 optimization when playing explosion audio.

---

<a id="audio-system-fields-soundholder"></a>
#### `public SoundHolder soundHolder`

Container for all grenade-related sound effects including defend sounds (knockback),
 hit sounds (bouncing), death sounds (explosion), special sounds, and greeting sounds
 (countdown beeps). Central audio management for the grenade.

---

<a id="networking--rpc"></a>
## Networking & RPC

<a id="networking--rpc-methods"></a>
### Methods

<a id="networking--rpc-methods-packstate"></a>
#### `public override UnityStream PackState(UnityStream stream)`

Serializes the grenade's network state for synchronization. Packs the X/Y position
 and enabled state into the stream, then calls base packing for additional data.

**Parameters:**
- **UnityStream stream**: The network stream to write state data to

**Returns:**
- `UnityStream`: The stream with serialized grenade state

---

<a id="networking--rpc-methods-unpackstate"></a>
#### `public override UnityStream UnpackState(UnityStream stream)`

Deserializes the grenade's network state from a stream. Reads position and enabled
 state, applies them to the grenade, then calls base unpacking for additional data.

**Parameters:**
- **UnityStream stream**: The network stream to read state data from

**Returns:**
- `UnityStream`: The stream after reading grenade state

---

<a id="networking--rpc-properties"></a>
### Properties

<a id="networking--rpc-properties-firedlocally"></a>
#### `public bool FiredLocally { get; set; }`

Determines if this grenade was fired by the local player rather than a remote
 networked player. Uses lazy evaluation to check if the firedBy unit is owned
 locally, falling back to the grenade's own ownership. Critical for preventing
 duplicate damage calculations in multiplayer.

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-runupdate"></a>
#### `public void RunUpdate()`

Allows external code to force an immediate update cycle. Simply calls the Update
 method to process physics and effects outside the normal update loop.

---

<a id="helper--utility-methods-update"></a>
#### `protected override bool Update()`

Main update loop called each frame. Processes base physics updates, runs warning
 effects when the fuse is below 1 second, and updates the visual trail.

**Returns:**
- `bool`: Always returns true to continue updating

---
