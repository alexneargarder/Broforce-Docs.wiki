# Player

## Table of Contents
- [Player Management](#player-management)
  - [Methods](#player-management-methods)
    - [AddPerksToHUD](#player-management-methods-addperkstohud)
    - [Awake](#player-management-methods-awake)
    - [DisableBotBrain](#player-management-methods-disablebotbrain)
    - [EnableBotBrain](#player-management-methods-enablebotbrain)
    - [OnDestroy](#player-management-methods-ondestroy)
    - [ResetPerkValuesOnLevelStart](#player-management-methods-resetperkvaluesonlevelstart)
    - [SetBotbrainLeader](#player-management-methods-setbotbrainleader)
    - [SetupHud](#player-management-methods-setuphud)
    - [Start](#player-management-methods-start)
  - [Properties](#player-management-properties)
    - [BotBrainLeader](#player-management-properties-botbrainleader)
    - [controllerNum](#player-management-properties-controllernum)
    - [UsingBotBrain](#player-management-properties-usingbotbrain)
  - [Fields](#player-management-fields)
    - [playerNum](#player-management-fields-playernum)
- [Lives & Respawn System](#lives--respawn-system)
  - [Methods](#lives--respawn-system-methods)
    - [AddLife](#lives--respawn-system-methods-addlife)
    - [RemoveLife](#lives--respawn-system-methods-removelife)
    - [SetLivesRPC](#lives--respawn-system-methods-setlivesrpc)
  - [Properties](#lives--respawn-system-properties)
    - [Lives](#lives--respawn-system-properties-lives)
  - [Fields](#lives--respawn-system-fields)
    - [lives](#lives--respawn-system-fields-lives)
- [Input & Control](#input--control)
  - [Methods](#input--control-methods)
    - [AddPlayerTarget](#input--control-methods-addplayertarget)
    - [GetInput](#input--control-methods-getinput)
    - [HasTemporaryTarget](#input--control-methods-hastemporarytarget)
    - [IsRescuingBro](#input--control-methods-isrescuingbro)
    - [RemovePlayerTarget](#input--control-methods-removeplayertarget)
    - [SetRumble](#input--control-methods-setrumble)
  - [Properties](#input--control-properties)
    - [awaitingHeroTypeFromServer](#input--control-properties-awaitingherotypefromserver)
    - [RescueInProgress](#input--control-properties-rescueinprogress)
  - [Fields](#input--control-fields)
    - [_awaitingHeroTypeFromServer](#input--control-fields-awaitingherotypefromserver)
    - [changingBroFromTrigger](#input--control-fields-changingbrofromtrigger)
    - [rescueInProgress](#input--control-fields-rescueinprogress)
    - [rescuingThisBro](#input--control-fields-rescuingthisbro)
    - [rumbleIntensity](#input--control-fields-rumbleintensity)
    - [serverResponseTimeout](#input--control-fields-serverresponsetimeout)
- [UI & HUD Management](#ui--hud-management)
  - [Methods](#ui--hud-management-methods)
    - [ActivateHUD](#ui--hud-management-methods-activatehud)
    - [DisableHud](#ui--hud-management-methods-disablehud)
    - [EnableHud](#ui--hud-management-methods-enablehud)
    - [FlashSpecialAmmo](#ui--hud-management-methods-flashspecialammo)
    - [SetAvatarDead](#ui--hud-management-methods-setavatardead)
    - [SetAvatarSpecialFrame](#ui--hud-management-methods-setavatarspecialframe)
    - [SetUpDeathMatchHUD](#ui--hud-management-methods-setupdeathmatchhud)
    - [ShowMinusPlum](#ui--hud-management-methods-showminusplum)
    - [ShowPlusPlum](#ui--hud-management-methods-showplusplum)
    - [StopAvatarSpecialFrame](#ui--hud-management-methods-stopavatarspecialframe)
    - [UnlockProcGenCamera](#ui--hud-management-methods-unlockprocgencamera)
  - [Fields](#ui--hud-management-fields)
    - [characterUI](#ui--hud-management-fields-characterui)
    - [deathMatchHUD](#ui--hud-management-fields-deathmatchhud)
    - [deathMatchHUDPrefab](#ui--hud-management-fields-deathmatchhudprefab)
    - [hud](#ui--hud-management-fields-hud)
    - [playerHUDPrefab](#ui--hud-management-fields-playerhudprefab)
- [Score & Statistics](#score--statistics)
  - [Methods](#score--statistics-methods)
    - [ReportGib](#score--statistics-methods-reportgib)
    - [ReportGib](#score--statistics-methods-reportgib)
    - [ReportKill](#score--statistics-methods-reportkill)
    - [TriggerPerkEvent](#score--statistics-methods-triggerperkevent)
    - [TriggerPerkEvent](#score--statistics-methods-triggerperkevent)
    - [TriggerPerkEvent](#score--statistics-methods-triggerperkevent)
  - [Properties](#score--statistics-properties)
    - [PlayerColor](#score--statistics-properties-playercolor)
    - [ValueOrchestrator](#score--statistics-properties-valueorchestrator)
- [Game State & Flow](#game-state--flow)
  - [Methods](#game-state--flow-methods)
    - [ClearTimeSinceDeath](#game-state--flow-methods-cleartimesincedeath)
    - [Exists](#game-state--flow-methods-exists)
    - [GetCharacterPosition](#game-state--flow-methods-getcharacterposition)
    - [GetFollowPosition](#game-state--flow-methods-getfollowposition)
    - [HasFollowPosition](#game-state--flow-methods-hasfollowposition)
    - [IsAlive](#game-state--flow-methods-isalive)
    - [IsAliveAndSpawnedHero](#game-state--flow-methods-isaliveandspawnedhero)
    - [IsInvulnerable](#game-state--flow-methods-isinvulnerable)
    - [IsNearbyActivatedCheckPoint](#game-state--flow-methods-isnearbyactivatedcheckpoint)
    - [IsNearbyActivatedCheckPoint](#game-state--flow-methods-isnearbyactivatedcheckpoint)
    - [IsPendingRespawnOrResuingInProgress](#game-state--flow-methods-ispendingrespawnorresuinginprogress)
    - [IsThisWay](#game-state--flow-methods-isthisway)
    - [LateUpdate](#game-state--flow-methods-lateupdate)
    - [PackState](#game-state--flow-methods-packstate)
    - [UnpackState](#game-state--flow-methods-unpackstate)
    - [Update](#game-state--flow-methods-update)
    - [UpdateSmoothFollowPos](#game-state--flow-methods-updatesmoothfollowpos)
  - [Fields](#game-state--flow-fields)
    - [AFKTimeLimit](#game-state--flow-fields-afktimelimit)
    - [charHasBeenInstantiated](#game-state--flow-fields-charhasbeeninstantiated)
    - [firstDeployment](#game-state--flow-fields-firstdeployment)
    - [idleTimer](#game-state--flow-fields-idletimer)
    - [playerDelay](#game-state--flow-fields-playerdelay)
    - [playerTemporaryTarget](#game-state--flow-fields-playertemporarytarget)
    - [SmoothedFollowPosition](#game-state--flow-fields-smoothedfollowposition)
    - [timeSinceDeath](#game-state--flow-fields-timesincedeath)
    - [timeSinceDeathToFollow](#game-state--flow-fields-timesincedeathtofollow)
- [Character & Hero Control](#character--hero-control)
  - [Methods](#character--hero-control-methods)
    - [AddFlexPower](#character--hero-control-methods-addflexpower)
    - [AssignCharacter](#character--hero-control-methods-assigncharacter)
    - [BoostHero](#character--hero-control-methods-boosthero)
    - [ClearFlexPower](#character--hero-control-methods-clearflexpower)
    - [DeRegisterMinion](#character--hero-control-methods-deregisterminion)
    - [ForceRespawnWithFlexPower](#character--hero-control-methods-forcerespawnwithflexpower)
    - [GetFlexPower](#character--hero-control-methods-getflexpower)
    - [HasFlexPower](#character--hero-control-methods-hasflexpower)
    - [HasFlexPower](#character--hero-control-methods-hasflexpower)
    - [InstantiateHero](#character--hero-control-methods-instantiatehero)
    - [RegisterMinion](#character--hero-control-methods-registerminion)
    - [ReRequestHeroTypeFromMasterOnServerMigration](#character--hero-control-methods-rerequestherotypefrommasteronservermigration)
    - [RespawnBro](#character--hero-control-methods-respawnbro)
    - [SetHeroType](#character--hero-control-methods-setherotype)
    - [SetInvulnerable](#character--hero-control-methods-setinvulnerable)
    - [SetSpawnPositon](#character--hero-control-methods-setspawnpositon)
    - [SpawnHero](#character--hero-control-methods-spawnhero)
    - [TimeBroBoostHero](#character--hero-control-methods-timebroboosthero)
    - [WorkOutSpawnPosition](#character--hero-control-methods-workoutspawnposition)
    - [WorkOutSpawnScenario](#character--hero-control-methods-workoutspawnscenario)
  - [Properties](#character--hero-control-properties)
    - [character](#character--hero-control-properties-character)
  - [Fields](#character--hero-control-fields)
    - [_character](#character--hero-control-fields-character)
    - [_forceFlexPowerupSpawn](#character--hero-control-fields-forceflexpowerupspawn)
    - [heroType](#character--hero-control-fields-herotype)
    - [minions](#character--hero-control-fields-minions)
    - [recentlyUnlockedHeros](#character--hero-control-fields-recentlyunlockedheros)

<a id="player-management"></a>
## Player Management

<a id="player-management-methods"></a>
### Methods

<a id="player-management-methods-addperkstohud"></a>
#### `private void AddPerksToHUD()`

Adds the player's current perks to their HUD display. Retrieves perks from
 PlayerInventory and displays them on the HUD interface for the player to see their
 active bonuses.

---

<a id="player-management-methods-awake"></a>
#### `public virtual void Awake()`

Initializes the player instance with network instantiation data. Sets up player
 number, network PID, controller ID, and creates the HUD if needed. Also initializes
 lives to 0 if the player dropped out this round (except for solo host who gets 1
 life).

---

<a id="player-management-methods-disablebotbrain"></a>
#### `public void DisableBotBrain()`

Disables AI control for this player by setting the UsingBotBrain flag to false. The
 player will return to normal input control after this is called. Note that this
 doesn't remove the BotBrain component, only disables its use.

---

<a id="player-management-methods-enablebotbrain"></a>
#### `public void EnableBotBrain()`

Enables AI control for this player by adding and configuring a BotBrain component.
 Creates a new BotBrain component if one doesn't exist, assigns the current character
 to it, and sets the UsingBotBrain flag to true. This allows the player to be
 controlled by AI instead of player input.

---

<a id="player-management-methods-ondestroy"></a>
#### `protected override void OnDestroy()`

Cleanup method called when the player object is destroyed. Properly disposes of the
 player's HUD by unparenting it and destroying the game object, then destroys any
 active character unit. This ensures proper cleanup of player-owned resources.

---

<a id="player-management-methods-resetperkvaluesonlevelstart"></a>
#### `private void ResetPerkValuesOnLevelStart()`

Resets per-level perk values at the start of each level. Calls into PlayerInventory
 to reset any perk effects that don't persist between levels.

---

<a id="player-management-methods-setbotbrainleader"></a>
#### `public void SetBotbrainLeader(int playerNum)`

Sets which player the bot should follow when using AI control. The bot brain will
 attempt to follow and support the character of the specified player number. This is
 used to coordinate AI teammates with human players.

**Parameters:**
- **int playerNum**: The player number that this bot should follow. Use -1 for no specific leader.

---

<a id="player-management-methods-setuphud"></a>
#### `private void SetupHud()`

Creates and initializes the player's HUD interface. Instantiates the PlayerHUD
 prefab, sets it up with current lives and player number, then hides it initially
 until needed.

---

<a id="player-management-methods-start"></a>
#### `private void Start()`

Performs initial player setup after instantiation. Verifies network connection, sets
 lives for specific game modes (ProcGen, DeathMatch, BroDown) and dropped out
 scenarios, and requests player data from server if not host.

---

<a id="player-management-properties"></a>
### Properties

<a id="player-management-properties-botbrainleader"></a>
#### `public int BotBrainLeader { get; set; }`

Gets or sets the player number that this bot should follow when using AI control.
 The bot brain will attempt to follow the character of the specified player number.
 -1 indicates no specific leader.

---

<a id="player-management-properties-controllernum"></a>
#### `public int controllerNum { get; set; }`

Gets the controller ID assigned to this player. Returns the controller ID from
 HeroController.playerControllerIDs based on this player's playerNum. Returns -1 if
 playerNum is invalid (less than 0).

---

<a id="player-management-properties-usingbotbrain"></a>
#### `public bool UsingBotBrain { get; set; }`

Gets or sets whether this player is being controlled by AI. When true, the BotBrain
 component controls the player's character instead of player input. Used for
 AI-controlled teammates or testing.

---

<a id="player-management-fields"></a>
### Fields

<a id="player-management-fields-playernum"></a>
#### `public int playerNum = -1`

The player's unique identifier number in the game session. Ranges from 0-3 for the
 four possible players. Used as an index into various player arrays like
 HeroController.players, PlayerInventory arrays, and for network identification.
 Initialized to -1 until properly set during Awake.

---

<a id="lives--respawn-system"></a>
## Lives & Respawn System

<a id="lives--respawn-system-methods"></a>
### Methods

<a id="lives--respawn-system-methods-addlife"></a>
#### `public void AddLife()`

Adds one life to the player's life count. Only executes for the local player,
 incrementing Lives and triggering a free life animation on the HUD.

---

<a id="lives--respawn-system-methods-removelife"></a>
#### `public void RemoveLife()`

Removes a life from the player based on the current game mode rules. In hardcore
 mode, moves the hero from available to dead list and may force level restart. In
 campaign mode, decrements Lives by 1 and clears any active flex powers if the player
 has one. In all other game modes, simply decrements Lives by 1.

---

<a id="lives--respawn-system-methods-setlivesrpc"></a>
#### `public void SetLivesRPC(int _lives)`

RPC method that sets the player's lives count and updates the HUD. Called by the
 Lives property setter to synchronize life count across all clients in multiplayer.

**Parameters:**
- **int _lives**: The new lives count to set.

---

<a id="lives--respawn-system-properties"></a>
### Properties

<a id="lives--respawn-system-properties-lives"></a>
#### `public int Lives { get; set; }`

Gets or sets the player's remaining lives count. Handles different game modes:
 returns/sets hardcore lives for hardcore mode, procedural generation lives for
 procgen mode, or standard lives otherwise. When setting as the local player, also
 syncs the value via RPC to other players.

---

<a id="lives--respawn-system-fields"></a>
### Fields

<a id="lives--respawn-system-fields-lives"></a>
#### `private int lives = 1`

Private backing field for the Lives property storing the player's current life
 count. Initialized to 1 and modified through the Lives property setter which handles
 RPC synchronization. In standard gameplay this tracks the player's remaining lives,
 but the Lives property getter may return different values based on game mode
 (hardcore or procedural generation).

---

<a id="input--control"></a>
## Input & Control

<a id="input--control-methods"></a>
### Methods

<a id="input--control-methods-addplayertarget"></a>
#### `public void AddPlayerTarget(Transform target)`

Sets a temporary target transform for this player to focus on. This target overrides
 normal camera behavior and can be used to direct player attention to specific
 objects or locations in the game world, such as during scripted sequences or
 tutorials.

**Parameters:**
- **Transform target**: The transform to set as the temporary target.

---

<a id="input--control-methods-getinput"></a>
#### `public void GetInput(ref bool up, ref bool down, ref bool left, ref bool right, ref bool fire, ref bool buttonJump, ref bool special, ref bool highFive, ref bool buttonGesture, ref bool sprint)`

Retrieves input state for all control actions from the appropriate source. If using
 bot brain, gets AI-generated input. If chat or pause menu is active (based on
 controller number), returns all false inputs. Otherwise reads input from the
 physical controller via InputReader. This centralizes all input handling for the
 player.

**Parameters:**
- **ref bool up**: Output parameter set to true if up direction is pressed.
- **ref bool down**: Output parameter set to true if down direction is pressed.
- **ref bool left**: Output parameter set to true if left direction is pressed.
- **ref bool right**: Output parameter set to true if right direction is pressed.
- **ref bool fire**: Output parameter set to true if fire button is pressed.
- **ref bool buttonJump**: Output parameter set to true if jump button is pressed.
- **ref bool special**: Output parameter set to true if special/grenade button is pressed.
- **ref bool highFive**: Output parameter set to true if high five button is pressed.
- **ref bool buttonGesture**: Output parameter set to true if gesture button is pressed.
- **ref bool sprint**: Output parameter set to true if sprint button is pressed.

---

<a id="input--control-methods-hastemporarytarget"></a>
#### `public bool HasTemporaryTarget()`

Checks whether this player currently has a temporary target set. Returns true if a
 temporary target transform is assigned, false otherwise. Used to determine if the
 camera should follow a special target instead of the player character.

**Returns:**
- `bool`: True if the player has a temporary target set, false otherwise.

---

<a id="input--control-methods-isrescuingbro"></a>
#### `public bool IsRescuingBro()`

Checks if the player is currently rescuing a specific bro. Returns true if
 rescuingThisBro field is not null, indicating an active rescue operation in
 progress.

**Returns:**
- `bool`: True if actively rescuing a bro, false otherwise.

---

<a id="input--control-methods-removeplayertarget"></a>
#### `public void RemovePlayerTarget()`

Clears the temporary target transform for this player. Returns camera focus to
 normal behavior, typically following the player's character. This is called when a
 scripted sequence ends or the target object is no longer relevant.

---

<a id="input--control-methods-setrumble"></a>
#### `internal void SetRumble(float amount)`

Sets the controller rumble intensity for force feedback. Updates the rumbleIntensity
 to the maximum of the current value and the provided amount, ensuring the strongest
 rumble effect is preserved. The rumble will fade out over time based on the update
 loop logic.

**Parameters:**
- **float amount**: The rumble intensity to apply (0 to 1 range).

---

<a id="input--control-properties"></a>
### Properties

<a id="input--control-properties-awaitingherotypefromserver"></a>
#### `public bool awaitingHeroTypeFromServer { get; set; }`

Gets or sets whether the player is waiting for the server to assign a hero type.
 When set to true, starts a 15-second timeout. Used during respawn/rescue operations
 to track server response state.

---

<a id="input--control-properties-rescueinprogress"></a>
#### `public bool RescueInProgress { get; set; }`

Gets or sets whether this player is currently in the process of rescuing a bro. When
 set to true, starts a 15-second timeout. Used to track rescue operation state and
 prevent multiple simultaneous rescues.

---

<a id="input--control-fields"></a>
### Fields

<a id="input--control-fields-awaitingherotypefromserver"></a>
#### `private bool _awaitingHeroTypeFromServer`

Private flag indicating the player is waiting for the server to assign a hero type
 during respawn. Set via the awaitingHeroTypeFromServer property which also manages
 the server timeout. Prevents multiple hero requests and tracks respawn state.

---

<a id="input--control-fields-changingbrofromtrigger"></a>
#### `public bool changingBroFromTrigger`

Flag indicating the player is swapping bros via a trigger (like swap bro crates).
 Checked in WorkOutSpawnScenario to return TriggerSwapBro spawn type, then
 immediately cleared. Used to maintain position when swapping heroes through game
 triggers rather than death.

---

<a id="input--control-fields-rescueinprogress"></a>
#### `private bool rescueInProgress`

Private flag indicating whether this player is currently rescuing a bro. Set via the
 RescueInProgress property which also manages the server timeout. Prevents multiple
 simultaneous rescue attempts and tracks rescue state for spawn positioning.

---

<a id="input--control-fields-rescuingthisbro"></a>
#### `public RescueBro rescuingThisBro`

Reference to the RescueBro object currently being rescued by this player. Set when
 the player initiates a rescue operation via HeroController.RescueBro or
 HeroController.SpawnOnPlayer. Used to determine spawn position (RespawnAtRescueBro)
 and properly destroy the rescue cage when the hero spawns. Null when no rescue is in
 progress.

---

<a id="input--control-fields-rumbleintensity"></a>
#### `private float rumbleIntensity`

Current controller vibration intensity (0 to 1 range) for force feedback effects.
 Set via SetRumble which takes the maximum of current and new values. Automatically
 decreases by 2 per second in Update loop until reaching 0. Passed to
 InputReader.SetRumble each frame to apply controller vibration if the player has
 rumble enabled in options.

---

<a id="input--control-fields-serverresponsetimeout"></a>
#### `public float serverResponseTimeout`

Timeout counter for server operations in seconds. Set to 15 seconds when starting a
 rescue operation or requesting hero type from server. Counts down each frame and
 clears rescue/hero request flags if it reaches 0, preventing indefinite waiting for
 server responses.

---

<a id="ui--hud-management"></a>
## UI & HUD Management

<a id="ui--hud-management-methods"></a>
### Methods

<a id="ui--hud-management-methods-activatehud"></a>
#### `public void ActivateHUD()`

Activates and shows the player's HUD if standard HUDs are enabled in the current
 game mode. Creates the HUD if needed and makes it visible on screen.

---

<a id="ui--hud-management-methods-disablehud"></a>
#### `public void DisableHud()`

Hides and deactivates the player's HUD elements. Calls Hide on the HUD, deactivates
 the HUD game object, and also deactivates the lives text display if it exists.

---

<a id="ui--hud-management-methods-enablehud"></a>
#### `public void EnableHud()`

Shows and activates the player's HUD elements if standard HUDs are enabled. Checks
 GameModeController.ShowStandardHUDS before making the HUD visible, activating the
 game object and lives text display.

---

<a id="ui--hud-management-methods-flashspecialammo"></a>
#### `public void FlashSpecialAmmo()`

Triggers a flash effect on the special ammo/grenade icons in the HUD. Creates the
 HUD if it doesn't exist, then calls FlashSpecialIcons to provide visual feedback for
 special ammo changes.

---

<a id="ui--hud-management-methods-setavatardead"></a>
#### `public void SetAvatarDead(bool primaryAvatar)`

Updates the HUD to show the player's avatar as dead. Calls the HUD's SetAvatarDead
 method to update the visual representation of the player's death state.

**Parameters:**
- **bool primaryAvatar**: Whether this is the primary avatar that died.

---

<a id="ui--hud-management-methods-setavatarspecialframe"></a>
#### `public void SetAvatarSpecialFrame(float time)`

Sets a special animation frame on the player's HUD avatar for a specified duration.
 Used for special visual effects or states on the HUD avatar display.

**Parameters:**
- **float time**: The duration to display the special frame.

---

<a id="ui--hud-management-methods-setupdeathmatchhud"></a>
#### `private void SetUpDeathMatchHUD(TestVanDammeAnim newUnit)`

Creates and configures a death match HUD that follows the hero character. Hides the
 standard HUD, instantiates the death match HUD prefab, sets it up with player lives
 and number, and parents it to the hero transform at zero offset.

**Parameters:**
- **TestVanDammeAnim newUnit**: The hero unit to attach the death match HUD to.

---

<a id="ui--hud-management-methods-showminusplum"></a>
#### `internal void ShowMinusPlum()`

Displays a negative score indicator (plum) on the player's deathmatch HUD. Shows a
 visual feedback element indicating point loss, typically when the player dies or
 loses points in deathmatch game modes.

---

<a id="ui--hud-management-methods-showplusplum"></a>
#### `internal void ShowPlusPlum()`

Displays a positive score indicator (plum) on the player's deathmatch HUD. Shows a
 visual feedback element indicating point gain, typically when the player scores a
 kill or earns points in deathmatch game modes.

---

<a id="ui--hud-management-methods-stopavatarspecialframe"></a>
#### `public void StopAvatarSpecialFrame()`

Stops any active special animation frame on the player's HUD avatar. Returns the
 avatar display to its normal state by calling StopUsingSpecialFrame on the HUD.

---

<a id="ui--hud-management-methods-unlockprocgencamera"></a>
#### `private void UnlockProcGenCamera()`

Unlocks the procedural generation camera after a delay. Called via Invoke after
 spawning a hero in ProcGen mode when the player died inside a room. Note:
 ProcGenGameMode is an unfinished feature.

---

<a id="ui--hud-management-fields"></a>
### Fields

<a id="ui--hud-management-fields-characterui"></a>
#### `public CharacterUI characterUI`

Reference to the CharacterUI component on this player game object. Retrieved during
 Awake and used for character-specific UI functionality. The specific usage of this
 component is not shown in the available code.

---

<a id="ui--hud-management-fields-deathmatchhud"></a>
#### `public HUDHeadGear deathMatchHUD`

The instantiated HUDHeadGear instance for deathmatch modes. Follows the player's
 character transform and displays game mode specific information. Created from
 deathMatchHUDPrefab when playing deathmatch and parented to the hero transform.

---

<a id="ui--hud-management-fields-deathmatchhudprefab"></a>
#### `public HUDHeadGear deathMatchHUDPrefab`

Prefab reference for the deathmatch-specific HUD that appears above the player's
 character. Used in deathmatch game modes to show player-specific information like
 lives and grenades directly on the character rather than in screen corners.

---

<a id="ui--hud-management-fields-hud"></a>
#### `public PlayerHUD hud`

The instantiated PlayerHUD instance for this player. Displays lives count,
 grenade/special ammo count, avatar icon, and perk information. Created from
 playerHUDPrefab and managed throughout the player's lifetime. Can be null before
 setup or in certain game modes.

---

<a id="ui--hud-management-fields-playerhudprefab"></a>
#### `public PlayerHUD playerHUDPrefab`

Prefab reference for the standard player HUD interface. Used as a template to
 instantiate the player's HUD display showing lives, grenades, and other UI elements.
 Instantiated in SetupHud method when needed.

---

<a id="score--statistics"></a>
## Score & Statistics

<a id="score--statistics-methods"></a>
### Methods

<a id="score--statistics-methods-reportgib"></a>
#### `public void ReportGib(KillData killData, DamageObject damageObject)`

Reports when this player gibs (completely destroys) an enemy for perk triggering. If
 the character is alive, triggers the OnEnemyGibbed perk event with player inventory
 items and gib data. Gibbing enemies often provides bonus effects or satisfies
 specific perk conditions.

**Parameters:**
- **KillData killData**: Struct containing information about the gibbed unit including damage type.
- **DamageObject damageObject**: The damage source object that caused the gib.

---

<a id="score--statistics-methods-reportgib"></a>
#### `public void ReportGib(Unit gibbedUnit)`

Simplified gib reporting method that takes only the gibbed unit. Currently has an
 empty implementation after checking if the character exists and is alive. This
 appears to be an incomplete overload for simpler gib tracking scenarios.

**Parameters:**
- **Unit gibbedUnit**: The unit that was gibbed.

---

<a id="score--statistics-methods-reportkill"></a>
#### `public void ReportKill(KillData killData, DamageObject damageObject)`

Reports a kill made by this player's character for statistics and perk triggering.
 If the character is alive, triggers the OnMookKilled perk event with player
 inventory items and kill data, then notifies the character of the kill. This tracks
 combat performance and activates kill-based perks.

**Parameters:**
- **KillData killData**: Struct containing information about the killed unit including damage type and whether it was gibbed.
- **DamageObject damageObject**: The damage source object that caused the kill.

---

<a id="score--statistics-methods-triggerperkevent"></a>
#### `public void TriggerPerkEvent(PerkTriggerController.PerkEvent eventType, TestVanDammeAnim bro)`

Triggers a perk event for this player with just the hero as context. Passes the
 event type, player's inventory items, and hero reference to the perk trigger
 controller. Used for hero-specific events like spawning, death, or ability usage.

**Parameters:**
- **PerkTriggerController.PerkEvent eventType**: The type of perk event to trigger.
- **TestVanDammeAnim bro**: The hero character associated with this event.

---

<a id="score--statistics-methods-triggerperkevent"></a>
#### `public void TriggerPerkEvent(PerkTriggerController.PerkEvent eventType, TestVanDammeAnim bro, Mook mook)`

Triggers a perk event for this player with hero and mook context. Passes the event
 type, player's inventory items, hero, and mook references to the perk trigger
 controller. Used for combat events involving specific enemy interactions.

**Parameters:**
- **PerkTriggerController.PerkEvent eventType**: The type of perk event to trigger.
- **TestVanDammeAnim bro**: The hero character associated with this event.
- **Mook mook**: The mook (enemy) involved in this event.

---

<a id="score--statistics-methods-triggerperkevent"></a>
#### `public void TriggerPerkEvent(PerkTriggerController.PerkEvent eventType, TestVanDammeAnim bro, CheckPoint checkPoint)`

Triggers a perk event for this player with hero and checkpoint context. Passes the
 event type, player's inventory items, hero, and checkpoint references to the perk
 trigger controller. Used for checkpoint-related events like reaching or activating
 checkpoints.

**Parameters:**
- **PerkTriggerController.PerkEvent eventType**: The type of perk event to trigger.
- **TestVanDammeAnim bro**: The hero character associated with this event.
- **CheckPoint checkPoint**: The checkpoint involved in this event.

---

<a id="score--statistics-properties"></a>
### Properties

<a id="score--statistics-properties-playercolor"></a>
#### `public Color PlayerColor { get; set; }`

Gets the color assigned to this player based on their player number. Retrieves the
 color from HeroController.GetHeroColor for consistent player identification across
 UI elements.

---

<a id="score--statistics-properties-valueorchestrator"></a>
#### `public ValueOrchestrator ValueOrchestrator { get; set; }`

Gets the ValueOrchestrator instance for this player from the global PlayerInventory.
 The ValueOrchestrator manages dynamic value modifications from perks, power-ups, and
 other sources, calculating final multipliers for various gameplay values like
 damage, speed, or health.

---

<a id="game-state--flow"></a>
## Game State & Flow

<a id="game-state--flow-methods"></a>
### Methods

<a id="game-state--flow-methods-cleartimesincedeath"></a>
#### `public void ClearTimeSinceDeath()`

Resets the death timer to allow continued camera following. Sets timeSinceDeath to
 timeSinceDeathToFollow value, effectively extending the camera follow duration after
 death.

---

<a id="game-state--flow-methods-exists"></a>
#### `public bool Exists()`

Checks if the player has an active character in the game world. Returns true only if
 the character reference is not null and the character's game object is active in the
 hierarchy.

**Returns:**
- `bool`: True if the player has an active character, false otherwise.

---

<a id="game-state--flow-methods-getcharacterposition"></a>
#### `public Vector3 GetCharacterPosition()`

Gets the current position of the player's character. Returns the character's
 transform position if it exists, otherwise returns Vector3.zero. Special handling
 for Snake Broskin's active grenade hologram and piloted units.

**Returns:**
- `Vector3`: The character's current position or Vector3.zero if no character exists.

---

<a id="game-state--flow-methods-getfollowposition"></a>
#### `public Vector3 GetFollowPosition()`

Gets the position the camera should follow for this player. Returns temporary target
 position if set, otherwise returns the smoothed character position. Updates death
 timer and follow position for living characters. Falls back to last known position
 after death.

**Returns:**
- `Vector3`: The world position the camera should follow.

---

<a id="game-state--flow-methods-hasfollowposition"></a>
#### `public bool HasFollowPosition()`

Determines if this player should be followed by the camera. For local players,
 returns true if alive or within the death follow time window. For remote players,
 returns true if alive and instantiated. Tracks time since death to allow brief
 following after death.

**Returns:**
- `bool`: True if the camera should follow this player, false otherwise.

---

<a id="game-state--flow-methods-isalive"></a>
#### `public bool IsAlive()`

Determines if the player is considered alive in the game. Returns true if the
 character exists and is alive, OR if the player is pending respawn/rescue (waiting
 states count as alive for game logic).

**Returns:**
- `bool`: True if the player is alive or pending respawn, false otherwise.

---

<a id="game-state--flow-methods-isaliveandspawnedhero"></a>
#### `public bool IsAliveAndSpawnedHero()`

Checks if the player has a fully spawned and alive hero. More strict than IsAlive -
 requires the character to exist, be alive, AND have completed spawn position setup.

**Returns:**
- `bool`: True if the hero is alive and fully spawned, false otherwise.

---

<a id="game-state--flow-methods-isinvulnerable"></a>
#### `public bool IsInvulnerable()`

Checks if the player's character is currently invulnerable. Returns the invulnerable
 state of the character if it exists, false otherwise.

**Returns:**
- `bool`: True if the character is invulnerable, false otherwise.

---

<a id="game-state--flow-methods-isnearbyactivatedcheckpoint"></a>
#### `public bool IsNearbyActivatedCheckPoint(ref Vector2 pos, ref bool spawnViaAirdrop)`

Checks if the player's character is near an activated checkpoint and gets the
 checkpoint position. Delegates to Map.IsNearActivatedCheckPoint using the
 character's current position. Modifies the ref parameters with checkpoint data if
 found.

**Parameters:**
- **ref Vector2 pos**: Output parameter that receives the checkpoint position if one is found nearby.
- **ref bool spawnViaAirdrop**: Output parameter that indicates if the checkpoint requires air drop spawning.

**Returns:**
- `bool`: True if near an activated checkpoint, false otherwise.

---

<a id="game-state--flow-methods-isnearbyactivatedcheckpoint"></a>
#### `public bool IsNearbyActivatedCheckPoint(ref bool spawnViaAirdrop)`

Checks if the player's character is near an activated checkpoint without retrieving
 position. Overload that only returns whether an air drop spawn is required, without
 the checkpoint position.

**Parameters:**
- **ref bool spawnViaAirdrop**: Output parameter that indicates if the checkpoint requires air drop spawning.

**Returns:**
- `bool`: True if near an activated checkpoint, false otherwise.

---

<a id="game-state--flow-methods-ispendingrespawnorresuinginprogress"></a>
#### `public bool IsPendingRespawnOrResuingInProgress()`

Checks if the player is in a pending state waiting for respawn or rescue. Returns
 true if either RescueInProgress or awaitingHeroTypeFromServer flags are set.

**Returns:**
- `bool`: True if waiting for respawn or in rescue process, false otherwise.

---

<a id="game-state--flow-methods-isthisway"></a>
#### `public bool IsThisWay(float x, float y, int xDirection)`

Checks if the player's character is in the specified direction from a given
 position. Special handling for Snake Broskin's grenade hologram position. Returns
 true if the character (or hologram) is in the direction indicated by xDirection from
 the given coordinates.

**Parameters:**
- **float x**: The X coordinate to check from.
- **float y**: The Y coordinate to check from.
- **int xDirection**: The direction to check (-1 for left, 1 for right).

**Returns:**
- `bool`: True if the character is in the specified direction, false otherwise.

---

<a id="game-state--flow-methods-lateupdate"></a>
#### `protected override void LateUpdate()`

Late update processing that occurs after all Update calls. Calls base class
 LateUpdate and then updates the smoothed follow position for camera tracking.

---

<a id="game-state--flow-methods-packstate"></a>
#### `public override UnityStream PackState(UnityStream stream)`

Serializes the player's state for network synchronization. Packs the current lives
 count, character reference, and firstDeployment flag into the stream, then calls the
 base class PackState. This method is used to sync player state across the network in
 multiplayer games. Note: Network functionality may not work reliably in mods.

**Parameters:**
- **UnityStream stream**: The Unity network stream to write the state data to.

**Returns:**
- `UnityStream`: The stream with the serialized player state.

---

<a id="game-state--flow-methods-unpackstate"></a>
#### `public override UnityStream UnpackState(UnityStream stream)`

Deserializes the player's state from network data. Reads lives count, character
 reference, and firstDeployment flag from the stream, enables the HUD with updated
 data, then calls the base class UnpackState. This method receives player state
 updates in multiplayer games. Note: Network functionality may not work reliably in
 mods.

**Parameters:**
- **UnityStream stream**: The Unity network stream to read the state data from.

**Returns:**
- `UnityStream`: The stream after reading the player state.

---

<a id="game-state--flow-methods-update"></a>
#### `private void Update()`

Main update loop for the player. Handles idle timeout detection (35 seconds),
 controller rumble, server response timeouts, fuel/grenade HUD updates, and bot brain
 management. Monitors player input to detect AFK players in multiplayer and manages
 various time-based states.

---

<a id="game-state--flow-methods-updatesmoothfollowpos"></a>
#### `public void UpdateSmoothFollowPos()`

Updates the smoothed follow position used for camera tracking. For local players,
 directly uses character position. For remote players, smoothly interpolates position
 unless the character has moved too far (200 units squared), in which case it snaps
 to the new position.

---

<a id="game-state--flow-fields"></a>
### Fields

<a id="game-state--flow-fields-afktimelimit"></a>
#### `private const float AFKTimeLimit = 35f`

Constant defining the idle time limit before a player is considered AFK (Away From
 Keyboard). Set to 35 seconds. When idleTimer reaches this value in multiplayer
 games, the player is automatically dropped out and an AFK message is displayed. This
 prevents inactive players from blocking game progress.

---

<a id="game-state--flow-fields-charhasbeeninstantiated"></a>
#### `public bool charHasBeenInstantiated`

Flag indicating whether the player's character has completed at least one update
 cycle. Set to true in Update when character exists and UpdateHasRunAtleastOnce is
 true. Used by remote players in HasFollowPosition to determine if the character is
 ready for camera following. Ensures character is fully initialized before certain
 operations.

---

<a id="game-state--flow-fields-firstdeployment"></a>
#### `public bool firstDeployment = true`

Tracks whether this is the player's first spawn in the current level. Initialized to
 true and set to false after first spawn. Used to determine spawn behavior (transport
 vs checkpoint), suppress spawn sounds, and handle special first-spawn logic. Reset
 between levels.

---

<a id="game-state--flow-fields-idletimer"></a>
#### `private float idleTimer`

Tracks how long the player has been idle (no input) in seconds. Incremented by
 unscaled delta time when the player has no input in multiplayer games with other
 alive players. Reset to 0 when any input is detected. When this reaches AFKTimeLimit
 (35 seconds), triggers automatic dropout and shows AFK message.

---

<a id="game-state--flow-fields-playerdelay"></a>
#### `public float playerDelay`

Timer field that counts down in the Update loop. Decremented by deltaTime each frame
 when greater than 0. The specific purpose is not clear from the available code, but
 appears to be a general-purpose delay timer for player actions.

---

<a id="game-state--flow-fields-playertemporarytarget"></a>
#### `public Transform playerTemporaryTarget`

Optional transform that overrides normal camera following behavior. When set, the
 camera will follow this target instead of the player's character. Used for scripted
 sequences, cutscenes, or directing player attention to specific objects. Cleared
 with RemovePlayerTarget.

---

<a id="game-state--flow-fields-smoothedfollowposition"></a>
#### `public Vector3 SmoothedFollowPosition = -Vector3.one`

The interpolated position used for smooth camera following. For local players,
 directly matches character position. For remote players, smoothly interpolates
 toward the character position unless they teleport (move more than 200 units).
 Initialized to -Vector3.one and updated in UpdateSmoothFollowPos.

---

<a id="game-state--flow-fields-timesincedeath"></a>
#### `private float timeSinceDeath`

Tracks elapsed time in seconds since the player's character died. Incremented in
 HasFollowPosition for local players after death. Reset to 0 when character is alive
 and updating. Used with timeSinceDeathToFollow to allow brief camera following after
 death before switching to other players. Can be reset via ClearTimeSinceDeath.

---

<a id="game-state--flow-fields-timesincedeathtofollow"></a>
#### `protected float timeSinceDeathToFollow = 1.5f`

The duration in seconds to continue following a dead player's last position. Set to
 1.5 seconds by default. After a player dies, the camera continues following their
 position for this duration before switching to other players. This provides visual
 continuity and lets players see the immediate aftermath of their death.

---

<a id="character--hero-control"></a>
## Character & Hero Control

<a id="character--hero-control-methods"></a>
### Methods

<a id="character--hero-control-methods-addflexpower"></a>
#### `public void AddFlexPower(PickupType pickup, bool forced = true)`

Adds a flex power pickup to the player's inventory. Flex powers are temporary
 power-ups that grant special abilities like invulnerability, air jump, teleport, or
 golden light. If forced is true, overwrites any existing flex power. If forced is
 false, only adds if the player has no current flex power. This is an RPC method for
 network synchronization.

**Parameters:**
- **PickupType pickup**: The type of flex power pickup to add (e.g., FlexInvulnerability, FlexAirJump, FlexTeleport, FlexGoldenLight).
- **bool forced = true**: If true, replaces any existing flex power. If false, only adds if no flex power is currently active.

---

<a id="character--hero-control-methods-assigncharacter"></a>
#### `public void AssignCharacter(TestVanDammeAnim character)`

Assigns a hero character to this player and clears pending state flags. Sets the
 character reference and resets awaitingHeroTypeFromServer and RescueInProgress flags
 to false.

**Parameters:**
- **TestVanDammeAnim character**: The hero character to assign to this player.

---

<a id="character--hero-control-methods-boosthero"></a>
#### `public void BoostHero(float time)`

Applies a speed boost to the player's hero character for the specified duration. If
 the player has an active character, calls the character's Boost method which
 increases movement speed temporarily. This is typically used for power-ups or
 special abilities that enhance hero mobility.

**Parameters:**
- **float time**: The duration in seconds for which the speed boost should last.

---

<a id="character--hero-control-methods-clearflexpower"></a>
#### `public void ClearFlexPower()`

Removes the player's current flex power. Calls PlayerInventory.HeroHasDied which
 clears the flex power from the global inventory. This is typically called when the
 player dies to ensure flex powers don't persist between lives in campaign mode.

---

<a id="character--hero-control-methods-deregisterminion"></a>
#### `public void DeRegisterMinion(Unit minion)`

Removes a unit from this player's minion list. If the unit is currently registered
 as a minion, removes it from the tracking list. This is typically called when a
 minion dies or is no longer under the player's control.

**Parameters:**
- **Unit minion**: The unit to remove from this player's minion list.

---

<a id="character--hero-control-methods-forcerespawnwithflexpower"></a>
#### `public void ForceRespawnWithFlexPower(PickupType pickup, bool respawnWithFlexPower = false)`

Sets a flex power to be automatically applied when the player respawns. Stores the
 specified pickup type in _forceFlexPowerupSpawn field, which is checked during hero
 instantiation to grant the power immediately upon spawning. The respawnWithFlexPower
 parameter is not used in the current implementation.

**Parameters:**
- **PickupType pickup**: The flex power pickup type to grant on respawn.
- **bool respawnWithFlexPower = false**: Unused parameter in current implementation.

---

<a id="character--hero-control-methods-getflexpower"></a>
#### `public PickupType GetFlexPower()`

Gets the player's currently active flex power type. Retrieves the flex power from
 PlayerInventory for this player number.

**Returns:**
- `PickupType`: The PickupType of the current flex power, or PickupType.None if no power is active.

---

<a id="character--hero-control-methods-hasflexpower"></a>
#### `public bool HasFlexPower(PickupType flexType)`

Checks if the player currently has a specific type of flex power. Compares the
 player's current flex power in PlayerInventory against the specified type.

**Parameters:**
- **PickupType flexType**: The flex power type to check for.

**Returns:**
- `bool`: True if the player has the specified flex power type, false otherwise.

---

<a id="character--hero-control-methods-hasflexpower"></a>
#### `public bool HasFlexPower()`

Checks if the player currently has any flex power active. Returns true if the
 player's flex power in PlayerInventory is not None.

**Returns:**
- `bool`: True if the player has any flex power, false otherwise.

---

<a id="character--hero-control-methods-instantiatehero"></a>
#### `private TestVanDammeAnim InstantiateHero(HeroType heroTypeEnum, int PlayerNum, int ControllerNum)`

Creates and initializes a new hero instance for the local player only. Instantiates
 the hero prefab via networking, sets up the hero with player data, calculates spawn
 position, configures death match HUD if needed, and applies any flex powers. Returns
 null for non-local players. Note: ProcGenGameMode references are for an unfinished
 feature.

**Parameters:**
- **HeroType heroTypeEnum**: The type of hero to instantiate.
- **int PlayerNum**: The player number who owns this hero.
- **int ControllerNum**: The controller number assigned to this player.

**Returns:**
- `TestVanDammeAnim`: The instantiated hero character, or null if not the local player.

---

<a id="character--hero-control-methods-registerminion"></a>
#### `public void RegisterMinion(Unit minion)`

Registers a unit as a minion controlled by this player. Adds the unit to the
 player's minions list if not already present. Minions are AI-controlled units that
 fight alongside the player, such as rescued animals or summoned allies.

**Parameters:**
- **Unit minion**: The unit to register as a minion of this player.

---

<a id="character--hero-control-methods-rerequestherotypefrommasteronservermigration"></a>
#### `public void ReRequestHeroTypeFromMasterOnServerMigration()`

Re-requests hero type information from the new master after server migration.
 Currently empty implementation - appears to be a stub for handling host migration
 scenarios.

---

<a id="character--hero-control-methods-respawnbro"></a>
#### `public void RespawnBro(bool swappingBro = false)`

Initiates the respawn process for the player's hero. Sets awaitingHeroTypeFromServer
 flag and requests a hero type from the master/host. The swappingBro parameter
 indicates if this is a hero swap rather than a death respawn. This is an RPC method
 that only executes for the local player.

**Parameters:**
- **bool swappingBro = false**: If true, indicates this is a hero swap rather than a death respawn.

---

<a id="character--hero-control-methods-setherotype"></a>
#### `public void SetHeroType(HeroType heroTypeEnum)`

Sets the current hero type and updates the HUD avatar display. Changes the HUD
 avatar and grenade material to match the specified hero type and sets the avatar to
 calm state.

**Parameters:**
- **HeroType heroTypeEnum**: The hero type to set as current.

---

<a id="character--hero-control-methods-setinvulnerable"></a>
#### `public void SetInvulnerable(float time)`

Sets the hero character to be invulnerable for the specified duration. Calls the
 character's SetInvulnerable method with the fadeIn parameter set to true and the
 showSmoke parameter set to false. This provides temporary protection from damage,
 typically used after spawning or during special events.

**Parameters:**
- **float time**: The duration in seconds for which the character should be invulnerable.

---

<a id="character--hero-control-methods-setspawnpositon"></a>
#### `public void SetSpawnPositon(TestVanDammeAnim bro, Player.SpawnType spawnType, bool spawnViaAirDrop, Vector3 pos)`

RPC method that sets the spawn position and state for a hero character. Applies the
 calculated position, enables parachute if spawning via air drop, plays spawn sounds
 for non-first deployments, and grants temporary invulnerability. Updates rescue and
 hero request flags to false.

**Parameters:**
- **TestVanDammeAnim bro**: The hero character being spawned.
- **Player.SpawnType spawnType**: The type of spawn scenario being used.
- **bool spawnViaAirDrop**: Whether the hero should spawn with a parachute.
- **Vector3 pos**: The world position where the hero should spawn.

---

<a id="character--hero-control-methods-spawnhero"></a>
#### `public void SpawnHero(HeroType nextHeroType)`

Spawns a new hero of the specified type for this player. Recalls any existing living
 hero, handles cutscene loading for newly played heroes, unlocks heroes in campaign
 mode, and calls InstantiateHero to create the actual character. Updates player
 progress for unlocked heroes.

**Parameters:**
- **HeroType nextHeroType**: The type of hero to spawn.

---

<a id="character--hero-control-methods-timebroboosthero"></a>
#### `public void TimeBroBoostHero(float time)`

Applies a TimeBro-specific boost effect to the player's hero character. If the
 player has an active character, calls the character's TimeBroBoost method which
 provides special time-manipulation abilities. This boost is specific to TimeBro's
 unique gameplay mechanics.

**Parameters:**
- **float time**: The duration in seconds for which the TimeBro boost should last.

---

<a id="character--hero-control-methods-workoutspawnposition"></a>
#### `public void WorkOutSpawnPosition(TestVanDammeAnim bro)`

Calculates and sets the spawn position for a hero based on the determined spawn
 scenario. Evaluates the spawn type, retrieves the appropriate position (checkpoint,
 cage, transport, etc.), and calls SetSpawnPositon via RPC to synchronize the
 position across all clients. Handles special cases like air drops and level editor
 reloads.

**Parameters:**
- **TestVanDammeAnim bro**: The hero character to position for spawning.

---

<a id="character--hero-control-methods-workoutspawnscenario"></a>
#### `private Player.SpawnType WorkOutSpawnScenario()`

Determines the appropriate spawn scenario based on current game state and player
 conditions. Evaluates various factors including rescue status, game mode, checkpoint
 activation, and initial deployment to select the correct SpawnType. Returns Unknown
 type for explosion run mode without first deployment.

**Returns:**
- `SpawnType`: The SpawnType enum value indicating how the player should spawn.

---

<a id="character--hero-control-properties"></a>
### Properties

<a id="character--hero-control-properties-character"></a>
#### `public TestVanDammeAnim character { get; set; }`

Gets or sets the current hero character (TestVanDammeAnim) controlled by this
 player. This is the actual bro/character unit in the game world that the player
 controls. Setting this property also updates internal state tracking.

---

<a id="character--hero-control-fields"></a>
### Fields

<a id="character--hero-control-fields-character"></a>
#### `public TestVanDammeAnim _character`

The current hero character (TestVanDammeAnim) instance controlled by this player.
 This is the actual bro unit in the game world. Can be null when the player is dead
 or waiting to spawn. Accessed through the character property which provides
 additional logic when setting.

---

<a id="character--hero-control-fields-forceflexpowerupspawn"></a>
#### `private PickupType _forceFlexPowerupSpawn`

Private field storing a flex power type to be automatically granted when the player
 spawns a new hero. Set by ForceRespawnWithFlexPower and checked during
 InstantiateHero to apply the power immediately after spawning.

---

<a id="character--hero-control-fields-herotype"></a>
#### `public HeroType heroType = HeroType.None`

The HeroType enum value of the player's current hero. Used for HUD avatar display
 and tracking which bro the player is currently playing as. Set to HeroType.None when
 no hero is active. Updated when spawning a new hero via SetHeroType method.

---

<a id="character--hero-control-fields-minions"></a>
#### `public List<Unit> minions = new List<Unit>()`

List of AI-controlled units that fight alongside this player. Includes rescued
 animals, summoned allies, or other units under the player's control. Units are added
 via RegisterMinion and removed via DeRegisterMinion. Used to track and manage AI
 companions.

---

<a id="character--hero-control-fields-recentlyunlockedheros"></a>
#### `public List<HeroType> recentlyUnlockedHeros = new List<HeroType>()`

List of hero types that were recently unlocked but not yet used by the player. This
 field appears to be defined but not actively used in the current implementation.
 Likely intended for tracking newly unlocked bros for UI notifications or
 achievements.

---
