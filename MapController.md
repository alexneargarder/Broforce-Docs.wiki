# MapController

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Fields](#unity-lifecycle--setup-fields)
    - [explosionPrefab](#unity-lifecycle--setup-fields-explosionprefab)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [BurnGround_Local](#combat--damage-methods-burngroundlocal)
    - [BurnUnitsAround_NotNetworked](#combat--damage-methods-burnunitsaroundnotnetworked)
    - [Damage_Local](#combat--damage-methods-damagelocal)
    - [Damage_Networked](#combat--damage-methods-damagenetworked)
    - [DamageBlock](#combat--damage-methods-damageblock)
    - [DamageGround](#combat--damage-methods-damageground)
    - [DamageGround](#combat--damage-methods-damageground)
    - [DamageGroundLocal](#combat--damage-methods-damagegroundlocal)
    - [IsIndestructibleGround](#combat--damage-methods-isindestructibleground)
- [Position & Physics](#position--physics)
  - [Methods](#position--physics-methods)
    - [SendRollBlockRPC](#position--physics-methods-sendrollblockrpc)
    - [SetBlockBeingPushedByPlayer](#position--physics-methods-setblockbeingpushedbyplayer)
    - [SettleBlockRPC](#position--physics-methods-settleblockrpc)
- [Entity Spawning](#entity-spawning)
  - [Methods](#entity-spawning-methods)
    - [SpawnDrone_Networked](#entity-spawning-methods-spawndronenetworked)
    - [SpawnMook_Local](#entity-spawning-methods-spawnmooklocal)
    - [SpawnMook_Networked](#entity-spawning-methods-spawnmooknetworked)
    - [SpawnMookJumping_Networked](#entity-spawning-methods-spawnmookjumpingnetworked)
    - [SpawnResource_Networked](#entity-spawning-methods-spawnresourcenetworked)
    - [SpawnResource_Networked_Block](#entity-spawning-methods-spawnresourcenetworkedblock)
    - [SpawnTestVanDamme_Networked](#entity-spawning-methods-spawntestvandammenetworked)
    - [SpawnVehicle_Networked](#entity-spawning-methods-spawnvehiclenetworked)
    - [SpawnVillager_Networked](#entity-spawning-methods-spawnvillagernetworked)
  - [Fields](#entity-spawning-fields)
    - [currentActiveDeadMooksInScene](#entity-spawning-fields-currentactivedeadmooksinscene)
    - [currentActiveMooksInScene](#entity-spawning-fields-currentactivemooksinscene)
    - [currentDeadMooksInScene](#entity-spawning-fields-currentdeadmooksinscene)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-explosionprefab"></a>
#### explosionPrefab

The prefab used for creating hidden explosive effects. Referenced by various game
 systems for spawning explosion effects.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-burngroundlocal"></a>
#### BurnGround_Local

Burns ground in a circular pattern using raycasts from a central point. Creates 24
 rays in a circular pattern to detect and burn ground objects within range. The
 position is snapped to a 16-unit grid for consistent burning patterns.

**Parameters:**
- **range** (`float`): The maximum distance for the burn rays.
- **x** (`float`): The X coordinate of the burn center (snapped to 16-unit grid).
- **y** (`float`): The Y coordinate of the burn center (snapped to 16-unit grid).
- **groundLayer** (`int`): The layer mask for ground detection (currently unused in the implementation).

---

<a id="combat--damage-methods-burnunitsaroundnotnetworked"></a>
#### BurnUnitsAround_NotNetworked

Burns units in an area without network synchronization by delegating to
 Map.BurnUnitsAround_Local. Used for fire damage effects that don't need to be
 replicated.

**Parameters:**
- **firedBy** (`MonoBehaviour`): The entity that started the fire.
- **playerNum** (`int`): The player number who caused the burning.
- **damage** (`int`): The amount of damage to deal.
- **range** (`float`): The radius of the burn effect.
- **x** (`float`): The X coordinate of the burn center.
- **y** (`float`): The Y coordinate of the burn center.
- **penetrates** (`bool`): Whether the fire penetrates through objects.
- **setGroundAlight** (`bool`): Whether to set the ground on fire.

---

<a id="combat--damage-methods-damagelocal"></a>
#### Damage_Local

Applies damage to an object locally without network synchronization. Similar to
 Damage_Networked but only affects the local client. Includes additional special case
 handling for Tank damage sources.

**Parameters:**
- **damageSender** (`MonoBehaviour`): The entity causing the damage.
- **damageReciever** (`GameObject`): The object receiving the damage.
- **damage** (`int`): The amount of damage to deal.
- **type** (`DamageType`): The type of damage being dealt.
- **forceX** (`float`): The horizontal force to apply.
- **forceY** (`float`): The vertical force to apply.
- **x** (`float`): The X coordinate where damage occurs.
- **y** (`float`): The Y coordinate where damage occurs.

---

<a id="combat--damage-methods-damagenetworked"></a>
#### Damage_Networked

Applies damage to an object with network synchronization based on damage policies.
 This method enforces damage rules between different entity types and handles special
 cases for certain damage sources.

**Parameters:**
- **damageSender** (`MonoBehaviour`): The entity causing the damage.
- **damageReciever** (`GameObject`): The object receiving the damage.
- **damage** (`int`): The amount of damage to deal.
- **type** (`DamageType`): The type of damage being dealt.
- **forceX** (`float`): The horizontal force to apply.
- **forceY** (`float`): The vertical force to apply.
- **x** (`float`): The X coordinate where damage occurs.
- **y** (`float`): The Y coordinate where damage occurs.

---

<a id="combat--damage-methods-damageblock"></a>
#### DamageBlock

Damages a specific block with network synchronization. This is a convenience method
 that wraps Damage_Networked for block-specific damage.

**Parameters:**
- **damageSender** (`MonoBehaviour`): The entity causing the damage.
- **b** (`Block`): The block to damage.
- **damage** (`int`): The amount of damage to deal.
- **damageType** (`DamageType`): The type of damage being dealt.
- **forceX** (`float`): The horizontal force to apply.
- **forceY** (`float`): The vertical force to apply.

---

<a id="combat--damage-methods-damageground"></a>
#### DamageGround

Damages ground and damageable objects within a spherical area with network
 synchronization. This is the standard method for dealing environmental damage that
 should be replicated to all players.

**Parameters:**
- **damageSender** (`MonoBehaviour`): The entity causing the damage.
- **damage** (`int`): The amount of damage to deal.
- **damageType** (`DamageType`): The type of damage being dealt.
- **range** (`float`): The diameter of the damage area (internally halved for radius calculation).
- **x** (`float`): The X coordinate of the damage center.
- **y** (`float`): The Y coordinate of the damage center.
- **ignoreTheseColliders** (`Collider[]`): Optional array of colliders to exclude from damage.
- **groundLayerStrict** (`bool`): If true, only damages ground layer objects; if false, damages both ground and damageable objects.

**Returns:**
- True if any objects were damaged, false otherwise.

---

<a id="combat--damage-methods-damageground"></a>
#### DamageGround

Damages ground and damageable objects within a rectangular area with network
 synchronization. Uses a larger sphere check for initial object detection, then
 filters by rectangular bounds for precise area damage.

**Parameters:**
- **damageSender** (`MonoBehaviour`): The entity causing the damage.
- **damage** (`int`): The amount of damage to deal.
- **damageType** (`DamageType`): The type of damage being dealt.
- **width** (`float`): The width of the damage rectangle (automatically increased by 8 units internally).
- **height** (`float`): The height of the damage rectangle (automatically increased by 8 units internally).
- **x** (`float`): The X coordinate of the damage center.
- **y** (`float`): The Y coordinate of the damage center.
- **debugDraw** (`bool`): If true, enables debug drawing (currently no implementation).
- **ignoreTheseColliders** (`Collider[]`): Optional array of colliders to exclude from damage.

**Returns:**
- True if any objects were damaged, false otherwise.

---

<a id="combat--damage-methods-damagegroundlocal"></a>
#### DamageGroundLocal

Damages ground and damageable objects within a spherical area locally without
 network synchronization. Primarily used for client-side damage effects that don't
 need to be replicated across the network.

**Parameters:**
- **damageSender** (`MonoBehaviour`): The entity causing the damage.
- **damage** (`int`): The amount of damage to deal.
- **damageType** (`DamageType`): The type of damage being dealt.
- **range** (`float`): The diameter of the damage area (internally halved for radius calculation).
- **x** (`float`): The X coordinate of the damage center.
- **y** (`float`): The Y coordinate of the damage center.
- **ignoreTheseColliders** (`Collider[]`): Optional array of colliders to exclude from damage.
- **strictlyGround** (`bool`): If true, only damages ground layer objects; if false, damages both ground and damageable objects.

**Returns:**
- True if any objects were damaged, false otherwise.

---

<a id="combat--damage-methods-isindestructibleground"></a>
#### IsIndestructibleGround

Checks if there is any indestructible ground (blocks with health greater than 200)
 within the specified spherical area. Used to determine if an area contains terrain
 that cannot be destroyed.

**Parameters:**
- **range** (`float`): The diameter of the check area (internally halved for radius calculation).
- **x** (`float`): The X coordinate of the check center.
- **y** (`float`): The Y coordinate of the check center.
- **ignoreTheseColliders** (`Collider[]`): Optional array of colliders to exclude from the check.
- **groundLayerStrict** (`bool`): If true, only checks ground layer objects; if false, checks both ground and damageable objects.

**Returns:**
- True if any indestructible ground is found, false otherwise.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-sendrollblockrpc"></a>
#### SendRollBlockRPC

Sends network RPCs to synchronize a falling block being rolled by a player. First
 sets the player pushing the block, then sends the roll direction to all clients.

**Parameters:**
- **block** (`FallingBlock`): The falling block being rolled.
- **direction** (`int`): The direction of the roll (typically -1 or 1).

---

<a id="position--physics-methods-setblockbeingpushedbyplayer"></a>
#### SetBlockBeingPushedByPlayer

Sets which player is currently pushing a falling block, used for network ownership
 tracking. Only updates if the provided timestamp is earlier than the existing
 timestamp.

**Parameters:**
- **block** (`Block`): The block being pushed (must be a FallingBlock).
- **player** (`PID`): The player ID pushing the block.
- **timeStamp** (`float`): The timestamp of when the push started.

---

<a id="position--physics-methods-settleblockrpc"></a>
#### SettleBlockRPC

Handles the network RPC for settling a falling block after it has been rolled. Only
 processes the settlement if the RPC sender matches the player who pushed the block
 or if no player is assigned.

**Parameters:**
- **block** (`Block`): The block to settle (must be a FallingBlock).
- **X** (`float`): The final X position for the block.
- **Y** (`float`): The final Y position for the block.
- **colOffset** (`int`): The column offset for settlement.
- **final_zAngle** (`float`): The final Z-axis rotation angle.

---

<a id="entity-spawning"></a>
## Entity Spawning

<a id="entity-spawning-methods"></a>
### Methods

<a id="entity-spawning-methods-spawndronenetworked"></a>
#### SpawnDrone_Networked

Spawns a drone with network synchronization that follows a specific hero character.
 The drone is linked to a BroBase instance for following behavior.

**Parameters:**
- **dronePrefab** (`Drone`): The drone prefab to instantiate.
- **followBro** (`BroBase`): The hero character the drone should follow.
- **x** (`float`): The X coordinate to spawn at.
- **y** (`float`): The Y coordinate to spawn at.
- **xI** (`float`): The initial horizontal velocity.
- **yI** (`float`): The initial vertical velocity.

**Returns:**
- The spawned drone instance.

---

<a id="entity-spawning-methods-spawnmooklocal"></a>
#### SpawnMook_Local

Spawns a mook locally without network synchronization. Used for client-side mook
 spawning that doesn't need to be replicated.

**Parameters:**
- **mookPrefab** (`Mook`): The mook prefab to instantiate.
- **x** (`float`): The X coordinate to spawn at.
- **y** (`float`): The Y coordinate to spawn at.
- **xI** (`float`): The initial horizontal velocity.
- **yI** (`float`): The initial vertical velocity.
- **tumble** (`bool`): Whether the mook should tumble on spawn.
- **useParachuteDelay** (`bool`): Whether to delay parachute deployment.
- **useParachute** (`bool`): Whether the mook should use a parachute.
- **onFire** (`bool`): Whether the mook spawns on fire.
- **isAlert** (`bool`): Whether the mook spawns in an alert state.

**Returns:**
- The spawned mook instance.

---

<a id="entity-spawning-methods-spawnmooknetworked"></a>
#### SpawnMook_Networked

Spawns a mook with network synchronization. Creates the mook on all connected
 clients and synchronizes its spawn state including alert status.

**Parameters:**
- **mookPrefab** (`Mook`): The mook prefab to instantiate.
- **x** (`float`): The X coordinate to spawn at.
- **y** (`float`): The Y coordinate to spawn at.
- **xI** (`float`): The initial horizontal velocity.
- **yI** (`float`): The initial vertical velocity.
- **tumble** (`bool`): Whether the mook should tumble on spawn.
- **useParachuteDelay** (`bool`): Whether to delay parachute deployment.
- **useParachute** (`bool`): Whether the mook should use a parachute.
- **onFire** (`bool`): Whether the mook spawns on fire.
- **isAlert** (`bool`): Whether the mook spawns in an alert state.

**Returns:**
- The spawned mook instance.

---

<a id="entity-spawning-methods-spawnmookjumpingnetworked"></a>
#### SpawnMookJumping_Networked

Spawns a mook in a jumping state with network synchronization. Includes additional
 parameters for forced jumping and sound effects on spawn.

**Parameters:**
- **mookPrefab** (`Mook`): The mook prefab to instantiate.
- **x** (`float`): The X coordinate to spawn at.
- **y** (`float`): The Y coordinate to spawn at.
- **xI** (`float`): The initial horizontal velocity.
- **yI** (`float`): The initial vertical velocity.
- **forceJump** (`bool`): Whether to force the mook to jump on spawn.
- **tumble** (`bool`): Whether the mook should tumble.
- **onFire** (`bool`): Whether the mook spawns on fire.
- **isAlert** (`bool`): Whether the mook spawns in an alert state.
- **panicSound** (`bool`): Whether to play panic sound on spawn.
- **laughSound** (`bool`): Whether to play laugh sound on spawn.

**Returns:**
- The spawned mook instance.

---

<a id="entity-spawning-methods-spawnresourcenetworked"></a>
#### SpawnResource_Networked

Spawns a resource by name with network synchronization. Uses the
 InstantiationController to resolve legacy resource names to prefabs.

**Parameters:**
- **resourceName** (`string`): The legacy resource name to spawn.
- **x** (`float`): The X coordinate to spawn at.
- **y** (`float`): The Y coordinate to spawn at.
- **tag** (`string`): Optional tag to assign to the spawned object for later reference (converted to uppercase).

---

<a id="entity-spawning-methods-spawnresourcenetworkedblock"></a>
#### SpawnResource_Networked_Block

Spawns a block-based resource with network synchronization. Handles block
 initialization, immediate step-on notifications, and optional tagging for later
 reference.

**Parameters:**
- **prefab** (`GameObject`): The block prefab to instantiate.
- **x** (`float`): The X coordinate to spawn at.
- **y** (`float`): The Y coordinate to spawn at.
- **tag** (`string`): Optional tag to assign to the spawned object for later reference (converted to uppercase).

---

<a id="entity-spawning-methods-spawntestvandammenetworked"></a>
#### SpawnTestVanDamme_Networked

Spawns a TestVanDammeAnim (hero character) with network synchronization. Creates the
 character on all connected clients and synchronizes its spawn state.

**Parameters:**
- **vanDamPrefab** (`TestVanDammeAnim`): The TestVanDammeAnim prefab to instantiate.
- **x** (`float`): The X coordinate to spawn at.
- **y** (`float`): The Y coordinate to spawn at.
- **xI** (`float`): The initial horizontal velocity.
- **yI** (`float`): The initial vertical velocity.
- **tumble** (`bool`): Whether the character should tumble on spawn.
- **useParachuteDelay** (`bool`): Whether to delay parachute deployment.
- **useParachute** (`bool`): Whether the character should use a parachute.
- **onFire** (`bool`): Whether the character spawns on fire.

**Returns:**
- The spawned TestVanDammeAnim instance.

---

<a id="entity-spawning-methods-spawnvehiclenetworked"></a>
#### SpawnVehicle_Networked

Spawns a vehicle (tank) with network synchronization. Creates the vehicle on all
 connected clients with synchronized movement and alert state.

**Parameters:**
- **vehiclePrefab** (`Tank`): The tank prefab to instantiate.
- **x** (`float`): The X coordinate to spawn at.
- **y** (`float`): The Y coordinate to spawn at.
- **xI** (`float`): The initial horizontal velocity.
- **yI** (`float`): The initial vertical velocity.
- **isAlert** (`bool`): Whether the vehicle spawns in an alert state.

**Returns:**
- The spawned tank instance.

---

<a id="entity-spawning-methods-spawnvillagernetworked"></a>
#### SpawnVillager_Networked

Spawns a villager with network synchronization. Includes support for armed villagers
 that can be associated with a specific player.

**Parameters:**
- **villagerPrefab** (`Villager`): The villager prefab to instantiate.
- **x** (`float`): The X coordinate to spawn at.
- **y** (`float`): The Y coordinate to spawn at.
- **xI** (`float`): The initial horizontal velocity.
- **yI** (`float`): The initial vertical velocity.
- **tumble** (`bool`): Whether the villager should tumble on spawn.
- **useParachuteDelay** (`bool`): Whether to delay parachute deployment.
- **useParachute** (`bool`): Whether the villager should use a parachute.
- **onFire** (`bool`): Whether the villager spawns on fire.
- **isAlert** (`bool`): Whether the villager spawns in an alert state.
- **armedPlayerNum** (`int`): The player number if this is an armed villager, or -1 for unarmed.

**Returns:**
- The spawned villager instance.

---

<a id="entity-spawning-fields"></a>
### Fields

<a id="entity-spawning-fields-currentactivedeadmooksinscene"></a>
#### currentActiveDeadMooksInScene

Tracks the current number of active dead mooks (animated corpses or death animations
 still playing). Used to manage visual corpse limits and performance.

---

<a id="entity-spawning-fields-currentactivemooksinscene"></a>
#### currentActiveMooksInScene

Tracks the current number of active (alive) mooks in the scene. Used by spawn
 systems to manage enemy population and by the alarm system for threat assessment.

---

<a id="entity-spawning-fields-currentdeadmooksinscene"></a>
#### currentDeadMooksInScene

Tracks the current number of dead mooks in the scene. Used for cleanup and
 performance management of corpses.

---
