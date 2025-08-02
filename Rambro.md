# Rambro

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [FireWeapon](#combat--damage-methods-fireweapon)
  - [Fields](#combat--damage-fields)
    - [bulletShell](#combat--damage-fields-bulletshell)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### `protected override void Awake()`

Initializes the Rambro instance by marking it as a hero character before calling the
 base Awake method. This simple initialization reflects Rambro's nature as the
 starter hero with minimal customizations.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-fireweapon"></a>
#### `protected override void FireWeapon(float x, float y, float xSpeed, float ySpeed)`

Fires Rambro's weapon with visual bullet shell ejection effect. When attached to a
 zipline, adjusts gun sprite positioning. Rambro's simple firing behavior creates a
 shell casing effect and delegates actual projectile spawning to the base method.

**Parameters:**
- **float x**: X position for projectile spawn
- **float y**: Y position for projectile spawn
- **float xSpeed**: X velocity for projectile
- **float ySpeed**: Y velocity for projectile

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-bulletshell"></a>
#### `public Shrapnel bulletShell`

Shrapnel prefab used to create bullet shell casing effects when firing. Ejected
 shells fly backward relative to Rambro's facing direction with realistic physics.

---
