# BroforceObject

## Table of Contents
- [Position & Physics](#position--physics)
  - [Methods](#position--physics-methods)
    - [SetPosition](#position--physics-methods-setposition)
    - [SetSpeed](#position--physics-methods-setspeed)
    - [SetXY](#position--physics-methods-setxy)
    - [SetXY](#position--physics-methods-setxy)
  - [Properties](#position--physics-properties)
    - [X](#position--physics-properties-x)
    - [Y](#position--physics-properties-y)
  - [Fields](#position--physics-fields)
    - [x](#position--physics-fields-x)
    - [xI](#position--physics-fields-xi)
    - [y](#position--physics-fields-y)
    - [yI](#position--physics-fields-yi)
- [Environmental Interaction](#environmental-interaction)
  - [Methods](#environmental-interaction-methods)
    - [AttachMe](#environmental-interaction-methods-attachme)
    - [CrumbleBridge](#environmental-interaction-methods-crumblebridge)
    - [Disturb](#environmental-interaction-methods-disturb)
    - [HideOtherAttachments](#environmental-interaction-methods-hideotherattachments)
  - [Fields](#environmental-interaction-fields)
    - [chainAnchor](#environmental-interaction-fields-chainanchor)
    - [collapsed](#environmental-interaction-fields-collapsed)
    - [otherAttachments](#environmental-interaction-fields-otherattachments)
- [Character State & Effects](#character-state--effects)
  - [Methods](#character-state--effects-methods)
    - [ForgetPlayer](#character-state--effects-methods-forgetplayer)
    - [GetHealthPercentage](#character-state--effects-methods-gethealthpercentage)
    - [IsAlive](#character-state--effects-methods-isalive)
  - [Fields](#character-state--effects-fields)
    - [destroyed](#character-state--effects-fields-destroyed)
    - [health](#character-state--effects-fields-health)
    - [maxHealth](#character-state--effects-fields-maxhealth)
    - [protectedFromDestruction](#character-state--effects-fields-protectedfromdestruction)
- [Helper & Utility](#helper--utility)
  - [Fields](#helper--utility-fields)
    - [predabroTarget](#helper--utility-fields-predabrotarget)

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-setposition"></a>
#### SetPosition

Sets the object's world position to the specified coordinates while preserving the
 current Z position. Updates the internal X and Y fields to match the new transform
 position.

**Parameters:**
- **pos** (`Vector3`): The new position vector (only X and Y components are used, Z is preserved from current transform)

---

<a id="position--physics-methods-setspeed"></a>
#### SetSpeed

Virtual method for setting the object's velocity. Base implementation is empty -
 derived classes should override to implement velocity changes.

**Parameters:**
- **xi** (`float`): The horizontal velocity component
- **yi** (`float`): The vertical velocity component

---

<a id="position--physics-methods-setxy"></a>
#### SetXY

Updates the internal X and Y coordinate fields directly without modifying the
 transform position. This method only updates the backing fields for the X and Y
 properties.

**Parameters:**
- **x** (`float`): The new X coordinate value to store
- **y** (`float`): The new Y coordinate value to store

---

<a id="position--physics-methods-setxy"></a>
#### SetXY

Convenience method that extracts the X and Y position from a transform and calls
 SetXY(float, float) to update the internal coordinate fields.

**Parameters:**
- **t** (`Transform`): The transform whose position will be used to set the X and Y coordinates

---

<a id="position--physics-properties"></a>
### Properties

<a id="position--physics-properties-x"></a>
#### X

Gets or sets the object's X position coordinate. This property provides access to
 the private x field which stores the horizontal position.

---

<a id="position--physics-properties-y"></a>
#### Y

Gets or sets the object's Y position coordinate. This property provides access to
 the private y field which stores the vertical position.

---

<a id="position--physics-fields"></a>
### Fields

<a id="position--physics-fields-x"></a>
#### x

Private backing field that stores the object's X coordinate position. Serialized for
 persistence and accessed through the X property.

---

<a id="position--physics-fields-xi"></a>
#### xI

The object's horizontal velocity component. Used for physics calculations and
 movement updates in derived classes.

---

<a id="position--physics-fields-y"></a>
#### y

Private backing field that stores the object's Y coordinate position. Serialized for
 persistence and accessed through the Y property.

---

<a id="position--physics-fields-yi"></a>
#### yI

The object's vertical velocity component. Used for physics calculations and movement
 updates in derived classes.

---

<a id="environmental-interaction"></a>
## Environmental Interaction

<a id="environmental-interaction-methods"></a>
### Methods

<a id="environmental-interaction-methods-attachme"></a>
#### AttachMe

Attaches another GameObject to this object by adding it to the otherAttachments
 list. Used by the attachment system to track objects that are connected to this one.

**Parameters:**
- **t** (`Transform`): The transform of the GameObject to attach

---

<a id="environmental-interaction-methods-crumblebridge"></a>
#### CrumbleBridge

Virtual method that triggers a bridge crumbling event. The base implementation only
 invokes the OnCrumbleBridge event if handlers are subscribed. Derived classes can
 override to add specific crumbling behavior.

**Parameters:**
- **chance** (`float`): The probability or intensity of the crumbling effect (unused in base implementation)

---

<a id="environmental-interaction-methods-disturb"></a>
#### Disturb

Triggers a disturbance event on this object. If the object has a chain anchor, it
 collapses the chain. Then invokes the OnDisturb event if any handlers are
 subscribed. Can be called via RPC for network synchronization.

---

<a id="environmental-interaction-methods-hideotherattachments"></a>
#### HideOtherAttachments

Hides all attached objects by sending them a "Collapse" message and deactivating
 their GameObjects. Iterates through the otherAttachments list and processes each
 non-null attachment.

---

<a id="environmental-interaction-fields"></a>
### Fields

<a id="environmental-interaction-fields-chainanchor"></a>
#### chainAnchor

Reference to a ChainAnchor component that can connect this object to chains or
 ropes. When the object is disturbed, the chain anchor will collapse if present.

---

<a id="environmental-interaction-fields-collapsed"></a>
#### collapsed

Flag indicating whether this object has collapsed or fallen. Used by environmental
 systems to track the state of destructible or physics-enabled objects.

---

<a id="environmental-interaction-fields-otherattachments"></a>
#### otherAttachments

List of GameObjects that are attached to this object. Used by the attachment system
 to track and manage connected objects. Initialized as an empty list.

---

<a id="character-state--effects"></a>
## Character State & Effects

<a id="character-state--effects-methods"></a>
### Methods

<a id="character-state--effects-methods-forgetplayer"></a>
#### ForgetPlayer

Virtual method called when a player should be forgotten by this object. Base
 implementation is empty - derived classes override to implement AI behavior changes
 when players die or disconnect.

**Parameters:**
- **playerNum** (`int`): The player number (0-3) that should be forgotten
- **confuseMooks** (`bool`): If true, mooks should become confused instead of simply forgetting the player
- **amuseMooks** (`bool`): If true, mooks should laugh at the dead player instead of forgetting them

---

<a id="character-state--effects-methods-gethealthpercentage"></a>
#### GetHealthPercentage

Calculates the object's health as a percentage of its maximum health. Returns a
 value between 0 and 1, clamped to prevent invalid percentages.

**Returns:**
- The health percentage as a float between 0.0 (dead) and 1.0 (full health)

---

<a id="character-state--effects-methods-isalive"></a>
#### IsAlive

Checks if the object is still alive based on its health value. Returns true if
 health is greater than 0, false otherwise.

**Returns:**
- True if the object has health remaining (health > 0), false if dead or destroyed

---

<a id="character-state--effects-fields"></a>
### Fields

<a id="character-state--effects-fields-destroyed"></a>
#### destroyed

Flag indicating whether this object has been destroyed. Used to prevent multiple
 destruction calls and to track object lifecycle state.

---

<a id="character-state--effects-fields-health"></a>
#### health

The object's current health points. Defaults to 3. When health reaches 0 or below,
 the object is considered dead as determined by IsAlive().

---

<a id="character-state--effects-fields-maxhealth"></a>
#### maxHealth

The object's maximum health capacity used for calculating health percentage.
 Defaults to -1, which should be set by derived classes to an appropriate value.

---

<a id="character-state--effects-fields-protectedfromdestruction"></a>
#### protectedFromDestruction

When true, prevents this object from being destroyed by normal damage or destruction
 calls. Used for invincible objects or during special game states.

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-fields"></a>
### Fields

<a id="helper--utility-fields-predabrotarget"></a>
#### predabroTarget

Reference to a PredabroTarget component used by the Predabro enemy type for
 targeting logic. Hidden in inspector as it's managed programmatically.

---
