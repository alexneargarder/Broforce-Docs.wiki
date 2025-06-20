# Alien

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Start](#unity-lifecycle--setup-methods-start)
    - [Update](#unity-lifecycle--setup-methods-update)
- [Position & Physics](#position--physics)
  - [Methods](#position--physics-methods)
    - [AnimateActualJumpingFrames](#position--physics-methods-animateactualjumpingframes)
    - [GetEnemyMovement](#position--physics-methods-getenemymovement)
    - [NotPressingJump](#position--physics-methods-notpressingjump)
  - [Properties](#position--physics-properties)
    - [WallDrag](#position--physics-properties-walldrag)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [Death](#combat--damage-methods-death)
    - [FallDamage](#combat--damage-methods-falldamage)
- [Special Abilities](#special-abilities)
  - [Methods](#special-abilities-methods)
    - [CanPassThroughBarriers](#special-abilities-methods-canpassthroughbarriers)
    - [Inseminate](#special-abilities-methods-inseminate)
- [Environmental Interaction](#environmental-interaction)
  - [Methods](#environmental-interaction-methods)
    - [IsAboveLadder](#environmental-interaction-methods-isaboveladder)
    - [IsNearbyLadder](#environmental-interaction-methods-isnearbyladder)
    - [IsOverLadder](#environmental-interaction-methods-isoverladder)
- [Networking & RPC](#networking--rpc)
  - [Methods](#networking--rpc-methods)
    - [UnpackState](#networking--rpc-methods-unpackstate)
- [Helper & Utility](#helper--utility)
  - [Fields](#helper--utility-fields)
    - [lastActionState](#helper--utility-fields-lastactionstate)
    - [lastWallClimbing](#helper--utility-fields-lastwallclimbing)
    - [lastWallDragging](#helper--utility-fields-lastwalldragging)
    - [panicSurroundingMooksDelay](#helper--utility-fields-panicsurroundingmooksdelay)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-start"></a>
#### Start

Initializes the alien unit with enhanced mobility settings for wall climbing and
 jumping

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### Update

Updates the alien's behavior including panic-inducing presence that affects nearby
 enemy units

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-animateactualjumpingframes"></a>
#### AnimateActualJumpingFrames

Animates jumping frames while maintaining proper vertical scale during acrobatic
 movements

---

<a id="position--physics-methods-getenemymovement"></a>
#### GetEnemyMovement

Processes enemy AI movement unless the alien is performing tumbling or somersault
 maneuvers

---

<a id="position--physics-methods-notpressingjump"></a>
#### NotPressingJump

Handles wall climbing state transitions based on directional input when not jumping

---

<a id="position--physics-properties"></a>
### Properties

<a id="position--physics-properties-walldrag"></a>
#### WallDrag

Gets or sets wall dragging state with automatic wall climbing activation based on
 input

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-death"></a>
#### Death

Handles alien death while ensuring proper sprite scaling is maintained

**Parameters:**
- **xI** (`float`): Horizontal force applied to the corpse
- **yI** (`float`): Vertical force applied to the corpse
- **damage** (`DamageObject`): The damage object that caused death

---

<a id="combat--damage-methods-falldamage"></a>
#### FallDamage

Applies fall damage effects based on fall speed and current acrobatic state

**Parameters:**
- **yI** (`float`): The vertical impact velocity (negative values indicate downward motion)

---

<a id="special-abilities"></a>
## Special Abilities

<a id="special-abilities-methods"></a>
### Methods

<a id="special-abilities-methods-canpassthroughbarriers"></a>
#### CanPassThroughBarriers

Determines that aliens can always pass through barrier blocks

**Returns:**
- Always returns true, granting aliens unrestricted barrier passage

---

<a id="special-abilities-methods-inseminate"></a>
#### Inseminate

Prevents face hugger insemination of alien units

**Parameters:**
- **unit** (`AlienFaceHugger`): The AlienFaceHugger attempting insemination
- **xForce** (`float`): Horizontal force component (unused)
- **yForce** (`float`): Vertical force component (unused)

**Returns:**
- Always returns false, making aliens immune to face hugger attacks

---

<a id="environmental-interaction"></a>
## Environmental Interaction

<a id="environmental-interaction-methods"></a>
### Methods

<a id="environmental-interaction-methods-isaboveladder"></a>
#### IsAboveLadder

Determines that aliens never detect ladders below them

**Returns:**
- Always returns false, preventing downward ladder detection

---

<a id="environmental-interaction-methods-isnearbyladder"></a>
#### IsNearbyLadder

Determines that aliens never detect nearby ladders regardless of position

**Parameters:**
- **xOffset** (`float`): Horizontal offset for proximity check (unused)
- **yOffset** (`float`): Vertical offset for proximity check (unused)

**Returns:**
- Always returns false, preventing all ladder proximity detection

---

<a id="environmental-interaction-methods-isoverladder"></a>
#### IsOverLadder

Determines that aliens never interact with ladders when checking overhead positions

**Parameters:**
- **xOffset** (`float`): Horizontal offset for ladder detection (unused)
- **ladderXPos** (`out float`): Output parameter for ladder X position (not set)

**Returns:**
- Always returns false, preventing overhead ladder detection

---

<a id="networking--rpc"></a>
## Networking & RPC

<a id="networking--rpc-methods"></a>
### Methods

<a id="networking--rpc-methods-unpackstate"></a>
#### UnpackState

Deserializes network state and applies death state if the unit was dead

**Parameters:**
- **stream** (`UnityStream`): The network stream containing serialized state data

**Returns:**
- The stream after unpacking for potential further processing

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-fields"></a>
### Fields

<a id="helper--utility-fields-lastactionstate"></a>
#### lastActionState

Stores the previous action state for state transition detection

---

<a id="helper--utility-fields-lastwallclimbing"></a>
#### lastWallClimbing

Tracks the previous frame's wall climbing state for transition detection

---

<a id="helper--utility-fields-lastwalldragging"></a>
#### lastWallDragging

Tracks the previous frame's wall dragging state for transition detection

---

<a id="helper--utility-fields-panicsurroundingmooksdelay"></a>
#### panicSurroundingMooksDelay

Countdown timer controlling the panic aura effect frequency in seconds

---
