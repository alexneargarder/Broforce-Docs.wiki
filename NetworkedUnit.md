# NetworkedUnit

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
- [Position & Physics](#position--physics)
  - [Properties](#position--physics-properties)
    - [Direction](#position--physics-properties-direction)
    - [DirectionSynced](#position--physics-properties-directionsynced)
    - [DirectionVec](#position--physics-properties-directionvec)
    - [XY](#position--physics-properties-xy)
- [Character State & Effects](#character-state--effects)
  - [Properties](#character-state--effects-properties)
    - [IsEnemy](#character-state--effects-properties-isenemy)
    - [IsHero](#character-state--effects-properties-ishero)
    - [IsMook](#character-state--effects-properties-ismook)
  - [Fields](#character-state--effects-fields)
    - [isHero](#character-state--effects-fields-ishero)
- [Unit Management](#unit-management)
  - [Properties](#unit-management-properties)
    - [playerNum](#unit-management-properties-playernum)
  - [Fields](#unit-management-fields)
    - [_playerNum](#unit-management-fields-playernum)
- [AI Awareness](#ai-awareness)
  - [Properties](#ai-awareness-properties)
    - [IsLocalMook](#ai-awareness-properties-islocalmook)
  - [Fields](#ai-awareness-fields)
    - [enemyAI](#ai-awareness-fields-enemyai)
    - [enemyAIOnChildOrParent](#ai-awareness-fields-enemyaionchildorparent)
- [Networking & RPC](#networking--rpc)
  - [Methods](#networking--rpc-methods)
    - [ReadyTobeSynced](#networking--rpc-methods-readytobesynced)
  - [Fields](#networking--rpc-fields)
    - [syncedDirection](#networking--rpc-fields-synceddirection)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### Awake

Initializes the unit by setting maxHealth to the current health value. Called once
 when the unit is first instantiated.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-properties"></a>
### Properties

<a id="position--physics-properties-direction"></a>
#### Direction

Gets the facing direction of the unit as an integer. Returns -1 if facing left
 (negative X scale), 1 if facing right (positive X scale).

---

<a id="position--physics-properties-directionsynced"></a>
#### DirectionSynced

Gets or sets the synchronized direction as a byte value for network transmission.
 Uses byte value 2 for left direction (-1), 1 for right direction (1). When set,
 updates the unit's transform scale and internal syncedDirection field. This property
 does not use interpolation during synchronization.

---

<a id="position--physics-properties-directionvec"></a>
#### DirectionVec

Gets the full local scale vector of the unit's transform. Can be used to get both
 direction and scale information.

---

<a id="position--physics-properties-xy"></a>
#### XY

Gets or sets the 2D position of the unit as a Vector2. This property is synchronized
 across the network. Getting returns the current X and Y position from BroforceObject
 base class. Setting updates the position via SetXY method.

---

<a id="character-state--effects"></a>
## Character State & Effects

<a id="character-state--effects-properties"></a>
### Properties

<a id="character-state--effects-properties-isenemy"></a>
#### IsEnemy

Gets whether this unit is an enemy. Calculated based on whether the unit is a hero
 or RescueBro. If not a hero and not a RescueBro, the unit is considered an enemy.
 This value is cached after first access for performance.

---

<a id="character-state--effects-properties-ishero"></a>
#### IsHero

Gets whether this unit is a hero (player character). Based on the internal isHero
 field set by derived classes.

---

<a id="character-state--effects-properties-ismook"></a>
#### IsMook

Gets whether this unit is specifically a Mook enemy type. Returns true if the unit's
 type inherits from Mook class.

---

<a id="character-state--effects-fields"></a>
### Fields

<a id="character-state--effects-fields-ishero"></a>
#### isHero

Protected field that determines if this unit is a hero (player character). Set to
 true by hero classes during initialization.

---

<a id="unit-management"></a>
## Unit Management

<a id="unit-management-properties"></a>
### Properties

<a id="unit-management-properties-playernum"></a>
#### playerNum

Gets or sets the player number that owns this unit. Default value is -1, indicating
 no player ownership. Used to associate units with specific players in multiplayer.

---

<a id="unit-management-fields"></a>
### Fields

<a id="unit-management-fields-playernum"></a>
#### _playerNum

Backing field for the playerNum property. Stores the player number that owns this
 unit. Default value is -1, indicating no player ownership.

---

<a id="ai-awareness"></a>
## AI Awareness

<a id="ai-awareness-properties"></a>
### Properties

<a id="ai-awareness-properties-islocalmook"></a>
#### IsLocalMook

Gets whether this unit is a mook (enemy) that should be controlled locally. Returns
 true if the unit has an enemyAI or enemyAIOnChildOrParent component and is owned by
 the local player. Used to determine which client should control the AI behavior in
 multiplayer.

---

<a id="ai-awareness-fields"></a>
### Fields

<a id="ai-awareness-fields-enemyai"></a>
#### enemyAI

Reference to the PolymorphicAI component that controls this unit's AI behavior. Used
 for enemy units that have their AI component on the same GameObject.

---

<a id="ai-awareness-fields-enemyaionchildorparent"></a>
#### enemyAIOnChildOrParent

Reference to a PolymorphicAI component that might be on a child or parent
 GameObject. Used for units where the AI component is not directly on this
 GameObject.

---

<a id="networking--rpc"></a>
## Networking & RPC

<a id="networking--rpc-methods"></a>
### Methods

<a id="networking--rpc-methods-readytobesynced"></a>
#### ReadyTobeSynced

Determines if the unit is ready to be synchronized across the network. Returns true
 only if both X and Y position values are non-negative. This prevents synchronization
 of units that haven't been properly positioned yet.

**Returns:**
- True if the unit's position is valid (both X and Y >= 0), false otherwise

---

<a id="networking--rpc-fields"></a>
### Fields

<a id="networking--rpc-fields-synceddirection"></a>
#### syncedDirection

Stores the synchronized direction value (-1 for left, 1 for right). Updated when
 DirectionSynced property is set from network synchronization.

---
