# TriggerManager

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [Update](#unity-lifecycle--setup-methods-update)
  - [Properties](#unity-lifecycle--setup-properties)
    - [Instance](#unity-lifecycle--setup-properties-instance)
- [Trigger System Core](#trigger-system-core)
  - [Methods](#trigger-system-core-methods)
    - [ActivateTrigger](#trigger-system-core-methods-activatetrigger)
    - [CheckAndTriggerLevelEndTriggers](#trigger-system-core-methods-checkandtriggerlevelendtriggers)
    - [ClearAlreadyTriggeredTriggerOnceTriggers](#trigger-system-core-methods-clearalreadytriggeredtriggeroncetriggers)
    - [DeactivateTrigger](#trigger-system-core-methods-deactivatetrigger)
    - [ExecuteTrigger_Local](#trigger-system-core-methods-executetriggerlocal)
    - [ExecuteTrigger_Networked](#trigger-system-core-methods-executetriggernetworked)
    - [GetDeterministicUniqueTriggerName](#trigger-system-core-methods-getdeterministicuniquetriggername)
    - [LoadTriggers](#trigger-system-core-methods-loadtriggers)
    - [RegisterEntityTrigger](#trigger-system-core-methods-registerentitytrigger)
    - [Reset](#trigger-system-core-methods-reset)
  - [Fields](#trigger-system-core-fields)
    - [alreadyTriggeredTriggerOnceTriggers](#trigger-system-core-fields-alreadytriggeredtriggeroncetriggers)
    - [instance](#trigger-system-core-fields-instance)
- [Scripted Events](#scripted-events)
  - [Methods](#scripted-events-methods)
    - [AddRepeatingBombardment](#scripted-events-methods-addrepeatingbombardment)
    - [CreateAlienSpawnAttack](#scripted-events-methods-createalienspawnattack)
    - [CreateScriptedBlock](#scripted-events-methods-createscriptedblock)
    - [CreateScriptedBombardment](#scripted-events-methods-createscriptedbombardment)
    - [CreateScriptedBurn](#scripted-events-methods-createscriptedburn)
    - [CreateScriptedCollapse](#scripted-events-methods-createscriptedcollapse)
    - [CreateScriptedExplosion](#scripted-events-methods-createscriptedexplosion)
  - [Fields](#scripted-events-fields)
    - [bombardments](#scripted-events-fields-bombardments)
- [Trigger Actions](#trigger-actions)
  - [Methods](#trigger-actions-methods)
    - [AddCountdownAction](#trigger-actions-methods-addcountdownaction)
    - [AddExplosionRunSwoopAction](#trigger-actions-methods-addexplosionrunswoopaction)
    - [AddPlayerIntroAction](#trigger-actions-methods-addplayerintroaction)
    - [ClearActions](#trigger-actions-methods-clearactions)
    - [ClearActiveCameraActions](#trigger-actions-methods-clearactivecameraactions)
    - [GetActiveActions](#trigger-actions-methods-getactiveactions)
    - [StartActionRPC](#trigger-actions-methods-startactionrpc)
    - [StopTriggerAction](#trigger-actions-methods-stoptriggeraction)
  - [Fields](#trigger-actions-fields)
    - [activeActions](#trigger-actions-fields-activeactions)
- [Trigger Variables](#trigger-variables)
  - [Methods](#trigger-variables-methods)
    - [GetVariableValue](#trigger-variables-methods-getvariablevalue)
    - [HasVariable](#trigger-variables-methods-hasvariable)
    - [IncrementVariable](#trigger-variables-methods-incrementvariable)
    - [SetVariable](#trigger-variables-methods-setvariable)
  - [Fields](#trigger-variables-fields)
    - [OnTriggerVariableChanged](#trigger-variables-fields-ontriggervariablechanged)
- [Camera Control](#camera-control)
  - [Properties](#camera-control-properties)
    - [PauseCameraMovements](#camera-control-properties-pausecameramovements)
- [Player Management](#player-management)
  - [Properties](#player-management-properties)
    - [DestroyOffscreenPlayers](#player-management-properties-destroyoffscreenplayers)
  - [Fields](#player-management-fields)
    - [blockingUnitMovement](#player-management-fields-blockingunitmovement)
    - [destroyOffscreenFlipDelay](#player-management-fields-destroyoffscreenflipdelay)
    - [destroyOffscreenPlayers](#player-management-fields-destroyoffscreenplayers)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### `private void Awake()`

Unity Awake callback that initializes the TriggerManager singleton. Sets up the
 instance reference and initializes all collections including activeActions, triggers
 dictionary, bombardments list, and trigger variables.

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### `private void Update()`

Main update loop for the trigger system. Evaluates all enabled triggers, processes
 active actions based on their time offsets, updates camera control states, and
 manages repeating bombardments. Handles special timing for offscreen player
 destruction and blocks unit movement when needed.

---

<a id="unity-lifecycle--setup-properties"></a>
### Properties

<a id="unity-lifecycle--setup-properties-instance"></a>
#### `public static TriggerManager Instance { get; set; }`

Gets the singleton instance of the TriggerManager. Used to access the trigger system
 from anywhere in the game.

---

<a id="trigger-system-core"></a>
## Trigger System Core

<a id="trigger-system-core-methods"></a>
### Methods

<a id="trigger-system-core-methods-activatetrigger"></a>
#### `internal static void ActivateTrigger(string p)`

Activates a trigger by name, enabling it and resetting its state to allow it to be
 triggered again. Searches through all triggers in the system for a case-insensitive
 name match. Used by level scripts to dynamically enable triggers during gameplay.

**Parameters:**
- **string p**: The name of the trigger to activate (case-insensitive)

---

<a id="trigger-system-core-methods-checkandtriggerlevelendtriggers"></a>
#### `internal static bool CheckAndTriggerLevelEndTriggers()`

Checks for and executes any level completion triggers (success or failure) based on
 the current game state. Iterates through all enabled triggers looking for LevelFail
 or LevelSuccess types that match the current level result.

**Returns:**
- `bool`: True if a level end trigger was found and executed, false otherwise

---

<a id="trigger-system-core-methods-clearalreadytriggeredtriggeroncetriggers"></a>
#### `internal static void ClearAlreadyTriggeredTriggerOnceTriggers()`

Clears the list of triggers that have been marked as "trigger once" and already
 fired. This allows one-time triggers to be reset, typically used when restarting
 levels or resetting game state.

---

<a id="trigger-system-core-methods-deactivatetrigger"></a>
#### `internal static void DeactivateTrigger(string p)`

Deactivates a trigger by name, preventing it from being evaluated or executed.
 Searches through all triggers for a case-insensitive name match. Used to disable
 triggers that should no longer fire based on game state or player actions.

**Parameters:**
- **string p**: The name of the trigger to deactivate (case-insensitive)

---

<a id="trigger-system-core-methods-executetriggerlocal"></a>
#### `private void ExecuteTrigger_Local(Trigger trigger)`

Executes a trigger locally on this client, marking it as triggered and activating
 all its associated actions. For one-time triggers, adds them to the persistent
 tracking list. Only adds spawn actions if this is the host client to prevent
 duplicate spawns.

**Parameters:**
- **Trigger trigger**: The trigger to execute

---

<a id="trigger-system-core-methods-executetriggernetworked"></a>
#### `public void ExecuteTrigger_Networked(Trigger trigger)`

Executes a trigger across all connected clients by sending an RPC to execute the
 trigger locally on each client. This ensures synchronized trigger execution in
 multiplayer games.

**Parameters:**
- **Trigger trigger**: The trigger to execute on all clients

---

<a id="trigger-system-core-methods-getdeterministicuniquetriggername"></a>
#### `private static string GetDeterministicUniqueTriggerName(TriggerInfo trig)`

Generates a unique identifier string for a trigger based on its properties. Combines
 the trigger's name, type, and position data to create a deterministic key used for
 tracking one-time trigger execution across game sessions.

**Parameters:**
- **TriggerInfo trig**: The trigger information to generate a unique name for

**Returns:**
- `string`: A unique string identifier combining trigger properties

---

<a id="trigger-system-core-methods-loadtriggers"></a>
#### `public static void LoadTriggers(List<TriggerInfo> triggerInfos)`

Loads and initializes all triggers for the current level from trigger info data.
 Clears existing triggers, creates new trigger instances with deterministic IDs, and
 restores previously triggered states for one-time triggers. Also resets the
 PauseCameraMovements flag.

**Parameters:**
- **System.Collections.Generic.List{TriggerInfo} triggerInfos**: List of trigger information objects defining the triggers to create for the level

---

<a id="trigger-system-core-methods-registerentitytrigger"></a>
#### `public static Trigger RegisterEntityTrigger(TriggerInfo info)`

Registers a new entity-based trigger at runtime, typically used for dynamically
 spawned objects that need trigger functionality. Allocates a deterministic network
 ID and adds the trigger to the active triggers dictionary.

**Parameters:**
- **TriggerInfo info**: The trigger information defining the trigger's properties and behavior

**Returns:**
- `Trigger`: The newly created and registered Trigger instance, or null if TriggerManager instance doesn't exist

---

<a id="trigger-system-core-methods-reset"></a>
#### `public static void Reset()`

Resets all triggers in the current level by iterating through the triggers
 dictionary and calling Reset() on each trigger. This prepares triggers to be
 evaluated and fired again, typically used when restarting a level or checkpoint.

---

<a id="trigger-system-core-fields"></a>
### Fields

<a id="trigger-system-core-fields-alreadytriggeredtriggeroncetriggers"></a>
#### `private static readonly List<string> alreadyTriggeredTriggerOnceTriggers = new List<string>()`

Static list tracking unique identifiers of one-time triggers that have already been
 executed. Persists across level loads to prevent one-time triggers from firing
 multiple times in offline mode.

---

<a id="trigger-system-core-fields-instance"></a>
#### `protected static TriggerManager instance`

The singleton instance of TriggerManager. Set in Awake() and accessed through the
 Instance property to provide global access to the trigger system.

---

<a id="scripted-events"></a>
## Scripted Events

<a id="scripted-events-methods"></a>
### Methods

<a id="scripted-events-methods-addrepeatingbombardment"></a>
#### `public static BombardmentRepeat AddRepeatingBombardment(Vector3 pos, int seed, bool fireBallDiagonal, bool fireBallVertical)`

Adds a repeating bombardment pattern that will continue firing projectiles at
 intervals. Used to create ongoing artillery barrages or environmental hazards in
 levels.

**Parameters:**
- **Vector3 pos**: Target position for the repeating bombardment
- **int seed**: Random seed for determining bombardment timing and spread
- **bool fireBallDiagonal**: True to use diagonal fireball projectiles
- **bool fireBallVertical**: True to use vertical fireball projectiles

**Returns:**
- `BombardmentRepeat`: The BombardmentRepeat instance managing this repeating attack

---

<a id="scripted-events-methods-createalienspawnattack"></a>
#### `public static void CreateAlienSpawnAttack(GridPoint targetPoint, DirectionEnum direciton, bool faceHuggers, bool melters, bool xenomorphs, bool mosquitoes, int seed, bool spawnOffScreen)`

Spawns alien enemies from a specified direction attacking a target point. Handles
 different alien types (facehuggers, melters, xenomorphs, mosquitoes) and spawn
 behaviors based on direction. Can spawn enemies offscreen and set up their initial
 AI behaviors.

**Parameters:**
- **GridPoint targetPoint**: The grid point that spawned aliens should move toward
- **DirectionEnum direciton**: Direction from which aliens spawn (Up, Down, Left, Right)
- **bool faceHuggers**: True to spawn facehugger aliens
- **bool melters**: True to spawn melter/baneling aliens
- **bool xenomorphs**: True to spawn xenomorph aliens
- **bool mosquitoes**: True to spawn mosquito aliens (default if others are false)
- **int seed**: Random seed for spawn patterns (currently unused in implementation)
- **bool spawnOffScreen**: True to spawn aliens outside the visible screen area

---

<a id="scripted-events-methods-createscriptedblock"></a>
#### `public static Block CreateScriptedBlock(GridPoint gridPoint, GroundType groundType, bool disturbed, NID blockNID)`

Creates a new block at runtime with specified properties, useful for dynamic level
 modifications. Can create the block in a disturbed state (falling/moving) and
 handles special cases like parachuting crates or cages.

**Parameters:**
- **GridPoint gridPoint**: The grid position where the block should be placed
- **GroundType groundType**: The type of block to create (e.g., brick, metal, cage)
- **bool disturbed**: Whether the block should start in a disturbed/falling state
- **NID blockNID**: Network ID to assign to the block for multiplayer synchronization

**Returns:**
- `Block`: The created Block instance

---

<a id="scripted-events-methods-createscriptedbombardment"></a>
#### `public static void CreateScriptedBombardment(Vector3 pos, bool repeat, bool fireBallDiagonal, bool fireBallVertical, int seed)`

Creates a bombardment projectile attack at the specified position. Can create
 diagonal fireballs, vertical fireballs, or standard artillery shells. Optionally
 sets up repeating bombardment.

**Parameters:**
- **Vector3 pos**: Target position for the bombardment
- **bool repeat**: Whether this bombardment should repeat at intervals
- **bool fireBallDiagonal**: True to use diagonal fireball projectiles
- **bool fireBallVertical**: True to use vertical fireball projectiles
- **int seed**: Random seed for repeating bombardment patterns

---

<a id="scripted-events-methods-createscriptedburn"></a>
#### `public static void CreateScriptedBurn(Vector3 location)`

Sets a block on fire at the specified location by sending a Fire damage message to
 the block. Used for scripted fire spreading or burning sequences in levels.

**Parameters:**
- **Vector3 location**: World position where the fire should start

---

<a id="scripted-events-methods-createscriptedcollapse"></a>
#### `public static void CreateScriptedCollapse(Vector3 location)`

Triggers a block collapse at the specified location by sending an InstaGib damage
 RPC to the block at that position. Used to create scripted terrain destruction
 sequences.

**Parameters:**
- **Vector3 location**: World position where the block collapse should occur

---

<a id="scripted-events-methods-createscriptedexplosion"></a>
#### `public static void CreateScriptedExplosion(Vector3 location, int damage)`

Creates an explosion at the specified location with customizable damage.
 Instantiates a HiddenExplosives prefab and immediately triggers its explosion,
 useful for scripted explosive sequences in levels.

**Parameters:**
- **Vector3 location**: World position where the explosion should occur
- **int damage**: The damage value for the explosion

---

<a id="scripted-events-fields"></a>
### Fields

<a id="scripted-events-fields-bombardments"></a>
#### `public static List<BombardmentRepeat> bombardments = new List<BombardmentRepeat>()`

Static list of active repeating bombardment patterns. Each bombardment fires
 projectiles at timed intervals when visible on screen. Updated in Update() to
 countdown and spawn projectiles with random spread.

---

<a id="trigger-actions"></a>
## Trigger Actions

<a id="trigger-actions-methods"></a>
### Methods

<a id="trigger-actions-methods-addcountdownaction"></a>
#### `public static void AddCountdownAction(float offset)`

Adds a countdown timer action to the active actions queue. Creates a system action
 that will start the level countdown after the specified delay.

**Parameters:**
- **float offset**: Time in seconds to wait before starting the countdown

---

<a id="trigger-actions-methods-addexplosionrunswoopaction"></a>
#### `public static void AddExplosionRunSwoopAction()`

Creates a dramatic camera sequence that starts at the nearest checkpoint then swoops
 to the starting position. Used for explosion run game modes to show the level before
 the action begins.

---

<a id="trigger-actions-methods-addplayerintroaction"></a>
#### `public static void AddPlayerIntroAction(Player player, float timeOffset)`

Creates a player introduction sequence with camera movements and UI elements. Adds
 multiple timed actions including camera zoom/pan to the player, player highlighting,
 and hero name display. Each player gets staggered timing for multiplayer intros.

**Parameters:**
- **Player player**: The player to introduce
- **float timeOffset**: Additional time offset to add to the introduction sequence timing

---

<a id="trigger-actions-methods-clearactions"></a>
#### `internal static void ClearActions()`

Clears all active trigger actions and releases camera control back to normal
 gameplay. Called when actions need to be cancelled or when transitioning between
 game states.

---

<a id="trigger-actions-methods-clearactivecameraactions"></a>
#### `internal static void ClearActiveCameraActions()`

Marks all active camera movement actions as done without clearing other action
 types. Used when camera control needs to be returned to the player while other
 actions continue.

---

<a id="trigger-actions-methods-getactiveactions"></a>
#### `public List<TriggerAction> GetActiveActions(TriggerActionType type)`

Retrieves all currently active trigger actions of a specific type. Used to query
 what actions are running, particularly for camera control and UI systems.

**Parameters:**
- **TriggerActionType type**: The type of trigger actions to retrieve

**Returns:**
- `List<TriggerAction>`: List of active actions matching the specified type, or null if no matches found

---

<a id="trigger-actions-methods-startactionrpc"></a>
#### `protected void StartActionRPC(TriggerAction action)`

Protected method that starts a trigger action if it's in the waiting state or set to
 repeat. Called via RPC to ensure synchronized action execution across clients.

**Parameters:**
- **TriggerAction action**: The trigger action to start

---

<a id="trigger-actions-methods-stoptriggeraction"></a>
#### `internal static void StopTriggerAction(string action)`

Stops all active trigger actions with the specified name by marking them as done.
 Only affects actions currently in the Busy state. Used to interrupt ongoing
 sequences based on game events.

**Parameters:**
- **string action**: The name of the action(s) to stop

---

<a id="trigger-actions-fields"></a>
### Fields

<a id="trigger-actions-fields-activeactions"></a>
#### `protected List<TriggerAction> activeActions`

List of all currently active or pending trigger actions. Updated each frame in
 Update() to process waiting actions, execute busy actions, and remove completed
 ones. Initialized in Awake().

---

<a id="trigger-variables"></a>
## Trigger Variables

<a id="trigger-variables-methods"></a>
### Methods

<a id="trigger-variables-methods-getvariablevalue"></a>
#### `public static float GetVariableValue(string variableName)`

Retrieves the current value of a named trigger variable used for level scripting
 logic. Variables can track counts, states, or other numeric values that triggers can
 evaluate.

**Parameters:**
- **string variableName**: The name of the variable to retrieve

**Returns:**
- `float`: The current value of the variable, or -1 if the variable doesn't exist

---

<a id="trigger-variables-methods-hasvariable"></a>
#### `internal static bool HasVariable(string variableName)`

Checks whether a trigger variable exists in the system. Used by triggers and actions
 to verify variable existence before attempting to read or modify values.

**Parameters:**
- **string variableName**: The name of the variable to check for

**Returns:**
- `bool`: True if the variable exists in the trigger variables dictionary

---

<a id="trigger-variables-methods-incrementvariable"></a>
#### `public static void IncrementVariable(string variableName, float amount)`

Increments a trigger variable by the specified amount, creating it if it doesn't
 exist. Fires the OnTriggerVariableChanged event after modification to notify
 listeners of the change.

**Parameters:**
- **string variableName**: The name of the variable to increment
- **float amount**: The amount to add to the variable's current value (can be negative)

---

<a id="trigger-variables-methods-setvariable"></a>
#### `public static void SetVariable(string variableName, float amount)`

Sets a trigger variable to a specific value, creating it if it doesn't exist. Fires
 the OnTriggerVariableChanged event after modification to notify listeners of the
 change.

**Parameters:**
- **string variableName**: The name of the variable to set
- **float amount**: The new value for the variable

---

<a id="trigger-variables-fields"></a>
### Fields

<a id="trigger-variables-fields-ontriggervariablechanged"></a>
#### `public static TriggerManager.TriggerVariableChanged OnTriggerVariableChanged`

Event delegate fired whenever a trigger variable is modified through SetVariable or
 IncrementVariable. Allows systems to react to variable changes for UI updates or
 game logic.

---

<a id="camera-control"></a>
## Camera Control

<a id="camera-control-properties"></a>
### Properties

<a id="camera-control-properties-pausecameramovements"></a>
#### `public static bool PauseCameraMovements { get; set; }`

Gets or sets whether camera movement actions should be paused. When true, prevents
 camera move trigger actions from executing, allowing manual camera control during
 cutscenes or special sequences.

---

<a id="player-management"></a>
## Player Management

<a id="player-management-properties"></a>
### Properties

<a id="player-management-properties-destroyoffscreenplayers"></a>
#### `public static bool DestroyOffscreenPlayers { get; set; }`

Gets or sets whether players should be destroyed when they go offscreen. When set to
 true, initiates a 0.1 second delay before the setting automatically reverts to
 false. Used for special level sequences where offscreen players should be
 eliminated.

---

<a id="player-management-fields"></a>
### Fields

<a id="player-management-fields-blockingunitmovement"></a>
#### `public static bool blockingUnitMovement`

Flag that temporarily blocks all unit movement when set to true. Reset to false at
 the start of each Update() cycle. Used by trigger actions to freeze gameplay during
 scripted sequences.

---

<a id="player-management-fields-destroyoffscreenflipdelay"></a>
#### `private static float destroyOffscreenFlipDelay`

Countdown timer for the destroy offscreen players feature. When
 DestroyOffscreenPlayers is set to true, this timer counts down from 0.1 seconds
 before automatically disabling the feature.

---

<a id="player-management-fields-destroyoffscreenplayers"></a>
#### `private static bool destroyOffscreenPlayers`

Static backing field for the DestroyOffscreenPlayers property. When true, causes
 offscreen players to be destroyed. Automatically reverts to false after the flip
 delay expires.

---
