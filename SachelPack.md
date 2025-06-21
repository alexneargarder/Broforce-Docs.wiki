# SachelPack

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [OnDestroy](#unity-lifecycle--setup-methods-ondestroy)
    - [Update](#unity-lifecycle--setup-methods-update)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [Death](#combat--damage-methods-death)
    - [HitFragile](#combat--damage-methods-hitfragile)
    - [HitProjectiles](#combat--damage-methods-hitprojectiles)
    - [HitUnits](#combat--damage-methods-hitunits)
    - [MakeEffects](#combat--damage-methods-makeeffects)
    - [RunDamageBackground](#combat--damage-methods-rundamagebackground)
  - [Fields](#combat--damage-fields)
    - [blastForce](#combat--damage-fields-blastforce)
    - [fire1](#combat--damage-fields-fire1)
    - [range](#combat--damage-fields-range)
- [Special Abilities](#special-abilities)
  - [Methods](#special-abilities-methods)
    - [DetachFromUnit](#special-abilities-methods-detachfromunit)
    - [NoLongerSwallowedByObject](#special-abilities-methods-nolongerswallowedbyobject)
    - [StickToUnit](#special-abilities-methods-sticktounit)
    - [SwallowedByObject](#special-abilities-methods-swallowedbyobject)
    - [TryStickToUnit](#special-abilities-methods-trysticktounit)
    - [TryStickToUnit](#special-abilities-methods-trysticktounit)
  - [Fields](#special-abilities-fields)
    - [objectThatHasSwallowedMe](#special-abilities-fields-objectthathasswallowedme)
    - [stickToDeadUnit](#special-abilities-fields-sticktodeadunit)
    - [sticky](#special-abilities-fields-sticky)
    - [stickyToUnits](#special-abilities-fields-stickytounits)
    - [stuckLeft](#special-abilities-fields-stuckleft)
    - [stuckRight](#special-abilities-fields-stuckright)
    - [stuckTolocalPos](#special-abilities-fields-stucktolocalpos)
    - [stuckToUnit](#special-abilities-fields-stucktounit)
    - [stuckUp](#special-abilities-fields-stuckup)
- [Position & Physics](#position--physics)
  - [Methods](#position--physics-methods)
    - [ApplyGravity](#position--physics-methods-applygravity)
    - [CheckSpawnPoint](#position--physics-methods-checkspawnpoint)
    - [Fire](#position--physics-methods-fire)
    - [HitWalls](#position--physics-methods-hitwalls)
    - [MakeBounceEffect](#position--physics-methods-makebounceeffect)
    - [RunProjectile](#position--physics-methods-runprojectile)
  - [Fields](#position--physics-fields)
    - [bounceXM](#position--physics-fields-bouncexm)
    - [bounceYM](#position--physics-fields-bounceym)
    - [frictionM](#position--physics-fields-frictionm)
    - [heightOffGround](#position--physics-fields-heightoffground)
- [Audio System](#audio-system)
  - [Methods](#audio-system-methods)
    - [PlayBounceSound](#audio-system-methods-playbouncesound)
    - [PlayStuckSound](#audio-system-methods-playstucksound)
  - [Fields](#audio-system-fields)
    - [bounceVolumeM](#audio-system-fields-bouncevolumem)
- [Combat & Damage Fields (continued)](#combat--damage-fields-continued)
  - [Fields](#combat--damage-fields-continued-fields)
    - [explosion](#combat--damage-fields-continued-fields-explosion)
    - [explosionSmall](#combat--damage-fields-continued-fields-explosionsmall)
    - [fire2](#combat--damage-fields-continued-fields-fire2)
    - [fire3](#combat--damage-fields-continued-fields-fire3)
    - [hitProjectileDelay](#combat--damage-fields-continued-fields-hitprojectiledelay)
    - [projectileHitCount](#combat--damage-fields-continued-fields-projectilehitcount)
    - [smoke1](#combat--damage-fields-continued-fields-smoke1)
    - [smoke2](#combat--damage-fields-continued-fields-smoke2)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-ondestroy"></a>
#### `protected override void OnDestroy()`

Removes this satchel pack from the global registry when destroyed. Calls
 Map.RemoveSachelPack to ensure the projectile is properly unregistered from game
 systems before calling base OnDestroy for cleanup.

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### `protected override void Update()`

Frame update that applies gravity to non-stuck projectiles and handles rotation
 updates. Checks if the satchel is stuck to any surface (up, left, or right) and only
 applies gravity when not stuck. Calls base Update for standard projectile processing
 and SetRotation to update visual orientation.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-death"></a>
#### `public override void Death()`

Handles satchel pack destruction by notifying any object that has swallowed it
 before calling base death behavior. If this satchel has been swallowed by an object
 (like a worm), sends an "ExplodeWithin" message to cause internal damage before
 dying.

---

<a id="combat--damage-methods-hitfragile"></a>
#### `protected override void HitFragile()`

Handles collisions with fragile/destructible objects like doors and crates. Performs
 a raycast in the projectile's direction to detect fragile layer objects. For doors,
 plays a hit sound and reverses velocity based on the surface normal. For other
 fragile objects, applies damage that can destroy them.

---

<a id="combat--damage-methods-hitprojectiles"></a>
#### `protected override void HitProjectiles()`

Processes projectile-on-projectile collisions that can trigger early detonation.
 Manages a hit delay timer to prevent multiple hits in quick succession. When hit by
 another projectile, reduces the satchel's remaining lifetime and adds upward
 velocity. Multiple hits result in increasingly shorter fuse times (0.4s for first
 hit, 0.2s for subsequent hits).

---

<a id="combat--damage-methods-hitunits"></a>
#### `protected override void HitUnits()`

Checks for unit collisions when the satchel pack impacts entities. Simply calls
 TryStickToUnit to attempt sticking to any unit at the current position. Overrides
 base behavior to enable the sticky mechanic instead of standard projectile damage.

---

<a id="combat--damage-methods-makeeffects"></a>
#### `protected override void MakeEffects(bool particles, float x, float y, bool useRayCast, Vector3 hitNormal, Vector3 point)`

Creates the massive explosion effects when the satchel pack detonates. Generates
 multiple layers of fire, smoke, and explosion effects distributed within the blast
 radius, creates shrapnel, damages terrain and units, burns units in range, shakes
 the camera, and disturbs wildlife. Only executes once per explosion.

**Parameters:**
- **bool particles**: Whether to create particle effects (not used in implementation)
- **float x**: X coordinate of the explosion center
- **float y**: Y coordinate of the explosion center
- **bool useRayCast**: Whether to use raycasting for effects (not used in implementation)
- **Vector3 hitNormal**: Normal vector of the surface hit (not used in implementation)
- **Vector3 point**: Point of impact (not used in implementation)

---

<a id="combat--damage-methods-rundamagebackground"></a>
#### `protected override void RunDamageBackground(float t)`

Overrides base projectile behavior to disable background damage. Satchel packs don't
 damage background elements during flight - they only cause damage through their
 explosion effect when detonating.

**Parameters:**
- **float t**: Time delta (not used as method is empty)

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-blastforce"></a>
#### `public float blastForce = 20f`

Base explosion force multiplier for physics impulses. Multiplied by 40 when applied
 to create a final force of 800 units that launches units and debris away from the
 explosion center. Affects how far enemies and objects are thrown by the blast.

---

<a id="combat--damage-fields-fire1"></a>
#### `public FlickerFader fire1`

Primary fire effect prefab for explosion visuals. Creates flickering flame effects
 distributed randomly within the blast radius. Multiple instances are spawned with
 varying delays and velocities to create a dynamic fire spread effect.

---

<a id="combat--damage-fields-range"></a>
#### `public float range = 28f`

Explosion blast radius in world units. Determines the area of effect for damage,
 burning, and visual effects when the satchel pack detonates. Default value of 28
 units creates a medium-sized explosion suitable for clearing groups of enemies.

---

<a id="special-abilities"></a>
## Special Abilities

<a id="special-abilities-methods"></a>
### Methods

<a id="special-abilities-methods-detachfromunit"></a>
#### `public void DetachFromUnit()`

Detaches the satchel pack from any unit it's stuck to and disables unit sticking.
 Called via RPC when the stuck unit dies and is moving slowly enough that the satchel
 should fall off. Clears the stuck unit reference and prevents re-sticking.

---

<a id="special-abilities-methods-nolongerswallowedbyobject"></a>
#### `public void NoLongerSwallowedByObject()`

Clears the swallowed state when the satchel pack is no longer inside another object.
 Removes the reference to the swallowing object, preventing internal explosion damage
 when the satchel detonates.

---

<a id="special-abilities-methods-sticktounit"></a>
#### `public void StickToUnit(Unit unit, Vector3 stucklocalPos)`

Attaches the satchel pack to a unit at the specified local position. If the unit has
 enemy AI, triggers panic behavior for alerted enemies or shows a question bubble for
 unalerted ones. This method is called via RPC to synchronize sticking across all
 clients.

**Parameters:**
- **Unit unit**: The unit to stick to
- **Vector3 stucklocalPos**: The local position on the unit where the satchel is attached

---

<a id="special-abilities-methods-swallowedbyobject"></a>
#### `public void SwallowedByObject(GameObject gO)`

Marks this satchel pack as being swallowed by another game object. Stores a
 reference to the swallowing object so that it can be notified to "ExplodeWithin"
 when the satchel detonates, causing internal damage to creatures that eat it.

**Parameters:**
- **GameObject gO**: The GameObject that has swallowed this satchel pack

---

<a id="special-abilities-methods-trysticktounit"></a>
#### `public virtual void TryStickToUnit(Unit unit, bool _stickToDeadUnit = false)`

Attempts to stick the satchel pack to any living unit at its current position. Only
 executes if stickyToUnits is enabled, no unit is already stuck to, and this is the
 local player's projectile. Uses Map.GetLivingUnit to find a valid target at the
 current coordinates.

---

<a id="special-abilities-methods-trysticktounit"></a>
#### `public virtual void TryStickToUnit(Unit unit, bool _stickToDeadUnit = false)`

Attempts to stick the satchel pack to a specific unit with optional dead unit
 sticking. If successful, plays the stuck sound effect, calculates the local
 attachment position, and synchronizes the attachment across all clients via RPC.

**Parameters:**
- **Unit unit**: The unit to attempt sticking to
- **bool _stickToDeadUnit**: Whether the satchel should remain stuck to units after they die

---

<a id="special-abilities-fields"></a>
### Fields

<a id="special-abilities-fields-objectthathasswallowedme"></a>
#### `protected GameObject objectThatHasSwallowedMe`

Reference to a GameObject that has swallowed this satchel pack (like a worm enemy).
 When the satchel detonates while swallowed, it sends an "ExplodeWithin" message to
 cause internal damage to the creature that consumed it.

---

<a id="special-abilities-fields-sticktodeadunit"></a>
#### `private bool stickToDeadUnit`

Controls whether the satchel remains attached to units after they die. When false
 (default), the satchel detaches if the dead unit's velocity drops below 100 units
 per second. When true, stays attached regardless of death state.

---

<a id="special-abilities-fields-sticky"></a>
#### `public bool sticky`

Master toggle for all sticky behavior including wall and unit sticking. When true,
 enables special spawn point checking that allows immediate wall attachment. When
 false, the satchel behaves as a standard bouncing projectile.

---

<a id="special-abilities-fields-stickytounits"></a>
#### `public bool stickyToUnits`

Enables unit sticking mechanics for this satchel pack. When true, the satchel will
 attempt to attach to any living unit it contacts. Automatically disabled when the
 satchel hits walls or other surfaces to prevent re-sticking after bouncing.

---

<a id="special-abilities-fields-stuckleft"></a>
#### `protected bool stuckLeft`

Indicates the satchel is stuck to a wall on its left side. When true, the satchel
 maintains its position using raycasts to stay attached to the surface and stops all
 movement. Cleared if the wall is destroyed or disappears.

---

<a id="special-abilities-fields-stuckright"></a>
#### `protected bool stuckRight`

Indicates the satchel is stuck to a wall on its right side. When true, position is
 locked to the wall surface using raycasts and all velocity is zeroed. Can stick to
 damage relays and boss blocks in addition to regular terrain.

---

<a id="special-abilities-fields-stucktolocalpos"></a>
#### `protected Vector3 stuckTolocalPos`

Local position offset where the satchel is attached relative to the stuck unit's
 transform. Used with TransformPoint to maintain consistent attachment position as
 the unit moves and rotates, creating realistic sticky bomb behavior.

---

<a id="special-abilities-fields-stucktounit"></a>
#### `protected Unit stuckToUnit`

Reference to the unit this satchel pack is currently attached to. When set, the
 satchel follows the unit's position and inherits its velocity. Cleared when the unit
 dies (unless stickToDeadUnit is true) or when manually detached.

---

<a id="special-abilities-fields-stuckup"></a>
#### `protected bool stuckUp`

Indicates the satchel is stuck to a ceiling or overhead surface. Maintains position
 relative to the surface above using raycasts. Can stick to special surfaces like
 damage relays and boss block pieces that regular projectiles would bounce off.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-applygravity"></a>
#### `protected virtual void ApplyGravity()`

Applies downward gravitational acceleration to the satchel pack's velocity.
 Decreases Y velocity by 600 units per second squared, creating realistic falling
 motion for thrown satchels that aren't stuck to surfaces.

---

<a id="position--physics-methods-checkspawnpoint"></a>
#### `protected override void CheckSpawnPoint()`

Validates and adjusts the spawn position to handle initial wall sticking for sticky
 satchels. For sticky satchels, checks for immediate wall collisions in the throw
 direction and sticks to surfaces if found. For non-sticky satchels, uses base spawn
 point checking. Also attempts to stick to units at spawn position.

---

<a id="position--physics-methods-fire"></a>
#### `public override void Fire(float x, float y, float xI, float yI, float _zOffset, int playerNum, MonoBehaviour FiredBy)`

Initializes and launches the satchel pack projectile. Performs initial wall
 collision check, calls base fire method for standard setup, then registers the
 satchel as a fetchable object for pickup mechanics and adds it to the global satchel
 pack registry for chain detonation systems.

**Parameters:**
- **float x**: Starting X position
- **float y**: Starting Y position
- **float xI**: Initial X velocity
- **float yI**: Initial Y velocity
- **float _zOffset**: Z-axis offset for visual depth
- **int playerNum**: Player number who fired this projectile
- **MonoBehaviour FiredBy**: The MonoBehaviour that fired this projectile

---

<a id="position--physics-methods-hitwalls"></a>
#### `protected override bool HitWalls()`

Comprehensive wall collision detection and response system. For stuck satchels,
 maintains position relative to the stuck surface using raycasts. For flying
 satchels, checks all four directions for collisions. Handles special cases like saw
 blades (instant death), damage relays and boss blocks (sticking), and regular walls
 (bouncing). Updates position and velocity based on collision type.

**Returns:**
- `bool`: True if wall processing should continue, false if stuck to a unit

---

<a id="position--physics-methods-makebounceeffect"></a>
#### `protected virtual void MakeBounceEffect(DirectionEnum direction, Vector3 pos)`

Creates visual and audio effects when the satchel pack bounces off a surface.
 Override this method in derived classes to add bounce particles, sparks, or other
 impact effects at the specified position.

**Parameters:**
- **DirectionEnum direction**: The direction the satchel bounced from
- **Vector3 pos**: The world position where the bounce occurred

---

<a id="position--physics-methods-runprojectile"></a>
#### `protected override void RunProjectile(float t)`

Main projectile update method that processes movement and physics. Calls the base
 implementation to handle standard projectile behavior including position updates,
 collision detection, and lifetime management.

**Parameters:**
- **float t**: Delta time for this frame

---

<a id="position--physics-fields"></a>
### Fields

<a id="position--physics-fields-bouncexm"></a>
#### `public float bounceXM = 0.7f`

Horizontal bounce dampening multiplier applied when the satchel impacts vertical
 walls. Default value of 0.7 means the satchel retains 70% of its horizontal speed
 but reverses direction, creating a realistic ricochet effect off walls.

---

<a id="position--physics-fields-bounceym"></a>
#### `public float bounceYM = 0.3f`

Vertical bounce dampening multiplier applied when the satchel impacts horizontal
 surfaces. Default value of 0.3 means the satchel retains 30% of its vertical
 velocity after bouncing, creating realistic energy loss. Ceiling bounces use a
 slightly higher value (0.4) for gameplay reasons.

---

<a id="position--physics-fields-frictionm"></a>
#### `public float frictionM = 0.4f`

Ground friction multiplier applied to horizontal velocity when the satchel bounces
 on floors. Default value of 0.4 means horizontal speed is reduced to 40% on each
 ground contact, causing the satchel to gradually slow down and stop rolling.

---

<a id="position--physics-fields-heightoffground"></a>
#### `public float heightOffGround = 2f`

Offset distance in world units between the satchel's position and surfaces it sticks
 to. Default value of 2 units prevents the satchel from clipping into walls or
 floors, maintaining visual separation while appearing attached to the surface.

---

<a id="audio-system"></a>
## Audio System

<a id="audio-system-methods"></a>
### Methods

<a id="audio-system-methods-playbouncesound"></a>
#### `protected virtual void PlayBounceSound(float velocity)`

Plays impact sound effects when the satchel pack bounces off surfaces. Sound volume
 is calculated based on total velocity, with a minimum threshold of 33 units/second
 required to play. Volume scales quadratically with impact speed up to a maximum,
 then multiplied by the bounceVolumeM modifier.

**Parameters:**
- **float velocity**: The velocity component used for the bounce (not directly used, total velocity is calculated instead)

---

<a id="audio-system-methods-playstucksound"></a>
#### `protected virtual void PlayStuckSound(float v)`

Plays the attachment sound effect when the satchel pack sticks to a surface or unit.
 Uses the special attack sound from the sound holder at the specified volume with 3D
 positioning at the satchel's current location.

**Parameters:**
- **float v**: Volume level for the sound effect (typically 0.7f)

---

<a id="audio-system-fields"></a>
### Fields

<a id="audio-system-fields-bouncevolumem"></a>
#### `public float bounceVolumeM = 1f`

Master volume multiplier for bounce sound effects. Scales the calculated impact
 volume based on velocity, allowing different satchel types to have louder or quieter
 bounce sounds. Default value of 1.0 uses normal volume scaling.

---

<a id="combat--damage-fields-continued"></a>
## Combat & Damage Fields (continued)

<a id="combat--damage-fields-continued-fields"></a>
### Fields

<a id="combat--damage-fields-continued-fields-explosion"></a>
#### `public Puff explosion`

Main explosion puff effect prefab. Currently not used in the implementation but
 available for creating primary explosion visuals. The code uses shader explosions
 instead for the main blast effect.

---

<a id="combat--damage-fields-continued-fields-explosionsmall"></a>
#### `public Puff explosionSmall`

Small explosion puff effect prefab. Currently not used in the implementation but
 available for creating secondary explosion effects. The code uses shader explosions
 of varying sizes instead.

---

<a id="combat--damage-fields-continued-fields-fire2"></a>
#### `public FlickerFader fire2`

Secondary fire effect prefab for explosion visuals. Creates additional flickering
 flame effects that spawn alongside fire1 and fire3 to build dense fire coverage.
 Multiple instances spawn with random positions within the blast radius and varying
 delays between 0.1-0.7 seconds.

---

<a id="combat--damage-fields-continued-fields-fire3"></a>
#### `public FlickerFader fire3`

Tertiary fire effect prefab for explosion visuals. Works with fire1 and fire2 to
 create layered flame effects. Spawns once with randomized position and delay,
 contributing to the overall fire spread pattern during detonation.

---

<a id="combat--damage-fields-continued-fields-hitprojectiledelay"></a>
#### `protected float hitProjectileDelay`

Cooldown timer between projectile hit detections in seconds. Prevents multiple hits
 from being registered in rapid succession. Resets to 0.204s after each hit and
 counts down each frame until another hit can be detected.

---

<a id="combat--damage-fields-continued-fields-projectilehitcount"></a>
#### `protected int projectileHitCount`

Tracks how many times this satchel has been hit by other projectiles. Used to
 progressively shorten the fuse time with each hit - first hit reduces life to 0.4s,
 subsequent hits reduce it to 0.2s, encouraging chain reactions.

---

<a id="combat--damage-fields-continued-fields-smoke1"></a>
#### `public Puff smoke1`

Primary smoke puff effect for explosion atmosphere. Creates a single smoke cloud
 positioned randomly within 60% of the blast radius with a short delay (0-0.2s) and
 spreads outward at 3x the explosion range for dramatic smoke coverage.

---

<a id="combat--damage-fields-continued-fields-smoke2"></a>
#### `public Puff smoke2`

Secondary smoke puff effect for explosion atmosphere. Spawns with longer delay
 (0-0.5s) than smoke1 and uses directional velocity to spread in a specific
 direction, creating asymmetric smoke patterns for visual variety.

---
