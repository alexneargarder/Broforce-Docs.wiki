# CutsceneController

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [OnDestroy](#unity-lifecycle--setup-methods-ondestroy)
  - [Fields](#unity-lifecycle--setup-fields)
    - [letterBoxCamera](#unity-lifecycle--setup-fields-letterboxcamera)
- [Cutscene Management](#cutscene-management)
  - [Methods](#cutscene-management-methods)
    - [CloseAllCutscenes](#cutscene-management-methods-closeallcutscenes)
    - [LoadCutScene](#cutscene-management-methods-loadcutscene)
    - [LoadCutSceneRoutine](#cutscene-management-methods-loadcutsceneroutine)
    - [SceneChange](#cutscene-management-methods-scenechange)
  - [Properties](#cutscene-management-properties)
    - [InCutscene](#cutscene-management-properties-incutscene)
  - [Fields](#cutscene-management-fields)
    - [bossIntroRoot](#cutscene-management-fields-bossintroroot)
    - [broIntroRoot](#cutscene-management-fields-brointroroot)
    - [cutSceneInProgress](#cutscene-management-fields-cutsceneinprogress)
- [Boss Cutscenes](#boss-cutscenes)
  - [Methods](#boss-cutscenes-methods)
    - [InstantiateSatanHeliCutScene](#boss-cutscenes-methods-instantiatesatanhelicutscene)
    - [RevealAlienBoss](#boss-cutscenes-methods-revealalienboss)
  - [Fields](#boss-cutscenes-fields)
    - [revealScene](#boss-cutscenes-fields-revealscene)
    - [satanHeliCutscene](#boss-cutscenes-fields-satanhelicutscene)
- [Player Control](#player-control)
  - [Methods](#player-control-methods)
    - [HoldPlayersStill](#player-control-methods-holdplayersstill)
    - [PlayersCanMove](#player-control-methods-playerscanmove)
  - [Fields](#player-control-fields)
    - [holdPlayersStill](#player-control-fields-holdplayersstill)
- [Cutscene Types & Mapping](#cutscene-types--mapping)
  - [Methods](#cutscene-types--mapping-methods)
    - [GetCustsceneSceneName](#cutscene-types--mapping-methods-getcustscenescenename)
- [Singleton Pattern](#singleton-pattern)
  - [Methods](#singleton-pattern-methods)
    - [GetPosition](#singleton-pattern-methods-getposition)
    - [HasInstance](#singleton-pattern-methods-hasinstance)
  - [Properties](#singleton-pattern-properties)
    - [Instance](#singleton-pattern-properties-instance)
  - [Fields](#singleton-pattern-fields)
    - [instance](#singleton-pattern-fields-instance)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### `protected virtual void Awake()`

Initializes the CutsceneController singleton instance and subscribes to scene change
 events

---

<a id="unity-lifecycle--setup-methods-ondestroy"></a>
#### `public void OnDestroy()`

Cleans up the singleton instance and unsubscribes from scene change events

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-letterboxcamera"></a>
#### `public Camera letterBoxCamera`

Camera used for letterbox effect during cutscenes

---

<a id="cutscene-management"></a>
## Cutscene Management

<a id="cutscene-management-methods"></a>
### Methods

<a id="cutscene-management-methods-closeallcutscenes"></a>
#### `public void CloseAllCutscenes()`

Ends all active cutscenes including both bro and boss intro roots

---

<a id="cutscene-management-methods-loadcutscene"></a>
#### `public static void LoadCutScene(CutsceneName name, float delay)`

Loads and plays a cutscene with an optional delay. Handles pausing and special cases
 like offline mode

**Parameters:**
- **CutsceneName name**: The cutscene to load
- **float delay**: Time in seconds to wait before starting the cutscene

---

<a id="cutscene-management-methods-loadcutsceneroutine"></a>
#### `private IEnumerator LoadCutSceneRoutine(CutsceneName cutsceneName, float delay)`

Coroutine that handles the actual cutscene loading process, including intro roots
 and scene loading

**Parameters:**
- **CutsceneName cutsceneName**: The cutscene to load
- **float delay**: Time in seconds to wait before starting

**Returns:**
- `IEnumerator`: IEnumerator for coroutine execution

---

<a id="cutscene-management-methods-scenechange"></a>
#### `private void SceneChange(Scene oldScene, Scene newScene)`

Handles scene change events by closing any active cutscenes

**Parameters:**
- **Scene oldScene**: The scene being unloaded
- **Scene newScene**: The newly loaded scene

---

<a id="cutscene-management-properties"></a>
### Properties

<a id="cutscene-management-properties-incutscene"></a>
#### `public static bool InCutscene { get; set; }`

Gets whether a cutscene is currently in progress

---

<a id="cutscene-management-fields"></a>
### Fields

<a id="cutscene-management-fields-bossintroroot"></a>
#### `public CutsceneIntroRoot bossIntroRoot`

Root object for managing boss intro cutscenes

---

<a id="cutscene-management-fields-brointroroot"></a>
#### `public CutsceneIntroRoot broIntroRoot`

Root object for managing bro character intro cutscenes

---

<a id="cutscene-management-fields-cutsceneinprogress"></a>
#### `private static bool cutSceneInProgress`

Static flag indicating whether any cutscene is currently playing

---

<a id="boss-cutscenes"></a>
## Boss Cutscenes

<a id="boss-cutscenes-methods"></a>
### Methods

<a id="boss-cutscenes-methods-instantiatesatanhelicutscene"></a>
#### `public void InstantiateSatanHeliCutScene()`

Creates and positions the Satan helicopter cutscene relative to Satan's position

---

<a id="boss-cutscenes-methods-revealalienboss"></a>
#### `public void RevealAlienBoss()`

Creates and displays the alien boss reveal cutscene UI element on the UI camera

---

<a id="boss-cutscenes-fields"></a>
### Fields

<a id="boss-cutscenes-fields-revealscene"></a>
#### `public AlienBossReveal revealScene`

Prefab reference for the alien boss reveal cutscene

---

<a id="boss-cutscenes-fields-satanhelicutscene"></a>
#### `public SatanHeliCutscene satanHeliCutscene`

Prefab reference for the Satan helicopter cutscene

---

<a id="player-control"></a>
## Player Control

<a id="player-control-methods"></a>
### Methods

<a id="player-control-methods-holdplayersstill"></a>
#### `public static void HoldPlayersStill(bool hold)`

Controls whether players can move during cutscenes

**Parameters:**
- **bool hold**: True to prevent player movement, false to allow it

---

<a id="player-control-methods-playerscanmove"></a>
#### `public static bool PlayersCanMove()`

Checks if players are allowed to move (not held still by a cutscene)

**Returns:**
- `bool`: True if players can move, false if they're being held still

---

<a id="player-control-fields"></a>
### Fields

<a id="player-control-fields-holdplayersstill"></a>
#### `public static bool holdPlayersStill`

Static flag controlling whether players are prevented from moving

---

<a id="cutscene-types--mapping"></a>
## Cutscene Types & Mapping

<a id="cutscene-types--mapping-methods"></a>
### Methods

<a id="cutscene-types--mapping-methods-getcustscenescenename"></a>
#### `public static string GetCustsceneSceneName(CutsceneName cutscene)`

Maps a CutsceneName enum value to its corresponding Unity scene name. Handles
 special cases like hard mode variations

**Parameters:**
- **CutsceneName cutscene**: The cutscene enum value to map

**Returns:**
- `string`: The Unity scene name for the cutscene, or empty string if not found

---

<a id="singleton-pattern"></a>
## Singleton Pattern

<a id="singleton-pattern-methods"></a>
### Methods

<a id="singleton-pattern-methods-getposition"></a>
#### `public static Vector3 GetPosition()`

Gets the world position of the CutsceneController instance

**Returns:**
- `Vector3`: The transform position of the controller

---

<a id="singleton-pattern-methods-hasinstance"></a>
#### `public static bool HasInstance()`

Checks if a CutsceneController instance exists

**Returns:**
- `bool`: True if an instance exists, false otherwise

---

<a id="singleton-pattern-properties"></a>
### Properties

<a id="singleton-pattern-properties-instance"></a>
#### `public static CutsceneController Instance { get; set; }`

Gets the singleton instance of the CutsceneController

---

<a id="singleton-pattern-fields"></a>
### Fields

<a id="singleton-pattern-fields-instance"></a>
#### `protected static CutsceneController instance`

Protected static reference to the singleton instance

---
