# StatisticsController

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [NotifyPause](#unity-lifecycle--setup-methods-notifypause)
    - [NotOnGUI](#unity-lifecycle--setup-methods-notongui)
    - [Start](#unity-lifecycle--setup-methods-start)
  - [Fields](#unity-lifecycle--setup-fields)
    - [pauseTime](#unity-lifecycle--setup-fields-pausetime)
- [Networking & RPC](#networking--rpc)
  - [Methods](#networking--rpc-methods)
    - [DeserializeStats](#networking--rpc-methods-deserializestats)
    - [PackState](#networking--rpc-methods-packstate)
    - [SerializeStats](#networking--rpc-methods-serializestats)
    - [UnpackState](#networking--rpc-methods-unpackstate)
- [Statistics Tracking System](#statistics-tracking-system)
  - [Methods](#statistics-tracking-system-methods)
    - [CacheStats](#statistics-tracking-system-methods-cachestats)
    - [CalcAndSubmitCampaignScore](#statistics-tracking-system-methods-calcandsubmitcampaignscore)
    - [CalculateTotalTime](#statistics-tracking-system-methods-calculatetotaltime)
    - [ClearCachedStats](#statistics-tracking-system-methods-clearcachedstats)
    - [GetCampaignTotalBrotality](#statistics-tracking-system-methods-getcampaigntotalbrotality)
    - [GetCampaignTotalTime](#statistics-tracking-system-methods-getcampaigntotaltime)
    - [GetDeathsCount](#statistics-tracking-system-methods-getdeathscount)
    - [GetTime](#statistics-tracking-system-methods-gettime)
    - [GetTimeString](#statistics-tracking-system-methods-gettimestring)
    - [GetTimeString](#statistics-tracking-system-methods-gettimestring)
    - [LogLevelScore](#statistics-tracking-system-methods-loglevelscore)
    - [NotifyBlockDestroyed](#statistics-tracking-system-methods-notifyblockdestroyed)
    - [NotifyKnifedMook](#statistics-tracking-system-methods-notifyknifedmook)
    - [NotifyLevelFinished](#statistics-tracking-system-methods-notifylevelfinished)
    - [NotifyLevelLoaded](#statistics-tracking-system-methods-notifylevelloaded)
    - [NotifyMookDeath](#statistics-tracking-system-methods-notifymookdeath)
    - [NotifyMookHeardSound](#statistics-tracking-system-methods-notifymookheardsound)
    - [NotifyMookSeenBro](#statistics-tracking-system-methods-notifymookseenbro)
    - [NotifyMookTryShootAtBBro](#statistics-tracking-system-methods-notifymooktryshootatbbro)
    - [NotifyRescue](#statistics-tracking-system-methods-notifyrescue)
    - [NotifyTankDeath](#statistics-tracking-system-methods-notifytankdeath)
    - [NotifyTruckDeath](#statistics-tracking-system-methods-notifytruckdeath)
    - [RegisterMook](#statistics-tracking-system-methods-registermook)
    - [RegisterRescueBro](#statistics-tracking-system-methods-registerrescuebro)
    - [ResetScore](#statistics-tracking-system-methods-resetscore)
    - [SetTotalTime](#statistics-tracking-system-methods-settotaltime)
  - [Fields](#statistics-tracking-system-fields)
    - [cachedStats](#statistics-tracking-system-fields-cachedstats)
    - [currentStats](#statistics-tracking-system-fields-currentstats)
    - [efficiencyScore](#statistics-tracking-system-fields-efficiencyscore)
    - [killScore](#statistics-tracking-system-fields-killscore)
    - [lastLevelStats](#statistics-tracking-system-fields-lastlevelstats)
    - [rescueScore](#statistics-tracking-system-fields-rescuescore)
    - [totalMooks](#statistics-tracking-system-fields-totalmooks)
- [Brutality Scoring System](#brutality-scoring-system)
  - [Methods](#brutality-scoring-system-methods)
    - [AddBrotality](#brutality-scoring-system-methods-addbrotality)
    - [AddBrotalityGrace](#brutality-scoring-system-methods-addbrotalitygrace)
    - [CalculateBrotality](#brutality-scoring-system-methods-calculatebrotality)
    - [CalculateBrotalityLevel](#brutality-scoring-system-methods-calculatebrotalitylevel)
    - [CalculateStealth](#brutality-scoring-system-methods-calculatestealth)
    - [GetBrotalityLevel](#brutality-scoring-system-methods-getbrotalitylevel)
    - [GetBrotalometerValue](#brutality-scoring-system-methods-getbrotalometervalue)
    - [GetMusicIntensity](#brutality-scoring-system-methods-getmusicintensity)
    - [NotifyCaptureCheckPoint](#brutality-scoring-system-methods-notifycapturecheckpoint)
    - [ShowBrotalityScore](#brutality-scoring-system-methods-showbrotalityscore)
    - [Update](#brutality-scoring-system-methods-update)
  - [Fields](#brutality-scoring-system-fields)
    - [brotalitometerValue](#brutality-scoring-system-fields-brotalitometervalue)
    - [brotalityFifthBarValue](#brutality-scoring-system-fields-brotalityfifthbarvalue)
    - [brotalityFirstBarValue](#brutality-scoring-system-fields-brotalityfirstbarvalue)
    - [brotalityFourthBarValue](#brutality-scoring-system-fields-brotalityfourthbarvalue)
    - [brotalityGrace](#brutality-scoring-system-fields-brotalitygrace)
    - [brotalityLevel](#brutality-scoring-system-fields-brotalitylevel)
    - [brotalitySecondBarValue](#brutality-scoring-system-fields-brotalitysecondbarvalue)
    - [brotalityThirdBarValue](#brutality-scoring-system-fields-brotalitythirdbarvalue)
    - [lastBrotality](#brutality-scoring-system-fields-lastbrotality)
    - [lastKillTime](#brutality-scoring-system-fields-lastkilltime)
    - [musicIntensity](#brutality-scoring-system-fields-musicintensity)
- [Death Recording System](#death-recording-system)
  - [Methods](#death-recording-system-methods)
    - [AddToDeathList](#death-recording-system-methods-addtodeathlist)
    - [AddToDeathListRPC](#death-recording-system-methods-addtodeathlistrpc)
    - [AddToDeathListRPC](#death-recording-system-methods-addtodeathlistrpc)
    - [GetDeathObject](#death-recording-system-methods-getdeathobject)
    - [NotifyDeathType](#death-recording-system-methods-notifydeathtype)
    - [NotifyMookDeathType](#death-recording-system-methods-notifymookdeathtype)
    - [NotifyMookDeathType](#death-recording-system-methods-notifymookdeathtype)
- [Deathmatch Statistics](#deathmatch-statistics)
  - [Methods](#deathmatch-statistics-methods)
    - [AddDeathmatchDeathObject](#deathmatch-statistics-methods-adddeathmatchdeathobject)
    - [ClearDeathmatchDeathObjects](#deathmatch-statistics-methods-cleardeathmatchdeathobjects)
    - [GetDeathmatchKillObjects](#deathmatch-statistics-methods-getdeathmatchkillobjects)
- [Campaign Progress System](#campaign-progress-system)
  - [Fields](#campaign-progress-system-fields)
    - [brotalityPercentile](#campaign-progress-system-fields-brotalitypercentile)
    - [brotalityRank](#campaign-progress-system-fields-brotalityrank)
    - [levelAttempts](#campaign-progress-system-fields-levelattempts)
    - [stealthPercentile](#campaign-progress-system-fields-stealthpercentile)
    - [stealthRank](#campaign-progress-system-fields-stealthrank)
    - [timePercentile](#campaign-progress-system-fields-timepercentile)
    - [timeRank](#campaign-progress-system-fields-timerank)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### Awake

Initializes the singleton instance and creates a new LevelStats object for tracking
 current level statistics. Sets initial destruction count to 0.

---

<a id="unity-lifecycle--setup-methods-notifypause"></a>
#### NotifyPause

Handles pause state notifications for time tracking. Records pause start time when
 paused. Placeholder for pause duration calculation when unpaused (currently unused).

**Parameters:**
- **paused** (`bool`): True when game is paused, false when resumed

---

<a id="unity-lifecycle--setup-methods-notongui"></a>
#### NotOnGUI

Debug GUI display method (despite misleading name). Shows current level statistics
 including destruction count, kills/total enemies, formatted time, rescues/cages,
 brutality score, and brutality meter with scrollbar. Not actually disabled.

---

<a id="unity-lifecycle--setup-methods-start"></a>
#### Start

Initializes statistics tracking for the level start. Resets elapsed time to 0, sets
 brutality and time percentiles to -1, initializes brutality grace period to 6
 seconds, resets brutality level to 0, and loads existing campaign brutality totals
 if brutality scoring is enabled for the current campaign.

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-pausetime"></a>
#### pauseTime

Tracks the timestamp when the game was paused. Set to current Time.time when paused,
 used for pause duration tracking. Initialized to -1f indicating no pause has
 occurred yet.

---

<a id="networking--rpc"></a>
## Networking & RPC

<a id="networking--rpc-methods"></a>
### Methods

<a id="networking--rpc-methods-deserializestats"></a>
#### DeserializeStats

Deserializes received statistics data from network. Unpacks byte stream to populate
 current stats including all kill/alert counters, elapsed time, and level attempts.
 Creates new LevelStats if needed.

**Parameters:**
- **byteStream** (`Byte[]`): The serialized statistics data to unpack

---

<a id="networking--rpc-methods-packstate"></a>
#### PackState

Packs the current elapsed time into a network stream for multiplayer synchronization

**Parameters:**
- **stream** (`UnityStream`): The Unity network stream to serialize data to

**Returns:**
- The modified stream after serialization

---

<a id="networking--rpc-methods-serializestats"></a>
#### SerializeStats

Serializes current level statistics for network transmission. Packs destruction,
 kills, rescues, alert states, knife kills, unaware kills, elapsed time, and level
 attempts into byte array. Uses current stats or falls back to last level stats.

**Returns:**
- Serialized statistics data as byte array

---

<a id="networking--rpc-methods-unpackstate"></a>
#### UnpackState

Unpacks elapsed time from a network stream during multiplayer synchronization

**Parameters:**
- **stream** (`UnityStream`): The Unity network stream to deserialize data from

**Returns:**
- The stream after deserialization

---

<a id="statistics-tracking-system"></a>
## Statistics Tracking System

<a id="statistics-tracking-system-methods"></a>
### Methods

<a id="statistics-tracking-system-methods-cachestats"></a>
#### CacheStats

Caches the current level statistics for later aggregation (used by super
 checkpoints). If no cached stats exist, stores the current stats directly. If cached
 stats already exist, adds the current stats to them. Creates a new empty LevelStats
 object for continued tracking.

---

<a id="statistics-tracking-system-methods-calcandsubmitcampaignscore"></a>
#### CalcAndSubmitCampaignScore

Calculates total campaign statistics and submits them to leaderboards. Iterates
 through all level scores to sum brutality and time, then submits to Playtomic if
 using Badumna connection. Called at campaign completion.

---

<a id="statistics-tracking-system-methods-calculatetotaltime"></a>
#### CalculateTotalTime

Calculates and synchronizes the total elapsed time across all players. Gets time
 from current or last level stats and sends RPC to all players if host. Ensures
 consistent time tracking in multiplayer.

---

<a id="statistics-tracking-system-methods-clearcachedstats"></a>
#### ClearCachedStats

Clears the cached statistics buffer. Used to reset temporary stats storage between
 level attempts or when starting fresh.

---

<a id="statistics-tracking-system-methods-getcampaigntotalbrotality"></a>
#### GetCampaignTotalBrotality

Calculates and returns the total brutality score across all campaign levels. Sums
 calculated brutality values from each level's statistics. Also builds debug string
 with detailed breakdowns (unused).

**Returns:**
- Total brutality score for the entire campaign

---

<a id="statistics-tracking-system-methods-getcampaigntotaltime"></a>
#### GetCampaignTotalTime

Calculates and returns the total time spent across all campaign levels. Iterates
 through campaign score dictionary summing elapsed times. Also builds detailed debug
 string with per-level statistics (unused).

**Returns:**
- Total elapsed time across all completed campaign levels

---

<a id="statistics-tracking-system-methods-getdeathscount"></a>
#### GetDeathsCount

Returns the total number of recorded deaths from the last completed level's death
 list.

**Returns:**
- The count of death objects in the last level's death list

---

<a id="statistics-tracking-system-methods-gettime"></a>
#### GetTime

Gets the elapsed time from the last completed level's statistics.

**Returns:**
- The elapsed time in seconds from the last level stats

---

<a id="statistics-tracking-system-methods-gettimestring"></a>
#### GetTimeString

Converts the current level's elapsed time into a formatted time string in MM:SS.T
 format (where T is tenths of seconds).

**Returns:**
- Formatted time string showing minutes, seconds, and tenths

---

<a id="statistics-tracking-system-methods-gettimestring"></a>
#### GetTimeString

Converts a time value in seconds to a formatted string in MM:SS.T format (where T is
 tenths of seconds).

**Parameters:**
- **time** (`float`): Time in seconds to format

**Returns:**
- Formatted time string showing minutes, seconds, and tenths

---

<a id="statistics-tracking-system-methods-loglevelscore"></a>
#### LogLevelScore

Stores level statistics in the campaign score dictionary. Creates the dictionary if
 needed and replaces existing scores for the same level number. Used internally after
 level completion.

**Parameters:**
- **levelNum** (`int`): The level number identifier
- **time** (`float`): Time taken to complete the level
- **brotality** (`Int64`): Brutality score (unused in current implementation)
- **stealth** (`Int64`): Stealth score (unused in current implementation)
- **kills** (`int`): Number of enemies killed
- **levelAttempts** (`int`): Number of attempts to complete the level

---

<a id="statistics-tracking-system-methods-notifyblockdestroyed"></a>
#### NotifyBlockDestroyed

Records terrain destruction for brutality scoring. Called when any block is
 destroyed. Adds 0.1 to totalBrotality and increments destruction counter.

**Parameters:**
- **block** (`Block`): The block that was destroyed

---

<a id="statistics-tracking-system-methods-notifyknifedmook"></a>
#### NotifyKnifedMook

Records when a mook is killed by a knife attack. Called from mook damage handling
 when death is caused by knife damage type. Increments the mooksKnifed statistic for
 stealth tracking.

**Parameters:**
- **mook** (`Mook`): The mook that was knifed

---

<a id="statistics-tracking-system-methods-notifylevelfinished"></a>
#### NotifyLevelFinished

Handles all statistics processing when a level ends. Records death counts by
 hero/mook type for campaign tracking, merges cached stats on success, calculates
 stealth score, logs level score to campaign dictionary, and resets or increments
 level attempts based on result.

**Parameters:**
- **result** (`LevelResult`): Whether the level was completed successfully or failed

---

<a id="statistics-tracking-system-methods-notifylevelloaded"></a>
#### NotifyLevelLoaded

Records the total number of mooks at level start by storing the current totalMooks
 count. Called when a level finishes loading to establish the baseline mook count for
 completion percentage tracking.

---

<a id="statistics-tracking-system-methods-notifymookdeath"></a>
#### NotifyMookDeath

Records a mook death for statistics tracking. Increments kill count, updates
 brutality score based on kill timing (combo multiplier if kills within 0.5 seconds),
 sets brutality grace periods, adds 1 brutality point and 1 music intensity, updates
 last kill time, and tracks stealth kills if the mook was unaware.

**Parameters:**
- **mook** (`Mook`): The mook that died

---

<a id="statistics-tracking-system-methods-notifymookheardsound"></a>
#### NotifyMookHeardSound

Increments the count of mooks that have heard suspicious sounds. Only counts living
 mooks that can be added to statistics.

**Parameters:**
- **mook** (`Mook`): The mook that heard a sound

---

<a id="statistics-tracking-system-methods-notifymookseenbro"></a>
#### NotifyMookSeenBro

Notifies the statistics system when a mook has seen a bro (player). Called when AI
 becomes aware of player presence. Increments the mooksHalfAlerted counter if
 conditions are met.

**Parameters:**
- **mook** (`Mook`): The mook that has spotted a bro

---

<a id="statistics-tracking-system-methods-notifymooktryshootatbbro"></a>
#### NotifyMookTryShootAtBBro

Records when a mook attempts to shoot at a bro. Called by enemy AI when entering
 shooting state. Increments mooksFullyAlerted to track complete enemy awareness.

**Parameters:**
- **mook** (`Mook`): The mook attempting to shoot

---

<a id="statistics-tracking-system-methods-notifyrescue"></a>
#### NotifyRescue

Records a prisoner rescue event. Adds 3 brutality points, sets grace period based on
 current brutality level (unused grace calculation), and increments rescue counter.
 Called when players free prisoners from cages.

---

<a id="statistics-tracking-system-methods-notifytankdeath"></a>
#### NotifyTankDeath

Records a tank death for statistics and world map campaign tracking. Updates vehicle
 death counters in world map saves, sets last kill time, adds 10 brutality points and
 4 music intensity, and sets brutality grace period to 5 seconds (then immediately to
 1 second). Tracks as vehicle type in campaign statistics.

**Parameters:**
- **tank** (`Tank`): The tank that was destroyed

---

<a id="statistics-tracking-system-methods-notifytruckdeath"></a>
#### NotifyTruckDeath

Records a truck death for statistics and world map campaign tracking. Updates
 vehicle death counters in world map saves, sets last kill time, adds 5 brutality
 points and 3 music intensity, and sets brutality grace period to 4 seconds (then
 immediately to 1 second). Tracks as vehicle type in campaign statistics.

**Parameters:**
- **tank** (`Tank`): The truck (Tank instance) that was destroyed

---

<a id="statistics-tracking-system-methods-registermook"></a>
#### RegisterMook

Registers a mook as part of the level's total mook count for statistics tracking.
 Only counts mooks that return true from CanAddToStatistics().

**Parameters:**
- **mook** (`Mook`): The mook instance to register for statistics tracking

---

<a id="statistics-tracking-system-methods-registerrescuebro"></a>
#### RegisterRescueBro

Increments the total cage/rescue count for the current level statistics. Called when
 a bro rescue cage is discovered in the level.

---

<a id="statistics-tracking-system-methods-resetscore"></a>
#### ResetScore

Resets all campaign scoring data. Clears the campaign score dictionary and
 deathmatch death objects. Called when starting a new campaign or resetting progress.

---

<a id="statistics-tracking-system-methods-settotaltime"></a>
#### SetTotalTime

RPC method that sets the synchronized total time value. Called by host to update all
 players' elapsed time. Updates currentStats.elapsedTime if stats exist.

**Parameters:**
- **totatTime** (`float`): The synchronized total time value

---

<a id="statistics-tracking-system-fields"></a>
### Fields

<a id="statistics-tracking-system-fields-cachedstats"></a>
#### cachedStats

Temporary storage for statistics during level transitions or checkpoints

---

<a id="statistics-tracking-system-fields-currentstats"></a>
#### currentStats

Active statistics being tracked for the current level in progress

---

<a id="statistics-tracking-system-fields-efficiencyscore"></a>
#### efficiencyScore

Score based on completion efficiency (unused in current implementation)

---

<a id="statistics-tracking-system-fields-killscore"></a>
#### killScore

Score points awarded for kills (unused in current implementation)

---

<a id="statistics-tracking-system-fields-lastlevelstats"></a>
#### lastLevelStats

Statistics from the most recently completed level

---

<a id="statistics-tracking-system-fields-rescuescore"></a>
#### rescueScore

Score points awarded for rescuing bros (unused in current implementation)

---

<a id="statistics-tracking-system-fields-totalmooks"></a>
#### totalMooks

Running count of total mooks spawned across all levels in the current session

---

<a id="brutality-scoring-system"></a>
## Brutality Scoring System

<a id="brutality-scoring-system-methods"></a>
### Methods

<a id="brutality-scoring-system-methods-addbrotality"></a>
#### AddBrotality

Adds points to the brutality score and music intensity. Adds the specified amount to
 totalBrotality and musicIntensity. Sets grace period to 1 second (5+ points) or
 extends existing grace if less than 1 second (under 5 points).

**Parameters:**
- **extra** (`int`): The amount of brutality points to add

---

<a id="brutality-scoring-system-methods-addbrotalitygrace"></a>
#### AddBrotalityGrace

Extends the brutality grace period timer. Sets grace period to the specified value
 if greater than current. Grace period prevents brutality score decay temporarily
 after actions.

**Parameters:**
- **grace** (`float`): The grace period duration in seconds to potentially set

---

<a id="brutality-scoring-system-methods-calculatebrotality"></a>
#### CalculateBrotality

Calculates the final brutality score from level statistics. Subtracts penalties from
 total, multiplies by 10, rounds up, then multiplies by 10 again. Ensures scores are
 rounded to nearest 100.

**Parameters:**
- **stats** (`LevelStats`): The level statistics to calculate brutality from

**Returns:**
- Final brutality score as a long value

---

<a id="brutality-scoring-system-methods-calculatebrotalitylevel"></a>
#### CalculateBrotalityLevel

Determines brutality level based on current score value. Sets level 0-5 based on
 thresholds: 0 (≤12), 1 (≤37), 2 (≤87), 3 (≤162), 4 (≤362), 5 (>362). Updates
 static brotalityLevel field.

**Parameters:**
- **brotalityValue** (`float`): The current brutality score to evaluate

---

<a id="brutality-scoring-system-methods-calculatestealth"></a>
#### CalculateStealth

Placeholder method for stealth score calculation. Currently empty - stealth scoring
 system not implemented. Intended to evaluate undetected kills and silent
 progression.

---

<a id="brutality-scoring-system-methods-getbrotalitylevel"></a>
#### GetBrotalityLevel

Returns the current brutality level (0-5). Level determines score decay rate and
 visual feedback intensity. Static accessor for the private brotalityLevel field.

**Returns:**
- Current brutality level from 0 (lowest) to 5 (highest)

---

<a id="brutality-scoring-system-methods-getbrotalometervalue"></a>
#### GetBrotalometerValue

Gets the current brutality meter value, which represents total brutality minus
 penalties.

**Returns:**
- The current brutality meter value as displayed on the HUD

---

<a id="brutality-scoring-system-methods-getmusicintensity"></a>
#### GetMusicIntensity

Gets the current music intensity value that drives dynamic music changes based on
 combat action. Increased by kills and decreased over time when not in combat.

**Returns:**
- The current music intensity value

---

<a id="brutality-scoring-system-methods-notifycapturecheckpoint"></a>
#### NotifyCaptureCheckPoint

Awards brutality bonus for capturing a checkpoint. Adds 3 brutality points and sets
 brutality grace period to 5 seconds (then immediately to 1 second). Does nothing if
 level is already finished.

---

<a id="brutality-scoring-system-methods-showbrotalityscore"></a>
#### ShowBrotalityScore

Determines whether brutality score should be displayed based on current campaign
 settings. Returns true only if a campaign is loaded with a header that has brutality
 scoreboard enabled and the game is not in edit mode.

**Returns:**
- True if brutality score should be shown, false otherwise

---

<a id="brutality-scoring-system-methods-update"></a>
#### Update

Unity Update method that manages brutality scoring mechanics. Handles grace period
 countdown, brutality decay rates based on level (3-50 per second), applies decay
 multipliers for extended inactivity (up to 3x), manages music intensity fadeout,
 calculates brutality meter display value, updates brutality level thresholds, and
 tracks elapsed time when unpaused.

---

<a id="brutality-scoring-system-fields"></a>
### Fields

<a id="brutality-scoring-system-fields-brotalitometervalue"></a>
#### brotalitometerValue

Current visual fill level of the brutality meter UI (unused)

---

<a id="brutality-scoring-system-fields-brotalityfifthbarvalue"></a>
#### brotalityFifthBarValue

Deprecated constant that was likely used for visual brutality bar display. Value of
 200f represents the fifth threshold level. No longer used in current implementation.

---

<a id="brutality-scoring-system-fields-brotalityfirstbarvalue"></a>
#### brotalityFirstBarValue

Brutality score threshold for filling the first bar of the brutality meter (12
 points)

---

<a id="brutality-scoring-system-fields-brotalityfourthbarvalue"></a>
#### brotalityFourthBarValue

Deprecated constant that was likely used for visual brutality bar display. Value of
 75f represents the fourth threshold level. No longer used in current implementation.

---

<a id="brutality-scoring-system-fields-brotalitygrace"></a>
#### brotalityGrace

Grace period timer for maintaining brutality multiplier chains (unused)

---

<a id="brutality-scoring-system-fields-brotalitylevel"></a>
#### brotalityLevel

Tracks the current brutality level (0-5) based on brotalitometerValue thresholds.
 Used by UI elements like MookAlertLevelIndicator to display alert icons. Level 0:
 <=12, Level 1: <=37, Level 2: <=87, Level 3: <=162, Level 4: <=362,
 Level 5: >362. Reset to 0 at level start.

---

<a id="brutality-scoring-system-fields-brotalitysecondbarvalue"></a>
#### brotalitySecondBarValue

Deprecated constant that was likely used for visual brutality bar display. Value of
 25f represents the second threshold level. No longer used in current implementation.

---

<a id="brutality-scoring-system-fields-brotalitythirdbarvalue"></a>
#### brotalityThirdBarValue

Deprecated constant that was likely used for visual brutality bar display. Value of
 50f represents the third threshold level. No longer used in current implementation.

---

<a id="brutality-scoring-system-fields-lastbrotality"></a>
#### lastBrotality

Previous brutality score value (unused in current implementation)

---

<a id="brutality-scoring-system-fields-lastkilltime"></a>
#### lastKillTime

Timestamp of the most recent kill, used for brutality multiplier timing

---

<a id="brutality-scoring-system-fields-musicintensity"></a>
#### musicIntensity

Music intensity level based on recent player actions (unused)

---

<a id="death-recording-system"></a>
## Death Recording System

<a id="death-recording-system-methods"></a>
### Methods

<a id="death-recording-system-methods-addtodeathlist"></a>
#### AddToDeathList

Adds a death object to the current level's death list if it doesn't already exist.
 Checks for null objects and validates that statistics tracking is initialized.
 Prevents duplicate entries by checking if a death with the same unit ID already
 exists.

**Parameters:**
- **deathObj** (`DeathObject`): The death object to add to the tracking list

---

<a id="death-recording-system-methods-addtodeathlistrpc"></a>
#### AddToDeathListRPC

RPC method that creates and adds a mook death object to the current level's death
 list. Called on all clients to synchronize death tracking.

**Parameters:**
- **nid** (`NID`): Network ID of the unit that died
- **deathType** (`DeathType`): The type/cause of death
- **mookType** (`MookType`): The type of mook that died
- **xI** (`float`): X position where death occurred
- **yI** (`float`): Y position where death occurred

---

<a id="death-recording-system-methods-addtodeathlistrpc"></a>
#### AddToDeathListRPC

RPC method that creates and adds a hero death object to the current level's death
 list. Called on all clients to synchronize death tracking.

**Parameters:**
- **nid** (`NID`): Network ID of the hero that died
- **deathType** (`DeathType`): The type/cause of death
- **mookType** (`HeroType`): The type of hero that died (parameter name is legacy)
- **xI** (`float`): X position where death occurred
- **yI** (`float`): Y position where death occurred

---

<a id="death-recording-system-methods-getdeathobject"></a>
#### GetDeathObject

Retrieves a specific death object from the last level's death list by index. Used by
 the level over screen to display death replay information.

**Parameters:**
- **deathIndex** (`int`): The index of the death object to retrieve

**Returns:**
- The DeathObject at the specified index, or null if index is out of bounds

---

<a id="death-recording-system-methods-notifydeathtype"></a>
#### NotifyDeathType

Records and broadcasts a death event to all players via RPC. Only processes non-None
 and non-Unassigned death types when the level is not finished. Sends death
 information including unit ID, type, death cause, and position.

**Parameters:**
- **nid** (`NID`): Network ID of the unit that died
- **mookType** (`MookType`): The type of mook that died
- **deathType** (`DeathType`): The type/cause of death
- **xI** (`float`): X position where death occurred
- **yI** (`float`): Y position where death occurred

---

<a id="death-recording-system-methods-notifymookdeathtype"></a>
#### NotifyMookDeathType

Records and broadcasts a mook death with specific death type to all players via RPC.
 Extracts mook properties (ID, type, position) and sends death notification if death
 type is valid and level is not finished.

**Parameters:**
- **mook** (`Mook`): The mook that died
- **deathType** (`DeathType`): The type/cause of death

---

<a id="death-recording-system-methods-notifymookdeathtype"></a>
#### NotifyMookDeathType

Records and broadcasts a hero (bro) death with specific death type to all players
 via RPC. Extracts hero properties (ID, type, position) and sends death notification
 if death type is valid and level is not finished.

**Parameters:**
- **vanDamme** (`TestVanDammeAnim`): The hero/bro that died
- **deathType** (`DeathType`): The type/cause of death

---

<a id="deathmatch-statistics"></a>
## Deathmatch Statistics

<a id="deathmatch-statistics-methods"></a>
### Methods

<a id="deathmatch-statistics-methods-adddeathmatchdeathobject"></a>
#### AddDeathmatchDeathObject

Records a death event in deathmatch mode, tracking which player scored the kill

**Parameters:**
- **killer** (`int`): The player index who scored the kill (0-3)
- **deathObject** (`DeathObject`): The death object containing information about the death event

---

<a id="deathmatch-statistics-methods-cleardeathmatchdeathobjects"></a>
#### ClearDeathmatchDeathObjects

Clears all recorded deathmatch kills for all players

---

<a id="deathmatch-statistics-methods-getdeathmatchkillobjects"></a>
#### GetDeathmatchKillObjects

Retrieves all death objects (kills) recorded for a specific player in deathmatch

**Parameters:**
- **player** (`int`): The player index (0-3) to get kills for

**Returns:**
- List of death objects representing kills by this player, or null if no data exists

---

<a id="campaign-progress-system"></a>
## Campaign Progress System

<a id="campaign-progress-system-fields"></a>
### Fields

<a id="campaign-progress-system-fields-brotalitypercentile"></a>
#### brotalityPercentile

The percentile ranking for brutality score (0-100, where 0 means top percentile)

---

<a id="campaign-progress-system-fields-brotalityrank"></a>
#### brotalityRank

The player's global rank for brutality score on the current campaign leaderboard

---

<a id="campaign-progress-system-fields-levelattempts"></a>
#### levelAttempts

Tracks the number of attempts made on the current level before successful completion

---

<a id="campaign-progress-system-fields-stealthpercentile"></a>
#### stealthPercentile

The percentile ranking for stealth score (0-100, where 0 means top percentile)

---

<a id="campaign-progress-system-fields-stealthrank"></a>
#### stealthRank

The player's global rank for stealth score on the current campaign leaderboard

---

<a id="campaign-progress-system-fields-timepercentile"></a>
#### timePercentile

The percentile ranking for completion time (0-100, where 0 means top percentile)

---

<a id="campaign-progress-system-fields-timerank"></a>
#### timeRank

The player's global rank for completion time on the current campaign leaderboard

---
