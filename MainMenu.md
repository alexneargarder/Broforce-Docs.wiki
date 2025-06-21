# MainMenu

## Table of Contents
- [Menu Initialization & Setup](#menu-initialization--setup)
  - [Methods](#menu-initialization--setup-methods)
    - [Awake](#menu-initialization--setup-methods-awake)
    - [DelayInitializeMenu](#menu-initialization--setup-methods-delayinitializemenu)
    - [InitializeMenu](#menu-initialization--setup-methods-initializemenu)
    - [SetupItems](#menu-initialization--setup-methods-setupitems)
    - [Start](#menu-initialization--setup-methods-start)
    - [Update](#menu-initialization--setup-methods-update)
  - [Fields](#menu-initialization--setup-fields)
    - [clickToStartMesh](#menu-initialization--setup-fields-clicktostartmesh)
    - [gameStartedThroughtMainMenu](#menu-initialization--setup-fields-gamestartedthroughtmainmenu)
    - [hasInitialized](#menu-initialization--setup-fields-hasinitialized)
    - [haveCalibrated](#menu-initialization--setup-fields-havecalibrated)
    - [instance](#menu-initialization--setup-fields-instance)
    - [logo](#menu-initialization--setup-fields-logo)
    - [networkedBuild](#menu-initialization--setup-fields-networkedbuild)
    - [optionsMenu](#menu-initialization--setup-fields-optionsmenu)
    - [starFieldAnimation](#menu-initialization--setup-fields-starfieldanimation)
    - [wasShown](#menu-initialization--setup-fields-wasshown)
- [Menu Navigation & State](#menu-navigation--state)
  - [Methods](#menu-navigation--state-methods)
    - [GoBackToMenu](#menu-navigation--state-methods-gobacktomenu)
    - [GoToOptions](#menu-navigation--state-methods-gotooptions)
    - [HideRoutine](#menu-navigation--state-methods-hideroutine)
    - [RunInput](#menu-navigation--state-methods-runinput)
    - [Show](#menu-navigation--state-methods-show)
    - [ShowHideMenu](#menu-navigation--state-methods-showhidemenu)
    - [ShowRoutine](#menu-navigation--state-methods-showroutine)
    - [TransitionToOnlineOrOffline](#menu-navigation--state-methods-transitiontoonlineoroffline)
  - [Fields](#menu-navigation--state-fields)
    - [_previousHighlightIndex](#menu-navigation--state-fields-previoushighlightindex)
    - [currentInput](#menu-navigation--state-fields-currentinput)
    - [deathmatchCampaignSelectMenu](#menu-navigation--state-fields-deathmatchcampaignselectmenu)
    - [explanationTime](#menu-navigation--state-fields-explanationtime)
    - [hasOpenedWebPage](#menu-navigation--state-fields-hasopenedwebpage)
    - [ScaleFactor](#menu-navigation--state-fields-scalefactor)
    - [showHideRoutine](#menu-navigation--state-fields-showhideroutine)
    - [transitioning](#menu-navigation--state-fields-transitioning)
    - [transitioningToExplanation](#menu-navigation--state-fields-transitioningtoexplanation)
    - [worldMapOrArcadeMenu](#menu-navigation--state-fields-worldmaporarcademenu)
- [Campaign & Level Management](#campaign--level-management)
  - [Methods](#campaign--level-management-methods)
    - [CustomCampaign](#campaign--level-management-methods-customcampaign)
    - [FilmMode](#campaign--level-management-methods-filmmode)
    - [GoToCampaignMenu](#campaign--level-management-methods-gotocampaignmenu)
    - [GoToCampaignMenu](#campaign--level-management-methods-gotocampaignmenu)
    - [LevelEditor](#campaign--level-management-methods-leveleditor)
    - [LoadProcGen](#campaign--level-management-methods-loadprocgen)
    - [StartArcade](#campaign--level-management-methods-startarcade)
    - [StartDeathMatch](#campaign--level-management-methods-startdeathmatch)
    - [StartExplosionRun](#campaign--level-management-methods-startexplosionrun)
    - [StartRace](#campaign--level-management-methods-startrace)
    - [StartSuicideHorde](#campaign--level-management-methods-startsuicidehorde)
    - [TransitionToCustomCampaign](#campaign--level-management-methods-transitiontocustomcampaign)
    - [TransitionToExplanation](#campaign--level-management-methods-transitiontoexplanation)
    - [TransitionToGame](#campaign--level-management-methods-transitiontogame)
  - [Fields](#campaign--level-management-fields)
    - [customCampaignMenu](#campaign--level-management-fields-customcampaignmenu)
    - [gameExplanation](#campaign--level-management-fields-gameexplanation)
    - [thankYouBetaBackerText](#campaign--level-management-fields-thankyoubetabackertext)
- [Network & Multiplayer](#network--multiplayer)
  - [Methods](#network--multiplayer-methods)
    - [FindAGameToJoin](#network--multiplayer-methods-findagametojoin)
    - [FindALocalGameToJoin](#network--multiplayer-methods-findalocalgametojoin)
    - [HostAGame](#network--multiplayer-methods-hostagame)
    - [RecreateConnectObject](#network--multiplayer-methods-recreateconnectobject)
    - [TransitionToLobby](#network--multiplayer-methods-transitiontolobby)
    - [TryToGoToLobby](#network--multiplayer-methods-trytogotolobby)
  - [Fields](#network--multiplayer-fields)
    - [connectPrefab](#network--multiplayer-fields-connectprefab)
    - [lobby](#network--multiplayer-fields-lobby)
    - [lobbyGUI](#network--multiplayer-fields-lobbygui)
- [Audio System](#audio-system)
  - [Methods](#audio-system-methods)
    - [PlayImpactSound](#audio-system-methods-playimpactsound)
  - [Fields](#audio-system-fields)
    - [CameraShake](#audio-system-fields-camerashake)
    - [impactSound](#audio-system-fields-impactsound)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [CheckCheats](#helper--utility-methods-checkcheats)
    - [CheckCheatString](#helper--utility-methods-checkcheatstring)
    - [ClearUnlocks](#helper--utility-methods-clearunlocks)
    - [ExitGame](#helper--utility-methods-exitgame)
    - [Feedback](#helper--utility-methods-feedback)
    - [GoToSteamPage](#helper--utility-methods-gotosteampage)
    - [ProcessCharacter](#helper--utility-methods-processcharacter)
    - [Reload](#helper--utility-methods-reload)

<a id="menu-initialization--setup"></a>
## Menu Initialization & Setup

<a id="menu-initialization--setup-methods"></a>
### Methods

<a id="menu-initialization--setup-methods-awake"></a>
#### `protected override void Awake()`

Initializes the main menu when the scene loads, setting up all core menu systems and
 resetting game state. Performs platform-specific setup, clears player progress data,
 initializes multiplayer connections, and begins the delayed menu initialization
 process. Also resets various game states to ensure a clean main menu experience.

---

<a id="menu-initialization--setup-methods-delayinitializemenu"></a>
#### `private IEnumerator DelayInitializeMenu()`

Coroutine that delays menu initialization by 3 seconds, then checks for PlayTogether
 hosting status before initializing. If hosting PlayTogether, it checks multiplayer
 status with the host user before proceeding. Otherwise, directly calls
 InitializeMenu() after the delay.

**Returns:**
- `IEnumerator`: IEnumerator for coroutine execution.

---

<a id="menu-initialization--setup-methods-initializemenu"></a>
#### `protected void InitializeMenu()`

Completes the menu initialization process after the initial delay. Activates the
 menu highlight, sets the menu as active, restores any previously saved highlight
 index, and transitions to the campaign menu if hosting PlayTogether.

---

<a id="menu-initialization--setup-methods-setupitems"></a>
#### `protected override void SetupItems()`

Dynamically builds the main menu items list based on build configuration and player
 progress. Adds conditional menu items like Versus, Custom Campaign, Level Editor,
 and Join Online based on build type. Adjusts between "Start" and "Continue" arcade
 campaign based on player progress. Handles special logic for procedural generation
 test builds.

---

<a id="menu-initialization--setup-methods-start"></a>
#### `protected void Start()`

Called at scene start to finalize initialization. Sets time scale to normal, checks
 for immediate custom campaign transition if requested, plays the Broforce
 announcement sound, and stops all controller rumble effects.

---

<a id="menu-initialization--setup-methods-update"></a>
#### `protected override void Update()`

Main update loop that handles initialization checks, editor-specific unlock cheats
 (F5 key), click-to-start text animation effects, mouse click detection for menu
 activation, and cheat code input processing.

---

<a id="menu-initialization--setup-fields"></a>
### Fields

<a id="menu-initialization--setup-fields-clicktostartmesh"></a>
#### `public TextMesh clickToStartMesh`

Text mesh component displaying the "click to start" prompt before the main menu is
 active.

---

<a id="menu-initialization--setup-fields-gamestartedthroughtmainmenu"></a>
#### `public static bool gameStartedThroughtMainMenu`

Static flag indicating whether the current game session was started through the main
 menu. Set to true in StartGame() method and used by other systems to determine game
 initialization context.

---

<a id="menu-initialization--setup-fields-hasinitialized"></a>
#### `protected bool hasInitialized`

Tracks whether the menu has completed its initialization process, preventing input
 processing before initialization.

---

<a id="menu-initialization--setup-fields-havecalibrated"></a>
#### `private bool haveCalibrated`

Flag tracking whether initial calibration has occurred. Checked and set to true
 during the first Update() call. Purpose appears to be ensuring one-time
 initialization happens after menu is fully loaded.

---

<a id="menu-initialization--setup-fields-instance"></a>
#### `public static MainMenu instance`

Static singleton instance of the MainMenu class. Set during Start() initialization
 and used throughout the codebase for global access to main menu functionality.
 Checked for null in static methods like Reload().

---

<a id="menu-initialization--setup-fields-logo"></a>
#### `public GameObject logo`

Reference to the game logo GameObject displayed on the main menu. Animated during
 menu transitions with scaling effects. Hidden when transitioning to submenus and
 shown when returning to the main menu.

---

<a id="menu-initialization--setup-fields-networkedbuild"></a>
#### `public bool networkedBuild`

Indicates whether this is a networked build that should transition to the Campaign
 scene instead of the Join scene.

---

<a id="menu-initialization--setup-fields-optionsmenu"></a>
#### `public Menu optionsMenu`

Reference to the options menu that can be accessed from the main menu.

---

<a id="menu-initialization--setup-fields-starfieldanimation"></a>
#### `public Animation starFieldAnimation`

Animation component for the starfield background effect. Plays default animation on
 menu show and special "starfieldLobbyTransition" animation when transitioning to
 lobby or custom campaign screens.

---

<a id="menu-initialization--setup-fields-wasshown"></a>
#### `public static bool wasShown`

Static flag indicating whether the main menu has been shown at least once during the
 current game session.

---

<a id="menu-navigation--state"></a>
## Menu Navigation & State

<a id="menu-navigation--state-methods"></a>
### Methods

<a id="menu-navigation--state-methods-gobacktomenu"></a>
#### `public void GoBackToMenu()`

Returns to the main menu from a submenu, reactivating the main menu and playing a
 drum sound effect (attack sound at index 1 with 0.25 volume).

---

<a id="menu-navigation--state-methods-gotooptions"></a>
#### `private void GoToOptions()`

Transitions from the main menu to the options menu. Deactivates the main menu,
 activates the options menu, and triggers the options menu transition-in animation.

---

<a id="menu-navigation--state-methods-hideroutine"></a>
#### `private IEnumerator HideRoutine(bool hideLogo = true)`

Coroutine that animates hiding the menu with a scaling effect over 1 second. Scales
 both the menu and optionally the logo from normal size to an enlarged size based on
 ScaleFactor, then deactivates the GameObjects when complete.

**Parameters:**
- **object hideLogo**: Whether to also hide and scale the logo GameObject.

**Returns:**
- `IEnumerator`: IEnumerator for coroutine execution.

---

<a id="menu-navigation--state-methods-runinput"></a>
#### `protected override void RunInput()`

Processes input for menu navigation, disabling up/down movement when transitioning
 between menus or showing explanations. Overrides base Menu class input handling to
 prevent navigation during transitions.

---

<a id="menu-navigation--state-methods-show"></a>
#### `public void Show()`

Shows the main menu by activating both the menu and logo GameObjects, then starting
 the show animation coroutine.

---

<a id="menu-navigation--state-methods-showhidemenu"></a>
#### `private void ShowHideMenu(IEnumerator showHideMethod)`

Manages menu show/hide coroutines, stopping any existing coroutine before starting a
 new one to prevent animation conflicts.

**Parameters:**
- **object showHideMethod**: The coroutine method to execute for showing or hiding the menu.

---

<a id="menu-navigation--state-methods-showroutine"></a>
#### `public IEnumerator ShowRoutine()`

Coroutine that animates showing the menu with a scaling effect. Blocks input during
 animation, plays starfield animation, scales menu and logo from zero to normal size
 over approximately 1.2 seconds, then plays camera shake and impact sound when
 complete.

**Returns:**
- `IEnumerator`: IEnumerator for coroutine execution.

---

<a id="menu-navigation--state-methods-transitiontoonlineoroffline"></a>
#### `public static void TransitionToOnlineOrOffline(bool onlineAvalable)`

Static method that transitions from the main menu to either the online/offline
 selection menu or directly to custom campaign/exhibition mode based on build type
 and previous menu selections.

**Parameters:**
- **bool onlineAvalable**: Whether online multiplayer is available for the current platform/build.

---

<a id="menu-navigation--state-fields"></a>
### Fields

<a id="menu-navigation--state-fields-previoushighlightindex"></a>
#### `private static int _previousHighlightIndex`

Static field that stores the previously highlighted menu option index. Used to
 restore menu highlight position when returning to the main menu from other screens.
 Reset to 0 after being applied.

---

<a id="menu-navigation--state-fields-currentinput"></a>
#### `private string currentInput = string.Empty`

Accumulates keyboard input characters for cheat code detection. Characters are
 appended as typed and checked against known cheat strings. Initialized to empty
 string and grows with each character input during gameplay.

---

<a id="menu-navigation--state-fields-deathmatchcampaignselectmenu"></a>
#### `public Menu deathmatchCampaignSelectMenu`

Reference to the deathmatch campaign selection menu UI element. Used when
 transitioning to deathmatch mode from various menu navigation paths. Activated and
 transitioned in when players choose deathmatch game modes.

---

<a id="menu-navigation--state-fields-explanationtime"></a>
#### `protected float explanationTime = -1.5f`

Timestamp recording when the transition to the explanation screen began. Initialized
 to -1.5f.

---

<a id="menu-navigation--state-fields-hasopenedwebpage"></a>
#### `private bool hasOpenedWebPage`

Flag preventing multiple Steam store page openings in a single session. Set to true
 after first opening the Steam store URL, preventing subsequent calls to
 GoToSteamPage from opening duplicate browser tabs.

---

<a id="menu-navigation--state-fields-scalefactor"></a>
#### `public float ScaleFactor = 1f`

Scale multiplier applied during menu hide animations. Used in the HideRoutine to
 scale up the menu and logo by this factor (default 1.0) as they fade out. Affects
 the visual transition effect when hiding menus.

---

<a id="menu-navigation--state-fields-showhideroutine"></a>
#### `private Coroutine showHideRoutine`

Coroutine reference for the current menu show/hide animation routine. Stores the
 active coroutine to allow stopping previous animations before starting new ones. Set
 to null when animations complete.

---

<a id="menu-navigation--state-fields-transitioning"></a>
#### `protected bool transitioning`

Flag indicating the menu is currently transitioning between scenes, preventing input
 during transitions.

---

<a id="menu-navigation--state-fields-transitioningtoexplanation"></a>
#### `protected bool transitioningToExplanation`

Flag indicating the menu is transitioning to the game explanation screen.

---

<a id="menu-navigation--state-fields-worldmaporarcademenu"></a>
#### `public Menu worldMapOrArcadeMenu`

Reference to the world map or arcade mode selection menu. Used when transitioning
 from the main menu to campaign selection screens. Activated and transitioned in when
 players select campaign or arcade modes.

---

<a id="campaign--level-management"></a>
## Campaign & Level Management

<a id="campaign--level-management-methods"></a>
### Methods

<a id="campaign--level-management-methods-customcampaign"></a>
#### `private void CustomCampaign()`

Initiates transition to custom campaign menu after checking if the primary user has
 UGC restrictions. Shows an error dialog if restricted, otherwise sets up arcade
 difficulty mode and transitions to the difficulty menu with custom campaign flag
 set.

---

<a id="campaign--level-management-methods-filmmode"></a>
#### `public void FilmMode()`

Opens film mode for creating cinematics by activating the level editor in film mode
 and loading the FilmScene.

---

<a id="campaign--level-management-methods-gotocampaignmenu"></a>
#### `public void GoToCampaignMenu()`

Transitions to the campaign selection menu (world map or arcade). In exhibition
 build mode, directly starts arcade mode instead. Otherwise deactivates main menu and
 activates the world map/arcade selection menu.

---

<a id="campaign--level-management-methods-gotocampaignmenu"></a>
#### `public void GoToCampaignMenu()`

Navigates to the campaign selection menu. For exhibition builds, directly starts
 arcade mode. For regular builds, transitions to the world map or arcade menu.

---

<a id="campaign--level-management-methods-leveleditor"></a>
#### `public void LevelEditor()`

Opens the level editor by setting up the game state for level editing mode, loading
 the last custom level, and transitioning to the campaign scene.

---

<a id="campaign--level-management-methods-loadprocgen"></a>
#### `public void LoadProcGen()`

Loads the procedural generation game mode by loading persistent assets and
 transitioning to the RogueforceStartingPerk scene.

---

<a id="campaign--level-management-methods-startarcade"></a>
#### `private void StartArcade()`

Starts an arcade campaign by resetting all game state, clearing hero unlocks,
 initializing the default campaign settings, and transitioning to the online/offline
 selection screen.

---

<a id="campaign--level-management-methods-startdeathmatch"></a>
#### `public void StartDeathMatch()`

Opens the deathmatch campaign selection menu and deactivates the main menu.

---

<a id="campaign--level-management-methods-startexplosionrun"></a>
#### `public void StartExplosionRun()`

Starts the Explosion Run game mode (beta feature) with the DefaultExplosionRun
 campaign and displays beta feedback text.

---

<a id="campaign--level-management-methods-startrace"></a>
#### `public void StartRace()`

Starts the Race game mode (beta feature) with the DefaultRace campaign and displays
 beta feedback text.

---

<a id="campaign--level-management-methods-startsuicidehorde"></a>
#### `public void StartSuicideHorde()`

Starts the Suicide Horde game mode (beta feature) with the SuibroTest campaign,
 forcing offline mode, and displays beta feedback text.

---

<a id="campaign--level-management-methods-transitiontocustomcampaign"></a>
#### `public void TransitionToCustomCampaign()`

Performs the visual transition to the custom campaign menu by playing the starfield
 lobby transition animation, activating the custom campaign menu GameObject, and
 hiding the main menu with logo.

---

<a id="campaign--level-management-methods-transitiontoexplanation"></a>
#### `protected void TransitionToExplanation()`

Initiates the transition to the game explanation screen by setting the
 transitioningToExplanation flag and recording the transition time.

---

<a id="campaign--level-management-methods-transitiontogame"></a>
#### `protected void TransitionToGame()`

Transitions from the main menu to the game by fading to either the Campaign scene
 (for networked builds) or the Join scene (for non-networked builds).

---

<a id="campaign--level-management-fields"></a>
### Fields

<a id="campaign--level-management-fields-customcampaignmenu"></a>
#### `public NewCustomCampaignMenu customCampaignMenu`

Reference to the new custom campaign menu UI component. Activated when transitioning
 to custom campaign selection. GameObject is disabled during initialization and
 enabled when players select custom campaigns.

---

<a id="campaign--level-management-fields-gameexplanation"></a>
#### `public Text gameExplanation`

Text UI element displaying beta feature explanations. Updated with beta disclaimer
 text when entering multiplayer or custom campaign features. Shows feedback request
 message to players during beta features.

---

<a id="campaign--level-management-fields-thankyoubetabackertext"></a>
#### `public TextMesh thankYouBetaBackerText`

TextMesh component displaying thank you message to beta backers. Activated alongside
 beta feature explanations when players access multiplayer or custom campaign
 features during beta testing.

---

<a id="network--multiplayer"></a>
## Network & Multiplayer

<a id="network--multiplayer-methods"></a>
### Methods

<a id="network--multiplayer-methods-findagametojoin"></a>
#### `private void FindAGameToJoin()`

Initiates the process of finding an online multiplayer game to join by calling
 TryToGoToLobby with Online mode.

---

<a id="network--multiplayer-methods-findalocalgametojoin"></a>
#### `private void FindALocalGameToJoin()`

Initiates the process of finding a local wireless multiplayer game to join by
 calling TryToGoToLobby with LocalWireless mode.

---

<a id="network--multiplayer-methods-hostagame"></a>
#### `private void HostAGame()`

Initiates the process of hosting an online game by deactivating the main menu and
 opening the MakeOnlineMenu interface.

---

<a id="network--multiplayer-methods-recreateconnectobject"></a>
#### `public void RecreateConnectObject()`

Recreates the multiplayer connection object if not immediately going to custom
 campaign or joining through friend invite. Disconnects existing connection, destroys
 the current Connect singleton if it exists, and instantiates a new connection
 prefab. Also releases player movement restrictions.

---

<a id="network--multiplayer-methods-transitiontolobby"></a>
#### `private void TransitionToLobby()`

Performs the visual transition to the multiplayer lobby by playing the starfield
 lobby transition animation, opening the lobby if it exists, and hiding the main menu
 with logo.

---

<a id="network--multiplayer-methods-trytogotolobby"></a>
#### `private void TryToGoToLobby(MultiplayerPlayMode mode)`

Attempts to transition to the multiplayer lobby after checking the primary user's
 multiplayer status for the specified mode. Shows a "please wait" overlay during the
 asynchronous status check, then transitions to lobby on success.

**Parameters:**
- **object mode**: The multiplayer mode to check status for (Online or LocalWireless).

---

<a id="network--multiplayer-fields"></a>
### Fields

<a id="network--multiplayer-fields-connectprefab"></a>
#### `public Connect connectPrefab`

Prefab reference for the Connect networking component. Instantiated in
 RecreateConnectObject() to establish or refresh network connections. Used when
 starting games or resetting network state from the main menu.

---

<a id="network--multiplayer-fields-lobby"></a>
#### `public Lobby lobby`

Reference to the Lobby component handling multiplayer lobby functionality. Disabled
 during initialization, then opened via lobby.Open() when transitioning to
 multiplayer lobby screens from the main menu.

---

<a id="network--multiplayer-fields-lobbygui"></a>
#### `public GameObject lobbyGUI`

GameObject reference for the lobby GUI interface. Currently unused in the codebase -
 only the field declaration exists with no implementation references. Likely
 deprecated or placeholder for future use.

---

<a id="audio-system"></a>
## Audio System

<a id="audio-system-methods"></a>
### Methods

<a id="audio-system-methods-playimpactsound"></a>
#### `public static void PlayImpactSound()`

Static method that plays the main menu impact sound effect through the Sound
 singleton at 0.25 volume if the main menu instance exists.

---

<a id="audio-system-fields"></a>
### Fields

<a id="audio-system-fields-camerashake"></a>
#### `public Animation CameraShake`

Animation component for camera shake effects during menu transitions. Played after
 the menu show animation completes to add impact to the menu appearance. Triggered
 alongside impact sound for dramatic effect.

---

<a id="audio-system-fields-impactsound"></a>
#### `public AudioClip impactSound`

Audio clip for the impact sound effect played during menu transitions. Played
 through the Sound singleton at 0.25f volume when menus finish showing. Creates audio
 feedback for menu animation completion.

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-checkcheats"></a>
#### `protected void CheckCheats()`

Monitors keyboard input for letters A through Z and processes each character through
 the cheat code system by calling ProcessCharacter for each key pressed.

---

<a id="helper--utility-methods-checkcheatstring"></a>
#### `protected bool CheckCheatString(string cheatString)`

Checks if the current input string ends with the specified cheat string, performing
 a case-insensitive comparison.

**Parameters:**
- **string cheatString**: The cheat code string to check against the current input.

**Returns:**
- `bool`: True if the current input ends with the cheat string (case-insensitive), false otherwise.

---

<a id="helper--utility-methods-clearunlocks"></a>
#### `private void ClearUnlocks()`

Clears all hero unlocks through HeroUnlockController and updates the visual
 appearance of any "RESET" menu items by setting their text color to a dark gray
 (0.06, 0.06, 0.06, 1.0).

---

<a id="helper--utility-methods-exitgame"></a>
#### `private void ExitGame()`

Exits the game application by calling Application.Quit().

---

<a id="helper--utility-methods-feedback"></a>
#### `private void Feedback()`

Opens a web browser to navigate to the Broforce game forums feedback page.

---

<a id="helper--utility-methods-gotosteampage"></a>
#### `private void GoToSteamPage()`

Opens the Steam store page for Broforce in a web browser. Prevents multiple page
 opens by tracking if the page has already been opened.

---

<a id="helper--utility-methods-processcharacter"></a>
#### `private void ProcessCharacter(char c)`

Processes keyboard input characters for cheat code detection. Appends the character
 to the current input string and checks for various cheat codes including teabagging,
 unlock all bros, unlock all territories, and special editor modes.

**Parameters:**
- **char c**: The character input from keyboard.

---

<a id="helper--utility-methods-reload"></a>
#### `public static void Reload()`

Static method that reloads the main menu scene if a main menu instance exists, using
 GameState.LoadLevel with the main menu scene name from LevelSelectionController.

---
