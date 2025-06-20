# PolymorphicAI

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [InitialSetup](#unity-lifecycle--setup-methods-initialsetup)
    - [LateUpdate](#unity-lifecycle--setup-methods-lateupdate)
    - [SetDeltaTime](#unity-lifecycle--setup-methods-setdeltatime)
    - [UnitCanSetup](#unity-lifecycle--setup-methods-unitcansetup)
    - [Update](#unity-lifecycle--setup-methods-update)
  - [Fields](#unity-lifecycle--setup-fields)
    - [firstFrame](#unity-lifecycle--setup-fields-firstframe)
- [Position & Physics](#position--physics)
  - [Methods](#position--physics-methods)
    - [ForceFacingDirection](#position--physics-methods-forcefacingdirection)
    - [GetTargetPosition](#position--physics-methods-gettargetposition)
    - [GetTargetX](#position--physics-methods-gettargetx)
    - [GetTargetY](#position--physics-methods-gettargety)
  - [Properties](#position--physics-properties)
    - [FacingDirection](#position--physics-properties-facingdirection)
    - [UnitHalfWidth](#position--physics-properties-unithalfwidth)
  - [Fields](#position--physics-fields)
    - [blockOffset](#position--physics-fields-blockoffset)
    - [lastCollumn](#position--physics-fields-lastcollumn)
    - [lastRow](#position--physics-fields-lastrow)
    - [walkDirection](#position--physics-fields-walkdirection)
- [Character State & Effects](#character-state--effects)
  - [Methods](#character-state--effects-methods)
    - [AddLaughAction](#character-state--effects-methods-addlaughaction)
    - [GetActionGridPoint](#character-state--effects-methods-getactiongridpoint)
    - [GetActionType](#character-state--effects-methods-getactiontype)
    - [HideInGrass](#character-state--effects-methods-hideingrass)
    - [JumpOutOfHiding](#character-state--effects-methods-jumpoutofhiding)
    - [Panic](#character-state--effects-methods-panic)
    - [StopBeingBlind](#character-state--effects-methods-stopbeingblind)
    - [StopPanicking](#character-state--effects-methods-stoppanicking)
  - [Properties](#character-state--effects-properties)
    - [CurrentAction](#character-state--effects-properties-currentaction)
    - [ReadyToThink](#character-state--effects-properties-readytothink)
  - [Fields](#character-state--effects-fields)
    - [attackTime](#character-state--effects-fields-attacktime)
    - [delayBetweenFiring](#character-state--effects-fields-delaybetweenfiring)
    - [sightDelay](#character-state--effects-fields-sightdelay)
- [Environmental Interaction](#environmental-interaction)
  - [Methods](#environmental-interaction-methods)
    - [CheckJumpOverStep](#environmental-interaction-methods-checkjumpoverstep)
    - [FetchObject](#environmental-interaction-methods-fetchobject)
    - [GetNewGridPoint](#environmental-interaction-methods-getnewgridpoint)
    - [IsBlockedForward](#environmental-interaction-methods-isblockedforward)
    - [IsGridPointAvailable](#environmental-interaction-methods-isgridpointavailable)
    - [RandomFurthestGridPoint](#environmental-interaction-methods-randomfurthestgridpoint)
    - [SetupAvailableGridPoints](#environmental-interaction-methods-setupavailablegridpoints)
  - [Fields](#environmental-interaction-fields)
    - [availableGridPoints](#environmental-interaction-fields-availablegridpoints)
    - [patrolBlocksRadius](#environmental-interaction-fields-patrolblocksradius)
    - [willClimbThroughVents](#environmental-interaction-fields-willclimbthroughvents)
- [AI Awareness](#ai-awareness)
  - [Methods](#ai-awareness-methods)
    - [Alert](#ai-awareness-methods-alert)
    - [Attract](#ai-awareness-methods-attract)
    - [Blind](#ai-awareness-methods-blind)
    - [Blind](#ai-awareness-methods-blind)
    - [CanSeeEnemyThisWay](#ai-awareness-methods-canseeenemythisway)
    - [FaceDirectionWhileAlerted](#ai-awareness-methods-facedirectionwhilealerted)
    - [ForceFullyAlert](#ai-awareness-methods-forcefullyalert)
    - [ForgetPlayer](#ai-awareness-methods-forgetplayer)
    - [FullyAlert](#ai-awareness-methods-fullyalert)
    - [GetPlayerRange](#ai-awareness-methods-getplayerrange)
    - [GetSeenPlayerNum](#ai-awareness-methods-getseenplayernum)
    - [GreetPlayer](#ai-awareness-methods-greetplayer)
    - [HearSilencedSound](#ai-awareness-methods-hearsilencedsound)
    - [HearSound](#ai-awareness-methods-hearsound)
    - [HideSpeachBubbles](#ai-awareness-methods-hidespeachbubbles)
    - [IncrementLastAlertedTime](#ai-awareness-methods-incrementlastalertedtime)
    - [LaughAtPlayer](#ai-awareness-methods-laughatplayer)
    - [LookForEnemy](#ai-awareness-methods-lookforenemy)
    - [RestartExclamationBubble_Networked](#ai-awareness-methods-restartexclamationbubblenetworked)
    - [RestartQuestionBubble_Networked](#ai-awareness-methods-restartquestionbubblenetworked)
    - [ShowQuestionBubble](#ai-awareness-methods-showquestionbubble)
    - [TryForgetPlayer](#ai-awareness-methods-tryforgetplayer)
    - [TryLaughAtDeadPlayer](#ai-awareness-methods-trylaughatdeadplayer)
    - [TryLooseSightOfPlayer](#ai-awareness-methods-tryloosesightofplayer)
  - [Properties](#ai-awareness-properties)
    - [HasEverBeenAlerted](#ai-awareness-properties-haseverbeenalerted)
    - [LastAlertedTime](#ai-awareness-properties-lastalertedtime)
  - [Fields](#ai-awareness-fields)
    - [exclamationMark](#ai-awareness-fields-exclamationmark)
    - [hidingLookXRange](#ai-awareness-fields-hidinglookxrange)
    - [lastAlertedTime](#ai-awareness-fields-lastalertedtime)
    - [prevSeenPlayerNum](#ai-awareness-fields-prevseenplayernum)
    - [questionMark](#ai-awareness-fields-questionmark)
    - [seenEnemyNum](#ai-awareness-fields-seenenemynum)
    - [sightRangeX](#ai-awareness-fields-sightrangex)
    - [sightRangeY](#ai-awareness-fields-sightrangey)
    - [suspciousThinkCount](#ai-awareness-fields-suspciousthinkcount)
    - [thoughtsSincePlayerSeen](#ai-awareness-fields-thoughtssinceplayerseen)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [ActionQueueDoesntContainQuestionMark](#helper--utility-methods-actionqueuedoesntcontainquestionmark)
    - [ActionsContains](#helper--utility-methods-actionscontains)
    - [AddAction](#helper--utility-methods-addaction)
    - [AddAction](#helper--utility-methods-addaction)
    - [AddAction](#helper--utility-methods-addaction)
    - [AddAction](#helper--utility-methods-addaction)
    - [AddAction](#helper--utility-methods-addaction)
    - [AddAction](#helper--utility-methods-addaction)
    - [AddAction](#helper--utility-methods-addaction)
    - [AddAction](#helper--utility-methods-addaction)
    - [AddAction](#helper--utility-methods-addaction)
    - [BecomeAlert](#helper--utility-methods-becomealert)
    - [CheckActionQueue](#helper--utility-methods-checkactionqueue)
    - [ClearActionQueue](#helper--utility-methods-clearactionqueue)
    - [DebugShowActionQueue](#helper--utility-methods-debugshowactionqueue)
    - [DebugShowInput](#helper--utility-methods-debugshowinput)
    - [DelayedDeath](#helper--utility-methods-delayeddeath)
    - [Deserialize](#helper--utility-methods-deserialize)
    - [FinishResurrecting](#helper--utility-methods-finishresurrecting)
    - [FollowPath](#helper--utility-methods-followpath)
    - [ForceClimbing](#helper--utility-methods-forceclimbing)
    - [GetSatanPattern](#helper--utility-methods-getsatanpattern)
    - [HasPathAgent](#helper--utility-methods-haspathagent)
    - [IsAtActionGridpoint](#helper--utility-methods-isatactiongridpoint)
    - [IsRevealed](#helper--utility-methods-isrevealed)
    - [Land](#helper--utility-methods-land)
    - [RunNormalAction](#helper--utility-methods-runnormalaction)
    - [RunQueue](#helper--utility-methods-runqueue)
    - [Serialize](#helper--utility-methods-serialize)
    - [SetRevealed](#helper--utility-methods-setrevealed)
    - [StopAllActions](#helper--utility-methods-stopallactions)
    - [StopStomping](#helper--utility-methods-stopstomping)
    - [Sync](#helper--utility-methods-sync)
    - [Think_Networked](#helper--utility-methods-thinknetworked)
  - [Fields](#helper--utility-fields)
    - [actionQueue](#helper--utility-fields-actionqueue)
    - [framesSinceSync](#helper--utility-fields-framessincesync)
    - [hasActionQueueChanged](#helper--utility-fields-hasactionqueuechanged)
    - [laughIndex](#helper--utility-fields-laughindex)
    - [mook](#helper--utility-fields-mook)
    - [pathAgent](#helper--utility-fields-pathagent)
    - [rayCastHit](#helper--utility-fields-raycasthit)
    - [repathCount](#helper--utility-fields-repathcount)
    - [t](#helper--utility-fields-t)
    - [timeOnSameSpot](#helper--utility-fields-timeonsamespot)
    - [timeStuckAgainstWall](#helper--utility-fields-timestuckagainstwall)
    - [unit](#helper--utility-fields-unit)
- [AI Decision Making](#ai-decision-making)
  - [Methods](#ai-decision-making-methods)
    - [DoAlertedThink](#ai-decision-making-methods-doalertedthink)
    - [DoAttractedThink](#ai-decision-making-methods-doattractedthink)
    - [DoHidingThink](#ai-decision-making-methods-dohidingthink)
    - [DoIdleThink](#ai-decision-making-methods-doidlethink)
    - [DoPanicThink](#ai-decision-making-methods-dopanicthink)
    - [DoSuspiciousThink](#ai-decision-making-methods-dosuspiciousthink)
    - [GetInput](#ai-decision-making-methods-getinput)
    - [GetThinkState](#ai-decision-making-methods-getthinkstate)
    - [IsAlerted](#ai-decision-making-methods-isalerted)
    - [IsSuspicious](#ai-decision-making-methods-issuspicious)
    - [Reassess](#ai-decision-making-methods-reassess)
    - [RunHoverInput](#ai-decision-making-methods-runhoverinput)
    - [RunJumpingInput](#ai-decision-making-methods-runjumpinginput)
    - [RunMovementInput](#ai-decision-making-methods-runmovementinput)
    - [RunStompingInput](#ai-decision-making-methods-runstompinginput)
    - [SetMentalState](#ai-decision-making-methods-setmentalstate)
    - [Think](#ai-decision-making-methods-think)
  - [Fields](#ai-decision-making-fields)
    - [alwaysLookAround](#ai-decision-making-fields-alwayslookaround)
    - [attractPoint](#ai-decision-making-fields-attractpoint)
    - [maxIdleWaitDuration](#ai-decision-making-fields-maxidlewaitduration)
    - [mentalState](#ai-decision-making-fields-mentalstate)
    - [minIdleWaitDuration](#ai-decision-making-fields-minidlewaitduration)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### Awake

Unity Awake initialization. Caches references to the Unit, Mook, and PathAgent
 components. Calculates the block offset for grid-to-world position conversions using
 Map.GetUnitXOffset().

---

<a id="unity-lifecycle--setup-methods-initialsetup"></a>
#### InitialSetup

Performs initial AI setup including grid point calculation and special state
 initialization.

---

<a id="unity-lifecycle--setup-methods-lateupdate"></a>
#### LateUpdate

Unity's LateUpdate handling action queue execution and network synchronization.

---

<a id="unity-lifecycle--setup-methods-setdeltatime"></a>
#### SetDeltaTime

Calculates and sets the delta time multiplier for AI updates. In normal mode,
 multiplies Time.deltaTime by 2.5 for faster AI processing. In hard mode, uses
 unmodified Time.deltaTime for standard speed AI.

---

<a id="unity-lifecycle--setup-methods-unitcansetup"></a>
#### UnitCanSetup

Determines if the unit is in a valid state to perform initial setup. By default,
 requires the unit to be on ground.

**Returns:**
- True if the unit is on ground and can be set up, false otherwise

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### Update

Unity Update loop that drives AI behavior. Skips processing if editing, dead, or
 idle units are off-screen. On first frame, calls InitialSetup. Adjusts time delta
 for hard mode (2.5x speed). Calls Think_Networked when ready to think and not being
 controlled by triggers.

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-firstframe"></a>
#### firstFrame

Flag indicating if this is the first frame of execution. Set to false after the
 first Update cycle to handle one-time initialization logic.

---

<a id="position--physics"></a>
## Position & Physics

<a id="position--physics-methods"></a>
### Methods

<a id="position--physics-methods-forcefacingdirection"></a>
#### ForceFacingDirection

Forces the controlled unit to face a specific direction by calling the unit's
 ForceFaceDirection method. This immediately changes the unit's orientation.

**Parameters:**
- **direction** (`int`): The direction to face (1 for right, -1 for left)

---

<a id="position--physics-methods-gettargetposition"></a>
#### GetTargetPosition

Gets the target position for this AI to move towards. Virtual method that derived
 classes must implement to provide specific targeting behavior.

**Returns:**
- The world position coordinates of the current target. Base implementation throws NotImplementedException.

---

<a id="position--physics-methods-gettargetx"></a>
#### GetTargetX

Converts a grid column coordinate to world X position by multiplying the column by
 16 and adding the block offset. Used for pathfinding and movement calculations.

**Parameters:**
- **target** (`GridPoint`): The grid point containing the column coordinate

**Returns:**
- The world X position corresponding to the grid column

---

<a id="position--physics-methods-gettargety"></a>
#### GetTargetY

Converts a grid row coordinate to world Y position by multiplying the row by 16 and
 adding 12 units. This positions units slightly above the ground level of the grid
 cell.

**Parameters:**
- **target** (`GridPoint`): The grid point containing the row coordinate

**Returns:**
- The world Y position corresponding to the grid row

---

<a id="position--physics-properties"></a>
### Properties

<a id="position--physics-properties-facingdirection"></a>
#### FacingDirection

Gets the current facing direction of the unit this AI controls. For tank units,
 returns the tank's facingDirection field. For all other units, returns the sign of
 the transform's local scale X component (1 for right, -1 for left).

**Returns:**
- The facing direction as an integer (1 for right, -1 for left)

---

<a id="position--physics-properties-unithalfwidth"></a>
#### UnitHalfWidth

Gets half the width of the controlled unit, used for movement calculations and
 collision checks. Returns the mook's HalfWidth property if available, otherwise
 defaults to 4.0 units.

**Returns:**
- Half the width of the unit in world units

---

<a id="position--physics-fields"></a>
### Fields

<a id="position--physics-fields-blockoffset"></a>
#### blockOffset

X-axis offset used when converting grid positions to world coordinates. Initialized
 from Map.GetUnitXOffset() to ensure proper alignment with the game's grid system.

---

<a id="position--physics-fields-lastcollumn"></a>
#### lastCollumn

The column position of the AI from the previous frame. Used with lastRow to detect
 if the AI is stuck in the same position, triggering timeout behavior after 2
 seconds.

---

<a id="position--physics-fields-lastrow"></a>
#### lastRow

The row position of the AI from the previous frame. Used with lastCollumn to detect
 if the AI is stuck in the same position, triggering timeout behavior after 2
 seconds.

---

<a id="position--physics-fields-walkdirection"></a>
#### walkDirection

The current horizontal movement direction of the AI. -1 for left, 1 for right. Used
 for movement, facing direction, and sight checks. Updated when the AI changes
 direction or sees enemies. Default is -1.

---

<a id="character-state--effects"></a>
## Character State & Effects

<a id="character-state--effects-methods"></a>
### Methods

<a id="character-state--effects-methods-addlaughaction"></a>
#### AddLaughAction

Adds a sequence of actions to make the AI laugh at a dead player. Includes staggered
 timing based on laugh index, laugh animation, waiting, and looking around to ensure
 other threats aren't present.

---

<a id="character-state--effects-methods-getactiongridpoint"></a>
#### GetActionGridPoint

Returns the target grid point of the current action, or (-1, -1) if no action is
 active.

**Returns:**
- The GridPoint associated with the current action, or a GridPoint with coordinates (-1, -1) if CurrentAction is null

---

<a id="character-state--effects-methods-getactiontype"></a>
#### GetActionType

Returns the type of the current action being executed by the AI, or Wait if no
 action is active.

**Returns:**
- The EnemyActionType of the current action, or EnemyActionType.Wait if CurrentAction is null

---

<a id="character-state--effects-methods-hideingrass"></a>
#### HideInGrass

Makes the AI hide in grass or foliage. Clears the action queue, adds a wait action
 with random duration (1-2 seconds), and sets mental state to Hiding.

---

<a id="character-state--effects-methods-jumpoutofhiding"></a>
#### JumpOutOfHiding

Makes the AI jump out of hiding dramatically when alerted. Adds a short jump action
 followed by a 1-1.1 second wait to create a surprise emergence effect.

---

<a id="character-state--effects-methods-panic"></a>
#### Panic

Makes the AI panic and flee in a specified direction. Clears actions if changing
 direction, plays panic sound, sets Panicking state, and optionally forgets the
 player. Returns true if panic was initiated.

**Parameters:**
- **direction** (`int`): The direction to panic in (-1 for left, 1 for right)
- **forgetPlayer** (`bool`): Whether to forget the currently tracked player

**Returns:**
- True if the AI started panicking, false if already panicking

---

<a id="character-state--effects-methods-stopbeingblind"></a>
#### StopBeingBlind

Stops the AI from being blinded and returns to normal behavior. If alerted, adds
 BecomeIdle action; if panicking, calls StopPanicking to return to normal state.

---

<a id="character-state--effects-methods-stoppanicking"></a>
#### StopPanicking

Stops the AI from panicking and returns to appropriate state. Calls Reassess, clears
 actions, and switches to Idle if no player is tracked or Alerted if still tracking a
 player.

---

<a id="character-state--effects-properties"></a>
### Properties

<a id="character-state--effects-properties-currentaction"></a>
#### CurrentAction

Gets the action currently being executed from the action queue. Returns the first
 action in the queue if any exist, otherwise returns null. This represents what the
 AI is actively doing.

**Returns:**
- The current ActionObject being executed, or null if the queue is empty

---

<a id="character-state--effects-properties-readytothink"></a>
#### ReadyToThink

Gets whether the AI is ready to make new decisions. By default, returns true when
 the action queue is empty, indicating no actions are pending execution. Can be
 overridden for custom thinking conditions.

**Returns:**
- True if ready to think and plan new actions, false otherwise

---

<a id="character-state--effects-fields"></a>
### Fields

<a id="character-state--effects-fields-attacktime"></a>
#### attackTime

Duration in seconds for the Fire action when attacking. Default value is 0.06
 seconds.

---

<a id="character-state--effects-fields-delaybetweenfiring"></a>
#### delayBetweenFiring

Wait time in seconds between consecutive firing actions. Default value is 0.55
 seconds. Added as a Wait action after movement during alerted state.

---

<a id="character-state--effects-fields-sightdelay"></a>
#### sightDelay

Delay in seconds before reacting to seeing an enemy. Default value is 0.55 seconds.
 Currently not actively used in the base implementation.

---

<a id="environmental-interaction"></a>
## Environmental Interaction

<a id="environmental-interaction-methods"></a>
### Methods

<a id="environmental-interaction-methods-checkjumpoverstep"></a>
#### CheckJumpOverStep

Virtual method stub for checking if the AI should jump over an obstacle. The base
 implementation is empty, allowing derived classes to implement specific
 jump-over-step logic.

---

<a id="environmental-interaction-methods-fetchobject"></a>
#### FetchObject

Virtual method stub for object fetching behavior. The base implementation is empty,
 allowing derived classes to implement specific object fetching logic.

**Parameters:**
- **obj** (`Transform`): The transform of the object to fetch (unused in base implementation)

---

<a id="environmental-interaction-methods-getnewgridpoint"></a>
#### GetNewGridPoint

Selects a new grid point from available patrol points, avoiding the current position
 when possible.

**Returns:**
- A randomly selected GridPoint from availableGridPoints that differs from the current position, or the current position if no alternatives exist

---

<a id="environmental-interaction-methods-isblockedforward"></a>
#### IsBlockedForward

Checks if the AI's forward movement is blocked by terrain using raycasting. Casts a
 ray from slightly behind the unit's position in the walk direction to detect ground
 or fragile layer obstacles within the unit's width plus a small buffer.

**Returns:**
- True if forward movement is blocked by terrain, false if the path is clear or if the unit is not a mook

---

<a id="environmental-interaction-methods-isgridpointavailable"></a>
#### IsGridPointAvailable

Checks if a grid position is available for the AI to move to. Always returns true
 when panicking (ignoring patrol boundaries). Otherwise checks if the coordinates
 exist in the availableGridPoints list established during setup.

**Parameters:**
- **c** (`int`): The column coordinate to check
- **r** (`int`): The row coordinate to check

**Returns:**
- True if the position is available for movement, false otherwise

---

<a id="environmental-interaction-methods-randomfurthestgridpoint"></a>
#### RandomFurthestGridPoint

Selects a random grid point that is far from the specified position, preferring
 points at least 2 columns away.

**Parameters:**
- **currentGridPoint** (`GridPoint`): The grid point to move away from

**Returns:**
- A GridPoint that is preferably far from currentGridPoint, or a random point if no distant points exist

---

<a id="environmental-interaction-methods-setupavailablegridpoints"></a>
#### SetupAvailableGridPoints

Populates the available grid points list based on patrol radius and terrain
 walkability.

---

<a id="environmental-interaction-fields"></a>
### Fields

<a id="environmental-interaction-fields-availablegridpoints"></a>
#### availableGridPoints

List of grid points that are available for movement. Used when calculating patrol
 routes or finding valid movement destinations.

---

<a id="environmental-interaction-fields-patrolblocksradius"></a>
#### patrolBlocksRadius

Controls how far the AI can patrol from its current position in blocks. Used in
 CheckPatrolBlocks to determine available grid points. Values range from 1-5, with
 larger values allowing the AI to patrol further. Default is 2.

---

<a id="environmental-interaction-fields-willclimbthroughvents"></a>
#### willClimbThroughVents

Determines whether the AI can climb through vents when calculating available patrol
 points. When true, the AI can move through positions that have blocks above them
 (vents), otherwise it avoids such positions.

---

<a id="ai-awareness"></a>
## AI Awareness

<a id="ai-awareness-methods"></a>
### Methods

<a id="ai-awareness-methods-alert"></a>
#### Alert

Method stub that throws NotImplementedException. Appears to be an unimplemented
 alert system that would have taken position coordinates and an instant bubble
 display flag.

**Parameters:**
- **alertX** (`float`): X coordinate of the alert position (unused)
- **alertY** (`float`): Y coordinate of the alert position (unused)
- **showBubbleInstantly** (`bool`): Whether to show the alert bubble immediately (unused)

---

<a id="ai-awareness-methods-attract"></a>
#### Attract

Attracts the AI to a specific world position, typically used for distractions. Sets
 the attraction point, clears current actions, forgets any tracked player, adds a
 random wait, and switches to Attracted mental state.

**Parameters:**
- **xTarget** (`float`): The X world coordinate to be attracted to
- **yTarget** (`float`): The Y world coordinate to be attracted to

---

<a id="ai-awareness-methods-blind"></a>
#### Blind

Blinds the AI for a random duration between 1-1.85 seconds. Clears the action queue,
 forgets any seen enemy, adds a wait action, and sets mental state to Alerted.

---

<a id="ai-awareness-methods-blind"></a>
#### Blind

Blinds the AI for a specific duration. Clears the action queue, forgets any seen
 enemy, adds a wait action for the specified time, and sets mental state to Alerted.

**Parameters:**
- **time** (`float`): The duration in seconds to remain blinded

---

<a id="ai-awareness-methods-canseeenemythisway"></a>
#### CanSeeEnemyThisWay

Checks if the AI can see an enemy in the specified direction. First attempts to
 detect players using HeroController visibility checks, then checks for NPC enemy
 units using Map visibility checks. Updates the seenEnemyNum field when an enemy is
 detected.

**Parameters:**
- **direction** (`int`): The direction to check for enemies (-1 for left, 1 for right)

**Returns:**
- True if an enemy is visible in the specified direction, false otherwise

---

<a id="ai-awareness-methods-facedirectionwhilealerted"></a>
#### FaceDirectionWhileAlerted

Makes the AI face toward a specific position while in an alerted state. Sets walk
 direction toward the target and adds actions to face the point and wait briefly
 before continuing.

**Parameters:**
- **alertX** (`float`): The X world coordinate to face toward
- **alertY** (`float`): The Y world coordinate to face toward

---

<a id="ai-awareness-methods-forcefullyalert"></a>
#### ForceFullyAlert

Forces the AI to become fully alerted to the nearest player within range. Searches
 for players within 256 units and calls FullyAlert with the nearest player's position
 if found.

---

<a id="ai-awareness-methods-forgetplayer"></a>
#### ForgetPlayer

Makes the AI forget the currently tracked player. Sets seenEnemyNum to -10 (no
 player) and adds a BecomeIdle action if currently in Alerted state.

---

<a id="ai-awareness-methods-fullyalert"></a>
#### FullyAlert

Fully alerts the AI to a player's presence at a specific position. If hiding, jumps
 out dramatically; otherwise shows greeting reaction, faces the player, and enters
 Alerted state with appropriate reaction time delay.

**Parameters:**
- **x** (`float`): The X world coordinate of the detected player
- **y** (`float`): The Y world coordinate of the detected player
- **playerNum** (`int`): The player number that was detected

---

<a id="ai-awareness-methods-getplayerrange"></a>
#### GetPlayerRange

Calculates the distance to the currently tracked enemy player if one exists. Sets
 the horizontal distance (absolute value) and vertical distance (can be negative)
 from the mook to the tracked player.

**Parameters:**
- **xRange** (`out float`): Output parameter for horizontal distance to the player
- **yRange** (`out float`): Output parameter for vertical distance to the player (positive if player is above)

**Returns:**
- True if a player is being tracked and range was calculated, false otherwise

---

<a id="ai-awareness-methods-getseenplayernum"></a>
#### GetSeenPlayerNum

Gets the player number of the enemy unit currently being tracked by this AI. Returns
 -10 if no enemy is currently seen or tracked. Used for targeting and alert state
 management.

**Returns:**
- The player number of the seen enemy, or -10 if no enemy is tracked

---

<a id="ai-awareness-methods-greetplayer"></a>
#### GreetPlayer

Makes the AI unit greet the player when first spotting them. If the mook can speak,
 plays a greeting sound and displays an exclamation bubble. Part of the alert
 behavior when transitioning from unaware to alerted state.

---

<a id="ai-awareness-methods-hearsilencedsound"></a>
#### HearSilencedSound

Responds to hearing a silenced weapon sound. If not already alerted and no question
 mark is queued, clears actions and adds a question mark reaction with wait times to
 simulate investigation behavior.

---

<a id="ai-awareness-methods-hearsound"></a>
#### HearSound

Responds to hearing a loud sound at a specific position. Behavior varies by mental
 state: when hiding, shows a question mark; when idle, becomes suspicious and faces
 the sound source; when already suspicious/alerted, may turn to face if sound is
 behind them.

**Parameters:**
- **alertX** (`float`): The X world coordinate of the sound source
- **alertY** (`float`): The Y world coordinate of the sound source

---

<a id="ai-awareness-methods-hidespeachbubbles"></a>
#### HideSpeachBubbles

Hides both the exclamation mark and question mark speech bubbles by deactivating
 their game objects. Used to clear visual indicators when they are no longer needed.

---

<a id="ai-awareness-methods-incrementlastalertedtime"></a>
#### IncrementLastAlertedTime

Ensures the last alerted time is set to at least 1 second. Used to maintain a
 minimum alert duration when the AI becomes aware of threats.

---

<a id="ai-awareness-methods-laughatplayer"></a>
#### LaughAtPlayer

Makes the AI unit laugh at the player, typically when the player dies. Only executes
 if the mook can both speak and laugh. Plays a laughter sound and displays an
 exclamation bubble.

---

<a id="ai-awareness-methods-lookforenemy"></a>
#### LookForEnemy

Actively searches for enemies based on the AI's current mental state. When not
 hiding, checks for players and NPC enemies in the facing direction within sight
 range and calls FullyAlert if found. When hiding, searches for nearby players within
 a limited range and alerts if found. Updates seenEnemyNum when enemies are detected.

---

<a id="ai-awareness-methods-restartexclamationbubblenetworked"></a>
#### RestartExclamationBubble_Networked

Restarts the exclamation mark bubble animation and synchronizes it across the
 network. If this is the local instance, sends an RPC to other clients to restart
 their bubbles as well.

---

<a id="ai-awareness-methods-restartquestionbubblenetworked"></a>
#### RestartQuestionBubble_Networked

Restarts the question mark bubble animation and synchronizes it across the network.
 If this is the local instance, sends an RPC to other clients to restart their
 bubbles as well.

---

<a id="ai-awareness-methods-showquestionbubble"></a>
#### ShowQuestionBubble

Displays a question mark bubble above the AI unit and plays appropriate sound
 effects based on the current mental state. For Attracted state, has a 70% chance to
 play attracted sound, otherwise plays confused sound. For Hiding state, performs a
 hear sound animation. Only executes if the unit is alive and not incapacitated.

---

<a id="ai-awareness-methods-tryforgetplayer"></a>
#### TryForgetPlayer

Attempts to make the AI forget a specific player if they were tracking them. If the
 specified player was being tracked, adds a BecomeIdle action to the queue.

**Parameters:**
- **deadPayerNum** (`int`): The player number to potentially forget

---

<a id="ai-awareness-methods-trylaughatdeadplayer"></a>
#### TryLaughAtDeadPlayer

Attempts to make the AI laugh at a dead player if it was tracking them. If the dead
 player was the one being tracked and the AI is visible on screen, adds laugh
 actions; otherwise becomes idle.

**Parameters:**
- **deadPayerNum** (`int`): The player number that died

---

<a id="ai-awareness-methods-tryloosesightofplayer"></a>
#### TryLooseSightOfPlayer

Handles losing sight of a tracked player. If tracking the specified player while
 alerted, switches to idle state with question mark and extensive look-around
 behavior to search for the lost target.

**Parameters:**
- **hiddenPayerNum** (`int`): The player number that is now hidden

---

<a id="ai-awareness-properties"></a>
### Properties

<a id="ai-awareness-properties-haseverbeenalerted"></a>
#### HasEverBeenAlerted

Gets whether this AI has ever entered the Alerted mental state during its lifetime.
 Checks if LastAlertedTime is greater than 0, indicating at least one alert has
 occurred.

**Returns:**
- True if the unit has been alerted at least once, false otherwise

---

<a id="ai-awareness-properties-lastalertedtime"></a>
#### LastAlertedTime

Gets the game time when this AI was last put into the Alerted mental state. Used to
 track how long the unit has been alerted and for AI behavior decisions. Set when
 transitioning to Alerted state.

**Returns:**
- The Time.time value when last alerted, or 0 if never alerted

---

<a id="ai-awareness-fields"></a>
### Fields

<a id="ai-awareness-fields-exclamationmark"></a>
#### exclamationMark

Reference to the exclamation mark reaction bubble shown when the AI becomes alerted
 to enemy presence.

---

<a id="ai-awareness-fields-hidinglookxrange"></a>
#### hidingLookXRange

The horizontal sight range in units when the AI is in Hiding mental state.
 Significantly shorter than normal sight range to represent limited awareness while
 hiding. Default is 64 units.

---

<a id="ai-awareness-fields-lastalertedtime"></a>
#### lastAlertedTime

Tracks the time when the AI last entered the Alerted mental state. Used to determine
 if the AI has recently been alerted and for managing alert state transitions. A
 value greater than 0 indicates the AI has been alerted before.

---

<a id="ai-awareness-fields-prevseenplayernum"></a>
#### prevSeenPlayerNum

Player number of the previously seen enemy. Initialized to -10 and used for tracking
 when the AI loses sight of a target.

---

<a id="ai-awareness-fields-questionmark"></a>
#### questionMark

Reference to the question mark reaction bubble shown when the AI is suspicious or
 confused about something.

---

<a id="ai-awareness-fields-seenenemynum"></a>
#### seenEnemyNum

Player number of the currently tracked enemy, or -10 if no enemy is being tracked.
 Updated when the AI spots a player through sight checks.

---

<a id="ai-awareness-fields-sightrangex"></a>
#### sightRangeX

Horizontal sight range in pixels for detecting enemies. Default value is 300 pixels.

---

<a id="ai-awareness-fields-sightrangey"></a>
#### sightRangeY

Vertical sight range in pixels for detecting enemies. Default value is 20 pixels,
 creating a narrow horizontal detection cone.

---

<a id="ai-awareness-fields-suspciousthinkcount"></a>
#### suspciousThinkCount

Counter that tracks how many times the AI has performed suspicious thinking. Used in
 DoSuspiciousThink to determine when to change facing direction (typically after 10
 think cycles). Reset when hearing sounds or changing mental states.

---

<a id="ai-awareness-fields-thoughtssinceplayerseen"></a>
#### thoughtsSincePlayerSeen

Counter that tracks how many think cycles have passed since the AI last saw an
 enemy. Increments each think cycle without enemy visibility. Used to determine when
 to change behavior (e.g., change direction after 2 cycles, become idle after 6
 cycles).

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-actionqueuedoesntcontainquestionmark"></a>
#### ActionQueueDoesntContainQuestionMark

Checks whether the action queue contains any QuestionMark actions. Returns true if
 no QuestionMark actions are found, false if at least one exists. Used to prevent
 duplicate question mark reactions.

**Returns:**
- True if the queue doesn't contain any QuestionMark actions, false otherwise

---

<a id="helper--utility-methods-actionscontains"></a>
#### ActionsContains

Checks if the action queue contains any action of the specified type. Searches
 through all queued actions to find a matching type.

**Parameters:**
- **enemyActionType** (`EnemyActionType`): The type of action to search for in the queue

**Returns:**
- True if at least one action of the specified type exists in the queue; false if the queue is empty or no matching actions are found

---

<a id="helper--utility-methods-addaction"></a>
#### AddAction

Adds an action to the action queue with specified queue mode behavior.

**Parameters:**
- **action** (`ActionObject`): The action object to add to the queue
- **queueMode** (`QueueMode`): Determines how the action is added: Clear (replaces queue), First (insert at beginning), Last (append), or AfterCurrent (insert after first action)

---

<a id="helper--utility-methods-addaction"></a>
#### AddAction

Adds an action to the end of the action queue.

**Parameters:**
- **action** (`ActionObject`): The action object to append to the queue

---

<a id="helper--utility-methods-addaction"></a>
#### AddAction

Creates and adds an action of the specified type with default duration (0.0334f).

**Parameters:**
- **type** (`EnemyActionType`): The type of action to create and add

---

<a id="helper--utility-methods-addaction"></a>
#### AddAction

Creates and adds an action of the specified type with the specified queue mode.

**Parameters:**
- **type** (`EnemyActionType`): The type of action to create
- **Qmode** (`QueueMode`): The queue mode determining how the action is added to the queue

---

<a id="helper--utility-methods-addaction"></a>
#### AddAction

Creates and adds an action of the specified type with custom duration.

**Parameters:**
- **type** (`EnemyActionType`): The type of action to create
- **duration** (`float`): The duration in seconds for the action

---

<a id="helper--utility-methods-addaction"></a>
#### AddAction

Creates and adds an action with specified type, duration, and queue mode.

**Parameters:**
- **type** (`EnemyActionType`): The type of action to create
- **duration** (`float`): The duration in seconds for the action
- **Qmode** (`QueueMode`): The queue mode determining how the action is added

---

<a id="helper--utility-methods-addaction"></a>
#### AddAction

Creates and adds an action with a target grid point location.

**Parameters:**
- **type** (`EnemyActionType`): The type of action to create
- **point** (`GridPoint`): The target grid point for actions like Move or FacePoint

---

<a id="helper--utility-methods-addaction"></a>
#### AddAction

Creates and adds an action with target location and specified queue mode.

**Parameters:**
- **type** (`EnemyActionType`): The type of action to create
- **point** (`GridPoint`): The target grid point for the action
- **Qmode** (`QueueMode`): The queue mode determining how the action is added

---

<a id="helper--utility-methods-addaction"></a>
#### AddAction

Adds a new action to the action queue with a specific duration. This creates an
 ActionObject with the specified action type, target grid point, and duration, then
 adds it to the queue.

**Parameters:**
- **type** (`EnemyActionType`): The type of action to perform (Wait, Move, Fire, etc.)
- **point** (`GridPoint`): The target grid position for the action
- **duration** (`float`): The duration in seconds for the action to last

---

<a id="helper--utility-methods-becomealert"></a>
#### BecomeAlert

Transitions the AI to the Alerted mental state and removes the triggering action
 from the queue. Called when processing a BecomeAlert action type.

**Parameters:**
- **currentAction** (`ActionObject`): The action object that triggered the alert transition

---

<a id="helper--utility-methods-checkactionqueue"></a>
#### CheckActionQueue

Virtual method for checking the action queue state. The base implementation is
 empty, allowing derived classes to implement specific queue checking logic.

---

<a id="helper--utility-methods-clearactionqueue"></a>
#### ClearActionQueue

Clears all actions from the AI's action queue. Optionally marks the queue as changed
 for network synchronization.

**Parameters:**
- **syncAfterwards** (`bool`): If true, sets hasActionQueueChanged flag to trigger network synchronization in the next update

---

<a id="helper--utility-methods-debugshowactionqueue"></a>
#### DebugShowActionQueue

Displays debug information about the current action queue and mental state. Shows
 the mental state, action state, and all queued actions with their types, durations,
 and grid points when debug mode is enabled for this enemy.

---

<a id="helper--utility-methods-debugshowinput"></a>
#### DebugShowInput

Displays debug information about the current input state and pathfinding. Shows
 which movement directions are active and current pathfinding node information when
 debug mode is enabled.

**Parameters:**
- **left** (`bool`): Whether left movement is active
- **right** (`bool`): Whether right movement is active
- **up** (`bool`): Whether up movement is active
- **down** (`bool`): Whether down movement is active
- **jump** (`bool`): Whether jump is active
- **climb** (`bool`): Whether climb is active

---

<a id="helper--utility-methods-delayeddeath"></a>
#### DelayedDeath

Virtual method to trigger a delayed death for the AI unit. The base implementation
 is empty, allowing derived classes to implement specific delayed death behavior.

**Parameters:**
- **time** (`float`): The delay in seconds before death occurs

---

<a id="helper--utility-methods-deserialize"></a>
#### Deserialize

Deserializes AI state from a byte array. Base implementation does nothing.

**Parameters:**
- **byteStream** (`Byte[]`): The byte array containing serialized AI state

---

<a id="helper--utility-methods-finishresurrecting"></a>
#### FinishResurrecting

Called when the AI finishes a resurrection sequence. Virtual method that derived
 classes can override to implement post-resurrection behavior.

---

<a id="helper--utility-methods-followpath"></a>
#### FollowPath

Assigns a navigation path to the AI's path agent and queues a FollowPath action.
 This clears the current action queue and adds a new action to follow the specified
 path to its target point.

**Parameters:**
- **path** (`NavPath`): The navigation path for the AI to follow

---

<a id="helper--utility-methods-forceclimbing"></a>
#### ForceClimbing

Virtual method to force the AI into a climbing state. The base implementation is
 empty, allowing derived classes to implement specific climbing behavior based on the
 climb direction flags.

**Parameters:**
- **leftClimb** (`bool`): Whether the unit should climb on the left side
- **rightClimb** (`bool`): Whether the unit should climb on the right side
- **topClimb** (`bool`): Whether the unit should climb on top

---

<a id="helper--utility-methods-getsatanpattern"></a>
#### GetSatanPattern

Gets the Satan boss movement pattern. Virtual method intended for Satan boss AI
 implementation to override.

**Returns:**
- The current Satan boss pattern. Base implementation throws NotImplementedException.

---

<a id="helper--utility-methods-haspathagent"></a>
#### HasPathAgent

Checks if this AI has an active pathfinding agent attached for navigation.

**Returns:**
- True if the pathAgent field is not null; false otherwise

---

<a id="helper--utility-methods-isatactiongridpoint"></a>
#### IsAtActionGridpoint

Checks if the unit has reached the target grid position for a movement action.
 Compares the unit's world position to the target position, accounting for unit
 half-width tolerance on the X axis and exact row matching.

**Parameters:**
- **currentAction** (`ActionObject`): The movement action containing the target grid point

**Returns:**
- True if the unit has reached the target position, false otherwise

---

<a id="helper--utility-methods-isrevealed"></a>
#### IsRevealed

Checks if the AI unit is currently revealed (not hiding). A unit is considered
 revealed if its mental state is anything other than Hiding.

**Returns:**
- True if the unit is revealed (not in Hiding state), false if hiding

---

<a id="helper--utility-methods-land"></a>
#### Land

Virtual method called when the AI unit lands on the ground. The base implementation
 is empty, allowing derived classes to implement specific landing behavior.

---

<a id="helper--utility-methods-runnormalaction"></a>
#### RunNormalAction

Executes standard timed actions like Wait, Fire, and UseSpecial by decrementing the
 action's duration timer. Removes the action from the queue when the duration
 expires.

**Parameters:**
- **currentAction** (`ActionObject`): The action to process

---

<a id="helper--utility-methods-runqueue"></a>
#### RunQueue

Processes the current action in the action queue based on its type. Handles
 movement, firing, special abilities, path following, state changes, and various AI
 behaviors. Removes completed actions and manages timeouts for stuck movement.

---

<a id="helper--utility-methods-serialize"></a>
#### Serialize

Serializes the AI state to a byte array. Base implementation returns null.

**Returns:**
- Null in the base implementation

---

<a id="helper--utility-methods-setrevealed"></a>
#### SetRevealed

Sets whether the AI unit is revealed (no longer hidden). When revealing a hiding
 unit, changes its mental state to Idle and triggers a sound alert at the specified
 position.

**Parameters:**
- **revealed** (`bool`): Whether the unit should be revealed
- **fromX** (`float`): X coordinate of the source that revealed the unit
- **fromY** (`float`): Y coordinate of the source that revealed the unit

---

<a id="helper--utility-methods-stopallactions"></a>
#### StopAllActions

Immediately stops all AI actions by clearing the action queue with synchronization
 enabled. This ensures the action queue change is propagated across the network.

---

<a id="helper--utility-methods-stopstomping"></a>
#### StopStomping

Virtual method to stop any stomping action the AI might be performing. The base
 implementation is empty, allowing derived classes to implement specific
 stomp-stopping logic.

---

<a id="helper--utility-methods-sync"></a>
#### Sync

Synchronizes AI state from network data, updating action queue, mental state, and
 position.

**Parameters:**
- **queue** (`ActionObject[]`): Array of actions to replace the current action queue
- **mentalState** (`MentalState`): The mental state to apply
- **newX** (`float`): The X position to potentially warp to
- **newY** (`float`): The Y position to potentially warp to
- **seenPlayer** (`int`): The player number that has been seen (-10 or actual player number)
- **state** (`ActionState`): The action state to apply if position correction occurs

---

<a id="helper--utility-methods-thinknetworked"></a>
#### Think_Networked

Wrapper for Think() that only processes AI logic if the unit is alive.

---

<a id="helper--utility-fields"></a>
### Fields

<a id="helper--utility-fields-actionqueue"></a>
#### actionQueue

The queue of actions this AI will perform sequentially. Each ActionObject contains
 an action type, optional grid point target, and duration.

---

<a id="helper--utility-fields-framessincesync"></a>
#### framesSinceSync

Tracks frames elapsed since last network synchronization of the action queue. Reset
 to 0 when syncing. Used for network optimization to avoid excessive RPC calls.
 Default is 100.

---

<a id="helper--utility-fields-hasactionqueuechanged"></a>
#### hasActionQueueChanged

Flag indicating whether the action queue has been modified since the last network
 sync. Set to true when actions are added. Used to determine when to send network
 updates. Reset after syncing.

---

<a id="helper--utility-fields-laughindex"></a>
#### laughIndex

Static counter shared across all AI instances to stagger laugh timing. Increments
 each time a laugh action is added. Used with modulo 4 to create varied wait times
 (0.4s intervals) before laughing.

---

<a id="helper--utility-fields-mook"></a>
#### mook

Reference to the Mook component if this AI controls a Mook unit. Used for
 Mook-specific behaviors like hiding in grass, somersaulting, and sound playback.

---

<a id="helper--utility-fields-pathagent"></a>
#### pathAgent

The pathfinding agent component used for navigation. Handles movement calculations
 and obstacle avoidance for this AI.

---

<a id="helper--utility-fields-raycasthit"></a>
#### rayCastHit

Stores raycast hit information for physics queries. Protected field available to
 derived classes for collision detection operations.

---

<a id="helper--utility-fields-repathcount"></a>
#### repathCount

Counter that tracks failed pathfinding attempts for the current FollowPath action.
 Increments when path is null. If exceeds 5, the action is cancelled. Resets to 0
 when path succeeds or action completes.

---

<a id="helper--utility-fields-t"></a>
#### t

Time delta value clamped between 0 and 0.033334 seconds. Multiplied by 2.5 in
 Tutorial mode, used for all time-based calculations in the AI update loop.

---

<a id="helper--utility-fields-timeonsamespot"></a>
#### timeOnSameSpot

Accumulates time in seconds when the AI remains at the same grid position. Resets
 when position changes. If exceeds 2 seconds, the current action is cancelled to
 prevent being permanently stuck.

---

<a id="helper--utility-fields-timestuckagainstwall"></a>
#### timeStuckAgainstWall

Accumulates time in seconds when the AI is blocked while trying to move forward.
 Resets to 0 when movement succeeds. If exceeds 0.3 seconds, the current move action
 is cancelled.

---

<a id="helper--utility-fields-unit"></a>
#### unit

Reference to the Unit component attached to this GameObject. Provides access to
 health, position, facing direction, and other unit properties.

---

<a id="ai-decision-making"></a>
## AI Decision Making

<a id="ai-decision-making-methods"></a>
### Methods

<a id="ai-decision-making-methods-doalertedthink"></a>
#### DoAlertedThink

Executes combat behavior when an enemy is seen. Fires at the target, then checks if
 the enemy is still visible. If the enemy is lost, increments thoughtsSincePlayerSeen
 and eventually returns to idle. Otherwise continues firing with movement between
 shots.

---

<a id="ai-decision-making-methods-doattractedthink"></a>
#### DoAttractedThink

Executes behavior when attracted to a sound or distraction. Determines direction
 toward the attraction point, shows a question mark bubble (70% chance), waits
 briefly, then moves 2-4 spaces toward the attraction before returning to idle.

---

<a id="ai-decision-making-methods-dohidingthink"></a>
#### DoHidingThink

Executes behavior while hiding in grass or cover. Alternates between short waits
 (0.25-0.3 seconds) and looking for enemies. Keeps the unit crouched and vigilant
 while concealed.

---

<a id="ai-decision-making-methods-doidlethink"></a>
#### DoIdleThink

Executes idle behavior by creating a patrol pattern. Generates 3-6 random actions
 alternating between waiting and moving to available grid points. If alwaysLookAround
 is true, adds looking actions and facing changes during the patrol.

---

<a id="ai-decision-making-methods-dopanicthink"></a>
#### DoPanicThink

Executes panic behavior by moving 2-4 grid spaces in the current walk direction.
 This creates a fleeing behavior when the unit is panicked by explosions or threats.

---

<a id="ai-decision-making-methods-dosuspiciousthink"></a>
#### DoSuspiciousThink

Executes suspicious behavior when the AI has heard something. Adds wait and look
 actions to investigate. After 10 think cycles, may randomly turn around to check
 behind. Tracks suspicion with suspciousThinkCount.

---

<a id="ai-decision-making-methods-getinput"></a>
#### GetInput

Processes the current action queue and sets input flags based on the next action to
 execute. This is the main method that translates queued AI actions into actual
 control inputs.

**Parameters:**
- **left** (`out bool`): Set to true when the AI should move left
- **right** (`out bool`): Set to true when the AI should move right
- **up** (`out bool`): Set to true when the AI should move up
- **down** (`out bool`): Set to true when the AI should move down (also used for hiding in grass)
- **jump** (`out bool`): Set to true when the AI should jump
- **fire** (`out bool`): Set to true when the AI should fire its weapon
- **special1** (`out bool`): Set to true when the AI should use special ability 1
- **special2** (`out bool`): Set to true when the AI should use special ability 2
- **special3** (`out bool`): Set to true when the AI should use special ability 3
- **special4** (`out bool`): Set to true when the AI should use special ability 4
- **climbButton** (`out bool`): Set to true when the AI should climb

---

<a id="ai-decision-making-methods-getthinkstate"></a>
#### GetThinkState

Returns the current mental state of the AI. Used to query what behavioral state the
 AI is currently in.

**Returns:**
- The current MentalState (Idle, Suspicious, Alerted, Panicking, Attracted, or Hiding)

---

<a id="ai-decision-making-methods-isalerted"></a>
#### IsAlerted

Checks whether the AI is currently in the Alerted mental state. This is when the AI
 has confirmed sight of an enemy.

**Returns:**
- True if mental state is Alerted, false otherwise

---

<a id="ai-decision-making-methods-issuspicious"></a>
#### IsSuspicious

Checks whether the AI is currently in the Suspicious mental state. This is when the
 AI has heard something but hasn't confirmed an enemy presence.

**Returns:**
- True if mental state is Suspicious, false otherwise

---

<a id="ai-decision-making-methods-reassess"></a>
#### Reassess

Reassesses the available movement grid points for the AI unit when not in a
 panicking state. This method is called when the AI needs to update its understanding
 of where it can move, typically after environmental changes or when switching mental
 states.

---

<a id="ai-decision-making-methods-runhoverinput"></a>
#### RunHoverInput

Handles hover input generation for AI units capable of hovering. Base implementation
 is empty.

**Parameters:**
- **left** (`out bool`): Hover left input flag
- **right** (`out bool`): Hover right input flag
- **up** (`out bool`): Hover up input flag
- **down** (`out bool`): Hover down input flag
- **currentAction** (`ActionObject`): The current hover action being processed

---

<a id="ai-decision-making-methods-runjumpinginput"></a>
#### RunJumpingInput

Handles input generation for the Jump action. Sets movement direction based on
 facing and activates jump.

**Parameters:**
- **left** (`out bool`): Set to true if the unit is facing left (negative scale.x)
- **right** (`out bool`): Set to true if the unit is facing right (positive scale.x)
- **up** (`out bool`): Movement up flag (not modified)
- **down** (`out bool`): Movement down flag (not modified)
- **jump** (`out bool`): Always set to true to perform the jump
- **fire** (`out bool`): Fire input flag (not modified)
- **special1** (`out bool`): Special ability 1 flag (not modified)
- **special2** (`out bool`): Special ability 2 flag (not modified)
- **special3** (`out bool`): Special ability 3 flag (not modified)
- **special4** (`out bool`): Special ability 4 flag (not modified)

---

<a id="ai-decision-making-methods-runmovementinput"></a>
#### RunMovementInput

Handles movement input generation when the current action is Move type. Sets
 left/right flags based on target position.

**Parameters:**
- **left** (`out bool`): Set to true if the unit needs to move left to reach target
- **right** (`out bool`): Set to true if the unit needs to move right to reach target
- **up** (`out bool`): Movement up flag (not modified by this method)
- **down** (`out bool`): Movement down flag (not modified by this method)
- **currentAction** (`ActionObject`): The current action containing the target grid point to move to

---

<a id="ai-decision-making-methods-runstompinginput"></a>
#### RunStompingInput

Handles input generation for the Stomp action. Sets movement direction and down
 input for stomping.

**Parameters:**
- **left** (`out bool`): Set to true if the unit is facing left
- **right** (`out bool`): Set to true if the unit is facing right
- **up** (`out bool`): Movement up flag (not modified)
- **down** (`out bool`): Always set to true for stomping action
- **jump** (`out bool`): Jump input flag (not modified)
- **fire** (`out bool`): Fire input flag (not modified)
- **special1** (`out bool`): Special ability 1 flag (not modified)
- **special2** (`out bool`): Special ability 2 flag (not modified)
- **special3** (`out bool`): Special ability 3 flag (not modified)
- **special4** (`out bool`): Special ability 4 flag (not modified)

---

<a id="ai-decision-making-methods-setmentalstate"></a>
#### SetMentalState

Sets the AI unit's mental state and performs necessary state transition logic. When
 transitioning to Alerted state, records the alert time. When entering Suspicious
 state, resets the suspicious think counter. This method can be called via RPC for
 network synchronization.

**Parameters:**
- **newMentalState** (`MentalState`): The new mental state to set (Idle, Suspicious, Alerted, Panicking, Attracted, or Hiding)

---

<a id="ai-decision-making-methods-think"></a>
#### Think

Main AI decision-making method that executes the appropriate thinking behavior based
 on the current mental state. Calls the corresponding Do[State]Think method for Idle,
 Suspicious, Alerted, Panicking, Attracted, or Hiding states.

---

<a id="ai-decision-making-fields"></a>
### Fields

<a id="ai-decision-making-fields-alwayslookaround"></a>
#### alwaysLookAround

When true, the AI will add look actions and face different directions during idle
 behavior, creating more alert-looking patrol patterns. Otherwise maintains current
 facing during idle movements.

---

<a id="ai-decision-making-fields-attractpoint"></a>
#### attractPoint

The grid point that the AI is attracted to when in Attracted mental state. Set by
 the Attract method and used in DoAttractedThink to move towards sounds or
 distractions.

---

<a id="ai-decision-making-fields-maxidlewaitduration"></a>
#### maxIdleWaitDuration

The maximum duration in seconds for wait actions during idle behavior. Used with
 Random.Range to create varied wait times. Also used as duration for move actions
 during idle. Default is 1 second.

---

<a id="ai-decision-making-fields-mentalstate"></a>
#### mentalState

The current mental state of the AI, determining its behavior patterns. Can be Idle,
 Suspicious, Alerted, Panicking, Attracted, or Hiding.

---

<a id="ai-decision-making-fields-minidlewaitduration"></a>
#### minIdleWaitDuration

The minimum duration in seconds for wait actions during idle behavior. Used with
 Random.Range to create varied wait times. Default is 0.3 seconds.

---
