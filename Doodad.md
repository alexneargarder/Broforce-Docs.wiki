# Doodad

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [FlipXRandom](#unity-lifecycle--setup-methods-flipxrandom)
    - [OnDestroy](#unity-lifecycle--setup-methods-ondestroy)
    - [SetupFirstFrame](#unity-lifecycle--setup-methods-setupfirstframe)
    - [Start](#unity-lifecycle--setup-methods-start)
    - [Update](#unity-lifecycle--setup-methods-update)
  - [Fields](#unity-lifecycle--setup-fields)
    - [firstFrame](#unity-lifecycle--setup-fields-firstframe)
    - [flipCount](#unity-lifecycle--setup-fields-flipcount)
    - [flipToClosestSurface](#unity-lifecycle--setup-fields-fliptoclosestsurface)
    - [flipXRandom](#unity-lifecycle--setup-fields-flipxrandom)
    - [initialXY](#unity-lifecycle--setup-fields-initialxy)
    - [rotate90](#unity-lifecycle--setup-fields-rotate90)
    - [unparentSelf](#unity-lifecycle--setup-fields-unparentself)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [Collapse](#combat--damage-methods-collapse)
    - [CollapseDelayed](#combat--damage-methods-collapsedelayed)
    - [Damage](#combat--damage-methods-damage)
    - [DamageEffects](#combat--damage-methods-damageeffects)
    - [DamageOptional](#combat--damage-methods-damageoptional)
    - [Death](#combat--damage-methods-death)
    - [DropGibs](#combat--damage-methods-dropgibs)
  - [Fields](#combat--damage-fields)
    - [alwaysDropGibs](#combat--damage-fields-alwaysdropgibs)
    - [CanBeDamagedByMooks](#combat--damage-fields-canbedamagedbymooks)
    - [collapseDelay](#combat--damage-fields-collapsedelay)
    - [createWholeGib](#combat--damage-fields-createwholegib)
    - [damageDelay](#combat--damage-fields-damagedelay)
    - [damageGreaterStateMaterial](#combat--damage-fields-damagegreaterstatematerial)
    - [damageStateMaterial](#combat--damage-fields-damagestatematerial)
    - [damageStateSpriteOffset](#combat--damage-fields-damagestatespriteoffset)
    - [disableOnDeath](#combat--damage-fields-disableondeath)
    - [explodeGibsFromHolder](#combat--damage-fields-explodegibsfromholder)
    - [gibHolderIsChild](#combat--damage-fields-gibholderischild)
    - [gibHolderPrefab](#combat--damage-fields-gibholderprefab)
    - [gibs](#combat--damage-fields-gibs)
    - [GibsHaveBeenDropped](#combat--damage-fields-gibshavebeendropped)
    - [gibsType](#combat--damage-fields-gibstype)
    - [immuneToHeroDamage](#combat--damage-fields-immunetoherodamage)
    - [isDamageable](#combat--damage-fields-isdamageable)
    - [isDead](#combat--damage-fields-isdead)
    - [lastDamageObject](#combat--damage-fields-lastdamageobject)
    - [lastDamageTime](#combat--damage-fields-lastdamagetime)
    - [skeletonMaterial](#combat--damage-fields-skeletonmaterial)
- [Position & Physics](#position--physics)
  - [Properties](#position--physics-properties)
    - [centerX](#position--physics-properties-centerx)
    - [centerY](#position--physics-properties-centery)
    - [groundLayer](#position--physics-properties-groundlayer)
  - [Fields](#position--physics-fields)
    - [collumn](#position--physics-fields-collumn)
    - [height](#position--physics-fields-height)
    - [isImpenetrable](#position--physics-fields-isimpenetrable)
    - [offsetX](#position--physics-fields-offsetx)
    - [offsetY](#position--physics-fields-offsety)
    - [row](#position--physics-fields-row)
    - [width](#position--physics-fields-width)
- [Environmental Interaction](#environmental-interaction)
  - [Methods](#environmental-interaction-methods)
    - [ApplyForce](#environmental-interaction-methods-applyforce)
    - [ApplyForce](#environmental-interaction-methods-applyforce)
    - [ApplyForce](#environmental-interaction-methods-applyforce)
    - [ApplyForce](#environmental-interaction-methods-applyforce)
    - [AttachDoodadToGround](#environmental-interaction-methods-attachdoodadtoground)
    - [AttachDownwards](#environmental-interaction-methods-attachdownwards)
    - [AttachSideways](#environmental-interaction-methods-attachsideways)
    - [AttachUpwards](#environmental-interaction-methods-attachupwards)
    - [IsPointInRange](#environmental-interaction-methods-ispointinrange)
    - [ShakeEffects](#environmental-interaction-methods-shakeeffects)
    - [TouchGrass](#environmental-interaction-methods-touchgrass)
  - [Fields](#environmental-interaction-fields)
    - [attachedToBlock](#environmental-interaction-fields-attachedtoblock)
    - [attachedToSideBlock](#environmental-interaction-fields-attachedtosideblock)
    - [attachToGroundNoMatterHowFarDownItIs](#environmental-interaction-fields-attachtogroundnomatterhowfardownitis)
    - [attachToSides](#environmental-interaction-fields-attachtosides)
    - [attachToTopAsWell](#environmental-interaction-fields-attachtotopaswell)
    - [attatchToTerrain](#environmental-interaction-fields-attatchtoterrain)
    - [destroyAttachedBlockOnCollapse](#environmental-interaction-fields-destroyattachedblockoncollapse)
    - [groundHit](#environmental-interaction-fields-groundhit)
    - [otherConnectedDoodads](#environmental-interaction-fields-otherconnecteddoodads)
- [Status Effects](#status-effects)
  - [Methods](#status-effects-methods)
    - [Bloody](#status-effects-methods-bloody)
    - [Bloody](#status-effects-methods-bloody)
    - [ForceBloody](#status-effects-methods-forcebloody)
  - [Fields](#status-effects-fields)
    - [bloodyMaterial](#status-effects-fields-bloodymaterial)
    - [canBloody](#status-effects-fields-canbloody)
    - [isScorched](#status-effects-fields-isscorched)
    - [onlyBloodyFromGround](#status-effects-fields-onlybloodyfromground)
- [Audio System](#audio-system)
  - [Fields](#audio-system-fields)
    - [soundHolder](#audio-system-fields-soundholder)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [SubMergesUnit](#helper--utility-methods-submergesunit)
  - [Fields](#helper--utility-fields)
    - [doodadType](#helper--utility-fields-doodadtype)
    - [isJiggly](#helper--utility-fields-isjiggly)
    - [unitsCanHideBehind](#helper--utility-fields-unitscanhidebehind)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### `protected virtual void Awake()`

Initializes the doodad's rotation based on configuration settings. If rotate90 is
 enabled, rotates the doodad 90 degrees. If flipToClosestSurface is enabled, performs
 raycasts to find the nearest surface and orients the doodad towards it, checking
 both downward and upward directions to ensure proper surface attachment.

---

<a id="unity-lifecycle--setup-methods-flipxrandom"></a>
#### `protected virtual void FlipXRandom()`

Applies alternating horizontal flipping to doodads for visual variety. Uses a static
 counter to ensure each doodad flips differently, creating a pattern where every
 other doodad is flipped horizontally.

---

<a id="unity-lifecycle--setup-methods-ondestroy"></a>
#### `protected override void OnDestroy()`

Cleanup method called when the doodad is destroyed. When in edit mode, recursively
 destroys all connected doodads to ensure proper cleanup of multi-part doodad
 structures. Calls base class OnDestroy for standard cleanup.

---

<a id="unity-lifecycle--setup-methods-setupfirstframe"></a>
#### `protected virtual void SetupFirstFrame()`

Called on the first Update frame to perform additional setup that requires the game
 to be running. Primarily handles terrain attachment by calling AttachDoodadToGround
 if attatchToTerrain is enabled.

---

<a id="unity-lifecycle--setup-methods-start"></a>
#### `protected virtual void Start()`

Performs initial setup including unparenting from other doodads, setting map grid
 position, initializing sprite offsets, registering with various Map systems
 (destroyable doodads, decal system, grass/blood effects), and applying random X
 flipping if configured. Also stores initial position and sets up health values.

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### `protected virtual void Update()`

Updates the doodad state each frame. Handles delayed collapse timing by counting
 down collapseDelay and triggering Collapse when it reaches zero. On the first frame
 after Start, calls SetupFirstFrame to perform additional initialization.

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-firstframe"></a>
#### `protected bool firstFrame = true`

Tracks whether the first frame setup has been completed. Used to delay
 initialization tasks like terrain attachment until after Start() has finished and
 the game is not in edit mode. Reset to false after SetupFirstFrame() is called.

---

<a id="unity-lifecycle--setup-fields-flipcount"></a>
#### `protected static int flipCount`

Static counter used with flipXRandom to determine flip state. Incremented for each
 doodad that uses flipXRandom, with even values resulting in normal orientation and
 odd values resulting in X-axis mirroring.

---

<a id="unity-lifecycle--setup-fields-fliptoclosestsurface"></a>
#### `public bool flipToClosestSurface`

Automatically orients the doodad to the nearest surface during Awake. Performs
 raycasts downward and if no ground is found within 16 units, flips 180 degrees and
 tries again, ensuring the doodad points toward solid terrain.

---

<a id="unity-lifecycle--setup-fields-flipxrandom"></a>
#### `public bool flipXRandom`

Randomly flips the doodad horizontally during Start initialization. Uses a static
 counter to alternate between normal and flipped states, providing visual variety by
 mirroring every other instance along the X-axis.

---

<a id="unity-lifecycle--setup-fields-initialxy"></a>
#### `protected Vector2 initialXY = default(Vector2)`

Stores the doodad's starting position set during Start initialization. Preserves the
 original X and Y coordinates before any movement or physics updates, useful for
 reset functionality or position-based calculations.

---

<a id="unity-lifecycle--setup-fields-rotate90"></a>
#### `public bool rotate90`

When enabled, rotates the doodad 90 degrees clockwise around the Z-axis during
 Awake. Applied before any flipToClosestSurface calculations, useful for objects that
 need to be oriented differently from their default rotation.

---

<a id="unity-lifecycle--setup-fields-unparentself"></a>
#### `public bool unparentSelf`

Detaches this doodad from its parent during Start while maintaining connections.
 When the parent is also a Doodad, adds both to each other's otherConnectedDoodads
 lists before reparenting to the grandparent, preserving logical relationships while
 changing hierarchy.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-collapse"></a>
#### `public virtual void Collapse()`

Triggers the collapse/destruction sequence for this doodad. Marks as collapsed,
 notifies connected systems, triggers chain anchor collapse if present, drops gibs,
 deactivates if configured, removes from map registries, propagates collapse to
 connected doodads with delay, forces attached block collapse if configured, and arms
 any attached tortured villagers. Synchronized across network.

---

<a id="combat--damage-methods-collapsedelayed"></a>
#### `protected void CollapseDelayed(float delay)`

Schedules this doodad to collapse after a specified delay. Sets the internal
 collapseDelay timer which is counted down in Update until collapse is triggered.
 Used for chain reaction collapses between connected doodads.

**Parameters:**
- **float delay**: Time in seconds before the collapse occurs

---

<a id="combat--damage-methods-damage"></a>
#### `public virtual bool Damage(DamageObject damageObject)`

Virtual method for applying damage to the doodad. Base implementation always returns
 false, indicating damage was not processed. Derived classes should override to
 implement specific damage behavior.

**Parameters:**
- **DamageObject damageObject**: The damage information including force and damage amount

**Returns:**
- `bool`: Always returns false in base implementation

---

<a id="combat--damage-methods-damageeffects"></a>
#### `protected void DamageEffects(float xForce, float yForce)`

Creates visual and audio effects when the doodad takes damage. Plays defend sounds
 if available and creates leaf burst effects for tree/bush type doodads. The leaf
 effects are influenced by the damage force parameters to create directional particle
 movement.

**Parameters:**
- **float xForce**: Horizontal force component from the damage source
- **float yForce**: Vertical force component from the damage source

---

<a id="combat--damage-methods-damageoptional"></a>
#### `public virtual bool DamageOptional(DamageObject damageObject, ref bool showBulletHit)`

Handles damage application with visual state changes based on health thresholds.
 Applies damage if sufficient time has passed since last damage, updates material to
 show damage states (normal damage at >50% health, greater damage at <=50%),
 triggers death when health depleted, and provides damage effects feedback. The ref
 parameter indicates whether bullet hit effects should be shown.

**Parameters:**
- **DamageObject damageObject**: The damage information including force and damage amount
- **ref bool showBulletHit**: Output parameter set to true when visual damage feedback should be shown

**Returns:**
- `bool`: True if the doodad was destroyed by this damage

---

<a id="combat--damage-methods-death"></a>
#### `public virtual void Death()`

Handles the complete destruction of the doodad. If skeleton material is available,
 changes to skeleton appearance and removes from destroyable list. Otherwise triggers
 collapse and optionally kills attached gibs based on alwaysDropGibs setting. Plays
 death sounds and creates final visual effects for trees/bushes. Registers with death
 tracking system.

---

<a id="combat--damage-methods-dropgibs"></a>
#### `protected virtual void DropGibs()`

Spawns gib particles and debris when the doodad is destroyed. Activates
 pre-configured gib objects, creates dynamic gibs from gibHolderPrefab with physics
 based on last damage force, handles special cases for grass/scorched states, and can
 create a whole doodad gib if configured. Ensures gibs are only dropped once per
 destruction.

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-alwaysdropgibs"></a>
#### `public bool alwaysDropGibs`

Forces gibs to always spawn when the doodad dies, overriding the default behavior.
 When false, non-skeleton deaths prevent gib array elements from spawning by calling
 Death() on each gib piece instead of dropping them.

---

<a id="combat--damage-fields-canbedamagedbymooks"></a>
#### `public bool CanBeDamagedByMooks`

Controls whether enemy units (mooks) can damage this doodad. When false, only player
 attacks can damage it.

---

<a id="combat--damage-fields-collapsedelay"></a>
#### `private float collapseDelay = -1f`

Time in seconds before the doodad collapses after CollapseDelayed is called.
 Decremented each Update frame and triggers Collapse when it reaches zero. Default -1
 indicates no delayed collapse is scheduled.

---

<a id="combat--damage-fields-createwholegib"></a>
#### `public bool createWholeGib`

When true, spawns the entire gib holder prefab as a single entity rather than
 individual pieces. Used for doodads that should break into one large chunk.

---

<a id="combat--damage-fields-damagedelay"></a>
#### `public float damageDelay = 0.33f`

Minimum time in seconds between damage applications. Prevents rapid damage from
 instantly destroying the doodad. Default is 0.33 seconds.

---

<a id="combat--damage-fields-damagegreaterstatematerial"></a>
#### `public Material damageGreaterStateMaterial`

Material applied when health drops to 50% or below. Provides visual feedback for
 heavy damage. If null, damageStateMaterial is used for all damage levels.

---

<a id="combat--damage-fields-damagestatematerial"></a>
#### `public Material damageStateMaterial`

Material applied to the doodad when health drops below maximum but above 50%.
 Provides visual feedback for light damage.

---

<a id="combat--damage-fields-damagestatespriteoffset"></a>
#### `public int damageStateSpriteOffset = -1`

Sprite frame offset applied when the doodad enters a damaged state. Set to -1 to
 disable sprite-based damage visualization.

---

<a id="combat--damage-fields-disableondeath"></a>
#### `public bool disableOnDeath = true`

Controls whether the GameObject is deactivated when the doodad collapses or dies.
 When true (default), the doodad's GameObject is set to inactive after collapse. Set
 to false for doodads that should remain visible after destruction.

---

<a id="combat--damage-fields-explodegibsfromholder"></a>
#### `public bool explodeGibsFromHolder`

When gibHolderIsChild is true, determines if gibs explode outward from the holder's
 position. Uses ExplodeFromPoint on the gibHolderPrefab with current velocities,
 otherwise uses CreateGibsFromNestedGibHolder for standard nested spawning.

---

<a id="combat--damage-fields-gibholderischild"></a>
#### `public bool gibHolderIsChild`

Determines how gibHolderPrefab is spawned. When true, treats it as a nested child
 holder and either explodes from position or creates nested gibs. When false, uses
 standard EffectsController.CreateGibs spawning with applied forces.

---

<a id="combat--damage-fields-gibholderprefab"></a>
#### `public GibHolder gibHolderPrefab`

Prefab containing additional gib pieces to spawn when the doodad is destroyed.
 Spawned during DropGibs based on gibHolderIsChild and explodeGibsFromHolder
 settings, with forces applied based on lastDamageObject if available.

---

<a id="combat--damage-fields-gibs"></a>
#### `public DoodadPiece[] gibs`

Array of doodad pieces that are spawned when this doodad is destroyed. These pieces
 become active and detach from the parent when the doodad collapses or dies.

---

<a id="combat--damage-fields-gibshavebeendropped"></a>
#### `protected bool GibsHaveBeenDropped`

Tracks whether gibs have already been spawned from this doodad to prevent duplicate
 gib creation. Set to true in DropGibs() to ensure gibs are only dropped once, even
 if multiple damage or death events occur.

---

<a id="combat--damage-fields-gibstype"></a>
#### `public DoodadGibsType gibsType`

Defines the visual and audio type of gibs spawned when destroyed. Determines
 particle effects, sounds, and visual appearance of debris (e.g., wood splinters,
 metal shards, leaves).

---

<a id="combat--damage-fields-immunetoherodamage"></a>
#### `public bool immuneToHeroDamage`

Makes the doodad immune to damage from player characters. Used for doodads that
 should only be damaged by specific sources or events.

---

<a id="combat--damage-fields-isdamageable"></a>
#### `public bool isDamageable`

Determines if this doodad can take damage from attacks. When false, the doodad is
 indestructible and ignores all damage events.

---

<a id="combat--damage-fields-isdead"></a>
#### `public bool isDead`

Tracks whether this doodad has been killed. Set to true by the Death method and
 prevents multiple death processing. Also checked by SubMergesUnit to determine if
 the doodad still provides visual obstruction for units.

---

<a id="combat--damage-fields-lastdamageobject"></a>
#### `public DamageObject lastDamageObject`

Stores the most recent DamageObject that affected this doodad. Used to determine
 force direction and magnitude for gib spawning, damage effects, and death
 animations. Updated by DamageOptional method before processing damage.

---

<a id="combat--damage-fields-lastdamagetime"></a>
#### `protected float lastDamageTime`

Tracks the time of the last damage event for damage rate limiting. Compared against
 Time.time with damageDelay to prevent damage from being applied too frequently.
 Updated when damage is successfully applied in DamageOptional.

---

<a id="combat--damage-fields-skeletonmaterial"></a>
#### `public Material skeletonMaterial`

Material applied upon death to show a skeletal or destroyed state. When set, the
 doodad remains visible as a skeleton instead of collapsing.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-properties"></a>
### Properties

<a id="position--physics-properties-centerx"></a>
#### `public float centerX { get; set; }`

Gets the horizontal center position of this doodad in world coordinates. Calculated
 as the base X position plus the sprite offset, providing the actual visual center of
 the doodad for collision detection and positioning purposes.

---

<a id="position--physics-properties-centery"></a>
#### `public float centerY { get; set; }`

Gets the vertical center position of this doodad in world coordinates. Calculated as
 the base Y position plus the sprite offset, providing the actual visual center of
 the doodad for collision detection and positioning purposes.

---

<a id="position--physics-properties-groundlayer"></a>
#### `protected LayerMask groundLayer { get; set; }`

Gets the ground layer mask used for terrain collision detection. This protected
 property provides access to Map.groundLayer, which is used for raycasting and
 physics queries when attaching doodads to terrain.

---

<a id="position--physics-fields"></a>
### Fields

<a id="position--physics-fields-collumn"></a>
#### `public int collumn`

Grid column position of the doodad in the map's terrain system. Set during
 initialization based on the doodad's world position.

---

<a id="position--physics-fields-height"></a>
#### `public float height = 16f`

Height of the doodad in world units, used for collision detection and effect
 spawning. Default is 16 units (one grid cell).

---

<a id="position--physics-fields-isimpenetrable"></a>
#### `public bool isImpenetrable`

Determines if units can pass through this doodad. When true, the doodad blocks
 movement like solid terrain.

---

<a id="position--physics-fields-offsetx"></a>
#### `protected float offsetX`

Horizontal offset applied to the doodad's visual position relative to its transform
 position. Used for precise visual alignment.

---

<a id="position--physics-fields-offsety"></a>
#### `protected float offsetY`

Vertical offset applied to the doodad's visual position relative to its transform
 position. Used for precise visual alignment.

---

<a id="position--physics-fields-row"></a>
#### `public int row`

Grid row position of the doodad in the map's terrain system. Set during
 initialization based on the doodad's world position.

---

<a id="position--physics-fields-width"></a>
#### `public float width = 16f`

Width of the doodad in world units, used for collision detection and effect
 spawning. Default is 16 units (one grid cell).

---

<a id="environmental-interaction"></a>
## Environmental Interaction

<a id="environmental-interaction-methods"></a>
### Methods

<a id="environmental-interaction-methods-applyforce"></a>
#### `public virtual void ApplyForce(float _x, float _y, float _xI, float _yI)`

Applies force effects to the doodad from a specific position. Base implementation
 does nothing, allowing derived classes to implement custom force reactions.

**Parameters:**
- **float _x**: X position where the force originates
- **float _y**: Y position where the force originates
- **float _xI**: Horizontal force intensity to apply
- **float _yI**: Vertical force intensity to apply

---

<a id="environmental-interaction-methods-applyforce"></a>
#### `public virtual void ApplyForce(float _x, float _y, float _xI, float _yI, float forceM)`

Applies force effects with interpolation between the force origin and doodad
 position. Used by grass doodads to create realistic force propagation effects.

**Parameters:**
- **float _x**: X position where the force originates
- **float _y**: Y position where the force originates
- **float _xI**: Horizontal force intensity to apply
- **float _yI**: Vertical force intensity to apply
- **float forceM**: Force multiplier for interpolation between origin and doodad position (0-1)

---

<a id="environmental-interaction-methods-applyforce"></a>
#### `public virtual void ApplyForce(float _xI, float _yI, float force)`

Applies directional force with a specific intensity multiplier. Commonly used for
 wind and explosion effects on vegetation.

**Parameters:**
- **float _xI**: Horizontal force direction component
- **float _yI**: Vertical force direction component
- **float force**: Force intensity multiplier applied to the direction vector

---

<a id="environmental-interaction-methods-applyforce"></a>
#### `public virtual void ApplyForce(float xI)`

Applies horizontal-only force effects. Used for simple sideways force applications
 like wind effects.

**Parameters:**
- **float xI**: Horizontal force intensity to apply

---

<a id="environmental-interaction-methods-attachdoodadtoground"></a>
#### `protected virtual void AttachDoodadToGround()`

Coordinates the attachment of this doodad to surrounding terrain. Based on
 configuration, calls AttachSideways if attachToSides is enabled, AttachUpwards if
 attachToTopAsWell is enabled, and always calls AttachDownwards for ground
 attachment.

---

<a id="environmental-interaction-methods-attachdownwards"></a>
#### `protected virtual void AttachDownwards()`

Attempts to attach this doodad to terrain below it. Uses either 48 units or infinite
 distance based on attachToGroundNoMatterHowFarDownItIs setting. If a Block is found
 below, stores the reference in attachedToBlock and calls its AttachMe method to
 establish the connection.

---

<a id="environmental-interaction-methods-attachsideways"></a>
#### `protected virtual void AttachSideways()`

Attempts to attach this doodad to terrain on either side. Performs raycasts left and
 right to find blocks within 14 units. If a Block component is found, directly calls
 its AttachMe method and stores the reference in attachedToSideBlock. Otherwise sends
 an "AttachMe" message to the collider for other attachable types.

---

<a id="environmental-interaction-methods-attachupwards"></a>
#### `protected virtual void AttachUpwards()`

Attempts to attach this doodad to terrain above it. Performs an upward raycast to
 find ground within 14 units and sends an "AttachMe" message to any collider found,
 establishing a connection with blocks or other attachable objects above.

---

<a id="environmental-interaction-methods-ispointinrange"></a>
#### `public bool IsPointInRange(float x, float y, float range)`

Checks if a given point is within range of this doodad's bounds. Uses fast absolute
 value comparisons to determine if the point falls within the doodad's width and
 height extended by the specified range value. Used by Map systems for spatial
 queries.

**Parameters:**
- **float x**: The X coordinate of the point to check
- **float y**: The Y coordinate of the point to check
- **float range**: Additional range to extend the doodad's bounds for the check

**Returns:**
- `bool`: True if the point is within the extended bounds of the doodad

---

<a id="environmental-interaction-methods-shakeeffects"></a>
#### `public virtual void ShakeEffects(float xI, float yI)`

Creates shake-based visual effects without applying actual physics forces. Used by
 grass doodads to spawn leaf particles during earthquakes or impacts.

**Parameters:**
- **float xI**: Horizontal shake intensity for effect generation
- **float yI**: Vertical shake intensity for effect generation

---

<a id="environmental-interaction-methods-touchgrass"></a>
#### `public virtual void TouchGrass(int playerNum)`

Handles interaction when a player touches grass-type doodads. Base implementation
 does nothing, allowing grass doodads to implement custom reactions.

**Parameters:**
- **int playerNum**: Player number (0-3) that touched the grass

---

<a id="environmental-interaction-fields"></a>
### Fields

<a id="environmental-interaction-fields-attachedtoblock"></a>
#### `public Block attachedToBlock`

Reference to the terrain Block this doodad is attached to below. Set during the
 AttachDownwards process when a ground block is found via raycasting. Used to
 establish parent-child relationships and can trigger block collapse when
 destroyAttachedBlockOnCollapse is enabled.

---

<a id="environmental-interaction-fields-attachedtosideblock"></a>
#### `public Block attachedToSideBlock`

Reference to the terrain Block this doodad is attached to on either side. Set during
 the AttachSideways process when a side block is found via left or right raycasting.
 Maintains the sideways attachment relationship for wall-mounted doodads.

---

<a id="environmental-interaction-fields-attachtogroundnomatterhowfardownitis"></a>
#### `public bool attachToGroundNoMatterHowFarDownItIs`

When true, removes the maximum distance limit for downward terrain attachment
 raycasts. Normal attachment is limited to 48 units, but this flag allows attachment
 to ground at any distance below. Useful for hanging objects or decorations that need
 to connect to terrain far below their spawn position.

---

<a id="environmental-interaction-fields-attachtosides"></a>
#### `public bool attachToSides`

When true, the doodad will attempt to attach to terrain blocks on its left and right
 sides during first frame setup. Used in conjunction with attatchToTerrain to create
 multi-directional terrain attachment. The attachment is performed via
 AttachSideways() method.

---

<a id="environmental-interaction-fields-attachtotopaswell"></a>
#### `public bool attachToTopAsWell`

When enabled along with attatchToTerrain, allows the doodad to attach to terrain
 above it as well as below. Uses raycasting upward to find and attach to overhead
 blocks, useful for hanging objects or ceiling-mounted doodads.

---

<a id="environmental-interaction-fields-attatchtoterrain"></a>
#### `public bool attatchToTerrain = true`

Enables automatic terrain attachment during first frame setup. When true, the doodad
 will attach itself to nearby terrain blocks in multiple directions based on other
 attachment settings. Default is true. Note: Field name contains typo "attatch"
 instead of "attach".

---

<a id="environmental-interaction-fields-destroyattachedblockoncollapse"></a>
#### `public bool destroyAttachedBlockOnCollapse`

When enabled, causes the attached terrain block to collapse when this doodad
 collapses. If attachedToBlock is set, calls CollapseForced() on it during the
 doodad's Collapse method, creating chain destruction effects.

---

<a id="environmental-interaction-fields-groundhit"></a>
#### `protected RaycastHit groundHit`

Stores the RaycastHit result from terrain attachment raycasts. Used by attachment
 methods (AttachUpwards, AttachSideways, AttachDownwards) to get collision
 information and send attachment messages to hit objects.

---

<a id="environmental-interaction-fields-otherconnecteddoodads"></a>
#### `public List<Doodad> otherConnectedDoodads = new List<Doodad>()`

List of other doodads that are connected to this one. When this doodad collapses or
 is destroyed, connected doodads will also collapse after a delay, creating chain
 reaction destruction effects. Populated during Start() when unparenting from parent
 doodads.

---

<a id="status-effects"></a>
## Status Effects

<a id="status-effects-methods"></a>
### Methods

<a id="status-effects-methods-bloody"></a>
#### `public virtual void Bloody()`

Applies blood effects to the doodad if it's configured to show blood and hasn't
 already been bloodied. Changes the material to bloodyMaterial, removes the doodad
 from the decal system, and marks it as no longer able to receive blood effects.
 Respects onlyBloodyFromGround setting.

---

<a id="status-effects-methods-bloody"></a>
#### `public virtual void Bloody(DecalInfo decal)`

Applies blood effects based on ground decal information. Only processes blood if
 onlyBloodyFromGround is true and the decal position falls within the doodad's
 horizontal bounds. Changes material and updates blood state similar to the
 parameterless Bloody method.

**Parameters:**
- **DecalInfo decal**: Information about the ground decal including its position

---

<a id="status-effects-methods-forcebloody"></a>
#### `public void ForceBloody()`

Immediately applies blood effects to the doodad by changing its material to the
 configured bloodyMaterial. Unlike Bloody(), this method bypasses all checks and
 forces the blood effect regardless of configuration settings.

---

<a id="status-effects-fields"></a>
### Fields

<a id="status-effects-fields-bloodymaterial"></a>
#### `public Material bloodyMaterial`

The material to apply when the doodad becomes bloodied. This material replaces the
 current renderer's material when blood effects are applied through either the
 Bloody() or ForceBloody() methods, giving the doodad a bloodied appearance.

---

<a id="status-effects-fields-canbloody"></a>
#### `public bool canBloody`

Controls whether blood effects can be applied to this doodad. When true, the doodad
 can display blood splatter when units are killed nearby.

---

<a id="status-effects-fields-isscorched"></a>
#### `protected bool isScorched`

Indicates whether the doodad has been scorched or burned. When true, prevents gib
 spawning from gibHolderPrefab for DoodadGrass types in the DropGibs method,
 representing destroyed vegetation that shouldn't produce normal debris.

---

<a id="status-effects-fields-onlybloodyfromground"></a>
#### `public bool onlyBloodyFromGround`

Determines if blood effects can only be applied from ground-based decals. When true,
 the doodad will only become bloody if a DecalInfo ground blood effect overlaps with
 its horizontal bounds. When false, blood can be applied through the general Bloody()
 method.

---

<a id="audio-system"></a>
## Audio System

<a id="audio-system-fields"></a>
### Fields

<a id="audio-system-fields-soundholder"></a>
#### `public SoundHolder soundHolder`

Reference to a SoundHolder component containing audio clips for various doodad
 events. Used to play defendSounds during damage effects and deathSounds when the
 doodad is destroyed. Allows audio customization per doodad type.

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-submergesunit"></a>
#### `public virtual bool SubMergesUnit()`

Determines whether this doodad should submerge or obscure units that overlap with
 it. Returns true if the doodad is not dead, allowing alive doodads to provide visual
 cover or submersion effects for units.

**Returns:**
- `bool`: True if units can be submerged/obscured by this doodad, false if the doodad is dead

---

<a id="helper--utility-fields"></a>
### Fields

<a id="helper--utility-fields-doodadtype"></a>
#### `public DoodadType doodadType`

Categorizes this doodad using the DoodadType enumeration. Used for type-specific
 behavior like spawning leaf effects for Tree and TreeBushes types during damage and
 death. Also used by map generation and editor systems for doodad classification.

---

<a id="helper--utility-fields-isjiggly"></a>
#### `public bool isJiggly`

Marks this doodad as a jiggly object (typically grass or vegetation) that responds
 to forces and movements. When true, the doodad is registered with
 Map.RegisterGrassAndBlood() during Start() and unregistered during Collapse(),
 enabling physics-based animations.

---

<a id="helper--utility-fields-unitscanhidebehind"></a>
#### `public bool unitsCanHideBehind`

Indicates whether units can use this doodad for cover or hiding. While not actively
 used in the codebase, this flag is intended to mark doodads that provide visual or
 tactical cover for units.

---
