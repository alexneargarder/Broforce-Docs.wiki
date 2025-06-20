# HeroUnlockController

## Table of Contents
- [Hero Unlock System](#hero-unlock-system)
  - [Methods](#hero-unlock-system-methods)
    - [AreAnyMoreBrosAvailableToBeSavedInHardcoreMode](#hero-unlock-system-methods-areanymorebrosavailabletobesavedinhardcoremode)
    - [CheckFreedBrosUnlocks](#hero-unlock-system-methods-checkfreedbrosunlocks)
    - [ClearHeroUnlockIntervals](#hero-unlock-system-methods-clearherounlockintervals)
    - [ClearUnlocks](#hero-unlock-system-methods-clearunlocks)
    - [FreeBro](#hero-unlock-system-methods-freebro)
    - [GetNextHeroToBeUnlocked](#hero-unlock-system-methods-getnextherotobeunlocked)
    - [GetNumberOfRescuesFromSinceUnlock](#hero-unlock-system-methods-getnumberofrescuesfromsinceunlock)
    - [GetNumberOfRescuesToNextUnlock](#hero-unlock-system-methods-getnumberofrescuestonextunlock)
    - [GetUnlockedHeroes](#hero-unlock-system-methods-getunlockedheroes)
    - [Initialize](#hero-unlock-system-methods-initialize)
    - [IsAvailableInCampaign](#hero-unlock-system-methods-isavailableincampaign)
    - [IsExpendaBro](#hero-unlock-system-methods-isexpendabro)
    - [MakeSureTheresEnoughUnlockedBrosForAllTheJoinedPlayers](#hero-unlock-system-methods-makesuretheresenoughunlockedbrosforallthejoinedplayers)
    - [UnlockAllBros](#hero-unlock-system-methods-unlockallbros)
    - [UnlockEverythingButBroheart](#hero-unlock-system-methods-unlockeverythingbutbroheart)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [IsDeathMatchBro](#helper--utility-methods-isdeathmatchbro)

<a id="hero-unlock-system"></a>
## Hero Unlock System

<a id="hero-unlock-system-methods"></a>
### Methods

<a id="hero-unlock-system-methods-areanymorebrosavailabletobesavedinhardcoremode"></a>
#### AreAnyMoreBrosAvailableToBeSavedInHardcoreMode

Checks if there are any heroes left to rescue in hardcore mode. Compares all
 unlocked heroes against those already available or dead in the current hardcore save
 to determine if more can be rescued.

**Returns:**
- True if there are heroes that can still be rescued in hardcore mode, false if all are either available or dead.

---

<a id="hero-unlock-system-methods-checkfreedbrosunlocks"></a>
#### CheckFreedBrosUnlocks

Checks if the current freed prisoner count has reached any hero unlock thresholds
 and unlocks the appropriate heroes. Also sets the next hero type for immediate
 availability.

**Parameters:**
- **announce** (`bool`): If true, displays an announcement when heroes are unlocked.

---

<a id="hero-unlock-system-methods-clearherounlockintervals"></a>
#### ClearHeroUnlockIntervals

Clears the cached hero unlock interval data and forces it to regenerate. The method
 also accesses the first unlock interval to trigger regeneration of the dictionary.

---

<a id="hero-unlock-system-methods-clearunlocks"></a>
#### ClearUnlocks

Resets all hero unlocks and clears the unlock progression data. If in exhibition
 build mode, also clears the cached unlock intervals to force regeneration.

---

<a id="hero-unlock-system-methods-freebro"></a>
#### FreeBro

Handles the rescue of a prisoner and associated hero unlock progression. In hardcore
 mode, randomly selects an available hero to add to the player's roster. In normal
 mode, increments the freed prisoner counter through PlayerProgress.

---

<a id="hero-unlock-system-methods-getnextherotobeunlocked"></a>
#### GetNextHeroToBeUnlocked

Determines which hero will be unlocked next based on the current rescue count.
 Iterates through the unlock intervals to find the next hero that hasn't been reached
 yet.

**Returns:**
- The HeroType that will be unlocked next, or HeroType.None if all heroes are unlocked.

---

<a id="hero-unlock-system-methods-getnumberofrescuesfromsinceunlock"></a>
#### GetNumberOfRescuesFromSinceUnlock

Calculates how many rescues have been performed since the last hero was unlocked.
 Used for tracking progress between unlock milestones.

**Returns:**
- The number of rescues since the last unlock, or 0 if no unlocks have occurred yet.

---

<a id="hero-unlock-system-methods-getnumberofrescuestonextunlock"></a>
#### GetNumberOfRescuesToNextUnlock

Calculates how many more prisoner rescues are needed to unlock the next hero. Used
 by the level complete screen to show unlock progress to players.

**Returns:**
- The number of rescues needed until the next hero unlock, or -1 if all heroes are unlocked.

---

<a id="hero-unlock-system-methods-getunlockedheroes"></a>
#### GetUnlockedHeroes

Gets a list of all currently unlocked heroes available for selection. Filters out
 heroes that aren't compatible with certain game modes (death match, explosion run,
 etc.) and optionally excludes heroes that haven't been played yet.

**Parameters:**
- **ignoreYetToBeSeenHeroes** (`bool`): If true, excludes newly unlocked heroes that haven't been played yet.

**Returns:**
- A list of HeroType values representing all unlocked and available heroes.

---

<a id="hero-unlock-system-methods-initialize"></a>
#### Initialize

Initializes the hero unlock system at game start. Removes any unlocked heroes that
 aren't available in the current campaign, checks for any new unlocks based on freed
 prisoner count, and preserves the next hero selection if valid.

---

<a id="hero-unlock-system-methods-isavailableincampaign"></a>
#### IsAvailableInCampaign

Checks if a specific hero can be unlocked in the current campaign mode. Heroes must
 be part of the unlock progression to be available (some heroes like Expendabros are
 special unlocks).

**Parameters:**
- **hero** (`HeroType`): The hero type to check for campaign availability.

**Returns:**
- True if the hero can be unlocked through normal campaign progression, false otherwise.

---

<a id="hero-unlock-system-methods-isexpendabro"></a>
#### IsExpendaBro

Determines if a hero is one of the Expendabros characters (special cross-promotion
 heroes from The Expendables movie franchise). These heroes have special unlock
 conditions.

**Parameters:**
- **hero** (`HeroType`): The hero type to check.

**Returns:**
- True if the hero is an Expendabro (LeeBroxmas, BroneyRoss, etc.), false otherwise.

---

<a id="hero-unlock-system-methods-makesuretheresenoughunlockedbrosforallthejoinedplayers"></a>
#### MakeSureTheresEnoughUnlockedBrosForAllTheJoinedPlayers

Ensures that enough heroes are unlocked to support all joined players. In exhibition
 builds, unlocks 4 specific heroes. In normal gameplay, automatically increases the
 freed prisoner count to unlock enough heroes for the player count.

---

<a id="hero-unlock-system-methods-unlockallbros"></a>
#### UnlockAllBros

Debug method that instantly unlocks all heroes by setting the freed prisoner count
 to 99999 and checking for unlocks. Used for testing purposes.

---

<a id="hero-unlock-system-methods-unlockeverythingbutbroheart"></a>
#### UnlockEverythingButBroheart

Debug method that unlocks all heroes except BroveHeart by setting the freed prisoner
 count to 399. BroveHeart requires 400 rescues, so this leaves only that hero locked.

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-isdeathmatchbro"></a>
#### IsDeathMatchBro

Determines if a hero is available for selection in death match and similar
 competitive game modes. Most heroes are available except for a few special cases
 like CaseyBroback.

**Parameters:**
- **nextHeroType** (`HeroType`): The hero type to check for death match availability.

**Returns:**
- True if the hero can be used in death match modes, false otherwise.

---
