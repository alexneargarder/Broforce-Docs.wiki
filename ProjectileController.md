# ProjectileController

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
  - [Properties](#unity-lifecycle--setup-properties)
    - [instance](#unity-lifecycle--setup-properties-instance)
  - [Fields](#unity-lifecycle--setup-fields)
    - [inst](#unity-lifecycle--setup-fields-inst)
- [Projectile Spawning](#projectile-spawning)
  - [Methods](#projectile-spawning-methods)
    - [SpawnGrenadeLocally](#projectile-spawning-methods-spawngrenadelocally)
    - [SpawnGrenadeOverNetwork](#projectile-spawning-methods-spawngrenadeovernetwork)
    - [SpawnLaserBeamLocally](#projectile-spawning-methods-spawnlaserbeamlocally)
    - [SpawnLaserBeamOverNetwork](#projectile-spawning-methods-spawnlaserbeamovernetwork)
    - [SpawnProjectileLocally](#projectile-spawning-methods-spawnprojectilelocally)
    - [SpawnProjectileLocally](#projectile-spawning-methods-spawnprojectilelocally)
    - [SpawnProjectileLocally](#projectile-spawning-methods-spawnprojectilelocally)
    - [SpawnProjectileOverNetwork](#projectile-spawning-methods-spawnprojectileovernetwork)
    - [SummonPortalNetworked](#projectile-spawning-methods-summonportalnetworked)
- [Projectile Return System](#projectile-return-system)
  - [Methods](#projectile-return-system-methods)
    - [CheckReturnZone](#projectile-return-system-methods-checkreturnzone)
    - [RegisterReturnZone](#projectile-return-system-methods-registerreturnzone)
    - [RemoveReturnZone](#projectile-return-system-methods-removereturnzone)
  - [Fields](#projectile-return-system-fields)
    - [returnZones](#projectile-return-system-fields-returnzones)
- [Prefab Management](#prefab-management)
  - [Methods](#prefab-management-methods)
    - [GetAirstrikeGrenadePrefab](#prefab-management-methods-getairstrikegrenadeprefab)
    - [GetAlienPheromoneGrenadePrefab](#prefab-management-methods-getalienpheromonegrenadeprefab)
    - [GetMechDropGrenadePrefab](#prefab-management-methods-getmechdropgrenadeprefab)
  - [Fields](#prefab-management-fields)
    - [airstrikeGrenade](#prefab-management-fields-airstrikegrenade)
    - [alienPheromoneGrenade](#prefab-management-fields-alienpheromonegrenade)
    - [allGrenadePrefabs](#prefab-management-fields-allgrenadeprefabs)
    - [allProjectilePrefabs](#prefab-management-fields-allprojectileprefabs)
    - [assasinationTargetPrefab](#prefab-management-fields-assasinationtargetprefab)
    - [brobocop](#prefab-management-fields-brobocop)
    - [broGummerSniperTargetPrefab](#prefab-management-fields-brogummersnipertargetprefab)
    - [fireBallBombardment](#prefab-management-fields-fireballbombardment)
    - [goldenLightProjectile](#prefab-management-fields-goldenlightprojectile)
    - [mechDropGrenade](#prefab-management-fields-mechdropgrenade)
    - [remoteRocketPrefab](#prefab-management-fields-remoterocketprefab)
    - [shellBombardment](#prefab-management-fields-shellbombardment)
    - [targetPrefab](#prefab-management-fields-targetprefab)
    - [targetSystemPrefab](#prefab-management-fields-targetsystemprefab)
    - [teleportTargetPrefab](#prefab-management-fields-teleporttargetprefab)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### Awake

Unity's Awake method that initializes mathematical lookup tables when the
 ProjectileController is first created.

---

<a id="unity-lifecycle--setup-properties"></a>
### Properties

<a id="unity-lifecycle--setup-properties-instance"></a>
#### instance

Gets the singleton instance of ProjectileController. Uses lazy initialization to
 find or create the instance when first accessed.

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-inst"></a>
#### inst

Private static field that stores the singleton instance of ProjectileController.

---

<a id="projectile-spawning"></a>
## Projectile Spawning

<a id="projectile-spawning-methods"></a>
### Methods

<a id="projectile-spawning-methods-spawngrenadelocally"></a>
#### SpawnGrenadeLocally

Spawns a grenade locally without network synchronization. Sets up the grenade with
 physics parameters and launches it.

**Parameters:**
- **grenadePrefab** (`Grenade`): The grenade prefab to instantiate.
- **firedBy** (`MonoBehaviour`): The MonoBehaviour that threw this grenade.
- **x** (`float`): The X position to spawn the grenade.
- **y** (`float`): The Y position to spawn the grenade.
- **radius** (`float`): The explosion radius of the grenade (passed to SetupGrenade but
 actual usage depends on grenade type).
- **force** (`float`): The explosion force of the grenade (passed to SetupGrenade but
 actual usage depends on grenade type).
- **xI** (`float`): The initial X velocity of the grenade.
- **yI** (`float`): The initial Y velocity of the grenade.
- **playerNum** (`int`): The player number who owns this grenade.
- **seed** (`int`): Random seed for deterministic grenade behavior.

**Returns:**
- The spawned Grenade instance.

---

<a id="projectile-spawning-methods-spawngrenadeovernetwork"></a>
#### SpawnGrenadeOverNetwork

Spawns a grenade across the network for multiplayer synchronization. Creates the
 grenade and sends RPCs to set it up and launch it on all clients. Note: Network
 functionality may not work reliably in mods.

**Parameters:**
- **grenadePrefab** (`Grenade`): The grenade prefab to instantiate.
- **firedBy** (`MonoBehaviour`): The MonoBehaviour that threw this grenade.
- **x** (`float`): The X position to spawn the grenade.
- **y** (`float`): The Y position to spawn the grenade.
- **radius** (`float`): The explosion radius (usage depends on grenade type).
- **force** (`float`): The explosion force (usage depends on grenade type).
- **xI** (`float`): The initial X velocity of the grenade.
- **yI** (`float`): The initial Y velocity of the grenade.
- **playerNum** (`int`): The player number who owns this grenade.
- **lifeM** (`float`): Life multiplier for the grenade. Values less than 1 reduce the
 grenade's fuse time.

**Returns:**
- The spawned Grenade instance.

---

<a id="projectile-spawning-methods-spawnlaserbeamlocally"></a>
#### SpawnLaserBeamLocally

Spawns a laser beam locally without network synchronization. Creates a laser beam
 with specified angle and rotation parameters.

**Parameters:**
- **prefab** (`LaserBeam`): The laser beam prefab to instantiate.
- **FiredBy** (`MonoBehaviour`): The MonoBehaviour that created this laser beam.
- **x** (`float`): The X position to spawn the laser beam.
- **y** (`float`): The Y position to spawn the laser beam.
- **z** (`float`): The Z position to spawn the laser beam.
- **angle** (`float`): The initial angle of the laser beam in degrees.
- **duration** (`float`): How long the laser beam should last in seconds.
- **rotateSpeed** (`float`): The rotation speed of the laser beam in degrees per second.
- **playerNum** (`int`): The player number who owns this laser beam.

**Returns:**
- The spawned LaserBeam instance.

---

<a id="projectile-spawning-methods-spawnlaserbeamovernetwork"></a>
#### SpawnLaserBeamOverNetwork

Spawns a laser beam across the network for multiplayer synchronization. Can target a
 specific transform. Note: Network functionality may not work reliably in mods.

**Parameters:**
- **prefab** (`LaserBeam`): The laser beam prefab to instantiate.
- **FiredBy** (`MonoBehaviour`): The MonoBehaviour that created this laser beam.
- **x** (`float`): The X position to spawn the laser beam.
- **y** (`float`): The Y position to spawn the laser beam.
- **z** (`float`): The Z position to spawn the laser beam.
- **duration** (`float`): How long the laser beam should last in seconds.
- **target** (`Transform`): Optional transform for the laser to track/target.
- **synced** (`bool`): Whether to enable continuous network synchronization.
- **playerNum** (`int`): The player number who owns this laser beam.
- **executeImmediately** (`bool`): Whether to execute the network commands immediately.

**Returns:**
- The spawned LaserBeam instance.

---

<a id="projectile-spawning-methods-spawnprojectilelocally"></a>
#### SpawnProjectileLocally

Spawns a projectile locally without network synchronization. This is the simplest
 overload for local projectile creation.

**Parameters:**
- **projectilePrefab** (`Projectile`): The projectile prefab to instantiate.
- **FiredBy** (`MonoBehaviour`): The MonoBehaviour that fired this projectile (usually the
 character or weapon).
- **x** (`float`): The X position to spawn the projectile.
- **y** (`float`): The Y position to spawn the projectile.
- **xI** (`float`): The initial X velocity of the projectile.
- **yI** (`float`): The initial Y velocity of the projectile.
- **playerNum** (`int`): The player number who owns this projectile.

**Returns:**
- The spawned Projectile instance.

---

<a id="projectile-spawning-methods-spawnprojectilelocally"></a>
#### SpawnProjectileLocally

Spawns a projectile locally with additional z-offset control. The
 AddTemporaryPlayerTarget parameter appears to be unused in this overload.

**Parameters:**
- **prefab** (`Projectile`): The projectile prefab to instantiate.
- **FiredBy** (`MonoBehaviour`): The MonoBehaviour that fired this projectile.
- **x** (`float`): The X position to spawn the projectile.
- **y** (`float`): The Y position to spawn the projectile.
- **xI** (`float`): The initial X velocity of the projectile.
- **yI** (`float`): The initial Y velocity of the projectile.
- **playerNum** (`int`): The player number who owns this projectile.
- **AddTemporaryPlayerTarget** (`bool`): Unused parameter in this overload.
- **_zOffset** (`float`): The Z-axis offset for the projectile spawn position.

**Returns:**
- The spawned Projectile instance.

---

<a id="projectile-spawning-methods-spawnprojectilelocally"></a>
#### SpawnProjectileLocally

Spawns a projectile locally with all available parameters. The synced,
 AddTemporaryPlayerTarget, and executeImmediately parameters appear to be unused in
 local spawning.

**Parameters:**
- **prefab** (`Projectile`): The projectile prefab to instantiate.
- **FiredBy** (`MonoBehaviour`): The MonoBehaviour that fired this projectile.
- **x** (`float`): The X position to spawn the projectile.
- **y** (`float`): The Y position to spawn the projectile.
- **xI** (`float`): The initial X velocity of the projectile.
- **yI** (`float`): The initial Y velocity of the projectile.
- **synced** (`bool`): Unused parameter in local spawning.
- **playerNum** (`int`): The player number who owns this projectile.
- **AddTemporaryPlayerTarget** (`bool`): Unused parameter in local spawning.
- **executeImmediately** (`bool`): Unused parameter in local spawning.
- **_zOffset** (`float`): The Z-axis offset for the projectile spawn position.

**Returns:**
- The spawned Projectile instance.

---

<a id="projectile-spawning-methods-spawnprojectileovernetwork"></a>
#### SpawnProjectileOverNetwork

Spawns a projectile across the network for multiplayer synchronization. Creates the
 projectile and sends RPCs to synchronize its state across all players. Note: Network
 functionality may not work reliably in mods.

**Parameters:**
- **prefab** (`Projectile`): The projectile prefab to instantiate.
- **FiredBy** (`MonoBehaviour`): The MonoBehaviour that fired this projectile.
- **x** (`float`): The X position to spawn the projectile.
- **y** (`float`): The Y position to spawn the projectile.
- **xI** (`float`): The initial X velocity of the projectile.
- **yI** (`float`): The initial Y velocity of the projectile.
- **synced** (`bool`): Whether to enable continuous network synchronization for this
 projectile.
- **playerNum** (`int`): The player number who owns this projectile.
- **AddTemporaryPlayerTarget** (`bool`): Whether to add this projectile as a temporary
 target for the specified player.
- **executeImmediately** (`bool`): Whether to execute the network commands immediately or
 queue them.
- **_zOffset** (`float`): The Z-axis offset for the projectile spawn position.

**Returns:**
- The spawned Projectile instance.

---

<a id="projectile-spawning-methods-summonportalnetworked"></a>
#### SummonPortalNetworked

Spawns a warlock portal across the network with a delay. Only creates the portal if
 spawnPos is not Vector2.zero. Note: Network functionality may not work reliably in
 mods.

**Parameters:**
- **portalPrefab** (`WarlockPortal`): The warlock portal prefab to instantiate.
- **seenPlayerNum** (`int`): The player number associated with this portal.
- **spawnPos** (`Vector2`): The position to spawn the portal. Portal is not created if this
 is Vector2.zero.
- **delay** (`float`): Delay in seconds before the portal activates.

---

<a id="projectile-return-system"></a>
## Projectile Return System

<a id="projectile-return-system-methods"></a>
### Methods

<a id="projectile-return-system-methods-checkreturnzone"></a>
#### CheckReturnZone

Checks if a position is within any registered return zone. If found, updates the
 projectile ownership and provides zone information. Return zones only affect
 projectiles from different players.

**Parameters:**
- **x** (`float`): The X position to check.
- **y** (`float`): The Y position to check.
- **playerNum** (`out int`): The current player number of the projectile. Updated to the
 zone's player number if a zone is found.
- **returnZone** (`out ProjectileReturnZone`): Output parameter that receives the ProjectileReturnZone if one
 is found at the position.
- **zoneFiredBy** (`out MonoBehaviour`): Output parameter that receives the MonoBehaviour that created
 the return zone.

**Returns:**
- True if a return zone was found at the position, false otherwise.

---

<a id="projectile-return-system-methods-registerreturnzone"></a>
#### RegisterReturnZone

Registers a projectile return zone with the controller. Return zones can capture and
 redirect projectiles that enter their area.

**Parameters:**
- **zone** (`ProjectileReturnZone`): The ProjectileReturnZone to register.

---

<a id="projectile-return-system-methods-removereturnzone"></a>
#### RemoveReturnZone

Removes a previously registered projectile return zone from the controller.

**Parameters:**
- **zone** (`ProjectileReturnZone`): The ProjectileReturnZone to unregister.

---

<a id="projectile-return-system-fields"></a>
### Fields

<a id="projectile-return-system-fields-returnzones"></a>
#### returnZones

List of all currently active projectile return zones. These zones can capture and
 redirect projectiles that enter their radius.

---

<a id="prefab-management"></a>
## Prefab Management

<a id="prefab-management-methods"></a>
### Methods

<a id="prefab-management-methods-getairstrikegrenadeprefab"></a>
#### GetAirstrikeGrenadePrefab

Gets the airstrike grenade prefab used for calling in aerial bombardments.

**Returns:**
- The airstrike Grenade prefab.

---

<a id="prefab-management-methods-getalienpheromonegrenadeprefab"></a>
#### GetAlienPheromoneGrenadePrefab

Gets the alien pheromone grenade prefab used for alien-related mechanics.

**Returns:**
- The alien pheromone Grenade prefab.

---

<a id="prefab-management-methods-getmechdropgrenadeprefab"></a>
#### GetMechDropGrenadePrefab

Gets the mech drop grenade prefab used for deploying mechs.

**Returns:**
- The mech drop Grenade prefab.

---

<a id="prefab-management-fields"></a>
### Fields

<a id="prefab-management-fields-airstrikegrenade"></a>
#### airstrikeGrenade

The grenade prefab for airstrike special abilities. Used by character abilities and
 perks to call in aerial bombardment at marked locations. Can be spawned with
 stance-based trajectories (close-range: 30 velocity/70 angle, long-range: 200
 velocity/150 angle) or immediately detonated for instant strikes. Shared with
 SpecialAbilitiesController for consistent access.

---

<a id="prefab-management-fields-alienpheromonegrenade"></a>
#### alienPheromoneGrenade

The grenade prefab for alien pheromone biological warfare. Creates pheromone effects
 that influence alien enemy behavior when detonated. Available as pocketed special
 ammunition pickup. Uses stance-based throwing system (crouching: 30/70 for close
 range, standing: 200/150 for long range) and shares animation behavior with
 airstrike and mech drop abilities.

---

<a id="prefab-management-fields-allgrenadeprefabs"></a>
#### allGrenadePrefabs

Unity Inspector field containing references to all grenade prefabs in the game. Not
 referenced in code but likely populated via Unity Editor for cataloging, validation,
 or potential editor tooling purposes. Serves as a central registry of available
 grenade types.

---

<a id="prefab-management-fields-allprojectileprefabs"></a>
#### allProjectilePrefabs

Unity Inspector field containing references to all projectile prefabs in the game.
 Not referenced in code but likely populated via Unity Editor for cataloging,
 validation, or potential editor tooling purposes. Initialized as empty list in code.

---

<a id="prefab-management-fields-assasinationtargetprefab"></a>
#### assasinationTargetPrefab

The assassination target prefab used by Matilda for marking elimination targets.

---

<a id="prefab-management-fields-brobocop"></a>
#### brobocop

The projectile prefab specifically used by Brobocop character.

---

<a id="prefab-management-fields-brogummersnipertargetprefab"></a>
#### broGummerSniperTargetPrefab

The specialized sniper targeting system prefab used by Bro Gummer.

---

<a id="prefab-management-fields-fireballbombardment"></a>
#### fireBallBombardment

The projectile prefab used for fireball bombardment attacks. Used in
 TimePressureBombardment for Rogueforce procedural generation mode to create
 environmental fire hazards. Spawned at random positions and immediately detonated to
 create explosive fiery bombardment effects.

---

<a id="prefab-management-fields-goldenlightprojectile"></a>
#### goldenLightProjectile

The golden light projectile prefab, likely used for special holy or light-based
 attacks by specific characters or abilities.

---

<a id="prefab-management-fields-mechdropgrenade"></a>
#### mechDropGrenade

The grenade prefab for mech deployment special ability. Acts as a beacon that spawns
 a combat mech on detonation. Part of the pocketed special ammo system - players can
 collect and use this to deploy mechs using stance-based throwing mechanics identical
 to airstrikes. Uses custom animation sequence (row 5, frames 17-24) with deployment
 trigger at frame 4.

---

<a id="prefab-management-fields-remoterocketprefab"></a>
#### remoteRocketPrefab

The prefab for remote-controlled rockets that can be guided by the player.

---

<a id="prefab-management-fields-shellbombardment"></a>
#### shellBombardment

The projectile prefab used for artillery shell bombardment attacks.

---

<a id="prefab-management-fields-targetprefab"></a>
#### targetPrefab

A general-purpose following object prefab that can track targets.

---

<a id="prefab-management-fields-targetsystemprefab"></a>
#### targetSystemPrefab

The targeting system prefab used by Robocop for locking onto enemies.

---

<a id="prefab-management-fields-teleporttargetprefab"></a>
#### teleportTargetPrefab

The remote teleport target prefab used for marking teleportation destinations in
 teleportation-based abilities and mechanics.

---
