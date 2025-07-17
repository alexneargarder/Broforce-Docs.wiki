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
#### `public HiddenExplosives explosionPrefab`

The prefab used for creating hidden explosive effects. Referenced by various game
 systems for spawning explosion effects.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-burngroundlocal"></a>
#### `public static void BurnGround_Local(float range, float x, float y, int groundLayer)`

Burns ground in a circular pattern using raycasts from a central point. Creates 24
 rays in a circular pattern to detect and burn ground objects within range. The
 position is snapped to a 16-unit grid for consistent burning patterns.

**Parameters:**
- **float range**: The maximum distance for the burn rays.
- **float x**: The X coordinate of the burn center (snapped to 16-unit grid).
- **float y**: The Y coordinate of the burn center (snapped to 16-unit grid).
- **int groundLayer**: The layer mask for ground detection (currently unused in the implementation).

---

<a id="combat--damage-methods-burnunitsaroundnotnetworked"></a>
#### `public static void BurnUnitsAround_NotNetworked(MonoBehaviour firedBy, int playerNum, int damage, float range, float x, float y, bool penetrates, bool setGroundAlight)`

Burns units in an area without network synchronization by delegating to
 Map.BurnUnitsAround_Local. Used for fire damage effects that don't need to be
 replicated.

**Parameters:**
- **MonoBehaviour firedBy**: The entity that started the fire.
- **int playerNum**: The player number who caused the burning.
- **int damage**: The amount of damage to deal.
- **float range**: The radius of the burn effect.
- **float x**: The X coordinate of the burn center.
- **float y**: The Y coordinate of the burn center.
- **bool penetrates**: Whether the fire penetrates through objects.
- **bool setGroundAlight**: Whether to set the ground on fire.

---

<a id="combat--damage-methods-damagelocal"></a>
#### `public static void Damage_Local(MonoBehaviour damageSender, GameObject damageReciever, int damage, DamageType type, float forceX, float forceY, float x, float y)`

Applies damage to an object locally without network synchronization. Similar to
 Damage_Networked but only affects the local client. Includes additional special case
 handling for Tank damage sources.

**Parameters:**
- **MonoBehaviour damageSender**: The entity causing the damage.
- **GameObject damageReciever**: The object receiving the damage.
- **int damage**: The amount of damage to deal.
- **DamageType type**: The type of damage being dealt.
- **float forceX**: The horizontal force to apply.
- **float forceY**: The vertical force to apply.
- **float x**: The X coordinate where damage occurs.
- **float y**: The Y coordinate where damage occurs.

---

<a id="combat--damage-methods-damagenetworked"></a>
#### `public static void Damage_Networked(MonoBehaviour damageSender, GameObject damageReciever, int damage, DamageType type, float forceX, float forceY, float x, float y)`

Applies damage to an object with network synchronization based on damage policies.
 This method enforces damage rules between different entity types and handles special
 cases for certain damage sources.

**Parameters:**
- **MonoBehaviour damageSender**: The entity causing the damage.
- **GameObject damageReciever**: The object receiving the damage.
- **int damage**: The amount of damage to deal.
- **DamageType type**: The type of damage being dealt.
- **float forceX**: The horizontal force to apply.
- **float forceY**: The vertical force to apply.
- **float x**: The X coordinate where damage occurs.
- **float y**: The Y coordinate where damage occurs.

---

<a id="combat--damage-methods-damageblock"></a>
#### `public static void DamageBlock(MonoBehaviour damageSender, Block b, int damage, DamageType damageType, float forceX, float forceY)`

Damages a specific block with network synchronization. This is a convenience method
 that wraps Damage_Networked for block-specific damage.

**Parameters:**
- **MonoBehaviour damageSender**: The entity causing the damage.
- **Block b**: The block to damage.
- **int damage**: The amount of damage to deal.
- **DamageType damageType**: The type of damage being dealt.
- **float forceX**: The horizontal force to apply.
- **float forceY**: The vertical force to apply.

---

<a id="combat--damage-methods-damageground"></a>
#### `public static bool DamageGround(MonoBehaviour damageSender, int damage, DamageType damageType, float range, float x, float y, Collider[] ignoreTheseColliders = null, bool groundLayerStrict = false)`

Damages ground and damageable objects within a spherical area with network
 synchronization. This is the standard method for dealing environmental damage that
 should be replicated to all players.

**Parameters:**
- **MonoBehaviour damageSender**: The entity causing the damage.
- **int damage**: The amount of damage to deal.
- **DamageType damageType**: The type of damage being dealt.
- **float range**: The diameter of the damage area (internally halved for radius calculation).
- **float x**: The X coordinate of the damage center.
- **float y**: The Y coordinate of the damage center.
- **Collider[] ignoreTheseColliders = null**: Optional array of colliders to exclude from damage.
- **bool groundLayerStrict = false**: If true, only damages ground layer objects; if false, damages both ground and damageable objects.

**Returns:**
- `bool`: True if any objects were damaged, false otherwise.

---

<a id="combat--damage-methods-damageground"></a>
#### `public static bool DamageGround(MonoBehaviour damageSender, int damage, DamageType damageType, float width, float height, float x, float y, bool debugDraw, Collider[] ignoreTheseColliders = null)`

Damages ground and damageable objects within a rectangular area with network
 synchronization. Uses a larger sphere check for initial object detection, then
 filters by rectangular bounds for precise area damage.

**Parameters:**
- **MonoBehaviour damageSender**: The entity causing the damage.
- **int damage**: The amount of damage to deal.
- **DamageType damageType**: The type of damage being dealt.
- **float width**: The width of the damage rectangle (automatically increased by 8 units internally).
- **float height**: The height of the damage rectangle (automatically increased by 8 units internally).
- **float x**: The X coordinate of the damage center.
- **float y**: The Y coordinate of the damage center.
- **bool debugDraw**: If true, enables debug drawing (currently no implementation).
- **Collider[] ignoreTheseColliders = null**: Optional array of colliders to exclude from damage.

**Returns:**
- `bool`: True if any objects were damaged, false otherwise.

---

<a id="combat--damage-methods-damagegroundlocal"></a>
#### `public static bool DamageGroundLocal(MonoBehaviour damageSender, int damage, DamageType damageType, float range, float x, float y, Collider[] ignoreTheseColliders = null, bool strictlyGround = false)`

Damages ground and damageable objects within a spherical area locally without
 network synchronization. Primarily used for client-side damage effects that don't
 need to be replicated across the network.

**Parameters:**
- **MonoBehaviour damageSender**: The entity causing the damage.
- **int damage**: The amount of damage to deal.
- **DamageType damageType**: The type of damage being dealt.
- **float range**: The diameter of the damage area (internally halved for radius calculation).
- **float x**: The X coordinate of the damage center.
- **float y**: The Y coordinate of the damage center.
- **Collider[] ignoreTheseColliders = null**: Optional array of colliders to exclude from damage.
- **bool strictlyGround = false**: If true, only damages ground layer objects; if false, damages both ground and damageable objects.

**Returns:**
- `bool`: True if any objects were damaged, false otherwise.

---

<a id="combat--damage-methods-isindestructibleground"></a>
#### `public static bool IsIndestructibleGround(float range, float x, float y, Collider[] ignoreTheseColliders = null, bool groundLayerStrict = false)`

Checks if there is any indestructible ground (blocks with health greater than 200)
 within the specified spherical area. Used to determine if an area contains terrain
 that cannot be destroyed.

**Parameters:**
- **float range**: The diameter of the check area (internally halved for radius calculation).
- **float x**: The X coordinate of the check center.
- **float y**: The Y coordinate of the check center.
- **Collider[] ignoreTheseColliders = null**: Optional array of colliders to exclude from the check.
- **bool groundLayerStrict = false**: If true, only checks ground layer objects; if false, checks both ground and damageable objects.

**Returns:**
- `bool`: True if any indestructible ground is found, false otherwise.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-sendrollblockrpc"></a>
#### `public static void SendRollBlockRPC(FallingBlock block, int direction)`

Sends network RPCs to synchronize a falling block being rolled by a player. First
 sets the player pushing the block, then sends the roll direction to all clients.

**Parameters:**
- **FallingBlock block**: The falling block being rolled.
- **int direction**: The direction of the roll (typically -1 or 1).

---

<a id="position--physics-methods-setblockbeingpushedbyplayer"></a>
#### `private void SetBlockBeingPushedByPlayer(Block block, PID player, float timeStamp)`

Sets which player is currently pushing a falling block, used for network ownership
 tracking. Only updates if the provided timestamp is earlier than the existing
 timestamp.

**Parameters:**
- **Block block**: The block being pushed (must be a FallingBlock).
- **PID player**: The player ID pushing the block.
- **float timeStamp**: The timestamp of when the push started.

---

<a id="position--physics-methods-settleblockrpc"></a>
#### `public static void SettleBlockRPC(Block block, float X, float Y, int colOffset, float final_zAngle)`

Handles the network RPC for settling a falling block after it has been rolled. Only
 processes the settlement if the RPC sender matches the player who pushed the block
 or if no player is assigned.

**Parameters:**
- **Block block**: The block to settle (must be a FallingBlock).
- **float X**: The final X position for the block.
- **float Y**: The final Y position for the block.
- **int colOffset**: The column offset for settlement.
- **float final_zAngle**: The final Z-axis rotation angle.

---

<a id="entity-spawning"></a>
## Entity Spawning

<a id="entity-spawning-methods"></a>
### Methods

<a id="entity-spawning-methods-spawndronenetworked"></a>
#### `public static Drone SpawnDrone_Networked(Drone dronePrefab, BroBase followBro, float x, float y, float xI, float yI)`

Spawns a drone with network synchronization that follows a specific hero character.
 The drone is linked to a BroBase instance for following behavior.

**Parameters:**
- **Drone dronePrefab**: The drone prefab to instantiate.
- **BroBase followBro**: The hero character the drone should follow.
- **float x**: The X coordinate to spawn at.
- **float y**: The Y coordinate to spawn at.
- **float xI**: The initial horizontal velocity.
- **float yI**: The initial vertical velocity.

**Returns:**
- `Drone`: The spawned drone instance.

---

<a id="entity-spawning-methods-spawnmooklocal"></a>
#### `public static Mook SpawnMook_Local(Mook mookPrefab, float x, float y, float xI, float yI, bool tumble, bool useParachuteDelay, bool useParachute, bool onFire, bool isAlert)`

Spawns a mook locally without network synchronization. Used for client-side mook
 spawning that doesn't need to be replicated.

**Parameters:**
- **Mook mookPrefab**: The mook prefab to instantiate.
- **float x**: The X coordinate to spawn at.
- **float y**: The Y coordinate to spawn at.
- **float xI**: The initial horizontal velocity.
- **float yI**: The initial vertical velocity.
- **bool tumble**: Whether the mook should tumble on spawn.
- **bool useParachuteDelay**: Whether to delay parachute deployment.
- **bool useParachute**: Whether the mook should use a parachute.
- **bool onFire**: Whether the mook spawns on fire.
- **bool isAlert**: Whether the mook spawns in an alert state.

**Returns:**
- `Mook`: The spawned mook instance.

---

<a id="entity-spawning-methods-spawnmooknetworked"></a>
#### `public static Mook SpawnMook_Networked(Mook mookPrefab, float x, float y, float xI, float yI, bool tumble, bool useParachuteDelay, bool useParachute, bool onFire, bool isAlert)`

Spawns a mook with network synchronization. Creates the mook on all connected
 clients and synchronizes its spawn state including alert status.

**Parameters:**
- **Mook mookPrefab**: The mook prefab to instantiate.
- **float x**: The X coordinate to spawn at.
- **float y**: The Y coordinate to spawn at.
- **float xI**: The initial horizontal velocity.
- **float yI**: The initial vertical velocity.
- **bool tumble**: Whether the mook should tumble on spawn.
- **bool useParachuteDelay**: Whether to delay parachute deployment.
- **bool useParachute**: Whether the mook should use a parachute.
- **bool onFire**: Whether the mook spawns on fire.
- **bool isAlert**: Whether the mook spawns in an alert state.

**Returns:**
- `Mook`: The spawned mook instance.

---

<a id="entity-spawning-methods-spawnmookjumpingnetworked"></a>
#### `public static Mook SpawnMookJumping_Networked(Mook mookPrefab, float x, float y, float xI, float yI, bool forceJump, bool tumble, bool onFire, bool isAlert, bool panicSound, bool laughSound)`

Spawns a mook in a jumping state with network synchronization. Includes additional
 parameters for forced jumping and sound effects on spawn.

**Parameters:**
- **Mook mookPrefab**: The mook prefab to instantiate.
- **float x**: The X coordinate to spawn at.
- **float y**: The Y coordinate to spawn at.
- **float xI**: The initial horizontal velocity.
- **float yI**: The initial vertical velocity.
- **bool forceJump**: Whether to force the mook to jump on spawn.
- **bool tumble**: Whether the mook should tumble.
- **bool onFire**: Whether the mook spawns on fire.
- **bool isAlert**: Whether the mook spawns in an alert state.
- **bool panicSound**: Whether to play panic sound on spawn.
- **bool laughSound**: Whether to play laugh sound on spawn.

**Returns:**
- `Mook`: The spawned mook instance.

---

<a id="entity-spawning-methods-spawnresourcenetworked"></a>
#### `public static void SpawnResource_Networked(string resourceName, float x, float y, string tag = null)`

Spawns a resource by name with network synchronization. Uses the
 InstantiationController to resolve legacy resource names to prefabs.

**Parameters:**
- **string resourceName**: The legacy resource name to spawn.
- **float x**: The X coordinate to spawn at.
- **float y**: The Y coordinate to spawn at.
- **string tag = null**: Optional tag to assign to the spawned object for later reference (converted to uppercase).

---

<a id="entity-spawning-methods-spawnresourcenetworkedblock"></a>
#### `public static void SpawnResource_Networked_Block(GameObject prefab, float x, float y, string tag = null)`

Spawns a block-based resource with network synchronization. Handles block
 initialization, immediate step-on notifications, and optional tagging for later
 reference.

**Parameters:**
- **GameObject prefab**: The block prefab to instantiate.
- **float x**: The X coordinate to spawn at.
- **float y**: The Y coordinate to spawn at.
- **string tag = null**: Optional tag to assign to the spawned object for later reference (converted to uppercase).

---

<a id="entity-spawning-methods-spawntestvandammenetworked"></a>
#### `public static TestVanDammeAnim SpawnTestVanDamme_Networked(TestVanDammeAnim vanDamPrefab, float x, float y, float xI, float yI, bool tumble, bool useParachuteDelay, bool useParachute, bool onFire)`

Spawns a TestVanDammeAnim (hero character) with network synchronization. Creates the
 character on all connected clients and synchronizes its spawn state.

**Parameters:**
- **TestVanDammeAnim vanDamPrefab**: The TestVanDammeAnim prefab to instantiate.
- **float x**: The X coordinate to spawn at.
- **float y**: The Y coordinate to spawn at.
- **float xI**: The initial horizontal velocity.
- **float yI**: The initial vertical velocity.
- **bool tumble**: Whether the character should tumble on spawn.
- **bool useParachuteDelay**: Whether to delay parachute deployment.
- **bool useParachute**: Whether the character should use a parachute.
- **bool onFire**: Whether the character spawns on fire.

**Returns:**
- `TestVanDammeAnim`: The spawned TestVanDammeAnim instance.

---

<a id="entity-spawning-methods-spawnvehiclenetworked"></a>
#### `public static Tank SpawnVehicle_Networked(Tank vehiclePrefab, float x, float y, float xI, float yI, bool isAlert)`

Spawns a vehicle (tank) with network synchronization. Creates the vehicle on all
 connected clients with synchronized movement and alert state.

**Parameters:**
- **Tank vehiclePrefab**: The tank prefab to instantiate.
- **float x**: The X coordinate to spawn at.
- **float y**: The Y coordinate to spawn at.
- **float xI**: The initial horizontal velocity.
- **float yI**: The initial vertical velocity.
- **bool isAlert**: Whether the vehicle spawns in an alert state.

**Returns:**
- `Tank`: The spawned tank instance.

---

<a id="entity-spawning-methods-spawnvillagernetworked"></a>
#### `public static Villager SpawnVillager_Networked(Villager villagerPrefab, float x, float y, float xI, float yI, bool tumble, bool useParachuteDelay, bool useParachute, bool onFire, bool isAlert, int armedPlayerNum)`

Spawns a villager with network synchronization. Includes support for armed villagers
 that can be associated with a specific player.

**Parameters:**
- **Villager villagerPrefab**: The villager prefab to instantiate.
- **float x**: The X coordinate to spawn at.
- **float y**: The Y coordinate to spawn at.
- **float xI**: The initial horizontal velocity.
- **float yI**: The initial vertical velocity.
- **bool tumble**: Whether the villager should tumble on spawn.
- **bool useParachuteDelay**: Whether to delay parachute deployment.
- **bool useParachute**: Whether the villager should use a parachute.
- **bool onFire**: Whether the villager spawns on fire.
- **bool isAlert**: Whether the villager spawns in an alert state.
- **int armedPlayerNum**: The player number if this is an armed villager, or -1 for unarmed.

**Returns:**
- `Villager`: The spawned villager instance.

---

<a id="entity-spawning-fields"></a>
### Fields

<a id="entity-spawning-fields-currentactivedeadmooksinscene"></a>
#### `public static int currentActiveDeadMooksInScene`

Tracks the current number of active dead mooks (animated corpses or death animations
 still playing). Used to manage visual corpse limits and performance.

---

<a id="entity-spawning-fields-currentactivemooksinscene"></a>
#### `public static int currentActiveMooksInScene`

Tracks the current number of active (alive) mooks in the scene. Used by spawn
 systems to manage enemy population and by the alarm system for threat assessment.

---

<a id="entity-spawning-fields-currentdeadmooksinscene"></a>
#### `public static int currentDeadMooksInScene`

Tracks the current number of dead mooks in the scene. Used for cleanup and
 performance management of corpses.

---
