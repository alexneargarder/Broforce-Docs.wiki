# HeroController

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [OnDestroy](#unity-lifecycle--setup-methods-ondestroy)
    - [Start](#unity-lifecycle--setup-methods-start)
    - [Update](#unity-lifecycle--setup-methods-update)
  - [Properties](#unity-lifecycle--setup-properties)
    - [Instance](#unity-lifecycle--setup-properties-instance)
    - [InstanceExists](#unity-lifecycle--setup-properties-instanceexists)
  - [Fields](#unity-lifecycle--setup-fields)
    - [inst](#unity-lifecycle--setup-fields-inst)
    - [playerPrefabReference](#unity-lifecycle--setup-fields-playerprefabreference)
    - [players](#unity-lifecycle--setup-fields-players)
- [Character State & Effects](#character-state--effects)
  - [Methods](#character-state--effects-methods)
    - [AllBrosUseSteroids](#character-state--effects-methods-allbrosusesteroids)
    - [GetCorpseExplosionChance](#character-state--effects-methods-getcorpseexplosionchance)
    - [GetPrimaryFireLevel](#character-state--effects-methods-getprimaryfirelevel)
    - [GetSecondaryFireLevel](#character-state--effects-methods-getsecondaryfirelevel)
    - [OneBroUseSteroids](#character-state--effects-methods-onebrousesteroids)
    - [OneBroUseSteroids](#character-state--effects-methods-onebrousesteroids)
    - [SetHeroesWillComebackToLife](#character-state--effects-methods-setheroeswillcomebacktolife)
    - [SetHeroInvulnerable](#character-state--effects-methods-setheroinvulnerable)
    - [SetHerosInvulnerable](#character-state--effects-methods-setherosinvulnerable)
    - [SetOffscreenHeroesInvulnerable](#character-state--effects-methods-setoffscreenheroesinvulnerable)
  - [Fields](#character-state--effects-fields)
    - [timeBoostTime](#character-state--effects-fields-timeboosttime)
    - [ultraHealthyHeroes](#character-state--effects-fields-ultrahealthyheroes)
- [Input & Control](#input--control)
  - [Methods](#input--control-methods)
    - [SetAllControllerRumble](#input--control-methods-setallcontrollerrumble)
    - [SetControllerRumble](#input--control-methods-setcontrollerrumble)
- [Player Management](#player-management)
  - [Methods](#player-management-methods)
    - [AddHeroToAlreadyChosenHeroes](#player-management-methods-addherotoalreadychosenheroes)
    - [AddLife](#player-management-methods-addlife)
    - [AddLocalPlayer](#player-management-methods-addlocalplayer)
    - [AddPlayer](#player-management-methods-addplayer)
    - [AssignPlayerCharacter](#player-management-methods-assignplayercharacter)
    - [AttachHeroToHelicopter](#player-management-methods-attachherotohelicopter)
    - [AutoJoinLocalHost](#player-management-methods-autojoinlocalhost)
    - [ChangeBro](#player-management-methods-changebro)
    - [DecreaseAmmo](#player-management-methods-decreaseammo)
    - [DeregisterPlayer](#player-management-methods-deregisterplayer)
    - [DetachHeroFromHelicopter](#player-management-methods-detachherofromhelicopter)
    - [Dropout](#player-management-methods-dropout)
    - [DropoutRPC](#player-management-methods-dropoutrpc)
    - [FindAndFlashNextSpawnDoor](#player-management-methods-findandflashnextspawndoor)
    - [FlagPlayerToDrop](#player-management-methods-flagplayertodrop)
    - [FlashSpecialAmmo](#player-management-methods-flashspecialammo)
    - [GetCurrentHeroType](#player-management-methods-getcurrentherotype)
    - [GetDefaultPlayerName](#player-management-methods-getdefaultplayername)
    - [GetFireKeyDown](#player-management-methods-getfirekeydown)
    - [GetHeroColor](#player-management-methods-getherocolor)
    - [GetHeroColorName](#player-management-methods-getherocolorname)
    - [GetHeroName](#player-management-methods-getheroname)
    - [GetHeroPrefab](#player-management-methods-getheroprefab)
    - [GetHeroType](#player-management-methods-getherotype)
    - [GetLastSpecialAmmo](#player-management-methods-getlastspecialammo)
    - [GetMostRightHero](#player-management-methods-getmostrighthero)
    - [GetNextUnusedPlayerNumber](#player-management-methods-getnextunusedplayernumber)
    - [GetNthAvailableSlot](#player-management-methods-getnthavailableslot)
    - [GetNthLocalPlayerPlaying](#player-management-methods-getnthlocalplayerplaying)
    - [GetPidFromControl](#player-management-methods-getpidfromcontrol)
    - [GetPlayerName](#player-management-methods-getplayername)
    - [GetPlayerNumForControllerID](#player-management-methods-getplayernumforcontrollerid)
    - [GetPlayerUsingController](#player-management-methods-getplayerusingcontroller)
    - [GetSpecialAmmo](#player-management-methods-getspecialammo)
    - [GiveAllLifelessPlayersALife](#player-management-methods-givealllifelessplayersalife)
    - [HaveAllHerosBeenInstantiated](#player-management-methods-haveallherosbeeninstantiated)
    - [IsControIdRegisteredToPID](#player-management-methods-iscontroidregisteredtopid)
    - [IsControllerIDUsed](#player-management-methods-iscontrolleridused)
    - [IsPlayerActiveForControllerID](#player-management-methods-isplayeractiveforcontrollerid)
    - [IsPlayerPlaying](#player-management-methods-isplayerplaying)
    - [IsTypeInUse](#player-management-methods-istypeinuse)
    - [KickPlayersIfHeHasNotJoined](#player-management-methods-kickplayersifhehasnotjoined)
    - [KickPlayersIfHeHasNotJoinedRoutine](#player-management-methods-kickplayersifhehasnotjoinedroutine)
    - [MonitorPlayerDropin](#player-management-methods-monitorplayerdropin)
    - [PlayerExists](#player-management-methods-playerexists)
    - [RecieveHeroTypeFromMaster](#player-management-methods-recieveherotypefrommaster)
    - [RegisterHeroToPlayer](#player-management-methods-registerherotoplayer)
    - [RequestAllPlayerData](#player-management-methods-requestallplayerdata)
    - [RequestHeroTypeFromMaster](#player-management-methods-requestherotypefrommaster)
    - [RequestHeroTypeFromMasterRPC](#player-management-methods-requestherotypefrommasterrpc)
    - [RequestJoinGame](#player-management-methods-requestjoingame)
    - [RestartAllHeroesBubbles](#player-management-methods-restartallheroesbubbles)
    - [SetAllHeroesImmuneToOutOfBounds](#player-management-methods-setallheroesimmunetooutofbounds)
    - [SetAllHeroesInvulnerable](#player-management-methods-setallheroesinvulnerable)
    - [SetIsPlaying](#player-management-methods-setisplaying)
    - [SetLives](#player-management-methods-setlives)
    - [SetOriginalSpecialAmmoCount](#player-management-methods-setoriginalspecialammocount)
    - [SetPlayerCharacter](#player-management-methods-setplayercharacter)
    - [SetPlayerName](#player-management-methods-setplayername)
    - [SetSpecialAmmo](#player-management-methods-setspecialammo)
    - [SpawnJoinedPlayers](#player-management-methods-spawnjoinedplayers)
    - [SpawnSuicideBro](#player-management-methods-spawnsuicidebro)
    - [UpdatePlayerData](#player-management-methods-updateplayerdata)
    - [UpdatePlayerUserData](#player-management-methods-updateplayeruserdata)
  - [Fields](#player-management-fields)
    - [ammoCounts](#player-management-fields-ammocounts)
    - [BotBrainLeader](#player-management-fields-botbrainleader)
    - [lastAmmoCounts](#player-management-fields-lastammocounts)
    - [PIDS](#player-management-fields-pids)
    - [playerControllerIDs](#player-management-fields-playercontrollerids)
    - [playerNames](#player-management-fields-playernames)
    - [playersPlaying](#player-management-fields-playersplaying)
    - [UseBotBrain](#player-management-fields-usebotbrain)
- [Player Status](#player-status)
  - [Methods](#player-status-methods)
    - [AreAllHerosDead](#player-status-methods-areallherosdead)
    - [AreAllOtherHerosDead](#player-status-methods-areallotherherosdead)
    - [AtLeastOnePlayerStillHasALife](#player-status-methods-atleastoneplayerstillhasalife)
    - [GetFirstHeroAlive](#player-status-methods-getfirstheroalive)
    - [GetFirstPlayerPosition](#player-status-methods-getfirstplayerposition)
    - [GetLocalPlayerCount](#player-status-methods-getlocalplayercount)
    - [GetPlayerLives](#player-status-methods-getplayerlives)
    - [GetPlayersAliveCount](#player-status-methods-getplayersalivecount)
    - [GetPlayersOnHelicopterAmount](#player-status-methods-getplayersonhelicopteramount)
    - [GetPlayersPlayingCount](#player-status-methods-getplayersplayingcount)
    - [GetTotalLives](#player-status-methods-gettotallives)
    - [HasJustStarted](#player-status-methods-hasjuststarted)
    - [HaveAllPlayersHaveSpawned](#player-status-methods-haveallplayershavespawned)
    - [HaveAllPlayersJoined](#player-status-methods-haveallplayersjoined)
    - [IsAnyHeroDead](#player-status-methods-isanyherodead)
    - [IsAnyPlayerDead](#player-status-methods-isanyplayerdead)
    - [IsDead](#player-status-methods-isdead)
    - [IsPlaying](#player-status-methods-isplaying)
    - [NumberOfPlayers](#player-status-methods-numberofplayers)
    - [NumberOfPlayersOnThisPC](#player-status-methods-numberofplayersonthispc)
    - [PlayerHasALife](#player-status-methods-playerhasalife)
    - [PlayerHasDied](#player-status-methods-playerhasdied)
    - [PlayerHasDiedRPC](#player-status-methods-playerhasdiedrpc)
    - [PlayerIsAlive](#player-status-methods-playerisalive)
    - [PlayerIsBeingRescuedOrRespawned](#player-status-methods-playerisbeingrescuedorrespawned)
    - [PlayerIsInvulnerable](#player-status-methods-playerisinvulnerable)
    - [PlayerIsNotInStealth](#player-status-methods-playerisnotinstealth)
    - [PlayerIsOnHelicopter](#player-status-methods-playerisonhelicopter)
    - [ResetPlayersPlaying](#player-status-methods-resetplayersplaying)
    - [UpdateDeathOrder](#player-status-methods-updatedeathorder)
- [Player Detection](#player-detection)
  - [Methods](#player-detection-methods)
    - [CanSeePlayer](#player-detection-methods-canseeplayer)
    - [CanSeePlayer](#player-detection-methods-canseeplayer)
    - [CanSeePlayer](#player-detection-methods-canseeplayer)
    - [CanSeePlayer](#player-detection-methods-canseeplayer)
    - [GetActualNearestPlayer](#player-detection-methods-getactualnearestplayer)
    - [GetNearestPlayer](#player-detection-methods-getnearestplayer)
    - [GetNearestPlayer](#player-detection-methods-getnearestplayer)
    - [GetNearestPlayerPos](#player-detection-methods-getnearestplayerpos)
    - [GetNearestPlayerPos](#player-detection-methods-getnearestplayerpos)
    - [GetPlayerPos](#player-detection-methods-getplayerpos)
    - [GetPlayerPos](#player-detection-methods-getplayerpos)
    - [GetPlayerPosition](#player-detection-methods-getplayerposition)
    - [GetPlayerTransform](#player-detection-methods-getplayertransform)
    - [GetRandomPlayerPlaying](#player-detection-methods-getrandomplayerplaying)
    - [GetRandomPlayerPos](#player-detection-methods-getrandomplayerpos)
    - [GetRandomPlayerPos](#player-detection-methods-getrandomplayerpos)
    - [IsAnotherPlayerNearby](#player-detection-methods-isanotherplayernearby)
    - [IsPlayerNearby](#player-detection-methods-isplayernearby)
    - [IsPlayerNearby](#player-detection-methods-isplayernearby)
    - [IsPlayerNearby](#player-detection-methods-isplayernearby)
    - [IsPlayerNearby](#player-detection-methods-isplayernearby)
    - [IsPlayerNearby](#player-detection-methods-isplayernearby)
    - [IsPlayerNearby](#player-detection-methods-isplayernearby)
    - [IsPlayerNearby](#player-detection-methods-isplayernearby)
    - [IsPlayerNearby](#player-detection-methods-isplayernearby)
    - [IsPlayerThisWay](#player-detection-methods-isplayerthisway)
    - [IsPlayerThisWay](#player-detection-methods-isplayerthisway)
    - [IsPlayerThisWay](#player-detection-methods-isplayerthisway)
  - [Fields](#player-detection-fields)
    - [fragileLayer](#player-detection-fields-fragilelayer)
    - [groundLayer](#player-detection-fields-groundlayer)
    - [rayCastHit](#player-detection-fields-raycasthit)
- [Rescue System](#rescue-system)
  - [Methods](#rescue-system-methods)
    - [CheckRescueBros](#rescue-system-methods-checkrescuebros)
    - [DestroyRescueBroRPC](#rescue-system-methods-destroyrescuebrorpc)
    - [MayIRescueThisBro](#rescue-system-methods-mayirescuethisbro)
    - [RespawnBro](#rescue-system-methods-respawnbro)
    - [SwapBro](#rescue-system-methods-swapbro)
  - [Fields](#rescue-system-fields)
    - [nextSpawnDoor](#rescue-system-fields-nextspawndoor)
- [Game State Management](#game-state-management)
  - [Methods](#game-state-management-methods)
    - [DoCountDown](#game-state-management-methods-docountdown)
    - [GetCheckPointOffset](#game-state-management-methods-getcheckpointoffset)
    - [GetCheckPointPosition](#game-state-management-methods-getcheckpointposition)
    - [GetCurrentCheckPointID](#game-state-management-methods-getcurrentcheckpointid)
    - [NotifyBrosReleased](#game-state-management-methods-notifybrosreleased)
    - [NumberOfConnectedMachines](#game-state-management-methods-numberofconnectedmachines)
    - [PlayerDelay](#game-state-management-methods-playerdelay)
    - [RegisterHiddenExplosives](#game-state-management-methods-registerhiddenexplosives)
    - [RemoveHiddenExplosives](#game-state-management-methods-removehiddenexplosives)
    - [RequestCheckpointSet](#game-state-management-methods-requestcheckpointset)
    - [ResetLossCounter](#game-state-management-methods-resetlosscounter)
    - [SetCheckPoint](#game-state-management-methods-setcheckpoint)
    - [SetCheckPointInternal](#game-state-management-methods-setcheckpointinternal)
  - [Properties](#game-state-management-properties)
    - [BrosReleased](#game-state-management-properties-brosreleased)
    - [isCountdownFinished](#game-state-management-properties-iscountdownfinished)
  - [Fields](#game-state-management-fields)
    - [_cameraHoldAfterLastHeroDeathTime](#game-state-management-fields-cameraholdafterlastherodeathtime)
    - [_connectRegistered](#game-state-management-fields-connectregistered)
    - [_curJoinMessageIndex](#game-state-management-fields-curjoinmessageindex)
    - [_isCountdownFinished](#game-state-management-fields-iscountdownfinished)
    - [AllPlayersHaveJoined](#game-state-management-fields-allplayershavejoined)
    - [brosHaveBeenReleased](#game-state-management-fields-broshavebeenreleased)
    - [checkPointSet](#game-state-management-fields-checkpointset)
    - [checkPointStart](#game-state-management-fields-checkpointstart)
    - [currentCheckPointID](#game-state-management-fields-currentcheckpointid)
    - [explosivesCounter](#game-state-management-fields-explosivescounter)
    - [faded](#game-state-management-fields-faded)
    - [finishedCounter](#game-state-management-fields-finishedcounter)
    - [forceInvulnerability](#game-state-management-fields-forceinvulnerability)
    - [forceSpecificBro](#game-state-management-fields-forcespecificbro)
    - [heroesHaveBeenReleasedFromTransport](#game-state-management-fields-heroeshavebeenreleasedfromtransport)
    - [IDroppedOutThisRound](#game-state-management-fields-idroppedoutthisround)
    - [lossCounterTime](#game-state-management-fields-losscountertime)
    - [lossTimer](#game-state-management-fields-losstimer)
    - [nextHeroType](#game-state-management-fields-nextherotype)
    - [playerDelayTime](#game-state-management-fields-playerdelaytime)
    - [suicideBroSpawnDelay](#game-state-management-fields-suicidebrospawndelay)
    - [WaitForAllPlayersToSpawnBeforeStarting](#game-state-management-fields-waitforallplayerstospawnbeforestarting)
- [Game Flow Control](#game-flow-control)
  - [Methods](#game-flow-control-methods)
    - [BeginGame](#game-flow-control-methods-begingame)
    - [BoostHeroes](#game-flow-control-methods-boostheroes)
    - [CancelTimeBroBoost](#game-flow-control-methods-canceltimebroboost)
    - [CanSpawn](#game-flow-control-methods-canspawn)
    - [GoBackToMainMenu](#game-flow-control-methods-gobacktomainmenu)
    - [HighFiveBoost](#game-flow-control-methods-highfiveboost)
    - [IsPlayerNearbyActivatedCheckPoint](#game-flow-control-methods-isplayernearbyactivatedcheckpoint)
    - [OnDisconnect](#game-flow-control-methods-ondisconnect)
    - [ReduceBroRespawnDelay](#game-flow-control-methods-reducebrorespawndelay)
    - [RunHeroRespawnLogic](#game-flow-control-methods-runherorespawnlogic)
    - [SetRoundBeginTimeStamp](#game-flow-control-methods-setroundbegintimestamp)
    - [StartCountdown](#game-flow-control-methods-startcountdown)
    - [SyncRespawnQueue](#game-flow-control-methods-syncrespawnqueue)
    - [TimeBroBoost](#game-flow-control-methods-timebroboost)
    - [TimeBroBoostHeroes](#game-flow-control-methods-timebroboostheroes)
  - [Fields](#game-flow-control-fields)
    - [allDead](#game-flow-control-fields-alldead)
    - [beginRoundAtTimeStamp](#game-flow-control-fields-beginroundattimestamp)
    - [broRespawnDelay](#game-flow-control-fields-brorespawndelay)
    - [inputDelay](#game-flow-control-fields-inputdelay)
    - [RoundHasBegun](#game-flow-control-fields-roundhasbegun)
    - [timeStampSet](#game-flow-control-fields-timestampset)
    - [waitForPlayersTimeout](#game-flow-control-fields-waitforplayerstimeout)
- [Camera System](#camera-system)
  - [Methods](#camera-system-methods)
    - [AddTemporaryPlayerTarget](#camera-system-methods-addtemporaryplayertarget)
    - [AddToExtents](#camera-system-methods-addtoextents)
    - [CanFollow](#camera-system-methods-canfollow)
    - [CanLookForReposition](#camera-system-methods-canlookforreposition)
    - [GetGetFollowPosition](#camera-system-methods-getgetfollowposition)
    - [RemoveTemporaryPlayerTarget](#camera-system-methods-removetemporaryplayertarget)
    - [StopFollowing](#camera-system-methods-stopfollowing)
    - [TryFollow](#camera-system-methods-tryfollow)
  - [Fields](#camera-system-fields)
    - [followingPreferredPlayer](#camera-system-fields-followingpreferredplayer)
    - [lastCameraFollowPos](#camera-system-fields-lastcamerafollowpos)
    - [lastFollowTimeSwitch](#camera-system-fields-lastfollowtimeswitch)
    - [lastFollowTimeSwitchBack](#camera-system-fields-lastfollowtimeswitchback)
    - [repositionDelay](#camera-system-fields-repositiondelay)
    - [timeSinceFinish](#camera-system-fields-timesincefinish)
    - [wasFollowingExtra](#camera-system-fields-wasfollowingextra)
- [UI/HUD System](#uihud-system)
  - [Methods](#uihud-system-methods)
    - [DisableHud](#uihud-system-methods-disablehud)
    - [EnableHud](#uihud-system-methods-enablehud)
    - [FlashAvatar](#uihud-system-methods-flashavatar)
    - [GetAvatarMaterial](#uihud-system-methods-getavatarmaterial)
    - [MustShowHuds](#uihud-system-methods-mustshowhuds)
    - [SetAvatarAngry](#uihud-system-methods-setavatarangry)
    - [SetAvatarBounceDown](#uihud-system-methods-setavatarbouncedown)
    - [SetAvatarBounceUp](#uihud-system-methods-setavatarbounceup)
    - [SetAvatarCalm](#uihud-system-methods-setavatarcalm)
    - [SetAvatarDead](#uihud-system-methods-setavatardead)
    - [SetAvatarFire](#uihud-system-methods-setavatarfire)
    - [SetAvatarFireFrame](#uihud-system-methods-setavatarfireframe)
    - [SetAvatarFrame](#uihud-system-methods-setavatarframe)
    - [SetAvatarMaterial](#uihud-system-methods-setavatarmaterial)
    - [ShowHuds](#uihud-system-methods-showhuds)
    - [SwitchAvatarMaterial](#uihud-system-methods-switchavatarmaterial)
  - [Fields](#uihud-system-fields)
    - [blankAvatar](#uihud-system-fields-blankavatar)
    - [doubleBroSevenAvatarCount](#uihud-system-fields-doublebrosevenavatarcount)
    - [infoBarColor](#uihud-system-fields-infobarcolor)
    - [mustShowHUDS](#uihud-system-fields-mustshowhuds)
    - [textureDoubleBroSevenAvatars](#uihud-system-fields-texturedoublebrosevenavatars)
- [Serialization](#serialization)
  - [Methods](#serialization-methods)
    - [DeserializeForJoin](#serialization-methods-deserializeforjoin)
    - [OnAfterDeserialize](#serialization-methods-onafterdeserialize)
    - [OnBeforeSerialize](#serialization-methods-onbeforeserialize)
    - [PackState](#serialization-methods-packstate)
    - [SerializeForJoin](#serialization-methods-serializeforjoin)
    - [UnpackState](#serialization-methods-unpackstate)
- [Testing/Debug](#testingdebug)
  - [Methods](#testingdebug-methods)
    - [DebugDraw](#testingdebug-methods-debugdraw)
    - [FindRemotePlayerToFollow](#testingdebug-methods-findremoteplayertofollow)
    - [SetTestInfo](#testingdebug-methods-settestinfo)
    - [UpdateDebugInputs](#testingdebug-methods-updatedebuginputs)
  - [Fields](#testingdebug-fields)
    - [alwaysChooseHero](#testingdebug-fields-alwayschoosehero)
- [Inner Class HeroDefinition](#inner-class-herodefinition)
  - [Fields](#inner-class-herodefinition-fields)
    - [avatar](#inner-class-herodefinition-fields-avatar)
    - [characterReference](#inner-class-herodefinition-fields-characterreference)
    - [name](#inner-class-herodefinition-fields-name)
- [Inner Class HeroSetupKeyPair](#inner-class-herosetupkeypair)
  - [Methods](#inner-class-herosetupkeypair-methods)
    - [GetPlayerNums](#inner-class-herosetupkeypair-methods-getplayernums)
  - [Fields](#inner-class-herosetupkeypair-fields)
    - [_playersToDrop](#inner-class-herosetupkeypair-fields-playerstodrop)
    - [data](#inner-class-herosetupkeypair-fields-data)
    - [deathmatchSpawnQueue](#inner-class-herosetupkeypair-fields-deathmatchspawnqueue)
    - [enumName](#inner-class-herosetupkeypair-fields-enumname)
    - [heroAlreadyChosenTypes](#inner-class-herosetupkeypair-fields-heroalreadychosentypes)
    - [heroList](#inner-class-herosetupkeypair-fields-herolist)
    - [playerDeathOrder](#inner-class-herosetupkeypair-fields-playerdeathorder)
- [Rescue System Section](#rescue-system-section)
  - [Fields](#rescue-system-section-fields)
    - [hiddenExplosives](#rescue-system-section-fields-hiddenexplosives)
    - [rescueBros](#rescue-system-section-fields-rescuebros)
- [Camera System Section](#camera-system-section)
  - [Methods](#camera-system-section-methods)
    - [ConvertHeroArrayToIntArray](#camera-system-section-methods-convertheroarraytointarray)
    - [ConvertIntArrayToHeroArray](#camera-system-section-methods-convertintarraytoheroarray)
  - [Fields](#camera-system-section-fields)
    - [extraFollowPositions](#camera-system-section-fields-extrafollowpositions)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### Awake

Unity Awake method that initializes the HeroController singleton. Sets up the
 instance reference, registers network event handlers for player drops and
 disconnections, and initializes hero tracking collections. Also sets the initial
 spawn point if one exists in the scene.

---

<a id="unity-lifecycle--setup-methods-ondestroy"></a>
#### OnDestroy

Unity OnDestroy cleanup method. Unregisters network event handlers, clears the
 singleton instance reference, and disposes of all tracking collections to prevent
 memory leaks and ensure clean shutdown.

---

<a id="unity-lifecycle--setup-methods-start"></a>
#### Start

Unity Start method that initializes the HeroController. Sets up game state, loads
 input settings from PlayerPrefs, finds the spawn point, initializes perks system,
 spawns joined players, and begins the game sequence. Core initialization point for
 multiplayer hero management.

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### Update

Main update loop for HeroController. Handles debug inputs, processes player drops,
 manages join messages, runs hero respawn logic, checks level completion, monitors
 player drop-ins, and updates time boost effects each frame.

---

<a id="unity-lifecycle--setup-properties"></a>
### Properties

<a id="unity-lifecycle--setup-properties-instance"></a>
#### Instance

Gets the singleton instance of HeroController, creating it if necessary. Provides
 global access to the hero controller for managing player spawning and game state.
 Uses lazy initialization with FindObjectOfType if the instance is null.

**Returns:**
- The singleton HeroController instance.

---

<a id="unity-lifecycle--setup-properties-instanceexists"></a>
#### InstanceExists

Gets whether a HeroController instance currently exists in the scene. Used to check
 availability before accessing the singleton instance to avoid unnecessary creation.

**Returns:**
- True if an instance exists; otherwise, false.

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-inst"></a>
#### inst

Private static instance reference for the singleton pattern. Stores the single
 HeroController instance to ensure only one exists. Accessed through the public
 Instance property with lazy initialization.

---

<a id="unity-lifecycle--setup-fields-playerprefabreference"></a>
#### playerPrefabReference

Reference to the Player prefab GameObject used for instantiating new players.
 Contains the template for creating networked player instances when players join the
 game session.

---

<a id="unity-lifecycle--setup-fields-players"></a>
#### players

Static array holding all four possible Player instances. Central storage for player
 data, character references, and game state. Indexed by player number (0-3) for
 direct access to player information.

---

<a id="character-state--effects"></a>
## Character State & Effects

<a id="character-state--effects-methods"></a>
### Methods

<a id="character-state--effects-methods-allbrosusesteroids"></a>
#### AllBrosUseSteroids

Activates steroid power-up for all living players simultaneously. Applies different
 time boost behavior based on game mode (competitive vs cooperative). Includes global
 time slow and color shift effects for dramatic impact.

---

<a id="character-state--effects-methods-getcorpseexplosionchance"></a>
#### GetCorpseExplosionChance

Gets the chance for corpses to explode from any playing player's upgrades. Returns
 the exploding corpse chance value from the first playing player found. Used for
 applying consistent corpse explosion mechanics across all players.

**Returns:**
- The corpse explosion chance (0.0-1.0) or -1 if no players playing.

---

<a id="character-state--effects-methods-getprimaryfirelevel"></a>
#### GetPrimaryFireLevel

Gets the primary fire upgrade level for a specific player. Retrieves the modified
 value from the player's inventory value orchestrator. Returns 0 for invalid player
 numbers or if no upgrades are active.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- The primary fire level (0 or higher).

---

<a id="character-state--effects-methods-getsecondaryfirelevel"></a>
#### GetSecondaryFireLevel

Gets the secondary fire (special ability) upgrade level for a specific player.
 Retrieves the modified value from the player's inventory value orchestrator. Returns
 0 for invalid player numbers or if no upgrades are active.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- The secondary fire level (0 or higher).

---

<a id="character-state--effects-methods-onebrousesteroids"></a>
#### OneBroUseSteroids

Activates steroid power-up for a single player with default settings. Applies
 networked steroid effect, Time Bro boost for 0.5 seconds, global time slow, and
 color shift visual effect. Standard quick steroid activation.

**Parameters:**
- **playerNum** (`int`): The player number to apply steroids to.

---

<a id="character-state--effects-methods-onebrousesteroids"></a>
#### OneBroUseSteroids

Activates steroid power-up for a single player with customizable parameters. Allows
 control over duration, visual effects, and whether to use high-five or standard time
 slow mechanics. Advanced steroid activation method.

**Parameters:**
- **playerNum** (`int`): The player number to apply steroids to.
- **duration** (`float`): Duration of the steroid effect in seconds.
- **timeSlowColors** (`bool`): Whether to apply time slow color shift effect.
- **highFiveSlowDown** (`bool`): Use high-five time slow instead of standard.
- **timeSlowDuration** (`float`): Duration of the time slow effect.

---

<a id="character-state--effects-methods-setheroeswillcomebacktolife"></a>
#### SetHeroesWillComebackToLife

Sets heroes within range to resurrect after death for the specified duration. This
 effect allows heroes to automatically respawn at their death location after being
 killed, useful for special game modes or power-ups.

**Parameters:**
- **x** (`float`): X coordinate of the center position.
- **y** (`float`): Y coordinate of the center position.
- **range** (`float`): Radius of the effect area.
- **duration** (`float`): Duration in seconds for the resurrection effect.

---

<a id="character-state--effects-methods-setheroinvulnerable"></a>
#### SetHeroInvulnerable

Sets a specific hero to invulnerable state for the specified duration. Validates the
 player number and checks that the player has a character instance before applying
 the invulnerability effect without showing halo or other visual indicators.

**Parameters:**
- **playerNum** (`int`): The player number to set invulnerable.
- **duration** (`float`): Duration in seconds for the invulnerability effect.

---

<a id="character-state--effects-methods-setherosinvulnerable"></a>
#### SetHerosInvulnerable

Sets all heroes within a specified range of a position to invulnerable state. Checks
 each player's distance from the center point and applies invulnerability if they are
 within the circular range. Optionally shows a visual halo effect.

**Parameters:**
- **x** (`float`): X coordinate of the center position.
- **y** (`float`): Y coordinate of the center position.
- **range** (`float`): Radius of the effect area.
- **duration** (`float`): Duration in seconds for the invulnerability effect.
- **showHalo** (`bool`): Whether to display a visual halo effect on affected heroes.

---

<a id="character-state--effects-methods-setoffscreenheroesinvulnerable"></a>
#### SetOffscreenHeroesInvulnerable

Sets all offscreen heroes to invulnerable state for the specified duration. Loops
 through all players and applies invulnerability to characters that are not visible
 on screen. Also resets their teleport counter to -2 to prevent immediate
 teleportation.

**Parameters:**
- **duration** (`float`): Duration in seconds for the invulnerability effect.

---

<a id="character-state--effects-fields"></a>
### Fields

<a id="character-state--effects-fields-timeboosttime"></a>
#### timeBoostTime

Remaining duration of time manipulation effects. Tracks how long time dilation from
 Time Bro abilities or power-ups should continue. Decrements each frame and restores
 normal time when it reaches zero.

---

<a id="character-state--effects-fields-ultrahealthyheroes"></a>
#### ultraHealthyHeroes

Flag indicating if heroes have enhanced health. When true, heroes may have
 additional hit points or damage resistance. Used for special game modes or
 difficulty modifiers.

---

<a id="input--control"></a>
## Input & Control

<a id="input--control-methods"></a>
### Methods

<a id="input--control-methods-setallcontrollerrumble"></a>
#### SetAllControllerRumble

Sets controller vibration/rumble for all connected players simultaneously. Used for
 major events that should provide feedback to everyone, such as large explosions or
 environmental effects.

**Parameters:**
- **amount** (`float`): The intensity of the rumble effect (0-1 range) for all controllers.

---

<a id="input--control-methods-setcontrollerrumble"></a>
#### SetControllerRumble

Sets controller vibration/rumble for a specific player. Provides haptic feedback
 through the controller to enhance game feel for explosions, impacts, or other
 significant events.

**Parameters:**
- **playerNum** (`int`): The player number whose controller should rumble.
- **amount** (`float`): The intensity of the rumble effect (0-1 range).

---

<a id="player-management"></a>
## Player Management

<a id="player-management-methods"></a>
### Methods

<a id="player-management-methods-addherotoalreadychosenheroes"></a>
#### AddHeroToAlreadyChosenHeroes

Adds a hero type to the list of already chosen heroes. Prevents duplicate entries
 and maintains the history of selected heroes for game modes that cycle through
 available characters.

**Parameters:**
- **currentType** (`HeroType`): The hero type to add to the chosen list.

---

<a id="player-management-methods-addlife"></a>
#### AddLife

Adds one life to a specific player. Validates that the player exists and is actively
 playing before calling the player's AddLife method. Used for life pickups, rewards,
 or game mechanics that grant extra lives.

**Parameters:**
- **playerNum** (`int`): The player number to add a life to.

---

<a id="player-management-methods-addlocalplayer"></a>
#### AddLocalPlayer

Adds a new local player to the game session. Validates the controller isn't already
 in use, gets the player's username from the platform, and sends a join request to
 the server. Marks countdown as finished upon joining.

**Parameters:**
- **playernum** (`int`): The player slot to add to (-1 for next available).
- **controllerID** (`int`): The controller ID for the new player.

---

<a id="player-management-methods-addplayer"></a>
#### AddPlayer

RPC method that adds a new player to the game. For local players, instantiates the
 player prefab with network buffering. For remote players, resets ping sampling. Also
 ensures enough bros are unlocked for all joined players.

**Parameters:**
- **playerNum** (`int`): The slot number for the new player.
- **controllerNum** (`int`): The controller ID for the new player.
- **playerPID** (`PID`): The network player ID.

---

<a id="player-management-methods-assignplayercharacter"></a>
#### AssignPlayerCharacter

Assigns a character instance to a player who is not currently alive. Used during
 respawn operations to link the new character to the player's data structure. Only
 works if the player isn't already alive.

**Parameters:**
- **playerNum** (`int`): The player number to assign the character to.
- **character** (`TestVanDammeAnim`): The TestVanDammeAnim character instance to assign.

---

<a id="player-management-methods-attachherotohelicopter"></a>
#### AttachHeroToHelicopter

Attaches a hero to a helicopter for extraction or transport. Disables the hero's
 normal functionality, parents them to the helicopter transform, and positions them
 appropriately. Handles special cases for different hero types.

**Parameters:**
- **localPosition** (`Vector3`): Local position relative to helicopter for attachment.
- **direction** (`float`): Direction the hero should face (-1 or 1).
- **hero** (`TestVanDammeAnim`): The hero character to attach to the helicopter.
- **heli** (`Helicopter`): The helicopter to attach the hero to.
- **startExplosions** (`bool`): Whether to trigger explosion effects on attachment.

---

<a id="player-management-methods-autojoinlocalhost"></a>
#### AutoJoinLocalHost

Automatically joins the primary user as the host player. Gets the primary controller
 from the platform, uses the player name from options, and directly calls the join
 game request for immediate hosting.

---

<a id="player-management-methods-changebro"></a>
#### ChangeBro

Changes a player's hero type mid-game. Creates a new hero of the specified type at
 the current position, transfers ownership, and destroys the old hero. Handles
 special cases for vehicles and maintains game state consistency.

**Parameters:**
- **playerNum** (`int`): The player number to change heroes for.
- **newHeroType** (`HeroType`): The new hero type to switch to.

---

<a id="player-management-methods-decreaseammo"></a>
#### DecreaseAmmo

Resets ammunition tracking for all players to -1. Called during game state
 transitions to clear previous ammo counts before respawning or starting new rounds.

---

<a id="player-management-methods-deregisterplayer"></a>
#### DeregisterPlayer

Removes a player from the game by their PID. Searches through all player slots to
 find the matching PID and calls DropoutRPC to remove them.

**Parameters:**
- **pid** (`PID`): The PID of the player to deregister.

---

<a id="player-management-methods-detachherofromhelicopter"></a>
#### DetachHeroFromHelicopter

Detaches a hero from a helicopter and restores normal functionality. Re-enables
 physics, unparents from helicopter, and allows the hero to resume normal gameplay.
 Updates the player's helicopter status accordingly.

**Parameters:**
- **hero** (`TestVanDammeAnim`): The hero character to detach from the helicopter.

---

<a id="player-management-methods-dropout"></a>
#### Dropout

Main dropout logic for removing a player from the game. Handles pause menu cleanup
 if the player was pausing, and optionally sends an RPC to notify all other players
 of the dropout.

**Parameters:**
- **playerNum** (`int`): The player number to drop out.
- **sendRPC** (`bool`): Whether to send network notification of the dropout.

---

<a id="player-management-methods-dropoutrpc"></a>
#### DropoutRPC

RPC method that performs the actual player removal. Destroys the player's
 GameObject, resets controller colors for local players, clears all player data,
 removes from death order, and marks local players as dropped out.

**Parameters:**
- **playerNum** (`int`): The player number to remove from the game.

---

<a id="player-management-methods-findandflashnextspawndoor"></a>
#### FindAndFlashNextSpawnDoor

Finds and highlights the next spawn door for a player in Suicide Horde mode.
 Randomly selects from available mook doors that are visible and not destroyed,
 ensuring no duplicate assignments. Flashes the door with the player's color.

**Parameters:**
- **playerNum** (`int`): The player number to find a spawn door for.

---

<a id="player-management-methods-flagplayertodrop"></a>
#### FlagPlayerToDrop

Flags a player for removal during the next update cycle. Adds the player number to a
 pending drop list, preventing duplicate entries. Used for deferred player removal to
 avoid mid-frame state issues.

**Parameters:**
- **playerNum** (`int`): The player number to flag for dropping.

---

<a id="player-management-methods-flashspecialammo"></a>
#### FlashSpecialAmmo

Triggers a visual flash effect on the special ammunition display in the player's
 HUD. Used to draw attention to ammo changes or special events.

**Parameters:**
- **playerNum** (`int`): The player number whose ammo display should flash.

---

<a id="player-management-methods-getcurrentherotype"></a>
#### GetCurrentHeroType

Gets the current hero type for a specific player. Returns None if the player doesn't
 exist or has no hero type assigned.

**Parameters:**
- **playerNum** (`int`): The player number to get hero type for.

**Returns:**
- The current HeroType or HeroType.None if not found.

---

<a id="player-management-methods-getdefaultplayername"></a>
#### GetDefaultPlayerName

Generates a default player name based on the player ID. Returns names in the format
 "P1", "P2", etc. for players who haven't set custom names.

**Parameters:**
- **playerID** (`int`): The zero-based index of the player.

**Returns:**
- A default name string like "P1" for player 0.

---

<a id="player-management-methods-getfirekeydown"></a>
#### GetFireKeyDown

Detects if any controller is pressing the join game button (fire key). Excludes
 input from the DaisyWheel controller to prevent menu conflicts. Updates the
 controllerNum reference with the pressing controller's ID.

**Parameters:**
- **controllerNum** (`out int`): Output parameter that receives the controller number pressing fire.

**Returns:**
- True if a valid controller pressed the join button; otherwise, false.

---

<a id="player-management-methods-getherocolor"></a>
#### GetHeroColor

Gets the color associated with a specific player number. Returns predefined colors
 for players 0-3 with additional colors available. Uses a switch with offset to
 provide unique colors for each player slot. Colors: Blue, Red, Orange, Purple.

**Parameters:**
- **playerNum** (`int`): The player number to get color for (0-3).

**Returns:**
- The Color associated with the player number.

---

<a id="player-management-methods-getherocolorname"></a>
#### GetHeroColorName

Gets the localized color name for a specific player number. Returns translated
 strings for "Blue", "Red", "Orange", and "Purple" based on player index. Falls back
 to "WHITE" for invalid player numbers.

**Parameters:**
- **playerNum** (`string`): The player number to get color name for.

**Returns:**
- The localized color name string.

---

<a id="player-management-methods-getheroname"></a>
#### GetHeroName

Converts a HeroType enum value to its display name string. Provides proper
 formatting and spacing for hero names like "B.A. Broracus", "Bro Hard", etc. Falls
 back to the enum's ToString() for unhandled types.

**Parameters:**
- **type** (`HeroType`): The HeroType to get the display name for.

**Returns:**
- The formatted display name of the hero.

---

<a id="player-management-methods-getheroprefab"></a>
#### GetHeroPrefab

Retrieves the prefab for a specific hero type from the theme's hero collection.
 Returns the TestVanDammeAnim prefab that can be instantiated to create the hero
 character.

**Parameters:**
- **heroType** (`HeroType`): The hero type to get the prefab for.

**Returns:**
- The hero prefab or null if not found.

---

<a id="player-management-methods-getherotype"></a>
#### GetHeroType

Determines the next hero type for a player based on game mode and availability.
 Handles forced hero mode, random selection, elimination mode cycling, and
 yet-to-be-seen hero prioritization. Complex logic for fair hero distribution.

**Parameters:**
- **playerNum** (`int`): The player requesting a hero.
- **unlockedBros** (`List{HeroType}`): List of all unlocked hero types.
- **yetToBeSeenUnlockedHereos** (`List{HeroType}`): Heroes unlocked but not yet played.
- **ignoreYetToBeSeenHeroes** (`bool`): Whether to skip unseen hero prioritization.

**Returns:**
- The selected HeroType for the player.

---

<a id="player-management-methods-getlastspecialammo"></a>
#### GetLastSpecialAmmo

Gets the last recorded special ammunition count for a player. Returns the stored
 value or 0 if no ammo count was previously recorded.

**Parameters:**
- **playerNum** (`int`): The player number to get ammo for.

**Returns:**
- The last special ammo count or 0 if none recorded.

---

<a id="player-management-methods-getmostrighthero"></a>
#### GetMostRightHero

Finds and returns the hero character that is positioned furthest to the right. Only
 considers alive heroes and compares their X positions to find the rightmost one.

**Returns:**
- The TestVanDammeAnim hero furthest right, or null if none alive.

---

<a id="player-management-methods-getnextunusedplayernumber"></a>
#### GetNextUnusedPlayerNumber

Finds the first available player slot that is not currently in use. Scans through
 all four slots and returns the index of the first one where playersPlaying is false.
 Used when adding new players to find where to place them.

**Returns:**
- The first available player slot (0-3) or -1 if all slots are full.

---

<a id="player-management-methods-getnthavailableslot"></a>
#### GetNthAvailableSlot

Finds the Nth available player slot that is not currently occupied. Scans through
 all four player slots and counts empty slots until reaching the requested index.
 Used for assigning new players to available positions.

**Parameters:**
- **n** (`int`): The zero-based index of the available slot to find.

**Returns:**
- Player slot number (0-3) or -1 if not enough slots available.

---

<a id="player-management-methods-getnthlocalplayerplaying"></a>
#### GetNthLocalPlayerPlaying

Gets the player number of the Nth local player who is actively playing. Counts only
 local players (IsMine) who have joined the game. Used for split-screen and local
 co-op player management.

**Parameters:**
- **n** (`int`): The zero-based index of the local player to find.

**Returns:**
- Player number (0-3) of the Nth local player or -1 if not found.

---

<a id="player-management-methods-getpidfromcontrol"></a>
#### GetPidFromControl

Maps a controller ID to its corresponding network Player ID (PID). Used to identify
 which network player corresponds to a given local controller input for proper
 multiplayer synchronization.

**Parameters:**
- **controlID** (`int`): The local controller ID to map.

**Returns:**
- The PID enum value for the controller, or PID.NoID if not found.

---

<a id="player-management-methods-getplayername"></a>
#### GetPlayerName

Retrieves the name of a specific player. Returns either the custom name set via
 SetPlayerName or the default name if none was set.

**Parameters:**
- **index** (`int`): The player index to get the name for.

**Returns:**
- The player's name string.

---

<a id="player-management-methods-getplayernumforcontrollerid"></a>
#### GetPlayerNumForControllerID

Gets the player number associated with a specific controller ID. Only checks local
 players (IsMine) and returns -1 if the controller is not assigned to any player.
 Used for mapping controller input to the correct player.

**Parameters:**
- **controllerID** (`int`): The controller ID to look up.

**Returns:**
- Player number (0-3) or -1 if not found.

---

<a id="player-management-methods-getplayerusingcontroller"></a>
#### GetPlayerUsingController

Finds the Player instance that is using a specific controller ID. Only returns local
 players (IsMine) that match the controller number. Used for mapping controller input
 to the correct player object.

**Parameters:**
- **controllerID** (`int`): The controller ID to search for.

**Returns:**
- The Player using the controller or null if not found.

---

<a id="player-management-methods-getspecialammo"></a>
#### GetSpecialAmmo

Gets the appropriate special ammunition count for a player, choosing between the
 current count and the last recorded count based on which is higher. Used to maintain
 ammo across respawns.

**Parameters:**
- **playerNum** (`int`): The player number to get ammo for.
- **currentSpecialAmmo** (`int`): The current special ammo count.

**Returns:**
- The maximum of current and last recorded ammo counts.

---

<a id="player-management-methods-givealllifelessplayersalife"></a>
#### GiveAllLifelessPlayersALife

Gives one life to all players who are currently at zero lives. Loops through all
 playing players and grants a life to those who have no lives remaining, preventing
 complete elimination from the game.

---

<a id="player-management-methods-haveallherosbeeninstantiated"></a>
#### HaveAllHerosBeenInstantiated

Checks whether all active players have had their hero characters instantiated. Used
 as a readiness check before starting gameplay to ensure all players have spawned
 characters in the scene.

**Returns:**
- True if all playing players have character instances; otherwise, false.

---

<a id="player-management-methods-iscontroidregisteredtopid"></a>
#### IsControIdRegisteredToPID

Checks if a controller ID is already registered to a specific network player ID.
 Prevents the same controller-PID combination from joining multiple times, ensuring
 each network player has only one slot.

**Parameters:**
- **controlId** (`int`): The controller ID to check.
- **pid** (`PID`): The player network ID to check against.

**Returns:**
- True if this controller-PID combination is already registered; otherwise, false.

---

<a id="player-management-methods-iscontrolleridused"></a>
#### IsControllerIDUsed

Checks if a controller ID is already assigned to an active player. Used internally
 to prevent duplicate controller assignments when players join the game.

**Parameters:**
- **controllerID** (`int`): The controller ID to check.

**Returns:**
- True if the controller is already in use; otherwise, false.

---

<a id="player-management-methods-isplayeractiveforcontrollerid"></a>
#### IsPlayerActiveForControllerID

Checks if the player using a specific controller is active and alive with lives
 remaining. More comprehensive than just checking if the controller is in use, this
 ensures the player can actually participate in gameplay.

**Parameters:**
- **controllerID** (`int`): The controller ID to check.

**Returns:**
- True if the player is active, alive, and has lives; otherwise, false.

---

<a id="player-management-methods-isplayerplaying"></a>
#### IsPlayerPlaying

Checks whether a specific player is currently active in the game. Used to determine
 which player slots are occupied for spawning and input handling.

**Parameters:**
- **index** (`int`): The player index to check.

**Returns:**
- True if the player at the given index is playing; otherwise, false.

---

<a id="player-management-methods-istypeinuse"></a>
#### IsTypeInUse

Checks if a specific hero type is currently being used by any player. Iterates
 through all playing players to see if any have the specified hero type assigned.
 Used to prevent duplicate hero selection.

**Parameters:**
- **typeTocheck** (`HeroType`): The HeroType to check for usage.

**Returns:**
- True if the hero type is in use; otherwise, false.

---

<a id="player-management-methods-kickplayersifhehasnotjoined"></a>
#### KickPlayersIfHeHasNotJoined

Initiates a timeout check for a player who is expected to join. Starts a coroutine
 that will kick the player if they haven't joined within the timeout period (2
 seconds).

**Parameters:**
- **playerPid** (`PID`): The PID of the player to monitor for joining.

---

<a id="player-management-methods-kickplayersifhehasnotjoinedroutine"></a>
#### KickPlayersIfHeHasNotJoinedRoutine

Coroutine that waits 2 seconds then checks if a player has joined. If the player's
 PID is not found in the active players list, sends a kick command to remove them
 from the session.

**Parameters:**
- **playerPid** (`PID`): The PID of the player to check and potentially kick.

**Returns:**
- IEnumerator for coroutine execution.

---

<a id="player-management-methods-monitorplayerdropin"></a>
#### MonitorPlayerDropin

Monitors a potential player slot for controller input to join the game. Checks for
 fire button press from a logged-in controller and initiates the join process if
 valid input is detected.

**Parameters:**
- **playernum** (`int`): The player slot number to monitor for drop-in.

---

<a id="player-management-methods-playerexists"></a>
#### PlayerExists

Checks if a player exists and has valid data at the specified player number.
 Verifies both that the player object is not null and that it reports existing
 through its Exists() method.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- True if the player exists with valid data; otherwise, false.

---

<a id="player-management-methods-recieveherotypefrommaster"></a>
#### RecieveHeroTypeFromMaster

Client-side RPC that receives the hero type assignment from the master. Updates the
 local hero type, synchronizes the already-chosen heroes list, and triggers the spawn
 process for the assigned hero.

**Parameters:**
- **nextHeroTypeRecieved** (`HeroType`): The hero type assigned by the master.
- **playerNum** (`int`): The player number receiving the assignment.
- **updatedHeroAlreadyChosenTypes** (`HeroType[]`): Updated list of heroes already chosen.
- **ackResponse** (`Ack`): Network acknowledgment response.

---

<a id="player-management-methods-registerherotoplayer"></a>
#### RegisterHeroToPlayer

Registers a spawned hero character to a specific player slot. Links the hero
 instance to the player data, activates the HUD, sets the hero type, and handles
 rescue bro visibility. Core method for establishing the player-hero connection.

**Parameters:**
- **hero** (`TestVanDammeAnim`): The TestVanDammeAnim hero instance to register.
- **playerNum** (`int`): The player number to register the hero to.
- **heroTypeEnum** (`HeroType`): The type of hero being registered.

---

<a id="player-management-methods-requestallplayerdata"></a>
#### RequestAllPlayerData

RPC method that sends complete player data to a specific network target. Broadcasts
 all player slots' information including playing status, lives (optionally), and
 special ammo counts. Used when players join to synchronize game state.

**Parameters:**
- **targetId** (`PID`): The network PID to send the data to.
- **requestLives** (`bool`): Whether to include life counts in the synchronization.

---

<a id="player-management-methods-requestherotypefrommaster"></a>
#### RequestHeroTypeFromMaster

Client-side method to request a hero type assignment from the master/host. Sends
 available hero types and preferences to the master who will assign an appropriate
 hero based on game rules and availability.

**Parameters:**
- **PlayerNum** (`int`): The player number requesting a hero.
- **ignoreYetToBeSeenHeroes** (`bool`): Whether to ignore heroes the player hasn't unlocked yet.

---

<a id="player-management-methods-requestherotypefrommasterrpc"></a>
#### RequestHeroTypeFromMasterRPC

Server-side RPC that processes hero type requests from clients. Determines the
 appropriate hero based on game mode, availability, and player preferences, then
 sends the assignment back to the requesting client.

**Parameters:**
- **Requestee** (`PID`): The PID of the requesting player.
- **PlayerNum** (`int`): The player slot number.
- **unlockedTypes** (`HeroType[]`): Array of heroes the player has unlocked.
- **preferedNextHero** (`HeroType`): The player's preferred hero choice.
- **yetToBeSeenUnlockedHereos** (`HeroType[]`): Heroes unlocked but not yet seen by player.
- **ackRequest** (`Ack`): Network acknowledgment request.
- **ignoreYetToBeSeenHeroes** (`bool`): Whether to skip unseen heroes.

---

<a id="player-management-methods-requestjoingame"></a>
#### RequestJoinGame

Processes a request to join the game from a client. Host-only method that validates
 the request, assigns an available player slot, broadcasts the addition to all
 players, and requests player data synchronization. Prevents duplicate joins and
 handles full games.

**Parameters:**
- **controllerNum** (`int`): The controller number of the joining player.
- **requesteeID** (`PID`): The network PID of the requesting player.
- **playerName** (`string`): The display name of the joining player.

---

<a id="player-management-methods-restartallheroesbubbles"></a>
#### RestartAllHeroesBubbles

Shows the start bubble animation for all living heroes. Creates visual feedback at
 level start or after checkpoints to indicate player positions and readiness.

---

<a id="player-management-methods-setallheroesimmunetooutofbounds"></a>
#### SetAllHeroesImmuneToOutOfBounds

Makes all living heroes immune to out-of-bounds death. Prevents heroes from dying
 when they go outside level boundaries, used during transitions or special sequences.

---

<a id="player-management-methods-setallheroesinvulnerable"></a>
#### SetAllHeroesInvulnerable

Sets all living heroes to invulnerable state for the specified duration. Loops
 through all player slots and applies invulnerability to each active character. Used
 for level transitions or special events.

**Parameters:**
- **duration** (`float`): Duration in seconds for the invulnerability effect.

---

<a id="player-management-methods-setisplaying"></a>
#### SetIsPlaying

Updates a player's playing status. Synchronizes with the platform controller,
 updates network room information, and manages player state. Handles both joining and
 leaving players with proper platform integration.

**Parameters:**
- **index** (`int`): The player index to update.
- **isPlaying** (`bool`): True if the player is joining; false if leaving.

---

<a id="player-management-methods-setlives"></a>
#### SetLives

Sets the number of lives for one or all players. Can target a specific player or set
 lives for all players when playerNum is -1. Updates both the lives count and any
 powerups that track lives.

**Parameters:**
- **playerNum** (`int`): The player to set lives for, or -1 for all players.
- **livesCount** (`int`): The number of lives to set.

---

<a id="player-management-methods-setoriginalspecialammocount"></a>
#### SetOriginalSpecialAmmoCount

Sets the original special ammunition count displayed in the HUD. Updates the player
 HUD's tracking of the base ammo count for display purposes, separate from the actual
 current ammo.

**Parameters:**
- **playerNum** (`int`): The player number to update HUD for.
- **count** (`int`): The original ammo count to display.

---

<a id="player-management-methods-setplayercharacter"></a>
#### SetPlayerCharacter

Assigns a character instance to a specific player slot. Links the spawned
 TestVanDammeAnim character to the player's data for tracking and control.

**Parameters:**
- **index** (`int`): The player index to assign the character to.
- **character** (`TestVanDammeAnim`): The TestVanDammeAnim character instance to assign.

---

<a id="player-management-methods-setplayername"></a>
#### SetPlayerName

Sets a custom name for a specific player. Overwrites the default "P1" style names
 with player-chosen or platform-provided names.

**Parameters:**
- **index** (`int`): The player index to set the name for.
- **pName** (`string`): The custom name to assign to the player.

---

<a id="player-management-methods-setspecialammo"></a>
#### SetSpecialAmmo

Sets the special ammunition count for a specific player. Updates the ammo tracking
 array if the count is non-negative, used for restoring ammo counts after respawn or
 power-ups.

**Parameters:**
- **playerNum** (`int`): The player number to set ammo for.
- **specialAmmo** (`int`): The special ammo count to set.

---

<a id="player-management-methods-spawnjoinedplayers"></a>
#### SpawnJoinedPlayers

Spawns hero characters for all joined players who haven't been spawned yet. Handles
 different game modes (BroDown, SuicideHorde, etc.) with appropriate spawn behavior.
 Uses RPC calls to synchronize player addition across the network.

---

<a id="player-management-methods-spawnsuicidebro"></a>
#### SpawnSuicideBro

Spawns a player in Suicide Horde mode. Calls the player's RespawnBro method without
 checkpoint and clears any associated spawn door reference. Used specifically for the
 Suicide Horde game mode's unique spawning system.

**Parameters:**
- **playerNum** (`int`): The player number to spawn as suicide bro.

---

<a id="player-management-methods-updateplayerdata"></a>
#### UpdatePlayerData

RPC method that updates all player data for a specific slot. Synchronizes player
 information across the network including playing status, network ID, name, and
 controller assignment. Core method for keeping player data consistent.

**Parameters:**
- **index** (`int`): The player slot index to update.
- **isPlaying** (`bool`): Whether the player is actively playing.
- **pid** (`PID`): The network player ID.
- **playerName** (`string`): The player's display name.
- **controller** (`int`): The controller ID assigned to this player.

---

<a id="player-management-methods-updateplayeruserdata"></a>
#### UpdatePlayerUserData

Updates a player's controller and name information and broadcasts the change to
 other players. Also updates the primary user ID for single-player scenarios. Used
 when players change controllers or update their names mid-game.

**Parameters:**
- **playerNum** (`int`): The player number to update.
- **controllerNum** (`int`): The new controller ID.
- **playerName** (`string`): The new player name.

---

<a id="player-management-fields"></a>
### Fields

<a id="player-management-fields-ammocounts"></a>
#### ammoCounts

Tracks current special ammunition counts for each player. Initialized to -1 to
 indicate no ammo data. Used for maintaining ammo state across respawns and for HUD
 display. Array indexed by player number.

---

<a id="player-management-fields-botbrainleader"></a>
#### BotBrainLeader

Specifies which player number the bot brain should follow. When using AI control,
 bots will follow and assist the specified player. Initialized to -1 (no leader) for
 each slot.

---

<a id="player-management-fields-lastammocounts"></a>
#### lastAmmoCounts

Stores the last known special ammunition count for each player. Used to restore ammo
 after respawn or to track ammo changes. Helps maintain ammo persistence across
 death/respawn cycles.

---

<a id="player-management-fields-pids"></a>
#### PIDS

Network Player IDs for each player slot. Maps local player indices to network
 identities for multiplayer synchronization. Initialized to NoID and updated when
 players join. Critical for network communication.

---

<a id="player-management-fields-playercontrollerids"></a>
#### playerControllerIDs

Maps player slots to physical controller IDs. Tracks which gamepad or input device
 controls each player. Initialized to -1 (no controller) and updated when players
 join with their controller ID.

---

<a id="player-management-fields-playernames"></a>
#### playerNames

Stores display names for each player slot. Can be custom names from platform
 profiles or default names like "P1". Initialized as empty strings and updated when
 players join or change names.

---

<a id="player-management-fields-playersplaying"></a>
#### playersPlaying

Private array tracking which player slots are actively in the game. True indicates
 the slot is occupied by a joined player, false means empty. Core state for player
 management.

---

<a id="player-management-fields-usebotbrain"></a>
#### UseBotBrain

Tracks whether each player slot is using AI bot brain control. When true, the player
 is controlled by AI instead of human input. Used for bot players in single player or
 when players disconnect.

---

<a id="player-status"></a>
## Player Status

<a id="player-status-methods"></a>
### Methods

<a id="player-status-methods-areallherosdead"></a>
#### AreAllHerosDead

Checks if all player heroes are currently dead. Used to determine game over
 conditions or trigger respawn sequences when no players remain alive.

**Returns:**
- True if no players are alive; otherwise, false.

---

<a id="player-status-methods-areallotherherosdead"></a>
#### AreAllOtherHerosDead

Checks if all heroes except the specified player are dead. Note: Current
 implementation has a bug and always returns false due to misplaced return statement.
 Intended to check if only one player remains alive.

**Parameters:**
- **playerNum** (`int`): The player number to exclude from the death check.

**Returns:**
- Always returns false due to implementation bug.

---

<a id="player-status-methods-atleastoneplayerstillhasalife"></a>
#### AtLeastOnePlayerStillHasALife

Checks if any playing player has at least one life remaining. Used to determine if
 the game should continue or trigger game over. Returns true as long as any player
 can still respawn.

**Returns:**
- True if at least one player has lives remaining; otherwise, false.

---

<a id="player-status-methods-getfirstheroalive"></a>
#### GetFirstHeroAlive

Finds the first player who has a living hero character. Scans through all player
 slots in order and returns the index of the first one with an alive character.
 Defaults to 0 if no living heroes found.

**Returns:**
- The player number of the first living hero, or 0 if none alive.

---

<a id="player-status-methods-getfirstplayerposition"></a>
#### GetFirstPlayerPosition

Gets the position of the first living player other than the specified one. Used for
 finding ally positions for AI or camera logic. Falls back to checkpoint position if
 no other living players exist.

**Parameters:**
- **ignorePlayerNum** (`int`): The player number to exclude from the search.

**Returns:**
- Vector2 position of the first other living player or checkpoint position.

---

<a id="player-status-methods-getlocalplayercount"></a>
#### GetLocalPlayerCount

Gets the count of local players (non-network players) in the game. Checks the IsMine
 property of each player's PID to identify local vs remote players. Used for
 split-screen and local co-op scenarios.

**Returns:**
- The number of local players (0-4).

---

<a id="player-status-methods-getplayerlives"></a>
#### GetPlayerLives

Gets the number of lives remaining for a specific player. Returns 0 if the player
 doesn't exist or isn't playing.

**Parameters:**
- **playerNum** (`int`): The player number to get lives for.

**Returns:**
- The number of lives remaining for the player.

---

<a id="player-status-methods-getplayersalivecount"></a>
#### GetPlayersAliveCount

Counts the number of players who are currently alive. Checks each playing player to
 see if they have a character instance that is alive. Used for gameplay logic that
 depends on active player count.

**Returns:**
- The number of players with living characters.

---

<a id="player-status-methods-getplayersonhelicopteramount"></a>
#### GetPlayersOnHelicopterAmount

Counts players who are both alive and currently on the extraction helicopter. Used
 for level completion checks to ensure all players have reached the extraction point
 before ending the level.

**Returns:**
- The number of living players on the helicopter.

---

<a id="player-status-methods-getplayersplayingcount"></a>
#### GetPlayersPlayingCount

Gets the total number of players currently marked as playing. Counts all players
 with isPlaying flag set to true, regardless of whether they are alive or have
 spawned characters.

**Returns:**
- The count of players currently in the game.

---

<a id="player-status-methods-gettotallives"></a>
#### GetTotalLives

Calculates the total remaining lives across all playing players. Sums up the Lives
 count for each active player to determine overall lives pool for game over
 conditions.

**Returns:**
- The total number of lives remaining for all players.

---

<a id="player-status-methods-hasjuststarted"></a>
#### HasJustStarted

Checks if the game has just started by testing if input is still delayed. Returns
 true during the initial game startup period before player input is enabled, used to
 prevent premature actions.

**Returns:**
- True if the game just started and input is delayed; otherwise, false.

---

<a id="player-status-methods-haveallplayershavespawned"></a>
#### HaveAllPlayersHaveSpawned

Checks if all players have completed spawning and are no longer in first deployment
 state. Game mode aware, checking only the expected number of players for BroDown or
 SuicideHorde modes.

**Returns:**
- True if all expected players have spawned; otherwise, false.

---

<a id="player-status-methods-haveallplayersjoined"></a>
#### HaveAllPlayersJoined

Checks if all players who are supposed to be playing have joined the game. Considers
 different game modes (BroDown, SuicideHorde) to determine expected player count.
 Sets AllPlayersHaveJoined field when all expected players join.

**Returns:**
- True if all expected players have joined; otherwise, false.

---

<a id="player-status-methods-isanyherodead"></a>
#### IsAnyHeroDead

Checks if any playing hero is currently dead. Only considers players who are
 actively playing, ignoring empty slots. Used for respawn timing logic.

**Returns:**
- True if any playing player is dead; otherwise, false.

---

<a id="player-status-methods-isanyplayerdead"></a>
#### IsAnyPlayerDead

Checks if any active player is currently dead. Only considers players who are marked
 as playing, ignoring empty slots. Used for game logic that triggers when at least
 one player needs respawning.

**Returns:**
- True if any playing player is dead; otherwise, false.

---

<a id="player-status-methods-isdead"></a>
#### IsDead

Protected method that checks if a specific player is dead. Returns true if the
 player exists but has no living character instance, indicating they are awaiting
 respawn.

**Parameters:**
- **playerNum** (`int`): The player number to check death status for.

**Returns:**
- True if the player is dead; otherwise, false.

---

<a id="player-status-methods-isplaying"></a>
#### IsPlaying

Checks if a specific player slot is active and playing. Simple accessor for the
 player's isPlaying flag without additional validation.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- True if the player is marked as playing; otherwise, false.

---

<a id="player-status-methods-numberofplayers"></a>
#### NumberOfPlayers

Counts the total number of players currently in the game. Includes both local and
 remote players who have joined but may not necessarily be alive. Used for game logic
 that depends on participant count.

**Returns:**
- The total number of players marked as playing (0-4).

---

<a id="player-status-methods-numberofplayersonthispc"></a>
#### NumberOfPlayersOnThisPC

Counts only local players on this machine. Checks each player's PID to determine if
 they belong to the local client. Used for split-screen management and local input
 handling.

**Returns:**
- The number of local players (0-4).

---

<a id="player-status-methods-playerhasalife"></a>
#### PlayerHasALife

Checks if a specific player has any lives remaining. Used to determine if a player
 can still respawn after death.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- True if the player has at least one life; otherwise, false.

---

<a id="player-status-methods-playerhasdied"></a>
#### PlayerHasDied

Public entry point for handling player death. Manages the complete death process
 including life deduction, death order tracking, game over checks, avatar updates,
 and network synchronization through RPC calls.

**Parameters:**
- **playerNum** (`int`): The player number who died.

---

<a id="player-status-methods-playerhasdiedrpc"></a>
#### PlayerHasDiedRPC

RPC method that notifies all clients when a player dies. Updates death tracking,
 manages lives, handles game over conditions, and coordinates the death state across
 the network. Only processes on non-host clients.

**Parameters:**
- **playerNum** (`int`): The player number who died.

---

<a id="player-status-methods-playerisalive"></a>
#### PlayerIsAlive

Simple check to determine if a player is currently alive. Verifies the player is
 playing and has a living character instance in the game world.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- True if the player has a living character; otherwise, false.

---

<a id="player-status-methods-playerisbeingrescuedorrespawned"></a>
#### PlayerIsBeingRescuedOrRespawned

Checks if a player is currently in the process of being rescued or respawned. Used
 to prevent interference with ongoing rescue operations and to track player state
 during transitions.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- True if the player is being rescued or respawned; otherwise, false.

---

<a id="player-status-methods-playerisinvulnerable"></a>
#### PlayerIsInvulnerable

Checks if a specific player is currently invulnerable. Returns true only if the
 player is alive and their character's invulnerable property is set.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- True if the player is alive and invulnerable; otherwise, false.

---

<a id="player-status-methods-playerisnotinstealth"></a>
#### PlayerIsNotInStealth

Checks if a player exists and is not currently in stealth mode. Used by AI and
 detection systems to determine if a player should be visible to enemies.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- True if the player exists and is not stealthed; otherwise, false.

---

<a id="player-status-methods-playerisonhelicopter"></a>
#### PlayerIsOnHelicopter

Checks if a specific player is currently on the extraction helicopter. Used for
 level completion checks to ensure all players have reached extraction.

**Parameters:**
- **playerNum** (`int`): The player number to check.

**Returns:**
- True if the player is alive and on the helicopter; otherwise, false.

---

<a id="player-status-methods-resetplayersplaying"></a>
#### ResetPlayersPlaying

Resets all player states to not playing. Clears the isPlaying flag for all four
 player slots, used when returning to menus or resetting the game session.

---

<a id="player-status-methods-updatedeathorder"></a>
#### UpdateDeathOrder

Updates the local death order array to match the authoritative version from the
 host. Ensures all clients maintain consistent death ordering for respawn priority
 and other death-related mechanics.

**Parameters:**
- **latestDeathOrder** (`Int32[]`): The authoritative death order array from the host.

---

<a id="player-detection"></a>
## Player Detection

<a id="player-detection-methods"></a>
### Methods

<a id="player-detection-methods-canseeplayer"></a>
#### CanSeePlayer

Performs a line of sight check for players in a specific direction. Uses raycasting
 to ensure no obstacles block the view. Checks both players and their owned units
 (like SnakeBroskin's grenade hologram).

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Direction to check (-1 for left, 1 for right).
- **xRange** (`float`): Maximum horizontal distance for line of sight.
- **yRange** (`float`): Maximum vertical distance for line of sight.
- **seenPlayerNum** (`out int`): Output parameter for the player number if seen.

**Returns:**
- True if a player is visible in the specified direction; otherwise, false.

---

<a id="player-detection-methods-canseeplayer"></a>
#### CanSeePlayer

Line of sight check with both X and Y direction constraints. Most restrictive
 visibility check that requires the target to be in the correct quadrant and have an
 unobstructed line of sight.

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Horizontal direction (-1 for left, 1 for right).
- **yDirection** (`int`): Vertical direction (-1 for down, 1 for up).
- **xRange** (`float`): Maximum horizontal distance for line of sight.
- **yRange** (`float`): Maximum vertical distance for line of sight.
- **seenPlayerNum** (`out int`): Output parameter for the player number if seen.

**Returns:**
- True if a player is visible in the specified quadrant; otherwise, false.

---

<a id="player-detection-methods-canseeplayer"></a>
#### CanSeePlayer

Checks if a specific player is visible from a given position. Uses raycasting to
 verify line of sight is not blocked by terrain or obstacles. Considers stealth mode
 - returns false if the player is in stealth.

**Parameters:**
- **lookForPlayerNum** (`int`): The specific player number to look for.
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.

**Returns:**
- True if the specified player is visible and not in stealth; otherwise, false.

---

<a id="player-detection-methods-canseeplayer"></a>
#### CanSeePlayer

Omnidirectional line of sight check for any player within range. Checks all living
 players and their units for visibility without direction constraints. Respects
 stealth mode and uses raycasting for obstacle detection.

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xRange** (`float`): Maximum horizontal distance for line of sight.
- **yRange** (`float`): Maximum vertical distance for line of sight.
- **seenPlayerNum** (`out int`): Output parameter for the nearest visible player number.

**Returns:**
- True if any player is visible within range; otherwise, false.

---

<a id="player-detection-methods-getactualnearestplayer"></a>
#### GetActualNearestPlayer

Finds the truly nearest player using combined X and Y distance. More accurate than
 GetNearestPlayer for finding the closest player as it uses actual distance rather
 than treating X and Y separately.

**Parameters:**
- **x** (`float`): X coordinate to search from.
- **y** (`float`): Y coordinate to search from.
- **xRange** (`float`): Maximum horizontal distance to search.
- **yRange** (`float`): Maximum vertical distance to search.

**Returns:**
- Player index (0-3) of nearest player or -1 if none in range.

---

<a id="player-detection-methods-getnearestplayer"></a>
#### GetNearestPlayer

Finds the nearest player within a specified rectangular range. Returns the player
 index of the closest player within the range or -1 if no players are found. Uses
 Manhattan distance for range checking.

**Parameters:**
- **x** (`float`): X coordinate to search from.
- **y** (`float`): Y coordinate to search from.
- **xRange** (`float`): Maximum horizontal distance to search.
- **yRange** (`float`): Maximum vertical distance to search.

**Returns:**
- Player index (0-3) of nearest player or -1 if none in range.

---

<a id="player-detection-methods-getnearestplayer"></a>
#### GetNearestPlayer

Finds the nearest player within range and updates the current nearest reference.
 Returns true if a closer player was found than the current nearest. Used for
 iterative searches to find the closest among multiple candidates.

**Parameters:**
- **x** (`float`): X coordinate to search from.
- **y** (`float`): Y coordinate to search from.
- **xRange** (`float`): Maximum horizontal distance to search.
- **yRange** (`float`): Maximum vertical distance to search.
- **currentNearest** (`out int`): Reference to current nearest player, updated if closer found.

**Returns:**
- True if a closer player was found; otherwise, false.

---

<a id="player-detection-methods-getnearestplayerpos"></a>
#### GetNearestPlayerPos

Finds the position of the nearest living player to the specified coordinates.
 Returns the player's position as a Vector3 or a far-away position (1000, 1000, 0) if
 no players are alive.

**Parameters:**
- **x** (`float`): X coordinate to search from.
- **y** (`float`): Y coordinate to search from.

**Returns:**
- Vector3 position of the nearest player or (1000, 1000, 0) if none found.

---

<a id="player-detection-methods-getnearestplayerpos"></a>
#### GetNearestPlayerPos

Finds the position of the nearest living player and returns their player number.
 Uses squared distance for efficiency and updates the playerNum reference with the
 nearest player's index.

**Parameters:**
- **x** (`float`): X coordinate to search from.
- **y** (`float`): Y coordinate to search from.
- **playerNum** (`out int`): Output parameter for the nearest player's number.

**Returns:**
- Vector3 position of the nearest player or (1000, 1000, 0) if none found.

---

<a id="player-detection-methods-getplayerpos"></a>
#### GetPlayerPos

Gets the position of a specific player through reference parameters. If the player
 doesn't exist or isn't alive, returns (-1000, -1000) as an invalid position marker.

**Parameters:**
- **playerNum** (`int`): The player number to get position for.
- **xPos** (`out float`): Output parameter that receives the player's X position.
- **yPos** (`out float`): Output parameter that receives the player's Y position.

---

<a id="player-detection-methods-getplayerpos"></a>
#### GetPlayerPos

Gets the position of a specific player as a Vector3. Returns the player's current
 position or (-1000, -1000, 0) if the player doesn't exist or isn't alive.

**Parameters:**
- **playerNum** (`int`): The player number to get position for.

**Returns:**
- Vector3 position of the player or (-1000, -1000, 0) if invalid.

---

<a id="player-detection-methods-getplayerposition"></a>
#### GetPlayerPosition

Gets the position of a specific player as a Vector3. Returns the player's current
 world position or Vector3.zero if the player doesn't exist or has no character
 instance.

**Parameters:**
- **playerNum** (`int`): The player number to get position for.

**Returns:**
- Vector3 position of the player or Vector3.zero if invalid.

---

<a id="player-detection-methods-getplayertransform"></a>
#### GetPlayerTransform

Gets the Transform component of a specific player's character. Returns null if the
 player doesn't exist, isn't playing, or has no character instance.

**Parameters:**
- **playerNum** (`int`): The player number to get the transform for.

**Returns:**
- The player's character Transform or null if unavailable.

---

<a id="player-detection-methods-getrandomplayerplaying"></a>
#### GetRandomPlayerPlaying

Gets the player number of a random living player. Useful for AI that needs to target
 a random player rather than the nearest one. Returns -1 if no players are alive.

**Returns:**
- Player number (0-3) of a random living player or -1 if none.

---

<a id="player-detection-methods-getrandomplayerpos"></a>
#### GetRandomPlayerPos

Gets the position of a random living player through reference parameters. Randomly
 selects from all alive players and returns their position and player number. Returns
 false if no players are alive.

**Parameters:**
- **xPos** (`out float`): Output parameter for the selected player's X position.
- **yPos** (`out float`): Output parameter for the selected player's Y position.
- **playerNum** (`out int`): Output parameter for the selected player's number.

**Returns:**
- True if a living player was found; otherwise, false.

---

<a id="player-detection-methods-getrandomplayerpos"></a>
#### GetRandomPlayerPos

Gets the position of a random living player as a Vector3. Returns a far-away
 position (1000, 1000, 0) if no players are alive. Used for AI targeting when any
 player target is acceptable.

**Returns:**
- Vector3 position of a random living player or (1000, 1000, 0) if none.

---

<a id="player-detection-methods-isanotherplayernearby"></a>
#### IsAnotherPlayerNearby

Checks if any player other than the specified player is within range. Used for co-op
 mechanics, friendly fire detection, and ensuring players don't interact with their
 own detection zones.

**Parameters:**
- **currentPlayerNum** (`int`): Player number to exclude from the search.
- **x** (`float`): X coordinate to search from.
- **y** (`float`): Y coordinate to search from.
- **xRange** (`float`): Maximum horizontal distance to search.
- **yRange** (`float`): Maximum vertical distance to search.

**Returns:**
- True if another player is found within range; otherwise, false.

---

<a id="player-detection-methods-isplayernearby"></a>
#### IsPlayerNearby

Checks if any player is within the specified range and returns their position.
 Updates reference parameters with the nearest player's coordinates and player
 number. Used for AI targeting and interaction systems.

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xRange** (`float`): Horizontal detection range.
- **yRange** (`float`): Vertical detection range.
- **playerX** (`out float`): Output parameter for found player's X position.
- **playerY** (`out float`): Output parameter for found player's Y position.
- **seenPlayer** (`out int`): Output parameter for found player's number.

**Returns:**
- True if a player is found within range; otherwise, false.

---

<a id="player-detection-methods-isplayernearby"></a>
#### IsPlayerNearby

Directional player detection that checks for players in a specific direction. Only
 detects players in the direction specified by xDirection parameter and returns their
 position and player number through reference parameters.

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Direction to check (-1 for left, 1 for right).
- **xRange** (`float`): Horizontal detection range in the specified direction.
- **yRange** (`float`): Vertical detection range.
- **playerX** (`out float`): Output parameter for found player's X position.
- **playerY** (`out float`): Output parameter for found player's Y position.
- **seenPlayerNum** (`out int`): Output parameter for found player's number.

**Returns:**
- True if a player is found in the specified direction; otherwise, false.

---

<a id="player-detection-methods-isplayernearby"></a>
#### IsPlayerNearby

Basic proximity check to determine if any player is within the specified rectangular
 range. Simple boolean check without returning player information.

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xRange** (`float`): Horizontal detection range.
- **yRange** (`float`): Vertical detection range.

**Returns:**
- True if any player is within range; otherwise, false.

---

<a id="player-detection-methods-isplayernearby"></a>
#### IsPlayerNearby

Directional proximity check that only detects players in the specified direction.
 Used for directional attacks, line of sight checks, and facing-dependent
 interactions.

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Direction to check (-1 for left, 1 for right).
- **xRange** (`float`): Horizontal detection range in the specified direction.
- **yRange** (`float`): Vertical detection range.

**Returns:**
- True if a player is found in the specified direction; otherwise, false.

---

<a id="player-detection-methods-isplayernearby"></a>
#### IsPlayerNearby

Directional player detection that finds players in a specific direction and returns
 their player number. Only detects players whose position relative to the check point
 matches the specified direction.

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Direction to check (-1 for left, 1 for right).
- **xRange** (`float`): Horizontal detection range in the specified direction.
- **yRange** (`float`): Vertical detection range.
- **seenPlayerNum** (`out int`): Output parameter for found player's number.

**Returns:**
- True if a player is found in the specified direction; otherwise, false.

---

<a id="player-detection-methods-isplayernearby"></a>
#### IsPlayerNearby

Checks if a specific player is nearby in a given direction and returns their
 position. Updates the xRange parameter and target position references if the player
 is found within the directional constraints.

**Parameters:**
- **playerNum** (`int`): The specific player number to check for.
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Direction to check (-1 for left, 1 for right).
- **xRange** (`out float`): Reference to horizontal range, updated based on player distance.
- **yRange** (`float`): Vertical detection range.
- **targetX** (`out float`): Output parameter for the player's X position if found.
- **targetY** (`out float`): Output parameter for the player's Y position if found.

**Returns:**
- True if the specified player is found in range and direction; otherwise, false.

---

<a id="player-detection-methods-isplayernearby"></a>
#### IsPlayerNearby

Checks if a specific player is nearby with both X and Y direction constraints. Most
 restrictive proximity check that requires the player to be in the correct quadrant
 relative to the check position.

**Parameters:**
- **playerNum** (`int`): The specific player number to check for.
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Horizontal direction (-1 for left, 1 for right).
- **yDirection** (`int`): Vertical direction (-1 for down, 1 for up).
- **xRange** (`out float`): Reference to horizontal range, updated based on player distance.
- **yRange** (`float`): Vertical detection range.
- **targetX** (`out float`): Output parameter for the player's X position if found.
- **targetY** (`out float`): Output parameter for the player's Y position if found.

**Returns:**
- True if the player is found in the specified quadrant; otherwise, false.

---

<a id="player-detection-methods-isplayernearby"></a>
#### IsPlayerNearby

Checks if a specific player is within range without direction constraints. Updates
 the xRange parameter and returns the player's position through reference parameters
 if found.

**Parameters:**
- **playerNum** (`int`): The specific player number to check for.
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xRange** (`out float`): Reference to horizontal range, updated based on player distance.
- **yRange** (`float`): Vertical detection range.
- **targetX** (`out float`): Output parameter for the player's X position if found.
- **targetY** (`out float`): Output parameter for the player's Y position if found.

**Returns:**
- True if the specified player is within range; otherwise, false.

---

<a id="player-detection-methods-isplayerthisway"></a>
#### IsPlayerThisWay

Checks if a specific player is positioned in the given direction from a point. Used
 for directional AI decisions and determining relative player positions.

**Parameters:**
- **playerNum** (`int`): The player number to check.
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Direction to check (-1 for left, 1 for right).

**Returns:**
- True if the player is in the specified direction; otherwise, false.

---

<a id="player-detection-methods-isplayerthisway"></a>
#### IsPlayerThisWay

Checks if any player is positioned in the given direction from a point. Searches all
 playing players to find if any are in the specified direction. Used for AI
 directional awareness without caring which specific player.

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Direction to check (-1 for left, 1 for right).

**Returns:**
- True if any player is in the specified direction; otherwise, false.

---

<a id="player-detection-methods-isplayerthisway"></a>
#### IsPlayerThisWay

Checks if any player is in the given direction and returns the nearest one. Finds
 the closest player in the specified direction based on absolute X distance and
 updates the seenPlayerNum reference with their index.

**Parameters:**
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **xDirection** (`int`): Direction to check (-1 for left, 1 for right).
- **seenPlayerNum** (`out int`): Output parameter for the nearest player's number in that direction.

**Returns:**
- True if a player is found in the direction; otherwise, false.

---

<a id="player-detection-fields"></a>
### Fields

<a id="player-detection-fields-fragilelayer"></a>
#### fragileLayer

Layer mask for fragile/destructible terrain detection. Used to identify breakable
 surfaces that might affect spawn positions or require special handling during
 physics checks.

---

<a id="player-detection-fields-groundlayer"></a>
#### groundLayer

Layer mask for ground collision detection. Used in raycasting operations to detect
 solid ground for spawn position validation, line of sight checks, and movement
 calculations.

---

<a id="player-detection-fields-raycasthit"></a>
#### rayCastHit

Shared RaycastHit structure for physics queries. Reused across multiple raycast
 operations to avoid allocation overhead. Stores hit information from the most recent
 raycast operation.

---

<a id="rescue-system"></a>
## Rescue System

<a id="rescue-system-methods"></a>
### Methods

<a id="rescue-system-methods-checkrescuebros"></a>
#### CheckRescueBros

Checks for rescue bros within range of the specified position and initiates rescue
 if found. Handles the rescue animation, network RPC calls, and returns whether any
 rescue was initiated. Only the host processes the actual rescue logic.

**Parameters:**
- **playerNum** (`int`): The player number checking for rescues.
- **x** (`float`): X coordinate to check from.
- **y** (`float`): Y coordinate to check from.
- **range** (`float`): Range to check for rescue bros.

**Returns:**
- True if a rescue was initiated; otherwise, false.

---

<a id="rescue-system-methods-destroyrescuebrorpc"></a>
#### DestroyRescueBroRPC

RPC method to destroy a rescue bro across all clients. Handles null checks and
 ensures proper cleanup of the rescue bro game object to prevent orphaned references
 in multiplayer games.

**Parameters:**
- **rescueBro** (`RescueBro`): The RescueBro instance to destroy.

---

<a id="rescue-system-methods-mayirescuethisbro"></a>
#### MayIRescueThisBro

Server-side validation method for rescue attempts. Coordinates rescue operations
 across the network to ensure only one player can rescue a bro. Handles both
 character swapping and respawning scenarios based on game state.

**Parameters:**
- **playerNum** (`int`): The player number attempting the rescue.
- **rescueBro** (`RescueBro`): The RescueBro object being rescued.
- **ackRequest** (`Ack`): Network acknowledgment for the rescue request.

---

<a id="rescue-system-methods-respawnbro"></a>
#### RespawnBro

RPC method that respawns a dead player when their bro is rescued. Updates the death
 order to maintain consistency across the network and calls the player's RespawnBro
 method to create their new character at the rescue location.

**Parameters:**
- **rescuedPlayer** (`int`): The player number being respawned.
- **rescueBro** (`RescueBro`): The RescueBro that triggered the respawn.
- **latestDeathOrder** (`Int32[]`): Array tracking the order of player deaths.
- **ackResponse** (`Ack`): Network acknowledgment for the operation.

---

<a id="rescue-system-methods-swapbro"></a>
#### SwapBro

RPC method that performs character swapping when rescuing a bro while alive. Swaps
 the current character with the rescued bro type, maintaining the player's position
 and state. Updates death order tracking for consistency.

**Parameters:**
- **playerNum** (`int`): The player number performing the swap.
- **rescueBro** (`RescueBro`): The RescueBro being swapped to.
- **latestDeathOrder** (`Int32[]`): Array tracking the order of player deaths.
- **ackResponse** (`Ack`): Network acknowledgment for the operation.

---

<a id="rescue-system-fields"></a>
### Fields

<a id="rescue-system-fields-nextspawndoor"></a>
#### nextSpawnDoor

Array tracking the assigned spawn door for each player in Suicide Horde mode. Each
 player gets a specific mook door to spawn from, preventing spawn conflicts and
 providing visual indicators of where players will appear.

---

<a id="game-state-management"></a>
## Game State Management

<a id="game-state-management-methods"></a>
### Methods

<a id="game-state-management-methods-docountdown"></a>
#### DoCountDown

Coroutine that manages the pre-game countdown sequence. Handles different countdown
 behaviors for various game modes, displays countdown numbers and announcements,
 manages encouragement messages for struggling players, and triggers game start when
 countdown completes. Special handling for edit mode, test runs, and DeathMatch.

**Returns:**
- IEnumerator for coroutine execution.

---

<a id="game-state-management-methods-getcheckpointoffset"></a>
#### GetCheckPointOffset

Calculates the spawn offset for a player at a checkpoint based on their player
 number. Players 0-1 spawn 8 units apart, players 2-3 spawn 12 units apart, creating
 a staggered formation to prevent spawn overlapping.

**Parameters:**
- **playerNum** (`int`): The player number to get offset for.

**Returns:**
- Vector2 offset to apply to the checkpoint position.

---

<a id="game-state-management-methods-getcheckpointposition"></a>
#### GetCheckPointPosition

Calculates the final spawn position for a player at the current checkpoint. For
 airdrop spawns, positions the player high above the screen. For ground spawns,
 applies the player-specific offset to prevent overlapping.

**Parameters:**
- **playerNum** (`int`): The player number to get spawn position for.
- **spawnViaAirDrop** (`bool`): Whether the player should spawn via airdrop from above.

**Returns:**
- Vector3 world position where the player should spawn.

---

<a id="game-state-management-methods-getcurrentcheckpointid"></a>
#### GetCurrentCheckPointID

Gets the ID of the current checkpoint. Used to track progression through the level
 and determine respawn locations. Returns -1 if no checkpoint has been activated.

**Returns:**
- The current checkpoint ID or -1 if none set.

---

<a id="game-state-management-methods-notifybrosreleased"></a>
#### NotifyBrosReleased

RPC method that sets the BrosReleased flag to true. Used to synchronize the game
 start state across all players, indicating that players can begin moving and
 playing.

---

<a id="game-state-management-methods-numberofconnectedmachines"></a>
#### NumberOfConnectedMachines

Counts the number of remote machines connected to the game session. Iterates through
 all PIDs checking for non-local connections. Used for network game management and
 connection tracking.

**Returns:**
- The count of connected remote machines.

---

<a id="game-state-management-methods-playerdelay"></a>
#### PlayerDelay

Sets a delay timer for a specific player, preventing immediate actions after certain
 events. Uses the configured playerDelayTime from the HeroController instance to set
 the delay duration.

**Parameters:**
- **playerNum** (`int`): The player number to apply the delay to.

---

<a id="game-state-management-methods-registerhiddenexplosives"></a>
#### RegisterHiddenExplosives

Registers a hidden explosive object for tracking. Creates the hiddenExplosives list
 if it doesn't exist and adds the explosive to it. Used to manage triggered
 explosives that are revealed during gameplay.

**Parameters:**
- **hiddenExplosive** (`HiddenExplosives`): The HiddenExplosives instance to register.

---

<a id="game-state-management-methods-removehiddenexplosives"></a>
#### RemoveHiddenExplosives

Removes a hidden explosive from the tracking list. Called when an explosive is
 triggered or destroyed to clean up references.

**Parameters:**
- **hiddenExplosive** (`HiddenExplosives`): The HiddenExplosives instance to remove.

---

<a id="game-state-management-methods-requestcheckpointset"></a>
#### RequestCheckpointSet

Server-side RPC handler for checkpoint requests. Broadcasts the checkpoint update to
 all connected players to ensure everyone has the same checkpoint data. Only
 processed by the host/server.

**Parameters:**
- **checkPointPos** (`Vector2`): The world position of the checkpoint.
- **checkPointID** (`int`): The unique ID of the checkpoint.

---

<a id="game-state-management-methods-resetlosscounter"></a>
#### ResetLossCounter

Resets the game over countdown timer if all players are dead. Checks each player's
 death state and if all are dead with remaining time, resets the loss timer and stops
 any active fade effects. Prevents premature game over transitions.

---

<a id="game-state-management-methods-setcheckpoint"></a>
#### SetCheckPoint

Sets a new checkpoint position and ID. Updates the local checkpoint data and sends
 an RPC to the server to synchronize the checkpoint across all players. Primary
 public interface for checkpoint management.

**Parameters:**
- **checkPointPos** (`Vector2`): The world position of the new checkpoint.
- **checkPointID** (`int`): The unique ID of the checkpoint.

---

<a id="game-state-management-methods-setcheckpointinternal"></a>
#### SetCheckPointInternal

Internal method that actually updates the checkpoint data. Sets the checkpoint start
 position, ID, and resets the checkPointSet flag. Called via RPC to ensure all
 clients have synchronized checkpoint data.

**Parameters:**
- **checkPointPos** (`Vector2`): The world position of the checkpoint.
- **checkPointID** (`int`): The unique ID of the checkpoint.

---

<a id="game-state-management-properties"></a>
### Properties

<a id="game-state-management-properties-brosreleased"></a>
#### BrosReleased

Gets or sets whether the bros (players) have been released to start playing. When
 set to true by the host, sends an RPC to notify all other players. Network-aware
 property that synchronizes game start state across multiplayer sessions.

**Returns:**
- True if bros have been released; otherwise, false.

---

<a id="game-state-management-properties-iscountdownfinished"></a>
#### isCountdownFinished

Gets or sets whether the game countdown has completed. Used to track the pre-game
 countdown state and determine when players can begin playing.

**Returns:**
- True if the countdown is finished; otherwise, false.

---

<a id="game-state-management-fields"></a>
### Fields

<a id="game-state-management-fields-cameraholdafterlastherodeathtime"></a>
#### _cameraHoldAfterLastHeroDeathTime

Time in seconds to hold the camera position after the last hero dies. Prevents
 immediate camera transitions on death, giving players time to see what happened
 before respawn or game over.

---

<a id="game-state-management-fields-connectregistered"></a>
#### _connectRegistered

Indicates whether network connection event handlers have been registered. Prevents
 duplicate registration of OnDisconnect handlers which could cause multiple
 executions of cleanup code.

---

<a id="game-state-management-fields-curjoinmessageindex"></a>
#### _curJoinMessageIndex

Tracks the current index for cycling through join notification messages. Used to
 display varied messages when players join the game, preventing repetitive
 notifications.

---

<a id="game-state-management-fields-iscountdownfinished"></a>
#### _isCountdownFinished

Private backing field for the isCountdownFinished property. Tracks whether the
 pre-game countdown sequence has completed. Set to true when players can begin
 playing after the 3-2-1-GO countdown.

---

<a id="game-state-management-fields-allplayershavejoined"></a>
#### AllPlayersHaveJoined

Indicates whether all expected players have joined the game session. Used to delay
 game start or enable certain features only after everyone is ready. Set by join
 detection logic.

---

<a id="game-state-management-fields-broshavebeenreleased"></a>
#### brosHaveBeenReleased

Private backing field for the BrosReleased property. Indicates whether players have
 been released to start playing. Synchronized across network to ensure all players
 start simultaneously.

---

<a id="game-state-management-fields-checkpointset"></a>
#### checkPointSet

Indicates whether a checkpoint has been explicitly set this session. Used to
 differentiate between default spawn positions and player-activated checkpoints for
 spawn logic.

---

<a id="game-state-management-fields-checkpointstart"></a>
#### checkPointStart

World position of the current checkpoint spawn location. Default is (128, 196) which
 represents the typical level start position. Updated when players activate new
 checkpoints during gameplay.

---

<a id="game-state-management-fields-currentcheckpointid"></a>
#### currentCheckPointID

ID of the currently active checkpoint. Used to track level progression and determine
 respawn locations. Set to -1 when no checkpoint is active. Static to persist across
 scene transitions.

---

<a id="game-state-management-fields-explosivescounter"></a>
#### explosivesCounter

Timer for tracking explosive-related events. Used internally for managing timed
 explosive spawns, detonations, or cooldowns related to explosive game mechanics.

---

<a id="game-state-management-fields-faded"></a>
#### faded

Tracks whether the screen has faded to black. Used during game over sequences, level
 transitions, or cutscenes to manage visual state and prevent duplicate fade
 operations.

---

<a id="game-state-management-fields-finishedcounter"></a>
#### finishedCounter

Timer tracking time since level completion. Increments after level finish to manage
 post-completion sequences, delays before transitions, and ensure completion
 animations play fully.

---

<a id="game-state-management-fields-forceinvulnerability"></a>
#### forceInvulnerability

Debug flag that makes all players permanently invulnerable. Used for testing,
 debugging, or special game modes where players cannot be damaged. Accessed via debug
 key commands.

---

<a id="game-state-management-fields-forcespecificbro"></a>
#### forceSpecificBro

Forces all players to spawn as a specific hero type when set. Used for testing,
 special game modes, or themed levels. Set to HeroType.None for normal hero selection
 behavior.

---

<a id="game-state-management-fields-heroeshavebeenreleasedfromtransport"></a>
#### heroesHaveBeenReleasedFromTransport

Indicates whether heroes have been released from the initial transport sequence.
 Used to track if the opening helicopter drop or transport animation has completed
 and players can begin normal gameplay.

---

<a id="game-state-management-fields-idroppedoutthisround"></a>
#### IDroppedOutThisRound

Tracks whether the local player has dropped out during the current round. Used to
 manage rejoin behavior and prevent duplicate dropout processing. Reset at the start
 of each new round.

---

<a id="game-state-management-fields-losscountertime"></a>
#### lossCounterTime

Maximum time allowed after all players die before game over. Set to 0.5 seconds by
 default. Gives a brief window for revival mechanics or last-second saves before
 triggering the loss condition.

---

<a id="game-state-management-fields-losstimer"></a>
#### lossTimer

Countdown timer for game over when all players are dead. Starts at 0.5 seconds and
 counts down to trigger loss condition. Can be reset if players gain lives or special
 conditions are met.

---

<a id="game-state-management-fields-nextherotype"></a>
#### nextHeroType

Stores the next hero type to be spawned. Used for hero selection queueing and
 ensuring the correct hero spawns after death or level start. Hidden in inspector as
 it's managed programmatically.

---

<a id="game-state-management-fields-playerdelaytime"></a>
#### playerDelayTime

Default delay duration applied to players for various events. Set to 0.5 seconds.
 Used by PlayerDelay method to create consistent timing for player state transitions.

---

<a id="game-state-management-fields-suicidebrospawndelay"></a>
#### suicideBroSpawnDelay

Array of spawn delays for each player in Suicide Horde mode. Negative values create
 staggered spawn times: -2, -2.25, -2.5, -2.75 seconds. Prevents all players spawning
 simultaneously at doors.

---

<a id="game-state-management-fields-waitforallplayerstospawnbeforestarting"></a>
#### WaitForAllPlayersToSpawnBeforeStarting

When true, delays game start until all joined players have spawned their characters.
 Ensures synchronized starts in multiplayer. Hidden in inspector as it's typically
 set programmatically based on game mode.

---

<a id="game-flow-control"></a>
## Game Flow Control

<a id="game-flow-control-methods"></a>
### Methods

<a id="game-flow-control-methods-begingame"></a>
#### BeginGame

Coroutine that manages the game start sequence. Waits for all players to spawn, then
 either announces "GO!" immediately or starts a countdown based on GameModeController
 settings. Handles different spawn timing for various game modes.

**Returns:**
- IEnumerator for coroutine execution.

---

<a id="game-flow-control-methods-boostheroes"></a>
#### BoostHeroes

Applies a speed boost to all living player characters for the specified duration.
 Enhances movement and action speed, typically used for power-ups or special game
 events that accelerate gameplay.

**Parameters:**
- **time** (`float`): Duration in seconds for the hero speed boost.

---

<a id="game-flow-control-methods-canceltimebroboost"></a>
#### CancelTimeBroBoost

Immediately cancels any active time manipulation effects from Time Bro. Restores
 normal time flow by clearing boost timers and resetting time scale if Time Bro
 effects were active.

---

<a id="game-flow-control-methods-canspawn"></a>
#### CanSpawn

Checks if a player is eligible to spawn or respawn. Returns true only if the player
 exists, has lives remaining, and is currently dead. Used internally by respawn logic
 to determine spawn eligibility.

**Parameters:**
- **playerNum** (`int`): The player number to check spawn eligibility for.

**Returns:**
- True if the player can spawn; otherwise, false.

---

<a id="game-flow-control-methods-gobacktomainmenu"></a>
#### GoBackToMainMenu

Returns the game to the main menu. Performs cleanup operations including stopping
 Steam integration, clearing cutscene state, resetting time scale, and loading the
 MainMenu scene.

---

<a id="game-flow-control-methods-highfiveboost"></a>
#### HighFiveBoost

Activates high-five time dilation effect, slowing time to 50% speed for the
 specified duration. Creates a bullet-time effect that enhances the high-five moment
 between players.

**Parameters:**
- **time** (`float`): Duration in seconds for the time dilation effect.

---

<a id="game-flow-control-methods-isplayernearbyactivatedcheckpoint"></a>
#### IsPlayerNearbyActivatedCheckPoint

Checks if any player is near an activated checkpoint and returns the checkpoint
 data. Updates the position and airdrop flag references if a player is found near a
 checkpoint. Used for respawn location determination.

**Parameters:**
- **pos** (`out Vector2`): Reference parameter that receives the checkpoint position if found.
- **spawnViaAirdrop** (`out bool`): Reference parameter that indicates if spawn should be via airdrop.

**Returns:**
- True if a player is near an activated checkpoint; otherwise, false.

---

<a id="game-flow-control-methods-ondisconnect"></a>
#### OnDisconnect

Handles network disconnection events. Drops out all local players, displays a
 disconnection error notification to the user for 5 seconds, and prepares the game
 state for returning to the menu or reconnecting.

---

<a id="game-flow-control-methods-reducebrorespawndelay"></a>
#### ReduceBroRespawnDelay

Reduces the respawn delay timer by the specified time. Resets to 0.4 seconds if no
 heroes are dead, otherwise decrements the timer. Controls the pacing of automatic
 respawns.

**Parameters:**
- **t** (`float`): Time in seconds to reduce from the respawn delay.

---

<a id="game-flow-control-methods-runherorespawnlogic"></a>
#### RunHeroRespawnLogic

Executes complex respawn logic for a player based on game mode. Handles Campaign
 checkpoint respawns, DeathMatch spawn queue system, and SuicideHorde spawn doors.
 Checks lives, death status, and spawn conditions before respawning.

**Parameters:**
- **playerNum** (`int`): The player number to run respawn logic for.

---

<a id="game-flow-control-methods-setroundbegintimestamp"></a>
#### SetRoundBeginTimeStamp

Sets the synchronized timestamp for when the round should begin. Used in multiplayer
 to ensure all players start at the same time by setting a future timestamp for
 coordinated round starts.

**Parameters:**
- **timestamp** (`float`): The network time when the round should begin.

---

<a id="game-flow-control-methods-startcountdown"></a>
#### StartCountdown

Initiates the game countdown sequence. Cancels any delayed announcements and starts
 the countdown coroutine through the Announcer system. Called to begin the pre-game
 countdown before releasing players.

---

<a id="game-flow-control-methods-syncrespawnqueue"></a>
#### SyncRespawnQueue

Synchronizes the deathmatch respawn queue from the network host. Converts the array
 to a list for local spawn order management in deathmatch games.

**Parameters:**
- **_deathmatchSpawnQueue** (`Int32[]`): Array of player numbers in spawn order.

---

<a id="game-flow-control-methods-timebroboost"></a>
#### TimeBroBoost

Activates Time Bro's time manipulation ability, slowing time to 35% speed for the
 specified duration. More extreme time dilation than high-five, specific to the Time
 Bro character's special ability.

**Parameters:**
- **time** (`float`): Duration in seconds for the time manipulation effect.

---

<a id="game-flow-control-methods-timebroboostheroes"></a>
#### TimeBroBoostHeroes

Applies Time Bro's time boost effect to all living heroes for the specified
 duration. Gives all players enhanced abilities similar to Time Bro's powers, used
 for special cooperative moments.

**Parameters:**
- **time** (`float`): Duration in seconds for the Time Bro boost effect.

---

<a id="game-flow-control-fields"></a>
### Fields

<a id="game-flow-control-fields-alldead"></a>
#### allDead

Tracks whether all players are currently dead. Used to trigger game over sequences,
 manage respawn timing, and control camera behavior when no living players remain.

---

<a id="game-flow-control-fields-beginroundattimestamp"></a>
#### beginRoundAtTimeStamp

Network timestamp for synchronized round start. Stores the exact time when all
 players should begin the round, ensuring multiplayer synchronization across
 different network latencies.

---

<a id="game-flow-control-fields-brorespawndelay"></a>
#### broRespawnDelay

Minimum delay between automatic respawn attempts. Set to 0.4 seconds to prevent
 respawn spam and ensure death animations complete before new spawn attempts begin.

---

<a id="game-flow-control-fields-inputdelay"></a>
#### inputDelay

Delay in seconds before player input is processed after spawning. Set to 0.25
 seconds by default. Prevents accidental inputs during spawn animations and ensures
 players have time to orient themselves.

---

<a id="game-flow-control-fields-roundhasbegun"></a>
#### RoundHasBegun

Tracks whether the current round has officially started. Set to true when the
 synchronized start time is reached or countdown completes. Controls game flow state
 transitions.

---

<a id="game-flow-control-fields-timestampset"></a>
#### timeStampSet

Indicates whether the round begin timestamp has been set. Prevents multiple
 timestamp assignments and ensures the round starts at the designated time across all
 clients.

---

<a id="game-flow-control-fields-waitforplayerstimeout"></a>
#### waitForPlayersTimeout

Timeout duration for waiting for all players to join or spawn. Prevents infinite
 waiting if a player fails to connect or load. Game proceeds when timeout expires
 regardless of missing players.

---

<a id="camera-system"></a>
## Camera System

<a id="camera-system-methods"></a>
### Methods

<a id="camera-system-methods-addtemporaryplayertarget"></a>
#### AddTemporaryPlayerTarget

RPC method that adds a temporary follow target for a specific player's camera. Used
 for cutscenes or special camera focus events where the camera needs to track
 something other than the player character temporarily.

**Parameters:**
- **playerNum** (`int`): The player number whose camera should follow the target.
- **target** (`Transform`): The transform for the camera to follow.

---

<a id="camera-system-methods-addtoextents"></a>
#### AddToExtents

Adds a position to the camera view extents calculation. Updates the minimum and
 maximum X/Y bounds by reference to include the given position. Used internally for
 calculating camera bounds that encompass all relevant targets.

**Parameters:**
- **pos** (`Vector3`): The position to include in the extents.
- **minX** (`out float`): Reference to minimum X bound, updated if pos.x is smaller.
- **maxX** (`out float`): Reference to maximum X bound, updated if pos.x is larger.
- **minY** (`out float`): Reference to minimum Y bound, updated if pos.y is smaller.
- **maxY** (`out float`): Reference to maximum Y bound, updated if pos.y is larger.

---

<a id="camera-system-methods-canfollow"></a>
#### CanFollow

Determines if a position can be followed by the camera while keeping it within
 screen bounds. Calculates whether including this position would push the camera view
 beyond acceptable limits with the specified buffer.

**Parameters:**
- **otherPosition** (`Vector3`): The position to check for followability.
- **minX** (`float`): Current minimum X bound of the camera.
- **maxX** (`float`): Current maximum X bound of the camera.
- **minY** (`float`): Current minimum Y bound of the camera.
- **maxY** (`float`): Current maximum Y bound of the camera.
- **requiredBuffer** (`float`): Buffer distance from screen edges (default 24).

**Returns:**
- True if the position can be followed within bounds; otherwise, false.

---

<a id="camera-system-methods-canlookforreposition"></a>
#### CanLookForReposition

Determines if the camera can look for repositioning opportunities. Returns false if
 controlled by trigger actions, in ExplosionRun mode, within reposition delay
 cooldown, or if any player has a temporary camera target. Sets a 0.6 second cooldown
 when conditions aren't met.

**Returns:**
- True if camera repositioning is allowed; otherwise, false.

---

<a id="camera-system-methods-getgetfollowposition"></a>
#### GetGetFollowPosition

Calculates the optimal camera follow position based on all active players, extra
 targets, and game state. This complex method handles multiple scenarios including
 death cam, race mode, helicopter sequences, and ensures all important elements stay
 in view. Updates the position parameter by reference.

**Parameters:**
- **pos** (`out Vector3`): Reference parameter that receives the calculated follow position.

**Returns:**
- True if a valid follow position was calculated; otherwise, false.

---

<a id="camera-system-methods-removetemporaryplayertarget"></a>
#### RemoveTemporaryPlayerTarget

RPC method that removes the temporary follow target for a player's camera, returning
 it to normal player following behavior. Called when special camera events end.

**Parameters:**
- **playerNum** (`int`): The player number to remove the temporary target from.

---

<a id="camera-system-methods-stopfollowing"></a>
#### StopFollowing

Removes a transform from the extra camera follow positions list. Called when an
 object no longer needs camera attention, such as when it's destroyed or becomes
 irrelevant.

**Parameters:**
- **trans** (`Transform`): The transform to stop following.

---

<a id="camera-system-methods-tryfollow"></a>
#### TryFollow

Adds a transform to the list of extra camera follow positions if not already
 present. Used for dynamic camera targets like important game objects or NPCs that
 the camera should include in its view calculations.

**Parameters:**
- **trans** (`Transform`): The transform to add to camera following.

---

<a id="camera-system-fields"></a>
### Fields

<a id="camera-system-fields-followingpreferredplayer"></a>
#### followingPreferredPlayer

Player number that the camera should prefer to follow. Set to -1 for no preference.
 Used to bias camera positioning toward specific players during gameplay or
 cutscenes.

---

<a id="camera-system-fields-lastcamerafollowpos"></a>
#### lastCameraFollowPos

Stores the last calculated camera follow position. Used for smooth camera
 interpolation and to track camera movement history. Updated each frame when
 calculating new follow positions.

---

<a id="camera-system-fields-lastfollowtimeswitch"></a>
#### lastFollowTimeSwitch

Timestamp of the last camera follow target switch. Used to prevent rapid camera
 target changes and ensure smooth transitions between follow targets.

---

<a id="camera-system-fields-lastfollowtimeswitchback"></a>
#### lastFollowTimeSwitchBack

Timestamp of the last switch back to default camera following. Tracks when the
 camera returned from following special targets to prevent oscillation between
 targets.

---

<a id="camera-system-fields-repositiondelay"></a>
#### repositionDelay

Cooldown timer for camera repositioning attempts. Prevents rapid camera adjustments
 by enforcing a minimum delay between reposition checks. Set when repositioning is
 blocked to create smoother camera behavior.

---

<a id="camera-system-fields-timesincefinish"></a>
#### timeSinceFinish

Time elapsed since level completion. Used for post-level timing, delayed
 transitions, and ensuring completion sequences play out fully before moving to next
 level.

---

<a id="camera-system-fields-wasfollowingextra"></a>
#### wasFollowingExtra

Tracks whether the camera was previously following extra targets beyond players.
 Used to detect state changes in camera following behavior and manage transitions
 between following players only versus including additional targets.

---

<a id="uihud-system"></a>
## UI/HUD System

<a id="uihud-system-methods"></a>
### Methods

<a id="uihud-system-methods-disablehud"></a>
#### DisableHud

Disables the HUD display for all players. Loops through all player slots and calls
 DisableHud on each player instance. Used during cutscenes or special game states
 where HUD should be hidden.

---

<a id="uihud-system-methods-enablehud"></a>
#### EnableHud

Enables the HUD display for all players. Loops through all player slots and calls
 EnableHud on each player instance. Used to restore HUD visibility after cutscenes or
 special events.

---

<a id="uihud-system-methods-flashavatar"></a>
#### FlashAvatar

Triggers a flashing effect on the player's avatar for the specified duration. Used
 to draw attention to status changes, damage, or special events. The avatar will
 flash for the given time period.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar should flash.
- **time** (`float`): Duration in seconds for the flash effect.
- **primaryAvatar** (`bool`): True to flash primary avatar; false for secondary.

---

<a id="uihud-system-methods-getavatarmaterial"></a>
#### GetAvatarMaterial

Retrieves the avatar material associated with a specific hero type. Each hero can
 have a unique avatar material for special visual effects in the HUD. Returns null if
 no custom material exists for the hero type.

**Parameters:**
- **heroType** (`HeroType`): The hero type to get avatar material for.

**Returns:**
- The avatar Material for the hero type or null if not found.

---

<a id="uihud-system-methods-mustshowhuds"></a>
#### MustShowHuds

Returns whether HUDs must be shown based on the global mustShowHUDS flag. Simple
 accessor for the HUD visibility state used by various game systems.

**Returns:**
- True if HUDs must be shown; otherwise, false.

---

<a id="uihud-system-methods-setavatarangry"></a>
#### SetAvatarAngry

Sets the player's avatar to the angry expression state. Updates the HUD avatar
 display to show an aggressive face, typically during combat or special actions. Can
 target either primary or secondary avatar displays.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar to update.
- **primaryAvatar** (`bool`): True to update primary avatar; false for secondary.

---

<a id="uihud-system-methods-setavatarbouncedown"></a>
#### SetAvatarBounceDown

Triggers a downward bounce animation on the player's avatar. Creates a visual
 feedback effect where the avatar appears to compress or bounce downward, often used
 for impact or landing effects.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar should bounce down.
- **primaryAvatar** (`bool`): True to bounce primary avatar; false for secondary.

---

<a id="uihud-system-methods-setavatarbounceup"></a>
#### SetAvatarBounceUp

Triggers an upward bounce animation on the player's avatar. Creates a visual
 feedback effect where the avatar appears to stretch or bounce upward, often used for
 jump or spring effects.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar should bounce up.
- **primaryAvatar** (`bool`): True to bounce primary avatar; false for secondary.

---

<a id="uihud-system-methods-setavatarcalm"></a>
#### SetAvatarCalm

Sets the player's avatar to the calm expression state. Updates the HUD avatar
 display to show the normal, non-angry face for the specified player. Can target
 either primary or secondary avatar displays.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar to update.
- **primaryAvatar** (`bool`): True to update primary avatar; false for secondary.

---

<a id="uihud-system-methods-setavatardead"></a>
#### SetAvatarDead

Sets the player's avatar to the dead state. Updates the HUD to show the death
 animation or static dead frame, indicating the player has died. Can target either
 primary or secondary avatar displays.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar to mark as dead.
- **primaryAvatar** (`bool`): True to update primary avatar; false for secondary.

---

<a id="uihud-system-methods-setavatarfire"></a>
#### SetAvatarFire

Sets the player's avatar to display fire animation. Shows the avatar with flames,
 typically used when the player is on fire or using fire-based abilities. Can target
 either primary or secondary avatar displays.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar to set on fire.
- **primaryAvatar** (`bool`): True to update primary avatar; false for secondary.

---

<a id="uihud-system-methods-setavatarfireframe"></a>
#### SetAvatarFireFrame

Sets a specific frame of the fire animation for the player's avatar. Allows precise
 control over which frame of the burning animation is displayed, useful for
 synchronized effects.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar fire frame to set.
- **frame** (`int`): The specific animation frame number to display.

---

<a id="uihud-system-methods-setavatarframe"></a>
#### SetAvatarFrame

Internal method to set a specific animation frame for the player's avatar. Provides
 low-level control over avatar animation state for custom effects or specific
 animation requirements.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar frame to set.
- **avatarFrame** (`int`): The specific frame number to display.

---

<a id="uihud-system-methods-setavatarmaterial"></a>
#### SetAvatarMaterial

Sets a custom material for the player's avatar display. Allows special visual
 effects by replacing the avatar's rendering material, such as for power-ups or
 status effects.

**Parameters:**
- **playerNum** (`int`): The player number whose avatar material to change.
- **material** (`Material`): The Material to apply to the avatar.

---

<a id="uihud-system-methods-showhuds"></a>
#### ShowHuds

Shows all player HUD displays if mustShowHUDS flag is true. Iterates through all
 players and calls Show() on each HUD component to make health, ammo, and lives
 visible.

---

<a id="uihud-system-methods-switchavatarmaterial"></a>
#### SwitchAvatarMaterial

Switches a sprite's material to match the specified hero type's avatar material.
 Retrieves the appropriate material and applies it to the sprite if available.
 Returns whether the switch was successful.

**Parameters:**
- **sprite** (`SpriteSM`): The SpriteSM to update with new material.
- **heroType** (`HeroType`): The hero type whose avatar material to use.

**Returns:**
- True if material was found and applied; otherwise, false.

---

<a id="uihud-system-fields"></a>
### Fields

<a id="uihud-system-fields-blankavatar"></a>
#### blankAvatar

Material used as a placeholder avatar when no hero-specific avatar is available.
 Displayed in the HUD before a hero is selected or as a fallback for missing avatar
 materials.

---

<a id="uihud-system-fields-doublebrosevenavatarcount"></a>
#### doubleBroSevenAvatarCount

Tracks the current avatar index for Double Bro Seven. Used to cycle through
 available avatar textures, providing visual variety for this character's HUD
 representation.

---

<a id="uihud-system-fields-infobarcolor"></a>
#### infoBarColor

Color used for the info bar display during countdown and announcements. Default is
 black. Can be customized per level or game mode to match the visual theme.

---

<a id="uihud-system-fields-mustshowhuds"></a>
#### mustShowHUDS

Global flag controlling HUD visibility. When true, all player HUDs must be shown.
 Used to force HUD display during gameplay and hide during cutscenes or menus.

---

<a id="uihud-system-fields-texturedoublebrosevenavatars"></a>
#### textureDoubleBroSevenAvatars

Array of avatar textures specifically for the Double Bro Seven character. Supports
 multiple avatar variations for this unique hero type that can cycle through
 different appearances.

---

<a id="serialization"></a>
## Serialization

<a id="serialization-methods"></a>
### Methods

<a id="serialization-methods-deserializeforjoin"></a>
#### DeserializeForJoin

Deserializes player data received during network join. Unpacks and updates the local
 arrays for playing status, controller IDs, and PIDs from the received stream data.

**Parameters:**
- **stream** (`UnityStream`): The UnityStream containing serialized player data.

---

<a id="serialization-methods-onafterdeserialize"></a>
#### OnAfterDeserialize

Unity deserialization callback that rebuilds the hero data dictionary from the
 serialized list. Handles duplicate keys by incrementing enum values to ensure data
 integrity. Part of the ISerializationCallbackReceiver interface.

---

<a id="serialization-methods-onbeforeserialize"></a>
#### OnBeforeSerialize

Unity serialization callback that converts the internal hero data dictionary to a
 serializable list format. Part of the ISerializationCallbackReceiver interface
 implementation for saving game state.

---

<a id="serialization-methods-packstate"></a>
#### PackState

Packs the HeroController's network state for synchronization. Includes checkpoint
 position, bros released status, round timestamps, and checkpoint ID. Overrides base
 class to add hero-specific state data.

**Parameters:**
- **stream** (`UnityStream`): The UnityStream to pack state into.

**Returns:**
- The stream with packed state data.

---

<a id="serialization-methods-serializeforjoin"></a>
#### SerializeForJoin

Serializes essential player data for network join operations. Packs the playing
 status, controller IDs, and network PIDs into the stream for transmission to joining
 players.

**Parameters:**
- **stream** (`UnityStream`): The UnityStream to serialize data into.

---

<a id="serialization-methods-unpackstate"></a>
#### UnpackState

Unpacks network state data to synchronize the HeroController. Restores checkpoint
 position, bros released status, timestamps, and checkpoint ID from the stream.
 Ensures proper state synchronization across the network.

**Parameters:**
- **stream** (`UnityStream`): The UnityStream containing packed state data.

**Returns:**
- The stream after unpacking.

---

<a id="testingdebug"></a>
## Testing/Debug

<a id="testingdebug-methods"></a>
### Methods

<a id="testingdebug-methods-debugdraw"></a>
#### DebugDraw

Comprehensive debug GUI display showing detailed player and game state information.
 Displays camera positions, player data tables including controllers, PIDs, playing
 status, hero states, positions, bot brain settings, and following relationships.
 Includes interactive controls for bot brain configuration during debug sessions.

---

<a id="testingdebug-methods-findremoteplayertofollow"></a>
#### FindRemotePlayerToFollow

Finds a suitable remote player for bot brain following behavior. Prioritizes remote
 players over local ones, returning the first remote player found or the last local
 player if no remote players exist. Returns -1 if no suitable follow target is found.

**Parameters:**
- **player** (`Player`): The player looking for someone to follow.

**Returns:**
- The player index to follow or -1 if none found.

---

<a id="testingdebug-methods-settestinfo"></a>
#### SetTestInfo

Sets which hero type should always be chosen for testing purposes. Overrides normal
 hero selection to force a specific character for debugging and testing.

**Parameters:**
- **alwaysChoose** (`HeroType`): The HeroType to always select during testing.

---

<a id="testingdebug-methods-updatedebuginputs"></a>
#### UpdateDebugInputs

Processes debug keyboard inputs for development and testing. Handles force
 invulnerability (F8), force level finish (Ctrl+Shift+F9), HUD toggle (Ctrl+F12), and
 editor-only commands like speed boost and unlock clearing.

---

<a id="testingdebug-fields"></a>
### Fields

<a id="testingdebug-fields-alwayschoosehero"></a>
#### alwaysChooseHero

Forces all players to spawn as a specific hero type when set. Used for testing
 specific heroes or creating themed gameplay experiences. Set to HeroType.None for
 normal random/sequential hero selection.

---

<a id="inner-class-herodefinition"></a>
## Inner Class HeroDefinition

<a id="inner-class-herodefinition-fields"></a>
### Fields

<a id="inner-class-herodefinition-fields-avatar"></a>
#### avatar

Avatar material for the hero in the HeroDefinition. Used for HUD display to show the
 hero's face/portrait. Each hero has a unique avatar material for visual
 identification.

---

<a id="inner-class-herodefinition-fields-characterreference"></a>
#### characterReference

Reference to the hero character prefab in the HeroDefinition. Points to the
 TestVanDammeAnim asset that will be instantiated when this hero type is spawned.

---

<a id="inner-class-herodefinition-fields-name"></a>
#### name

Display name of the hero in the HeroDefinition data structure. Used for UI display,
 announcements, and hero selection screens. Part of the hero configuration system.

---

<a id="inner-class-herosetupkeypair"></a>
## Inner Class HeroSetupKeyPair

<a id="inner-class-herosetupkeypair-methods"></a>
### Methods

<a id="inner-class-herosetupkeypair-methods-getplayernums"></a>
#### GetPlayerNums

Gets all player numbers associated with a specific player ID. Iterates through all 4
 possible player slots and returns a list of player numbers where the PID matches.
 Used for finding which player slots belong to a specific connected player.

**Parameters:**
- **playerID** (`PID`): The player ID to search for.

**Returns:**
- List of player numbers (0-3) that match the given player ID.

---

<a id="inner-class-herosetupkeypair-fields"></a>
### Fields

<a id="inner-class-herosetupkeypair-fields-playerstodrop"></a>
#### _playersToDrop

Static list of player numbers flagged to be dropped from the game. Players are added
 to this list via FlagPlayerToDrop and are actually dropped during the next Update
 cycle. This deferred dropping prevents issues with immediate disconnection.

---

<a id="inner-class-herosetupkeypair-fields-data"></a>
#### data

The HeroDefinition data in the key-value pair structure. Contains the actual hero
 configuration including name, prefab reference, and avatar material for the
 associated HeroType.

---

<a id="inner-class-herosetupkeypair-fields-deathmatchspawnqueue"></a>
#### deathmatchSpawnQueue

Queue of player numbers waiting to spawn in deathmatch mode. When multiple players
 need to respawn and spawning is limited (e.g., helicopter capacity), this queue
 tracks the order. The host manages the queue and syncs it to other players via the
 SyncRespawnQueue RPC.

---

<a id="inner-class-herosetupkeypair-fields-enumname"></a>
#### enumName

The HeroType enum value in the key-value pair structure. Maps the enum to its
 corresponding HeroDefinition data for serialization and configuration management.

---

<a id="inner-class-herosetupkeypair-fields-heroalreadychosentypes"></a>
#### heroAlreadyChosenTypes

Static list tracking which hero types have already been selected during the current
 game session. Used to prevent duplicate hero selection when spawning new characters,
 ensuring variety. The list is trimmed when it grows too large relative to active
 players.

---

<a id="inner-class-herosetupkeypair-fields-herolist"></a>
#### heroList

Serializable list of hero setup data using the HeroSetupKeyPair inner class. This
 list is populated during OnBeforeSerialize from the internal _heroData dictionary
 and restored during OnAfterDeserialize. Used for Unity's serialization system to
 persist hero configuration data.

---

<a id="inner-class-herosetupkeypair-fields-playerdeathorder"></a>
#### playerDeathOrder

Tracks the order in which players died during the current game session. Used by the
 rescue system to determine which player should be revived when a rescue bro is
 collected. Earlier deaths get priority for revival. Synced across network.

---

<a id="rescue-system-section"></a>
## Rescue System Section

<a id="rescue-system-section-fields"></a>
### Fields

<a id="rescue-system-section-fields-hiddenexplosives"></a>
#### hiddenExplosives

Static list of all registered hidden explosives in the game. Hidden explosives
 register via RegisterHiddenExplosives and are removed via RemoveHiddenExplosives.
 List is cleared on Awake and OnDestroy. Used for managing special explosive objects.

---

<a id="rescue-system-section-fields-rescuebros"></a>
#### rescueBros

List of all active rescue bros in the current level. Rescue bros register themselves
 on Start and are removed when freed or destroyed. Used for proximity checks when
 players attempt to rescue bros and for finding the nearest rescue bro to players.

---

<a id="camera-system-section"></a>
## Camera System Section

<a id="camera-system-section-methods"></a>
### Methods

<a id="camera-system-section-methods-convertheroarraytointarray"></a>
#### ConvertHeroArrayToIntArray

Converts an array of HeroType enums to an array of integers for serialization. Uses
 Array.ConvertAll with a lambda to cast each HeroType to its integer value. Used when
 hero type data needs to be transmitted or stored as integers.

**Parameters:**
- **heroArray** (`HeroType[]`): The array of HeroType enums to convert.

**Returns:**
- Array of integers representing the hero types.

---

<a id="camera-system-section-methods-convertintarraytoheroarray"></a>
#### ConvertIntArrayToHeroArray

Converts an array of integers back to an array of HeroType enums after
 deserialization. Uses Array.ConvertAll with a lambda to cast each integer to
 HeroType. Reverse operation of ConvertHeroArrayToIntArray for restoring hero type
 data.

**Parameters:**
- **intArray** (`Int32[]`): The array of integers to convert.

**Returns:**
- Array of HeroType enums restored from the integers.

---

<a id="camera-system-section-fields"></a>
### Fields

<a id="camera-system-section-fields-extrafollowpositions"></a>
#### extraFollowPositions

Static list of additional transform positions for the camera to follow beyond player
 characters. Objects can register via TryFollow and unregister via StopFollowing.
 Camera system checks these positions when determining view bounds and focus area.

---
