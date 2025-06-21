# FallingBlock

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [FirstFrame](#unity-lifecycle--setup-methods-firstframe)
    - [HideSurroundingDecorations](#unity-lifecycle--setup-methods-hidesurroundingdecorations)
    - [ResetBlock](#unity-lifecycle--setup-methods-resetblock)
    - [SetupBlock](#unity-lifecycle--setup-methods-setupblock)
    - [SetupBlockAtStart](#unity-lifecycle--setup-methods-setupblockatstart)
    - [ShouldEnable](#unity-lifecycle--setup-methods-shouldenable)
    - [Update](#unity-lifecycle--setup-methods-update)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [DamageInternal](#combat--damage-methods-damageinternal)
    - [HitUnits](#combat--damage-methods-hitunits)
  - [Fields](#combat--damage-fields)
    - [bounceDamage](#combat--damage-fields-bouncedamage)
    - [collapseHealthPoint](#combat--damage-fields-collapsehealthpoint)
    - [landDamage](#combat--damage-fields-landdamage)
    - [otherShrpnelPrefab](#combat--damage-fields-othershrpnelprefab)
    - [shakeAmountOnLand](#combat--damage-fields-shakeamountonland)
- [Position & Physics](#position--physics)
  - [Methods](#position--physics-methods)
    - [Bounce](#position--physics-methods-bounce)
    - [ClampToBounds](#position--physics-methods-clamptobounds)
    - [ClampToCeiling](#position--physics-methods-clamptoceiling)
    - [ClampToGround](#position--physics-methods-clamptoground)
    - [ClampToWalls](#position--physics-methods-clamptowalls)
    - [ClearBlock](#position--physics-methods-clearblock)
    - [FinishRoll](#position--physics-methods-finishroll)
    - [GetExtraFallSpeed](#position--physics-methods-getextrafallspeed)
    - [Land](#position--physics-methods-land)
    - [RollOverRPC](#position--physics-methods-rolloverrpc)
    - [SetPosition](#position--physics-methods-setposition)
    - [SetRotation](#position--physics-methods-setrotation)
    - [SetRotation](#position--physics-methods-setrotation)
    - [SetSpeed](#position--physics-methods-setspeed)
    - [Settle](#position--physics-methods-settle)
    - [SettleBlockAfterRoll](#position--physics-methods-settleblockafterroll)
    - [SetVerticalShakePosition](#position--physics-methods-setverticalshakeposition)
    - [StartFalling](#position--physics-methods-startfalling)
  - [Properties](#position--physics-properties)
    - [Rotation](#position--physics-properties-rotation)
  - [Fields](#position--physics-fields)
    - [bounceThreshold](#position--physics-fields-bouncethreshold)
    - [forceRequiredToRoll](#position--physics-fields-forcerequiredtoroll)
    - [halfHeight](#position--physics-fields-halfheight)
    - [maxFallSpeed](#position--physics-fields-maxfallspeed)
    - [minSpinAmount](#position--physics-fields-minspinamount)
    - [parentedToTransform](#position--physics-fields-parentedtotransform)
    - [parentedToTransformLastPosition](#position--physics-fields-parentedtotransformlastposition)
    - [pixelHeight](#position--physics-fields-pixelheight)
    - [rollingPivot](#position--physics-fields-rollingpivot)
    - [spinAmount](#position--physics-fields-spinamount)
    - [startY](#position--physics-fields-starty)
    - [xFallingSpeed](#position--physics-fields-xfallingspeed)
    - [yFallingSpeed](#position--physics-fields-yfallingspeed)
    - [zAngle](#position--physics-fields-zangle)
    - [zAngleI](#position--physics-fields-zanglei)
    - [zAngleTarget](#position--physics-fields-zangletarget)
    - [zOffset](#position--physics-fields-zoffset)
- [Environmental Interaction](#environmental-interaction)
  - [Methods](#environmental-interaction-methods)
    - [AssignBlockToMap](#environmental-interaction-methods-assignblocktomap)
    - [CollapseSurroundingBackgroundBlocks](#environmental-interaction-methods-collapsesurroundingbackgroundblocks)
    - [CollapseSurroundingBlocksOnFall](#environmental-interaction-methods-collapsesurroundingblocksonfall)
    - [CrumbleBridge](#environmental-interaction-methods-crumblebridge)
    - [CrumbleSurroundingBridges](#environmental-interaction-methods-crumblesurroundingbridges)
    - [DelayedCollapseAbove](#environmental-interaction-methods-delayedcollapseabove)
    - [InformSurroundingBlocksOfCollapse](#environmental-interaction-methods-informsurroundingblocksofcollapse)
    - [RollOnToUnits](#environmental-interaction-methods-rollontounits)
    - [StepOn](#environmental-interaction-methods-stepon)
    - [StepOn](#environmental-interaction-methods-stepon)
    - [StepOnBlock](#environmental-interaction-methods-steponblock)
    - [StepOnBlockForced](#environmental-interaction-methods-steponblockforced)
    - [StepOnBlockImmediate](#environmental-interaction-methods-steponblockimmediate)
    - [SupportedByDoodad](#environmental-interaction-methods-supportedbydoodad)
  - [Fields](#environmental-interaction-fields)
    - [chainAttachmentSupport](#environmental-interaction-fields-chainattachmentsupport)
    - [collapseBackgroundBlocks](#environmental-interaction-fields-collapsebackgroundblocks)
- [State & Behavior](#state--behavior)
  - [Methods](#state--behavior-methods)
    - [AboutToHitFloor](#state--behavior-methods-abouttohitfloor)
    - [AboutToHitWall](#state--behavior-methods-abouttohitwall)
    - [Collapse](#state--behavior-methods-collapse)
    - [CollapseForced](#state--behavior-methods-collapseforced)
    - [DestroyBlockInternal](#state--behavior-methods-destroyblockinternal)
    - [Disturb](#state--behavior-methods-disturb)
    - [IsBelowBlockSolid](#state--behavior-methods-isbelowblocksolid)
    - [IsSolid](#state--behavior-methods-issolid)
    - [NotBroken](#state--behavior-methods-notbroken)
    - [NotRolling](#state--behavior-methods-notrolling)
    - [Push](#state--behavior-methods-push)
    - [RollOver](#state--behavior-methods-rollover)
    - [Rotate](#state--behavior-methods-rotate)
  - [Properties](#state--behavior-properties)
    - [beingPushedByPlayerTimeStamp](#state--behavior-properties-beingpushedbyplayertimestamp)
    - [lastSettleTime](#state--behavior-properties-lastsettletime)
  - [Fields](#state--behavior-fields)
    - [becomeBoulderOnLand](#state--behavior-fields-becomeboulderonland)
    - [beingPushedByPlayer](#state--behavior-fields-beingpushedbyplayer)
    - [bounceOffWalls](#state--behavior-fields-bounceoffwalls)
    - [chainShakeTime](#state--behavior-fields-chainshaketime)
    - [disturbedByImpact](#state--behavior-fields-disturbedbyimpact)
    - [hasCollapsedSurroundingBlocks](#state--behavior-fields-hascollapsedsurroundingblocks)
    - [hideSurroundingDecorationsAtStart](#state--behavior-fields-hidesurroundingdecorationsatstart)
    - [invulnerable](#state--behavior-fields-invulnerable)
    - [invulnerableTime](#state--behavior-fields-invulnerabletime)
    - [isInQuicksand](#state--behavior-fields-isinquicksand)
    - [looseXVelocityOnBounce](#state--behavior-fields-loosexvelocityonbounce)
    - [originalCollumn](#state--behavior-fields-originalcollumn)
    - [originalRow](#state--behavior-fields-originalrow)
    - [originalShakeTime](#state--behavior-fields-originalshaketime)
    - [rollingLeft](#state--behavior-fields-rollingleft)
    - [rollingRight](#state--behavior-fields-rollingright)
    - [setupBlockAtStart](#state--behavior-fields-setupblockatstart)
    - [shakeCounter](#state--behavior-fields-shakecounter)
    - [shakeTime](#state--behavior-fields-shaketime)
    - [shouldHideAttatchments](#state--behavior-fields-shouldhideattatchments)
    - [shouldSpin](#state--behavior-fields-shouldspin)
    - [snapToMap](#state--behavior-fields-snaptomap)
    - [steppedOnBy](#state--behavior-fields-steppedonby)
    - [veryBouncy](#state--behavior-fields-verybouncy)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [CalculateAboveBlock](#helper--utility-methods-calculateaboveblock)
    - [ClearBlockOnRoll](#helper--utility-methods-clearblockonroll)
    - [PlayEffortSound](#helper--utility-methods-playeffortsound)
    - [PlayHitSound](#helper--utility-methods-playhitsound)
    - [PlaySplashSound](#helper--utility-methods-playsplashsound)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-firstframe"></a>
#### `public override void FirstFrame()`

Initializes the falling block on its first frame of existence. Sets up initial
 physics values, rotation angles, shake timers, and stores the original position and
 grid coordinates for later reference. This method ensures proper initialization
 happens only once.

---

<a id="unity-lifecycle--setup-methods-hidesurroundingdecorations"></a>
#### `protected virtual void HideSurroundingDecorations()`

Hides decorative elements on adjacent blocks that would visually conflict with this
 falling block. Uses raycasting to find blocks above and below, then hides their
 bottom and top decorations respectively if the hideSurroundingDecorationsAtStart
 flag is set.

---

<a id="unity-lifecycle--setup-methods-resetblock"></a>
#### `public override void ResetBlock()`

Resets the falling block to its original state when the level is restarted or reset.
 Restores position, rotation, visual state, and all physics properties to their
 initial values. Clears any disturbance or damage states and re-enables the block for
 normal operation.

---

<a id="unity-lifecycle--setup-methods-setupblock"></a>
#### `public override void SetupBlock(int row, int collumn, Block aboveBlock, Block belowBlock)`

Overrides the base block setup to clear the setupBlockAtStart flag and delegate to
 base implementation. Ensures that automatic start setup doesn't occur after manual
 setup has been called.

**Parameters:**
- **int row**: The grid row position
- **int collumn**: The grid column position
- **Block aboveBlock**: Reference to the block above (if any)
- **Block belowBlock**: Reference to the block below (if any)

---

<a id="unity-lifecycle--setup-methods-setupblockatstart"></a>
#### `protected virtual void SetupBlockAtStart()`

Performs initial setup for blocks that need special initialization at level start.
 Updates position from transform, hides surrounding decorations if configured, sets
 up the block in the map grid, and ensures no duplicate blocks exist at the same
 position.

---

<a id="unity-lifecycle--setup-methods-shouldenable"></a>
#### `protected override bool ShouldEnable()`

Determines whether this block should be enabled for updates. Always returns true for
 falling blocks, ensuring they remain active to process physics and interactions even
 when off-screen.

**Returns:**
- `bool`: Always returns true to keep the block active

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### `protected override void Update()`

Main update loop that handles the entire lifecycle of a falling block. Manages
 shaking animations when disturbed, physics-based falling with acceleration and
 collision detection, rolling mechanics when pushed, and various environmental
 interactions like quicksand and wind. Updates position, rotation, and handles state
 transitions throughout the block's existence.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-damageinternal"></a>
#### `public override void DamageInternal(int damage, float xI, float yI)`

Processes damage dealt to the falling block, potentially triggering it to fall.
 Handles different damage thresholds, applies push forces for horizontal impacts, and
 initiates collapse when health drops below the collapse threshold. Prioritizes
 falling for strong downward impacts.

**Parameters:**
- **int damage**: The amount of damage to apply
- **float xI**: The horizontal impact force
- **float yI**: The vertical impact force

---

<a id="combat--damage-methods-hitunits"></a>
#### `protected virtual void HitUnits()`

Damages units and doodads beneath the falling block when it's moving fast enough.
 Applies crushing damage in an area based on the block's velocity, with special
 handling for destructible doodads that can slow the block's fall.

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-bouncedamage"></a>
#### `public int bounceDamage`

Damage dealt to the block itself when it bounces in sandstorm conditions. Only
 applied when the value is greater than 0, representing wear from repeated impacts
 during extended bouncing sequences.

---

<a id="combat--damage-fields-collapsehealthpoint"></a>
#### `public int collapseHealthPoint = -15`

The health threshold below which the block will collapse and be destroyed. When
 health drops to or below this value (default -15), the block enters its destruction
 sequence. Negative values allow the block to take some damage before breaking.

---

<a id="combat--damage-fields-landdamage"></a>
#### `public int landDamage = 1`

The amount of crushing damage dealt to blocks beneath when this block lands after
 falling. Default value of 1 applies minor impact damage to whatever it lands on.

---

<a id="combat--damage-fields-othershrpnelprefab"></a>
#### `public Shrapnel otherShrpnelPrefab`

Optional prefab for creating additional shrapnel effects when the block is
 destroyed. Can be configured to spawn different visual debris for variety.

---

<a id="combat--damage-fields-shakeamountonland"></a>
#### `public float shakeAmountOnLand = 0.2f`

The intensity of camera shake when the block lands or bounces (default 0.2). Higher
 values create more dramatic impact effects, with the shake centered on the block's
 position for proper directional feedback.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-bounce"></a>
#### `protected virtual void Bounce()`

Processes bouncing behavior when the block hits a surface with sufficient velocity.
 Reverses and dampens velocity based on bounce settings, triggers camera shake, plays
 sound effects, and handles special physics for sandstorm conditions or very bouncy
 blocks.

---

<a id="position--physics-methods-clamptobounds"></a>
#### `protected virtual void ClampToBounds(ref float offSetX, ref float offsetY)`

Constrains both horizontal and vertical movement to keep the block within valid
 bounds. Uses raycasting in opposite directions to detect boundaries and adjusts
 movement deltas to prevent clipping through obstacles on any side.

**Parameters:**
- **out float offSetX**: Reference to the horizontal offset, modified if bounds are hit
- **out float offsetY**: Reference to the vertical offset, modified if bounds are hit

---

<a id="position--physics-methods-clamptoceiling"></a>
#### `protected virtual bool ClampToCeiling(ref float yIT)`

Constrains upward movement to prevent the falling block from passing through
 ceilings. Uses raycasting to detect solid obstacles above and adjusts the vertical
 movement delta to stop at the ceiling surface, accounting for the block's
 half-height.

**Parameters:**
- **out float yIT**: Reference to the vertical movement delta in pixels, modified if a ceiling is hit

**Returns:**
- `bool`: True if movement was clamped due to ceiling collision, false if no collision occurred

---

<a id="position--physics-methods-clamptoground"></a>
#### `protected virtual bool ClampToGround(ref float yIT)`

Constrains downward movement to prevent the falling block from passing through
 ground. Uses raycasting to detect solid surfaces below and adjusts the vertical
 movement delta to stop at the ground surface. Also handles special interactions with
 AssMouthOrifice objects that can consume the block and sets up parent transform
 relationships for moving platforms.

**Parameters:**
- **out float yIT**: Reference to the vertical movement delta in pixels, modified if ground is hit

**Returns:**
- `bool`: True if movement was clamped due to ground collision, false if no collision occurred

---

<a id="position--physics-methods-clamptowalls"></a>
#### `protected virtual bool ClampToWalls(ref float xIT)`

Constrains horizontal movement to prevent the falling block from passing through
 walls. Uses raycasting to detect solid obstacles in the direction of movement and
 adjusts the movement delta to stop at the wall surface, accounting for the block's
 half-width on each side.

**Parameters:**
- **out float xIT**: Reference to the horizontal movement delta in pixels, modified if a wall is hit

**Returns:**
- `bool`: True if movement was clamped due to wall collision, false if no collision occurred

---

<a id="position--physics-methods-clearblock"></a>
#### `public virtual void ClearBlock()`

Removes this block from the map grid at its current column and row position. Ensures
 the grid cell is marked as empty so other objects can occupy the space and collision
 detection works properly.

---

<a id="position--physics-methods-finishroll"></a>
#### `protected virtual void FinishRoll(float final_zAngle)`

Completes the rolling animation and settles the block in its new position. Adjusts
 the X coordinate based on roll direction, sends network updates if the local player
 initiated the roll, and triggers the settling process with appropriate offsets.

**Parameters:**
- **float final_zAngle**: The final rotation angle after rolling (typically a multiple of 90 degrees)

---

<a id="position--physics-methods-getextrafallspeed"></a>
#### `public virtual float GetExtraFallSpeed()`

Returns additional fall speed to be added to the base maximum fall speed. Virtual
 method that can be overridden by derived classes to implement variable falling
 speeds based on block type or environmental conditions.

**Returns:**
- `float`: Extra fall speed to add (default is 0)

---

<a id="position--physics-methods-land"></a>
#### `protected virtual void Land()`

Handles the landing sequence when a falling block comes to rest on a solid surface.
 Resets velocities, updates grid position, assigns the block back to the map, applies
 landing damage to blocks below, and handles special cases like landing in quicksand
 or transforming into a boulder.

---

<a id="position--physics-methods-rolloverrpc"></a>
#### `public void RollOverRPC(int direction)`

Network-synchronized method that initiates the block rolling animation in response
 to a push. Sets up the rolling state, calculates pivot points for rotation, and
 triggers the animation sequence. Automatically clears the block from its current
 position and prepares it to move to the adjacent grid cell.

**Parameters:**
- **int direction**: The roll direction - positive (1) for right, negative (-1) for left

---

<a id="position--physics-methods-setposition"></a>
#### `protected void SetPosition(float xOffset)`

Updates the block's visual position with an optional horizontal offset for shake
 effects. Sets the transform position and applies the offset to the sprite renderer,
 rounding to pixel-perfect positions for clean visual presentation.

**Parameters:**
- **float xOffset**: The horizontal offset to apply for shake animation

---

<a id="position--physics-methods-setrotation"></a>
#### `public virtual void SetRotation(float newAngle)`

Applies the current rotation angle to the block's transform. Updates the Euler
 angles to match the internal zAngle value, used during rolling and spinning
 animations.

---

<a id="position--physics-methods-setrotation"></a>
#### `public virtual void SetRotation(float newAngle)`

Sets a new rotation angle for the block and immediately applies it to the transform.
 Used for instant rotation changes without animation.

**Parameters:**
- **float newAngle**: The new rotation angle in degrees

---

<a id="position--physics-methods-setspeed"></a>
#### `public override void SetSpeed(float xi, float yi)`

Directly sets the velocity of the falling block and immediately triggers it to start
 falling. Used when external forces need to launch the block with specific speeds,
 bypassing the normal shaking phase.

**Parameters:**
- **float xi**: The horizontal velocity to apply
- **float yi**: The vertical velocity to apply

---

<a id="position--physics-methods-settle"></a>
#### `private void Settle(float newX, float newY, int colOffset, float final_zAngle)`

Completes the settling process after a block finishes rolling or falling. Updates
 the block's position and rotation, checks for solid ground beneath, assigns it back
 to the map grid if stable, and triggers appropriate sound effects. If no solid
 ground is found, the block continues falling.

**Parameters:**
- **float newX**: The new X coordinate for the block's center position
- **float newY**: The new Y coordinate for the block's center position
- **int colOffset**: Column offset applied during settling (-1 for left roll, 1 for right roll, 0 for vertical drop)
- **float final_zAngle**: The final rotation angle to apply to the block

---

<a id="position--physics-methods-settleblockafterroll"></a>
#### `public void SettleBlockAfterRoll(float X, float Y, int colOffset, float final_zAngle, double photonTimeStamp, PID sender)`

Network-synchronized settling method called after a block completes its roll
 animation. Validates the timestamp to prevent out-of-order updates, settles the
 block at the new position, and clears the pushing player reference if they initiated
 the roll.

**Parameters:**
- **float X**: The new X coordinate for the block
- **float Y**: The new Y coordinate for the block
- **int colOffset**: Column offset from the roll direction
- **float final_zAngle**: The final rotation angle
- **double photonTimeStamp**: Network timestamp for synchronization ordering
- **PID sender**: The player ID who initiated the roll

---

<a id="position--physics-methods-setverticalshakeposition"></a>
#### `protected void SetVerticalShakePosition(float yOffset)`

Updates the block's visual position with a vertical offset for chain shake effects.
 Used when the block is attached to chains and shakes vertically rather than
 horizontally, applying rounded pixel-perfect offsets to the sprite.

**Parameters:**
- **float yOffset**: The vertical offset to apply for shake animation

---

<a id="position--physics-methods-startfalling"></a>
#### `protected virtual void StartFalling()`

Initiates the falling state of the block after the shaking phase completes. Clears
 the block from its grid position, removes any parent transform relationships, hides
 attached decorations if configured, and triggers surrounding blocks to potentially
 collapse.

---

<a id="position--physics-properties"></a>
### Properties

<a id="position--physics-properties-rotation"></a>
#### `public int Rotation { get; set; }`

Gets the current rotation angle of the block as an integer. Returns the internal
 zAngle value cast to int for simplified rotation state checking.

---

<a id="position--physics-fields"></a>
### Fields

<a id="position--physics-fields-bouncethreshold"></a>
#### `public float bounceThreshold = -200f`

The minimum downward velocity required for the block to bounce when hitting the
 ground. When falling slower than this threshold (default -200), the block will
 bounce instead of landing solidly. Also bypassed when a parachute is active,
 allowing bouncing at any speed.

---

<a id="position--physics-fields-forcerequiredtoroll"></a>
#### `public float forceRequiredToRoll = 0.1f`

The accumulated horizontal push force threshold required to initiate rolling
 (default 0.1). When pushForce exceeds this value in either direction and there's
 clear space, the block begins its rolling animation. Lower values make blocks easier
 to push.

---

<a id="position--physics-fields-halfheight"></a>
#### `protected float halfHeight = 8f`

Half of the block's pixel height (default 8), calculated from pixelHeight. Used
 frequently in collision calculations to determine the block's center-to-edge
 distances.

---

<a id="position--physics-fields-maxfallspeed"></a>
#### `public float maxFallSpeed = -1200f`

The maximum downward velocity the block can achieve while falling (default -1200).
 This terminal velocity caps the acceleration from gravity to prevent excessive
 speeds. Can be modified by GetExtraFallSpeed() for special block types.

---

<a id="position--physics-fields-minspinamount"></a>
#### `public float minSpinAmount`

The minimum rotation speed maintained while spinning. Prevents the spin from slowing
 below this threshold, ensuring continuous rotation for blocks configured to spin
 during their fall.

---

<a id="position--physics-fields-parentedtotransform"></a>
#### `protected Transform parentedToTransform`

Reference to a moving platform or object this block is resting on. When set, the
 block follows the transform's movement to stay attached to moving surfaces like
 elevators or vehicles.

---

<a id="position--physics-fields-parentedtotransformlastposition"></a>
#### `protected Vector3 parentedToTransformLastPosition`

The previous frame's position of the parent transform. Used to calculate the delta
 movement each frame and apply it to the block's position, ensuring smooth following
 of moving platforms.

---

<a id="position--physics-fields-pixelheight"></a>
#### `public float pixelHeight = 16f`

The height of the block in pixels (default 16). Used for collision detection,
 raycasting distances, and determining the block's physical boundaries.

---

<a id="position--physics-fields-rollingpivot"></a>
#### `protected Vector3 rollingPivot = Vector3.zero`

The world position point around which the block rotates when rolling. Set to the
 bottom corner of the block in the direction of roll (8 units horizontally from
 center, 8 units below center). Used as the rotation center for the rolling animation
 to simulate realistic physics.

---

<a id="position--physics-fields-spinamount"></a>
#### `public float spinAmount`

The current rotation speed for spinning blocks. Decreases over time and controls how
 fast the block rotates around its pivot point when shouldSpin is true. Measured in
 degrees per second.

---

<a id="position--physics-fields-starty"></a>
#### `protected float startY`

The original Y coordinate where the block started, stored during initialization.
 Used to detect if the block has moved significantly from its starting position when
 checking if it's still stable.

---

<a id="position--physics-fields-xfallingspeed"></a>
#### `public float xFallingSpeed`

Horizontal acceleration applied while falling. Allows blocks to drift sideways
 during their fall, though this value is typically 0 for standard falling blocks
 unless affected by external forces.

---

<a id="position--physics-fields-yfallingspeed"></a>
#### `public float yFallingSpeed = -1000f`

Vertical acceleration rate while falling (default -1000). This gravity value is
 applied each frame to increase downward velocity until maxFallSpeed is reached.
 Negative values indicate downward acceleration.

---

<a id="position--physics-fields-zangle"></a>
#### `protected float zAngle`

The current rotation angle of the block in degrees around the Z-axis. Updated
 continuously during rolling animations and used to set the transform's rotation.
 Normalized to stay within reasonable ranges by subtracting 360 when exceeding 180
 degrees.

---

<a id="position--physics-fields-zanglei"></a>
#### `protected float zAngleI`

The angular velocity in degrees per second for rotation animations. During rolling,
 this value accelerates from ±420 to ±1200 degrees/second to create a realistic
 rolling motion. Positive values rotate counterclockwise, negative values clockwise.

---

<a id="position--physics-fields-zangletarget"></a>
#### `protected float zAngleTarget`

The target rotation angle the block is animating towards during rolling. When
 rolling left, this is increased by 90 degrees; when rolling right, decreased by 90.
 The animation completes when zAngle reaches this target value.

---

<a id="position--physics-fields-zoffset"></a>
#### `protected float zOffset`

Z-axis position offset applied to the block's transform. Used to adjust rendering
 depth, particularly when the block enters quicksand (set to 8) to make it appear
 partially submerged.

---

<a id="environmental-interaction"></a>
## Environmental Interaction

<a id="environmental-interaction-methods"></a>
### Methods

<a id="environmental-interaction-methods-assignblocktomap"></a>
#### `protected virtual void AssignBlockToMap()`

Assigns this falling block to its current grid position in the map. Virtual method
 that updates the map's block grid to reference this block at its current column and
 row coordinates.

---

<a id="environmental-interaction-methods-collapsesurroundingbackgroundblocks"></a>
#### `protected virtual void CollapseSurroundingBackgroundBlocks()`

Triggers collapse on all background blocks adjacent to this falling block's
 position. Affects blocks directly above, below, left, and right to create a more
 dynamic destruction effect.

---

<a id="environmental-interaction-methods-collapsesurroundingblocksonfall"></a>
#### `protected virtual void CollapseSurroundingBlocksOnFall()`

Comprehensive method that triggers various collapse effects when the block starts
 falling. Disturbs blocks above, collapses nearby cages and cage bars, triggers
 background block collapse if enabled, and crumbles adjacent bridges.

---

<a id="environmental-interaction-methods-crumblebridge"></a>
#### `public override void CrumbleBridge(float chance)`

Handles crumble effects when this block is part of a bridge structure. If the chance
 exceeds 0.4, triggers collapse with 80% of the original chance value to create a
 weakening cascade effect.

**Parameters:**
- **float chance**: The crumble chance factor (0 to 1)

---

<a id="environmental-interaction-methods-crumblesurroundingbridges"></a>
#### `protected virtual void CrumbleSurroundingBridges()`

Sends crumble messages to bridge blocks adjacent to this falling block. Uses both
 raycasting and direct grid lookups to find bridges to the left and right, applying a
 reduced collapse chance to create a ripple effect.

---

<a id="environmental-interaction-methods-delayedcollapseabove"></a>
#### `protected override void DelayedCollapseAbove()`

Handles delayed collapse effects for blocks above this one. Resets the collapse
 chance to maximum before delegating to the base implementation, ensuring maximum
 cascade potential.

---

<a id="environmental-interaction-methods-informsurroundingblocksofcollapse"></a>
#### `protected override void InformSurroundingBlocksOfCollapse()`

Notifies surrounding blocks about this block's collapse, unless it's currently in
 quicksand. Overrides base behavior to prevent cascade effects when sinking in
 quicksand.

---

<a id="environmental-interaction-methods-rollontounits"></a>
#### `protected virtual void RollOnToUnits()`

Checks for and damages units in the path of a rolling block. Called during the
 rolling animation to crush units that would be hit by the rotating block edge.

---

<a id="environmental-interaction-methods-stepon"></a>
#### `public override void StepOn(Grenade grenade)`

Handles when a unit steps on this block. Stores reference to the stepping unit and
 triggers the step-on behavior if the unit belongs to the player or is an enemy, and
 the block isn't already disturbed, invulnerable, or in edit mode.

**Parameters:**
- **TestVanDammeAnim unit**: The unit that stepped on the block

---

<a id="environmental-interaction-methods-stepon"></a>
#### `public override void StepOn(Grenade grenade)`

Handles when a grenade lands on this block. Triggers the step-on behavior if the
 grenade belongs to the player and the block isn't already disturbed, invulnerable,
 or in edit mode.

**Parameters:**
- **Grenade grenade**: The grenade that landed on the block

---

<a id="environmental-interaction-methods-steponblock"></a>
#### `public override void StepOnBlock()`

Standard step-on behavior that extends the shake time before falling. Only triggers
 if the block is configured to be disturbed by impacts, increasing shake duration by
 42.5% to give players more warning time.

---

<a id="environmental-interaction-methods-steponblockforced"></a>
#### `public override void StepOnBlockForced()`

Forced step-on behavior that bypasses invulnerability. Clears invulnerable state,
 extends shake time by 42.5%, and always triggers disturbance through network
 synchronization.

---

<a id="environmental-interaction-methods-steponblockimmediate"></a>
#### `public override void StepOnBlockImmediate()`

Immediate step-on behavior that triggers instant falling. Clears invulnerability and
 sets shake time to zero, causing the block to skip the warning phase and fall
 immediately.

---

<a id="environmental-interaction-methods-supportedbydoodad"></a>
#### `public override void SupportedByDoodad(Doodad doodad)`

Handles special support relationships when this block is held up by a doodad.
 Specifically checks for chain doodads and stores a reference for chain-specific
 shaking behavior when disturbed.

**Parameters:**
- **Doodad doodad**: The doodad providing support to this block

---

<a id="environmental-interaction-fields"></a>
### Fields

<a id="environmental-interaction-fields-chainattachmentsupport"></a>
#### `protected DoodadChain chainAttachmentSupport`

Reference to a chain doodad that's supporting this block. When set, the block
 exhibits special shaking behavior (vertical instead of horizontal) and can pull on
 the chain when disturbed before falling.

---

<a id="environmental-interaction-fields-collapsebackgroundblocks"></a>
#### `public bool collapseBackgroundBlocks = true`

Controls whether background layer blocks are affected when this block falls (default
 true). When enabled, background blocks at and around the falling block's position
 will also collapse, creating more thorough destruction.

---

<a id="state--behavior"></a>
## State & Behavior

<a id="state--behavior-methods"></a>
### Methods

<a id="state--behavior-methods-abouttohitfloor"></a>
#### `protected virtual bool AboutToHitFloor()`

Checks if the block is within 1 unit of hitting the floor below. Uses downward
 raycasting to detect imminent ground collision, used for preemptive collision
 handling.

**Returns:**
- `bool`: True if ground is detected within 1 unit below

---

<a id="state--behavior-methods-abouttohitwall"></a>
#### `protected virtual bool AboutToHitWall()`

Checks if the block is within 1 unit of hitting a wall on either side. Uses
 raycasting left and right to detect imminent wall collisions, primarily used for
 very bouncy blocks to preemptively stop movement.

**Returns:**
- `bool`: True if a wall is detected within 1 unit to the left or right

---

<a id="state--behavior-methods-collapse"></a>
#### `public override void Collapse(float xI, float yI, float chance)`

Initiates or updates the collapse sequence for the block. If the block still has
 health above the collapse threshold, it becomes disturbed (starts shaking).
 Otherwise, delegates to the base collapse behavior to destroy the block.

**Parameters:**
- **float xI**: The horizontal force of the collapse trigger
- **float yI**: The vertical force of the collapse trigger
- **float chance**: The probability factor for collapse (lower values are stored as higher priority)

---

<a id="state--behavior-methods-collapseforced"></a>
#### `public override void CollapseForced(float xI, float yI, float chance)`

Forces the block to collapse immediately, bypassing normal health checks. Delegates
 directly to the base implementation for immediate destruction.

**Parameters:**
- **float xI**: The horizontal force of the collapse
- **float yI**: The vertical force of the collapse
- **float chance**: The collapse chance factor

---

<a id="state--behavior-methods-destroyblockinternal"></a>
#### `public override void DestroyBlockInternal(bool CollapseBlocksAround)`

Internal method that handles the actual destruction of the block. Ensures
 surrounding blocks are notified to potentially collapse if this is the first
 destruction call and the parameter allows it.

**Parameters:**
- **bool CollapseBlocksAround**: Whether to trigger collapse checks on surrounding blocks

---

<a id="state--behavior-methods-disturb"></a>
#### `public override void Disturb()`

Triggers the block to enter a disturbed state and begin shaking before falling.
 Checks various conditions including invulnerability and support status. If supported
 by chains, triggers chain shaking instead. Plays effort sounds and initiates the
 shake-to-fall sequence.

---

<a id="state--behavior-methods-isbelowblocksolid"></a>
#### `protected virtual bool IsBelowBlockSolid()`

Determines if there's a solid, stable block directly below this one. Uses raycasting
 to find blocks below and verifies they are enabled, not falling, not rolling, and
 not ladder-type blocks. Also checks for solid falling doodads.

**Returns:**
- `bool`: True if a solid, stable block exists below

---

<a id="state--behavior-methods-issolid"></a>
#### `public override bool IsSolid()`

Indicates whether this block acts as a solid obstacle for movement and collision.
 Always returns false for falling blocks, allowing units to pass through them (though
 they may take damage).

**Returns:**
- `bool`: Always returns false as falling blocks are not solid obstacles

---

<a id="state--behavior-methods-notbroken"></a>
#### `public override bool NotBroken()`

Checks if the block is still in a stable, unbroken state. Returns true if the block
 hasn't been disturbed, is still supported by a solid block below, hasn't moved
 significantly from its starting position, and hasn't been destroyed.

**Returns:**
- `bool`: True if the block is stable and unbroken, false otherwise

---

<a id="state--behavior-methods-notrolling"></a>
#### `public override bool NotRolling()`

Checks if the block is currently in a stable state and not rolling in either
 direction. Used to determine if the block can accept new interactions or forces.

**Returns:**
- `bool`: True if not rolling left or right, false if currently rolling

---

<a id="state--behavior-methods-push"></a>
#### `public override bool Push(float xINormalized)`

Applies horizontal push force to potentially make the block roll sideways.
 Accumulates force over time and triggers rolling when the threshold is exceeded,
 checking for clear space and ability to roll onto units in the target direction.

**Parameters:**
- **float xINormalized**: The normalized horizontal force to apply (positive for right, negative for left)

**Returns:**
- `bool`: True if the push triggered a roll, false otherwise

---

<a id="state--behavior-methods-rollover"></a>
#### `protected virtual void RollOver(int direction)`

Initiates the rolling animation in the specified direction. Clears parent transform
 relationships and triggers network synchronization if not already being pushed by a
 player.

**Parameters:**
- **int direction**: The roll direction (1 for right, -1 for left)

---

<a id="state--behavior-methods-rotate"></a>
#### `public override void Rotate(int direction)`

Instantly rotates the block by 90-degree increments in the specified direction.
 Updates both the current angle and target angle, then applies the rotation to the
 transform.

**Parameters:**
- **int direction**: The number of 90-degree rotations to apply (positive for counterclockwise)

---

<a id="state--behavior-properties"></a>
### Properties

<a id="state--behavior-properties-beingpushedbyplayertimestamp"></a>
#### `public double beingPushedByPlayerTimeStamp { get; set; }`

Gets or sets the network timestamp when a player started pushing this block to roll.
 Used for synchronization to ensure proper ordering of roll commands and prevent
 conflicts when multiple players interact with the same block. Set to
 double.PositiveInfinity when no player is pushing.

---

<a id="state--behavior-properties-lastsettletime"></a>
#### `public double lastSettleTime { get; set; }`

Gets or sets the network timestamp of when this block last settled after rolling.
 Used to track the most recent settle operation and prevent out-of-order network
 updates from reverting the block to previous positions.

---

<a id="state--behavior-fields"></a>
### Fields

<a id="state--behavior-fields-becomeboulderonland"></a>
#### `public bool becomeBoulderOnLand`

Transforms this falling block into a boulder doodad upon landing. When true, the
 block is destroyed and replaced with a BoulderBlock at the landing position, already
 in a disturbed (rolling) state.

---

<a id="state--behavior-fields-beingpushedbyplayer"></a>
#### `public PID beingPushedByPlayer = PID.NoID`

Network player ID of the player currently pushing this block to roll. Used for
 network synchronization to ensure the pushing player has authority over the roll
 action and its completion.

---

<a id="state--behavior-fields-bounceoffwalls"></a>
#### `public bool bounceOffWalls`

Determines whether the block bounces horizontally when hitting walls. When true,
 horizontal velocity is reversed and dampened on wall impact. When false, the block
 stops immediately on wall contact.

---

<a id="state--behavior-fields-chainshaketime"></a>
#### `protected float chainShakeTime`

Separate shake timer used when the block is supported by chains. Creates a vertical
 shaking effect instead of horizontal, with a shorter duration than normal shaking.

---

<a id="state--behavior-fields-disturbedbyimpact"></a>
#### `public bool disturbedByImpact = true`

Determines whether this block responds to being stepped on or hit (default true).
 When false, the block ignores step-on events and won't start shaking from impacts,
 useful for blocks that should only fall from direct damage.

---

<a id="state--behavior-fields-hascollapsedsurroundingblocks"></a>
#### `protected bool hasCollapsedSurroundingBlocks`

Flag preventing multiple collapse cascade triggers. Set to true after the first
 collapse of surrounding blocks to ensure the cascade effect only happens once per
 fall event, preventing infinite collapse loops.

---

<a id="state--behavior-fields-hidesurroundingdecorationsatstart"></a>
#### `public bool hideSurroundingDecorationsAtStart`

Configuration flag that determines whether decorations on adjacent blocks should be
 hidden during setup. When true, removes visual decorations from blocks above and
 below to prevent clipping or visual conflicts.

---

<a id="state--behavior-fields-invulnerable"></a>
#### `protected bool invulnerable = true`

Flag indicating whether the block is currently immune to being disturbed (default
 true). Prevents the block from shaking or falling due to damage or impacts while
 active, typically set during initialization.

---

<a id="state--behavior-fields-invulnerabletime"></a>
#### `protected float invulnerableTime = 0.5f`

Duration in seconds that the block remains invulnerable to disturbance after certain
 events (default 0.5). Countdown timer that prevents the block from being triggered
 immediately after spawning or resetting.

---

<a id="state--behavior-fields-isinquicksand"></a>
#### `private bool isInQuicksand`

Tracks whether the block is currently falling through quicksand. Used to prevent
 duplicate splash effects and modify physics behavior while in quicksand, including
 reduced fall speed and special visual effects.

---

<a id="state--behavior-fields-loosexvelocityonbounce"></a>
#### `public bool looseXVelocityOnBounce`

Controls whether horizontal velocity is reduced when bouncing off the ground. When
 true, the block loses sideways momentum on each bounce, eventually falling straight
 down. Particularly relevant for veryBouncy blocks.

---

<a id="state--behavior-fields-originalcollumn"></a>
#### `protected int originalCollumn`

The block's starting grid column position, stored during initialization. Used to
 restore the block to its original location when the level is reset or restarted.

---

<a id="state--behavior-fields-originalrow"></a>
#### `protected int originalRow`

The block's starting grid row position, stored during initialization. Used alongside
 originalCollumn to restore the block's position during reset operations.

---

<a id="state--behavior-fields-originalshaketime"></a>
#### `protected float originalShakeTime = 0.5f`

The initial shake duration value (default 0.5), stored during initialization. Used
 to reset shakeTime to its original value and to calculate extended shake times when
 stepped on.

---

<a id="state--behavior-fields-rollingleft"></a>
#### `protected bool rollingLeft`

Flag indicating the block is currently rolling to the left. When true, the block is
 in the middle of a 90-degree counterclockwise rotation animation moving one grid
 space left. Mutually exclusive with rollingRight.

---

<a id="state--behavior-fields-rollingright"></a>
#### `protected bool rollingRight`

Flag indicating the block is currently rolling to the right. When true, the block is
 in the middle of a 90-degree clockwise rotation animation moving one grid space
 right. Mutually exclusive with rollingLeft.

---

<a id="state--behavior-fields-setupblockatstart"></a>
#### `public bool setupBlockAtStart`

Flag indicating whether this block needs special setup when the level starts. When
 true, triggers SetupBlockAtStart() during the first Update() call to handle
 positioning and decoration hiding.

---

<a id="state--behavior-fields-shakecounter"></a>
#### `protected float shakeCounter`

Running counter that tracks shake animation progress. Incremented each frame during
 shaking and used with sine functions to create the visual shake effect before
 falling.

---

<a id="state--behavior-fields-shaketime"></a>
#### `public float shakeTime = 0.5f`

The duration in seconds that the block shakes before starting to fall (default 0.5).
 When disturbed, this countdown begins and the block falls when it reaches zero.

---

<a id="state--behavior-fields-shouldhideattatchments"></a>
#### `protected bool shouldHideAttatchments = true`

Determines whether decorative attachments above the block should be hidden when it
 starts falling (default true). Prevents visual glitches with attached decorations
 that would otherwise float in the air.

---

<a id="state--behavior-fields-shouldspin"></a>
#### `public bool shouldSpin`

Enables rotation animation while the block is falling. When true, the block spins
 around its center based on spinAmount and movement direction, creating a tumbling
 effect during the fall.

---

<a id="state--behavior-fields-snaptomap"></a>
#### `public bool snapToMap`

Forces the block to align precisely to the grid after settling. When true, the
 block's position is snapped to exact grid coordinates (multiples of 16) at the end
 of each update, ensuring pixel-perfect alignment.

---

<a id="state--behavior-fields-steppedonby"></a>
#### `protected TestVanDammeAnim steppedOnBy`

Stores a reference to the unit that most recently stepped on this block. Set when a
 unit triggers the StepOn method, allowing the block to track which specific unit
 caused it to potentially fall. Used for attribution of the falling trigger.

---

<a id="state--behavior-fields-verybouncy"></a>
#### `public bool veryBouncy`

Special physics mode for blocks that bounce multiple times before settling. When
 true, applies different velocity calculations, maintains momentum longer, and allows
 repeated bouncing with reduced damping compared to normal blocks.

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-calculateaboveblock"></a>
#### `private void CalculateAboveBlock()`

Uses raycasting to find and cache a reference to the block directly above this one.
 Used to trigger cascade effects when this block falls or is destroyed.

---

<a id="helper--utility-methods-clearblockonroll"></a>
#### `protected virtual void ClearBlockOnRoll()`

Handles cleanup when a block starts rolling, including repositioning oil pools to
 the new location. Clears the block from its current grid position, updates oil pool
 positions if present, and triggers collapse on any blocks directly above.

---

<a id="helper--utility-methods-playeffortsound"></a>
#### `protected virtual void PlayEffortSound()`

Plays the straining/effort sound effect when the block is disturbed or shaking. Uses
 the configured effort sounds from the sound holder at 30% volume with 3D
 positioning.

---

<a id="helper--utility-methods-playhitsound"></a>
#### `protected virtual void PlayHitSound()`

Plays the impact sound effect when the block hits a surface. Uses the configured hit
 sounds from the sound holder at 30% volume with 3D positioning.

---

<a id="helper--utility-methods-playsplashsound"></a>
#### `protected virtual void PlaySplashSound()`

Plays the splash sound effect when the block enters quicksand or liquid. Uses the
 configured splash gunk sound from the sound holder at 50% volume with 3D
 positioning.

---
