# GameState

## Table of Contents
- [Core Singleton & Instance Management](#core-singleton--instance-management)
  - [Properties](#core-singleton--instance-management-properties)
    - [Instance](#core-singleton--instance-management-properties-instance)
    - [sessionID](#core-singleton--instance-management-properties-sessionid)
  - [Fields](#core-singleton--instance-management-fields)
    - [instance](#core-singleton--instance-management-fields-instance)
    - [sessionID2](#core-singleton--instance-management-fields-sessionid2)
- [Campaign & Level](#campaign--level)
  - [Properties](#campaign--level-properties)
    - [campaignName](#campaign--level-properties-campaignname)
  - [Fields](#campaign--level-fields)
    - [_campaignName](#campaign--level-fields-campaignname)
    - [customLevelID](#campaign--level-fields-customlevelid)
    - [levelNumber](#campaign--level-fields-levelnumber)
    - [loadCustomCampaign](#campaign--level-fields-loadcustomcampaign)
- [Core State Management](#core-state-management)
  - [Methods](#core-state-management-methods)
    - [Apply](#core-state-management-methods-apply)
    - [ClearSuperCheckPointStatus](#core-state-management-methods-clearsupercheckpointstatus)
    - [FullRefresh](#core-state-management-methods-fullrefresh)
    - [PickRandomSeed](#core-state-management-methods-pickrandomseed)
    - [ResetToDefault](#core-state-management-methods-resettodefault)
    - [SelectiveRefresh](#core-state-management-methods-selectiverefresh)
    - [ToString](#core-state-management-methods-tostring)
- [Scene Transition](#scene-transition)
  - [Methods](#scene-transition-methods)
    - [FadeToNextScene](#scene-transition-methods-fadetonextscene)
    - [GoBackToFreshMainMenuFromAnywhere](#scene-transition-methods-gobacktofreshmainmenufromanywhere)
    - [LoadLevel](#scene-transition-methods-loadlevel)
    - [OnCustomLevelLoad](#scene-transition-methods-oncustomlevelload)
  - [Properties](#scene-transition-properties)
    - [sceneToLoad](#scene-transition-properties-scenetoload)
  - [Fields](#scene-transition-fields)
    - [_blockInputForFade](#scene-transition-fields-blockinputforfade)
    - [_sceneToLoad](#scene-transition-fields-scenetoload)
- [Level Editor](#level-editor)
  - [Fields](#level-editor-fields)
    - [gameMode](#level-editor-fields-gamemode)
    - [levelEditorActive](#level-editor-fields-leveleditoractive)
    - [loadMode](#level-editor-fields-loadmode)
    - [publishRun](#level-editor-fields-publishrun)
    - [publishRunSuccessful](#level-editor-fields-publishrunsuccessful)
- [World Map & Navigation](#world-map--navigation)
  - [Fields](#world-map--navigation-fields)
    - [immediatelyGoToCustomCampaign](#world-map--navigation-fields-immediatelygotocustomcampaign)
    - [returnToWorldMap](#world-map--navigation-fields-returntoworldmap)
    - [startNewWorldMapGame](#world-map--navigation-fields-startnewworldmapgame)
- [Checkpoint & Spawn Management](#checkpoint--spawn-management)
  - [Fields](#checkpoint--spawn-management-fields)
    - [nextXLoadOffset](#checkpoint--spawn-management-fields-nextxloadoffset)
    - [nextYLoadOffset](#checkpoint--spawn-management-fields-nextyloadoffset)
    - [persistPastLevelLoad](#checkpoint--spawn-management-fields-persistpastlevelload)
    - [startFromSuperCheckPoint](#checkpoint--spawn-management-fields-startfromsupercheckpoint)
    - [superCheckpointStartPos](#checkpoint--spawn-management-fields-supercheckpointstartpos)
- [Save Game & Progress](#save-game--progress)
  - [Properties](#save-game--progress-properties)
    - [hardCoreMode](#save-game--progress-properties-hardcoremode)
    - [hardMode](#save-game--progress-properties-hardmode)
  - [Fields](#save-game--progress-fields)
    - [arcadeHardMode](#save-game--progress-fields-arcadehardmode)
    - [currentWorldmapSave](#save-game--progress-fields-currentworldmapsave)
- [Map Generation](#map-generation)
  - [Fields](#map-generation-fields)
    - [mapGenSeed](#map-generation-fields-mapgenseed)
    - [randomSeed](#map-generation-fields-randomseed)
    - [useRandomMapGenSeed](#map-generation-fields-userandommapgenseed)

<a id="core-singleton--instance-management"></a>
## Core Singleton & Instance Management

<a id="core-singleton--instance-management-properties"></a>
### Properties

<a id="core-singleton--instance-management-properties-instance"></a>
#### `public static GameState Instance { get; set; }`

Gets the singleton instance of the GameState class, creating it if it doesn't exist.
 This singleton manages persistent game state across all scenes.

---

<a id="core-singleton--instance-management-properties-sessionid"></a>
#### `public byte sessionID { get; set; }`

Gets or sets the current network session ID. Used to maintain session continuity
 across scene transitions in multiplayer games.

---

<a id="core-singleton--instance-management-fields"></a>
### Fields

<a id="core-singleton--instance-management-fields-instance"></a>
#### `private static GameState instance`

Private static field holding the singleton instance of GameState. Accessed through
 the Instance property.

---

<a id="core-singleton--instance-management-fields-sessionid2"></a>
#### `private byte sessionID2 = byte.MaxValue`

Private backing field for the sessionID property. Stores the network session
 identifier. Defaults to byte.MaxValue.

---

<a id="campaign--level"></a>
## Campaign & Level

<a id="campaign--level-properties"></a>
### Properties

<a id="campaign--level-properties-campaignname"></a>
#### `public string campaignName { get; set; }`

Gets or sets the name of the current campaign being played. Used to track which
 campaign the player is in across level transitions.

---

<a id="campaign--level-fields"></a>
### Fields

<a id="campaign--level-fields-campaignname"></a>
#### `public string _campaignName`

Public backing field for the campaignName property. Stores the current campaign
 name.

---

<a id="campaign--level-fields-customlevelid"></a>
#### `public string customLevelID = string.Empty`

The unique identifier for custom levels. Used when loading user-created content from
 Steam Workshop or Playtomic.

---

<a id="campaign--level-fields-levelnumber"></a>
#### `public int levelNumber`

The current level number within the campaign. Used to track progression and
 determine which level to load.

---

<a id="campaign--level-fields-loadcustomcampaign"></a>
#### `public bool loadCustomCampaign`

Flag indicating whether the game should load a custom campaign (user-created
 content) rather than built-in campaigns.

---

<a id="core-state-management"></a>
## Core State Management

<a id="core-state-management-methods"></a>
### Methods

<a id="core-state-management-methods-apply"></a>
#### `public void Apply()`

Applies the current GameState values to their respective game systems. Sets the
 static instance, updates network session ID, level editor state, checkpoint data,
 and other persistent values. Called after loading to restore game state.

---

<a id="core-state-management-methods-clearsupercheckpointstatus"></a>
#### `public void ClearSuperCheckPointStatus()`

Clears all super checkpoint related data, resetting the load offsets and checkpoint
 position. Called when starting fresh or when checkpoint data should be discarded.

---

<a id="core-state-management-methods-fullrefresh"></a>
#### `public void FullRefresh()`

Performs a complete refresh of the GameState by pulling current values from various
 game systems. Updates session ID, scene name, level editor status, publish run data,
 and checkpoint information. Used before scene transitions to ensure state
 consistency.

---

<a id="core-state-management-methods-pickrandomseed"></a>
#### `public void PickRandomSeed()`

Generates a new random seed based on the current time's millisecond value. Called
 during GameState construction and when a new random seed is needed.

---

<a id="core-state-management-methods-resettodefault"></a>
#### `public void ResetToDefault()`

Resets all GameState values to their default states. This includes clearing scene
 data, campaign info, game modes, level editor status, and checkpoint data. Commonly
 called when returning to main menu or starting a new game session.

---

<a id="core-state-management-methods-selectiverefresh"></a>
#### `public void SelectiveRefresh()`

Performs a selective refresh of the GameState, updating only session ID, scene name,
 level editor status, and publish run data. Does not update checkpoint-related data.
 Used for lighter state updates.

---

<a id="core-state-management-methods-tostring"></a>
#### `public override string ToString()`

Returns a formatted string representation of all GameState values for debugging
 purposes. Includes scene info, campaign data, session details, game modes,
 checkpoint status, and other state information.

**Returns:**
- `string`: A multi-line string containing all GameState values formatted for debug output.

---

<a id="scene-transition"></a>
## Scene Transition

<a id="scene-transition-methods"></a>
### Methods

<a id="scene-transition-methods-fadetonextscene"></a>
#### `public static void FadeToNextScene(string nextScene = "")`

Initiates a fade transition to the next scene. Blocks input during the fade, sets up
 the scene to load, and triggers the fade effect. Disables audio low pass filter for
 the transition.

**Parameters:**
- **string nextScene = ""**: Optional scene name to load. If empty, uses the scene stored in GameState.sceneToLoad.

---

<a id="scene-transition-methods-gobacktofreshmainmenufromanywhere"></a>
#### `public static bool GoBackToFreshMainMenuFromAnywhere()`

Attempts to return to the main menu from any game screen or state. Handles different
 scenarios including being in menus, world map, hero select, or during loading.
 Returns false if unable to determine current state.

**Returns:**
- `bool`: True if successfully initiated return to main menu, false if current state couldn't be determined.

---

<a id="scene-transition-methods-loadlevel"></a>
#### `public static void LoadLevel(string nextScene = "")`

Loads the specified level or scene, handling all necessary setup including network
 handshakes, scene type detection, and custom campaign loading. This is the main
 method for transitioning between game scenes.

**Parameters:**
- **string nextScene = ""**: Optional scene name to load. If empty, uses the scene stored in GameState.sceneToLoad.

---

<a id="scene-transition-methods-oncustomlevelload"></a>
#### `private static void OnCustomLevelLoad(Campaign camp)`

Callback method invoked when a custom level finishes loading from Playtomic. Sets
 the loaded campaign as current and initiates the scene transition.

**Parameters:**
- **Campaign camp**: The campaign data that was loaded from the online service.

---

<a id="scene-transition-properties"></a>
### Properties

<a id="scene-transition-properties-scenetoload"></a>
#### `public string sceneToLoad { get; set; }`

Gets or sets the name of the scene that should be loaded next. This property is used
 to coordinate scene transitions throughout the game.

---

<a id="scene-transition-fields"></a>
### Fields

<a id="scene-transition-fields-blockinputforfade"></a>
#### `private static bool _blockInputForFade`

Tracks whether input was blocked specifically for scene fade transitions. Used to
 properly restore input state after fade operations complete.

---

<a id="scene-transition-fields-scenetoload"></a>
#### `private string _sceneToLoad = string.Empty`

Private backing field for the sceneToLoad property. Stores the name of the next
 scene to load.

---

<a id="level-editor"></a>
## Level Editor

<a id="level-editor-fields"></a>
### Fields

<a id="level-editor-fields-gamemode"></a>
#### `public GameMode gameMode = GameMode.NotSet`

The current game mode (Campaign, ExplosionRun, DeathMatch, BroDown, SuicideHorde,
 Cutscene, Race, or NotSet). Determines gameplay rules and objectives for the current
 session.

---

<a id="level-editor-fields-leveleditoractive"></a>
#### `public bool levelEditorActive`

Indicates whether the level editor is currently active. Synchronized with
 LevelEditorGUI.levelEditorActive during state refresh operations.

---

<a id="level-editor-fields-loadmode"></a>
#### `public MapLoadMode loadMode = MapLoadMode.NotSet`

Specifies how the map should be loaded (Campaign, LoadFromMapdata, LoadFromFile,
 Generated, or NotSet). This determines the loading strategy when transitioning to a
 new level.

---

<a id="level-editor-fields-publishrun"></a>
#### `public bool publishRun`

Indicates whether the current session is a publish run for testing a level before
 uploading. Synchronized with GameModeController.publishRun during state refresh
 operations.

---

<a id="level-editor-fields-publishrunsuccessful"></a>
#### `public bool publishRunSuccessful`

Indicates whether the publish run was completed successfully. Synchronized with
 LevelEditorGUI.publishRunSuccessful during state refresh operations.

---

<a id="world-map--navigation"></a>
## World Map & Navigation

<a id="world-map--navigation-fields"></a>
### Fields

<a id="world-map--navigation-fields-immediatelygotocustomcampaign"></a>
#### `public bool immediatelyGoToCustomCampaign`

Flag to bypass menus and immediately load a custom campaign. Used for quick-loading
 user-created content from various menu screens.

---

<a id="world-map--navigation-fields-returntoworldmap"></a>
#### `public bool returnToWorldMap`

Flag indicating whether the game should return to the world map after the current
 level. Used to control navigation flow between levels and the campaign map.

---

<a id="world-map--navigation-fields-startnewworldmapgame"></a>
#### `public bool startNewWorldMapGame`

Flag indicating whether to start a new world map campaign game. Used when initiating
 a fresh campaign playthrough from the main menu.

---

<a id="checkpoint--spawn-management"></a>
## Checkpoint & Spawn Management

<a id="checkpoint--spawn-management-fields"></a>
### Fields

<a id="checkpoint--spawn-management-fields-nextxloadoffset"></a>
#### `public int nextXLoadOffset`

The X-axis offset for the next map load position. Used with super checkpoints to
 determine spawn location when continuing from a checkpoint.

---

<a id="checkpoint--spawn-management-fields-nextyloadoffset"></a>
#### `public int nextYLoadOffset`

The Y-axis offset for the next map load position. Used with super checkpoints to
 determine spawn location when continuing from a checkpoint.

---

<a id="checkpoint--spawn-management-fields-persistpastlevelload"></a>
#### `public bool persistPastLevelLoad`

Determines whether certain game elements should persist when loading a new level.
 Used to maintain continuity for specific objects or state across level transitions.

---

<a id="checkpoint--spawn-management-fields-startfromsupercheckpoint"></a>
#### `public bool startFromSuperCheckPoint`

Indicates whether the level should start from a super checkpoint position. When
 true, uses superCheckpointStartPos to determine spawn location.

---

<a id="checkpoint--spawn-management-fields-supercheckpointstartpos"></a>
#### `public GridPoint superCheckpointStartPos = new GridPoint()`

The grid position where players should spawn when starting from a super checkpoint.
 Only used when startFromSuperCheckPoint is true.

---

<a id="save-game--progress"></a>
## Save Game & Progress

<a id="save-game--progress-properties"></a>
### Properties

<a id="save-game--progress-properties-hardcoremode"></a>
#### `public bool hardCoreMode { get; set; }`

Gets whether the game is currently in hardcore mode (Iron Bro mode). This mode
 features permanent death and is only available in world map campaigns.

---

<a id="save-game--progress-properties-hardmode"></a>
#### `public bool hardMode { get; set; }`

Gets whether the game is currently in hard mode. Returns the world map hard mode
 status if in a world map campaign, otherwise returns arcade hard mode status.

---

<a id="save-game--progress-fields"></a>
### Fields

<a id="save-game--progress-fields-arcadehardmode"></a>
#### `public bool arcadeHardMode`

Hard mode setting for arcade (non-world map) game modes. Used when
 currentWorldmapSave is null or not in a world map campaign.

---

<a id="save-game--progress-fields-currentworldmapsave"></a>
#### `public WorldMapProgressSaveSlot currentWorldmapSave`

The current world map save slot data containing campaign progress. Holds information
 about unlocked levels, collected items, and difficulty settings for the active
 campaign.

---

<a id="map-generation"></a>
## Map Generation

<a id="map-generation-fields"></a>
### Fields

<a id="map-generation-fields-mapgenseed"></a>
#### `public int mapGenSeed`

The seed value used for procedural map generation when useRandomMapGenSeed is true.
 Allows for reproducible randomly generated levels.

---

<a id="map-generation-fields-randomseed"></a>
#### `public int randomSeed = 1`

The random seed used for level generation and other randomized game elements. Used
 to ensure consistency in procedural generation.

---

<a id="map-generation-fields-userandommapgenseed"></a>
#### `public bool useRandomMapGenSeed`

Determines whether to use a specific seed for map generation. When true, uses
 mapGenSeed value; when false, uses default generation behavior.

---
