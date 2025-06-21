# CheckPoint

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [OnDestroy](#unity-lifecycle--setup-methods-ondestroy)
    - [Start](#unity-lifecycle--setup-methods-start)
    - [Update](#unity-lifecycle--setup-methods-update)
  - [Fields](#unity-lifecycle--setup-fields)
    - [isSetup](#unity-lifecycle--setup-fields-issetup)
- [Checkpoint Activation & State](#checkpoint-activation--state)
  - [Methods](#checkpoint-activation--state-methods)
    - [ActivateInternal](#checkpoint-activation--state-methods-activateinternal)
    - [DelayDeactivate](#checkpoint-activation--state-methods-delaydeactivate)
    - [IsBlockedByUnit](#checkpoint-activation--state-methods-isblockedbyunit)
    - [ReactivateInternal](#checkpoint-activation--state-methods-reactivateinternal)
  - [Fields](#checkpoint-activation--state-fields)
    - [activated](#checkpoint-activation--state-fields-activated)
    - [blockingUnit](#checkpoint-activation--state-fields-blockingunit)
    - [deactivateDelay](#checkpoint-activation--state-fields-deactivatedelay)
    - [flag](#checkpoint-activation--state-fields-flag)
    - [isFinal](#checkpoint-activation--state-fields-isfinal)
- [Configuration & Properties](#configuration--properties)
  - [Fields](#configuration--properties-fields)
    - [airDropCheckPoint](#configuration--properties-fields-airdropcheckpoint)
    - [airDropExtraHeight](#configuration--properties-fields-airdropextraheight)
    - [checkPointID](#configuration--properties-fields-checkpointid)
    - [invisibleCheckPoint](#configuration--properties-fields-invisiblecheckpoint)
- [Audio System](#audio-system)
  - [Fields](#audio-system-fields)
    - [flagRaiseAudioClip](#audio-system-fields-flagraiseaudioclip)
    - [yeahVolume](#audio-system-fields-yeahvolume)
- [Networking & State Synchronization](#networking--state-synchronization)
  - [Methods](#networking--state-synchronization-methods)
    - [PackState](#networking--state-synchronization-methods-packstate)
    - [UnpackState](#networking--state-synchronization-methods-unpackstate)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### `protected virtual void Awake()`

Registers this checkpoint with the Map system and initializes position coordinates.
 Called when the checkpoint GameObject is first created.

---

<a id="unity-lifecycle--setup-methods-ondestroy"></a>
#### `protected override void OnDestroy()`

Removes the steel replacement flag from ground blocks below and adjacent to the
 checkpoint position. This reverses the ground reinforcement applied during setup,
 using raycasts to find the affected blocks.

---

<a id="unity-lifecycle--setup-methods-start"></a>
#### `protected virtual void Start()`

Hides the flag GameObject initially and disables the flag renderer for invisible
 checkpoints. Called after Awake on the first frame when the checkpoint becomes
 active.

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### `protected virtual void Update()`

Handles one-time setup when not in edit mode, reinforces nearby ground blocks,
 detects blocking units, and manages the deactivation delay timer. For non-invisible
 checkpoints, this method raycast-checks blocks directly below the checkpoint and its
 adjacent positions, marking them to be replaced with steel blocks if they collapse
 (excluding cage and sandbag blocks).

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-issetup"></a>
#### `protected bool isSetup`

Tracks whether the one-time setup in Update() has been completed. Prevents repeated
 setup operations and ground reinforcement checks after initial configuration.

---

<a id="checkpoint-activation--state"></a>
## Checkpoint Activation & State

<a id="checkpoint-activation--state-methods"></a>
### Methods

<a id="checkpoint-activation--state-methods-activateinternal"></a>
#### `public virtual void ActivateInternal()`

Activates the checkpoint, raising the flag, playing sound effects, setting it as the
 current spawn point, and triggering end-level sequences for final checkpoints.
 Notifies statistics controller of checkpoint capture and handles special behavior
 for Hell theme levels (portal) vs normal levels (helicopter).

---

<a id="checkpoint-activation--state-methods-delaydeactivate"></a>
#### `public void DelayDeactivate(float time)`

Sets a timer to automatically deactivate the checkpoint after the specified delay.
 Used for temporary checkpoint states or special game modes.

**Parameters:**
- **float time**: Time in seconds before the checkpoint deactivates

---

<a id="checkpoint-activation--state-methods-isblockedbyunit"></a>
#### `public bool IsBlockedByUnit()`

Checks if an evil unit is preventing checkpoint activation by being alive and within
 96 units distance. Final checkpoints detect blocking units during setup to determine
 end-level trigger behavior.

**Returns:**
- `bool`: True if a living evil unit is within blocking range, false otherwise

---

<a id="checkpoint-activation--state-methods-reactivateinternal"></a>
#### `public virtual void ReactivateInternal()`

Sets this checkpoint as the current spawn point without triggering activation
 effects. Used to restore checkpoint state when loading saved games or synchronizing
 multiplayer state.

---

<a id="checkpoint-activation--state-fields"></a>
### Fields

<a id="checkpoint-activation--state-fields-activated"></a>
#### `public bool activated`

Current activation state of the checkpoint. When true, the flag is raised and this
 serves as a valid spawn point. Synchronized across network for multiplayer games.

---

<a id="checkpoint-activation--state-fields-blockingunit"></a>
#### `protected Unit blockingUnit`

Reference to the nearest evil unit found during setup. Used to determine if
 checkpoint activation should be blocked and whether this is a final checkpoint that
 triggers level completion.

---

<a id="checkpoint-activation--state-fields-deactivatedelay"></a>
#### `protected float deactivateDelay`

Countdown timer in seconds for automatic deactivation. When greater than zero,
 decrements each frame and deactivates the checkpoint when reaching zero.

---

<a id="checkpoint-activation--state-fields-flag"></a>
#### `public FlagFlap flag`

Reference to the FlagFlap component that handles the visual flag raising animation.
 The flag GameObject is initially inactive and shown when the checkpoint activates.

---

<a id="checkpoint-activation--state-fields-isfinal"></a>
#### `protected bool isFinal`

Marks this as the level's final checkpoint. When activated, triggers level
 completion sequence (helicopter extraction or hell portal depending on theme). Set
 during setup if evil units are nearby.

---

<a id="configuration--properties"></a>
## Configuration & Properties

<a id="configuration--properties-fields"></a>
### Fields

<a id="configuration--properties-fields-airdropcheckpoint"></a>
#### `public bool airDropCheckPoint`

Determines if players respawn via airdrop parachute animation when spawning at this
 checkpoint. Map system checks this flag when determining spawn method for revived
 players.

---

<a id="configuration--properties-fields-airdropextraheight"></a>
#### `public float airDropExtraHeight = 128f`

Additional height offset in units added to airdrop spawn position when
 airDropCheckPoint is true. Default value of 128 units provides clearance for
 parachute deployment animation.

---

<a id="configuration--properties-fields-checkpointid"></a>
#### `public int checkPointID = -1`

Unique identifier assigned by Map.RegisterCheckPoint() based on registration order.
 Used to track which checkpoint is currently active and for save/load functionality.
 Default value of -1 indicates unregistered.

---

<a id="configuration--properties-fields-invisiblecheckpoint"></a>
#### `public bool invisibleCheckPoint`

When true, all renderers are disabled making the checkpoint completely invisible to
 players. Invisible checkpoints skip ground reinforcement and blocking unit detection
 during setup.

---

<a id="audio-system"></a>
## Audio System

<a id="audio-system-fields"></a>
### Fields

<a id="audio-system-fields-flagraiseaudioclip"></a>
#### `public AudioClip flagRaiseAudioClip`

Custom audio clip played when the checkpoint activates and raises its flag. If null,
 no additional sound is played beyond the standard spatial sound component.

---

<a id="audio-system-fields-yeahvolume"></a>
#### `public float yeahVolume = 0.5f`

Volume level for celebration sound effects. Default 0.5f provides balanced audio.
 Currently unused in the implementation but available for modders to implement custom
 sounds.

---

<a id="networking--state-synchronization"></a>
## Networking & State Synchronization

<a id="networking--state-synchronization-methods"></a>
### Methods

<a id="networking--state-synchronization-methods-packstate"></a>
#### `public override UnityStream PackState(UnityStream stream)`

Serializes the checkpoint's activation state for network synchronization. Only the
 activated boolean is transmitted to keep bandwidth usage minimal.

**Parameters:**
- **UnityStream stream**: Stream to write the serialized state data

**Returns:**
- `UnityStream`: The stream after serialization for method chaining

---

<a id="networking--state-synchronization-methods-unpackstate"></a>
#### `public override UnityStream UnpackState(UnityStream stream)`

Deserializes checkpoint state from network data, restoring activation status and
 triggering visual updates. For activated final checkpoints, also restores the
 helicopter/portal state.

**Parameters:**
- **UnityStream stream**: Stream containing the serialized state data

**Returns:**
- `UnityStream`: The stream after deserialization for method chaining

---
