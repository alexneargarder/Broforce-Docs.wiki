# Sound

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [LateUpdate](#unity-lifecycle--setup-methods-lateupdate)
    - [OnEnable](#unity-lifecycle--setup-methods-onenable)
    - [Start](#unity-lifecycle--setup-methods-start)
  - [Fields](#unity-lifecycle--setup-fields)
    - [isInMenuScreen](#unity-lifecycle--setup-fields-isinmenuscreen)
    - [playAutomatically](#unity-lifecycle--setup-fields-playautomatically)
    - [playDelay](#unity-lifecycle--setup-fields-playdelay)
- [Audio System Management](#audio-system-management)
  - [Methods](#audio-system-management-methods)
    - [GetInstance](#audio-system-management-methods-getinstance)
    - [Pause](#audio-system-management-methods-pause)
    - [PlayAnnouncer](#audio-system-management-methods-playannouncer)
    - [PlayAnnouncer](#audio-system-management-methods-playannouncer)
    - [Resume](#audio-system-management-methods-resume)
    - [SetPosition](#audio-system-management-methods-setposition)
  - [Properties](#audio-system-management-properties)
    - [MusicEnabled](#audio-system-management-properties-musicenabled)
  - [Fields](#audio-system-management-fields)
    - [instance](#audio-system-management-fields-instance)
    - [music](#audio-system-management-fields-music)
- [Music Playback & Control](#music-playback--control)
  - [Methods](#music-playback--control-methods)
    - [FadeInLevelMusic](#music-playback--control-methods-fadeinlevelmusic)
    - [FadeInMusic](#music-playback--control-methods-fadeinmusic)
    - [FadeMusic](#music-playback--control-methods-fademusic)
    - [FadeOutMusic](#music-playback--control-methods-fadeoutmusic)
    - [GetBossMusicVolumeM](#music-playback--control-methods-getbossmusicvolumem)
    - [GetVictorySting](#music-playback--control-methods-getvictorysting)
    - [IsVictoryStingPlaying](#music-playback--control-methods-isvictorystingplaying)
    - [PlayDeathMusic](#music-playback--control-methods-playdeathmusic)
    - [PlayMainMusic](#music-playback--control-methods-playmainmusic)
    - [PlayMusic](#music-playback--control-methods-playmusic)
    - [PlayVictorySting](#music-playback--control-methods-playvictorysting)
    - [PlayVictoryStingInternal](#music-playback--control-methods-playvictorystinginternal)
  - [Fields](#music-playback--control-fields)
    - [alertnessCounter](#music-playback--control-fields-alertnesscounter)
    - [currentIntensityMusicVolume](#music-playback--control-fields-currentintensitymusicvolume)
    - [deathClip](#music-playback--control-fields-deathclip)
    - [fadeSpeed](#music-playback--control-fields-fadespeed)
    - [fading](#music-playback--control-fields-fading)
    - [fadingInMusic](#music-playback--control-fields-fadinginmusic)
    - [fadingOutMusic](#music-playback--control-fields-fadingoutmusic)
    - [highAlienClip](#music-playback--control-fields-highalienclip)
    - [highDesertClip](#music-playback--control-fields-highdesertclip)
    - [highFactoryClip](#music-playback--control-fields-highfactoryclip)
    - [highHellClip](#music-playback--control-fields-highhellclip)
    - [highIntensityMusic](#music-playback--control-fields-highintensitymusic)
    - [highIntensityMusicClip](#music-playback--control-fields-highintensitymusicclip)
    - [highIntensityTime](#music-playback--control-fields-highintensitytime)
    - [highJungleBlueSkyClip](#music-playback--control-fields-highjungleblueskyclip)
    - [highJungleRedSkyClip](#music-playback--control-fields-highjungleredskyclip)
    - [highOriginalMusicClip](#music-playback--control-fields-highoriginalmusicclip)
    - [isVictoryStingPlaying](#music-playback--control-fields-isvictorystingplaying)
    - [lowAlienClip](#music-playback--control-fields-lowalienclip)
    - [lowDesertClip](#music-playback--control-fields-lowdesertclip)
    - [lowFactoryClip](#music-playback--control-fields-lowfactoryclip)
    - [lowHellClip](#music-playback--control-fields-lowhellclip)
    - [lowIntensityMusic](#music-playback--control-fields-lowintensitymusic)
    - [lowIntensityMusicClip](#music-playback--control-fields-lowintensitymusicclip)
    - [lowJungleBlueSkyClip](#music-playback--control-fields-lowjungleblueskyclip)
    - [lowJungleRedSkyClip](#music-playback--control-fields-lowjungleredskyclip)
    - [lowOriginalMusicClip](#music-playback--control-fields-loworiginalmusicclip)
    - [musicClip](#music-playback--control-fields-musicclip)
    - [musicOn](#music-playback--control-fields-musicon)
    - [musicStartTime](#music-playback--control-fields-musicstarttime)
    - [musicVolumeCaseSpecificMultiplier](#music-playback--control-fields-musicvolumecasespecificmultiplier)
    - [overrideVolumeLevel](#music-playback--control-fields-overridevolumelevel)
    - [playingIntensityIntro](#music-playback--control-fields-playingintensityintro)
    - [shopMusicElevatorJingle](#music-playback--control-fields-shopmusicelevatorjingle)
    - [starSpangledBanner](#music-playback--control-fields-starspangledbanner)
    - [useMusicIntensity](#music-playback--control-fields-usemusicintensity)
    - [victorySting](#music-playback--control-fields-victorysting)
- [Ambient Sound Management](#ambient-sound-management)
  - [Methods](#ambient-sound-management-methods)
    - [CheckInitialAmbience](#ambient-sound-management-methods-checkinitialambience)
    - [PlayAmbientSource](#ambient-sound-management-methods-playambientsource)
    - [PlayAutomaticAmbient](#ambient-sound-management-methods-playautomaticambient)
    - [SetAmbientToAlienCave](#ambient-sound-management-methods-setambienttoaliencave)
    - [SetAmbientToBurningJungle](#ambient-sound-management-methods-setambienttoburningjungle)
    - [SetAmbientToCave](#ambient-sound-management-methods-setambienttocave)
    - [SetAmbientToCity](#ambient-sound-management-methods-setambienttocity)
    - [SetAmbientToDesert](#ambient-sound-management-methods-setambienttodesert)
    - [SetAmbientToHeavyRain](#ambient-sound-management-methods-setambienttoheavyrain)
    - [SetAmbientToHell](#ambient-sound-management-methods-setambienttohell)
    - [SetAmbientToHellFirey](#ambient-sound-management-methods-setambienttohellfirey)
    - [SetAmbientToJungle](#ambient-sound-management-methods-setambienttojungle)
    - [SetAmbientToLightRain](#ambient-sound-management-methods-setambienttolightrain)
    - [StopAmbience](#ambient-sound-management-methods-stopambience)
    - [StopRainAmbience](#ambient-sound-management-methods-stoprainambience)
    - [SwitchAmbienceTo](#ambient-sound-management-methods-switchambienceto)
  - [Fields](#ambient-sound-management-fields)
    - [ambienceStartDelay](#ambient-sound-management-fields-ambiencestartdelay)
    - [ambienceVolume](#ambient-sound-management-fields-ambiencevolume)
    - [ambientBackground](#ambient-sound-management-fields-ambientbackground)
    - [ambientEffectDelay](#ambient-sound-management-fields-ambienteffectdelay)
    - [ambientEffects](#ambient-sound-management-fields-ambienteffects)
    - [playingAmbient](#ambient-sound-management-fields-playingambient)
    - [soundHolderAmbient](#ambient-sound-management-fields-soundholderambient)
    - [soundholderAmbientCave](#ambient-sound-management-fields-soundholderambientcave)
    - [soundholderAmbientCaveAlien](#ambient-sound-management-fields-soundholderambientcavealien)
    - [soundholderAmbientCity](#ambient-sound-management-fields-soundholderambientcity)
    - [soundholderAmbientDesert](#ambient-sound-management-fields-soundholderambientdesert)
    - [soundholderAmbientHeavyRain](#ambient-sound-management-fields-soundholderambientheavyrain)
    - [soundholderAmbientHell](#ambient-sound-management-fields-soundholderambienthell)
    - [soundholderAmbientHellFirey](#ambient-sound-management-fields-soundholderambienthellfirey)
    - [soundholderAmbientJungle](#ambient-sound-management-fields-soundholderambientjungle)
    - [soundholderAmbientJungleBurning](#ambient-sound-management-fields-soundholderambientjungleburning)
    - [soundholderAmbientRainy](#ambient-sound-management-fields-soundholderambientrainy)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [DisableLowPass](#helper--utility-methods-disablelowpass)
- [Boss Music System](#boss-music-system)
  - [Methods](#boss-music-system-methods)
    - [PlayBossFightMusic](#boss-music-system-methods-playbossfightmusic)
    - [PlayBossPulse](#boss-music-system-methods-playbosspulse)
    - [SetBossMusicVolume](#boss-music-system-methods-setbossmusicvolume)
  - [Fields](#boss-music-system-fields)
    - [bossFightClipAlien](#boss-music-system-fields-bossfightclipalien)
    - [bossFightClipCharlie](#boss-music-system-fields-bossfightclipcharlie)
    - [bossFightClipDelta](#boss-music-system-fields-bossfightclipdelta)
    - [bossFightClipDesert](#boss-music-system-fields-bossfightclipdesert)
    - [bossFightClipFinal](#boss-music-system-fields-bossfightclipfinal)
    - [bossFightClipForest](#boss-music-system-fields-bossfightclipforest)
    - [bossFightClipHell](#boss-music-system-fields-bossfightcliphell)
    - [bossFightClipJungle](#boss-music-system-fields-bossfightclipjungle)
    - [bossPulseAlien](#boss-music-system-fields-bosspulsealien)
    - [bossPulseAlienEpic](#boss-music-system-fields-bosspulsealienepic)
    - [bossPulseChaseHell](#boss-music-system-fields-bosspulsechasehell)
    - [bossPulseDolf](#boss-music-system-fields-bosspulsedolf)
    - [bossPulseElevator](#boss-music-system-fields-bosspulseelevator)
    - [bossPulseGoliath](#boss-music-system-fields-bosspulsegoliath)
    - [bossPulseHeavy](#boss-music-system-fields-bosspulseheavy)
    - [bossPulseHelicockter](#boss-music-system-fields-bosspulsehelicockter)
    - [bossPulseMammoth](#boss-music-system-fields-bosspulsemammoth)
    - [bossPulseMuscleTemple](#boss-music-system-fields-bosspulsemuscletemple)
    - [bossPulseSatan](#boss-music-system-fields-bosspulsesatan)
    - [bossPulseSuperSatan](#boss-music-system-fields-bosspulsesupersatan)
    - [bossPulseSwissArmy](#boss-music-system-fields-bosspulseswissarmy)
    - [bossPulseTerrorkockter](#boss-music-system-fields-bosspulseterrorkockter)
    - [bossVictoryClipAlien](#boss-music-system-fields-bossvictoryclipalien)
    - [bossVictoryClipCharlie](#boss-music-system-fields-bossvictoryclipcharlie)
    - [bossVictoryClipDelta](#boss-music-system-fields-bossvictoryclipdelta)
    - [bossVictoryClipDesert](#boss-music-system-fields-bossvictoryclipdesert)
    - [bossVictoryClipForest](#boss-music-system-fields-bossvictoryclipforest)
    - [bossVictoryClipHell](#boss-music-system-fields-bossvictorycliphell)
    - [bossVictoryClipJungle](#boss-music-system-fields-bossvictoryclipjungle)
    - [playingBossPulse](#boss-music-system-fields-playingbosspulse)
    - [playingMusicLoud](#boss-music-system-fields-playingmusicloud)
- [Sound Effects Playback](#sound-effects-playback)
  - [Methods](#sound-effects-playback-methods)
    - [PlaySoundEffect](#sound-effects-playback-methods-playsoundeffect)
    - [PlaySoundEffect](#sound-effects-playback-methods-playsoundeffect)
    - [PlaySoundEffect](#sound-effects-playback-methods-playsoundeffect)
    - [PlaySoundEffect](#sound-effects-playback-methods-playsoundeffect)
    - [PlaySoundEffectAt](#sound-effects-playback-methods-playsoundeffectat)
    - [PlaySoundEffectAt](#sound-effects-playback-methods-playsoundeffectat)
    - [PlaySoundEffectSpecial](#sound-effects-playback-methods-playsoundeffectspecial)
    - [PlaySoundEffectSpecial](#sound-effects-playback-methods-playsoundeffectspecial)
  - [Fields](#sound-effects-playback-fields)
    - [achievementSoundClip](#sound-effects-playback-fields-achievementsoundclip)
    - [brodownMusic](#sound-effects-playback-fields-brodownmusic)
    - [chainJangles](#sound-effects-playback-fields-chainjangles)
    - [chainSnap](#sound-effects-playback-fields-chainsnap)
    - [giveHalo](#sound-effects-playback-fields-givehalo)
    - [hasPlayedChargeSound](#sound-effects-playback-fields-hasplayedchargesound)
    - [hasPlayedCreatureSound](#sound-effects-playback-fields-hasplayedcreaturesound)
    - [hasPlayedEffectSound](#sound-effects-playback-fields-hasplayedeffectsound)
    - [hasPlayedExplosionSound](#sound-effects-playback-fields-hasplayedexplosionsound)
    - [hasPlayedHeroSound](#sound-effects-playback-fields-hasplayedherosound)
    - [hasPlayedSpeechSound](#sound-effects-playback-fields-hasplayedspeechsound)
    - [resurrectHoly](#sound-effects-playback-fields-resurrectholy)
    - [rogueforceBombardmentSiren](#sound-effects-playback-fields-rogueforcebombardmentsiren)
- [Audio Source Pool Management](#audio-source-pool-management)
  - [Methods](#audio-source-pool-management-methods)
    - [GetPoolClip](#audio-source-pool-management-methods-getpoolclip)
    - [PlayAudioClip](#audio-source-pool-management-methods-playaudioclip)
    - [Repool](#audio-source-pool-management-methods-repool)
  - [Fields](#audio-source-pool-management-fields)
    - [_oneShotBank](#audio-source-pool-management-fields-oneshotbank)
    - [OneShotPoolSize](#audio-source-pool-management-fields-oneshotpoolsize)
- [Volume & Settings Control](#volume--settings-control)
  - [Methods](#volume--settings-control-methods)
    - [Dimmusic](#volume--settings-control-methods-dimmusic)
    - [LowPassFilter](#volume--settings-control-methods-lowpassfilter)
    - [RunLowPassFilter](#volume--settings-control-methods-runlowpassfilter)
    - [RunPitch](#volume--settings-control-methods-runpitch)
    - [SetMusicVolume](#volume--settings-control-methods-setmusicvolume)
    - [SetPitch](#volume--settings-control-methods-setpitch)
    - [SetPitchNearInstant](#volume--settings-control-methods-setpitchnearinstant)
    - [StartDippingMusicVolume](#volume--settings-control-methods-startdippingmusicvolume)
    - [StopDippingMusicVolume](#volume--settings-control-methods-stopdippingmusicvolume)
    - [SuddenLowPass](#volume--settings-control-methods-suddenlowpass)
    - [SuddenLowPass](#volume--settings-control-methods-suddenlowpass)
  - [Fields](#volume--settings-control-fields)
    - [audioLowPass](#volume--settings-control-fields-audiolowpass)
    - [currentPitch](#volume--settings-control-fields-currentpitch)
    - [desiredPitch](#volume--settings-control-fields-desiredpitch)
    - [dippingMusicVolumeM](#volume--settings-control-fields-dippingmusicvolumem)
    - [lowPassFading](#volume--settings-control-fields-lowpassfading)
    - [lowPassFreqCurrent](#volume--settings-control-fields-lowpassfreqcurrent)
    - [lowPassFreqLoss](#volume--settings-control-fields-lowpassfreqloss)
    - [lowPassFreqTarget](#volume--settings-control-fields-lowpassfreqtarget)
    - [lowPassFrequencyJitterDampening](#volume--settings-control-fields-lowpassfrequencyjitterdampening)
    - [lowPassM](#volume--settings-control-fields-lowpassm)
    - [lowPassMaxRange](#volume--settings-control-fields-lowpassmaxrange)
    - [lowPassMinRange](#volume--settings-control-fields-lowpassminrange)
    - [lowPassTimeOut](#volume--settings-control-fields-lowpasstimeout)
    - [musicDimTime](#volume--settings-control-fields-musicdimtime)
    - [shiftingPitch](#volume--settings-control-fields-shiftingpitch)
    - [useSuddenLowPass](#volume--settings-control-fields-usesuddenlowpass)
    - [wordTime](#volume--settings-control-fields-wordtime)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### `private void Awake()`

Initializes the Sound singleton instance and sets up all audio components. Creates
 four primary AudioSource components: the main music source, high/low intensity music
 sources for dynamic music, and ambient background/effects sources. Configures volume
 based on PlayerOptions settings and whether in menu screen. Creates a pool of 64
 ReusableOneShotSound objects for efficient sound effect playback. Sets up 3D audio
 properties including rolloff mode and spatial blend.

---

<a id="unity-lifecycle--setup-methods-lateupdate"></a>
#### `private void LateUpdate()`

Main update loop for the Sound system. Handles ambient sound delays, music fading
 in/out, intensity-based music transitions, low pass filter effects, pitch shifting,
 ambient effects timing, and various sound category frame limiters. Manages smooth
 transitions between high and low intensity music based on gameplay alertness.
 Processes audio effects like boss pulse timing and victory sting playback.

---

<a id="unity-lifecycle--setup-methods-onenable"></a>
#### `private void OnEnable()`

Unity callback when the Sound object is enabled. Checks if automatic music playback
 should start based on several conditions: musicClip must be assigned, music volume
 must be above 0.1, music must not already be playing, playAutomatically must be
 true, and playDelay must be 0 or less. If all conditions are met, starts playing the
 main music track.

---

<a id="unity-lifecycle--setup-methods-start"></a>
#### `private void Start()`

Handles initial music playback setup when the component starts. Automatically plays
 music if playDelay is 0, playAutomatically is true, music is enabled, and no music
 is currently playing. Also disables the audio low pass filter if one is assigned.

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-isinmenuscreen"></a>
#### `public bool isInMenuScreen`

Indicates whether the Sound system is currently being used in a menu screen rather
 than gameplay. This affects music volume calculations in SetMusicVolume() and
 determines which volume settings to apply. Menu screens use direct PlayerOptions
 volume while gameplay may have additional volume modifiers.

---

<a id="unity-lifecycle--setup-fields-playautomatically"></a>
#### `public bool playAutomatically`

Controls whether music should start playing automatically when the Sound system
 initializes. When true, the music will begin playing in Start() or OnEnable() if
 other conditions are met. Set to false when boss music or special tracks are playing
 to prevent the main music from interfering. This flag is disabled during boss pulse
 and boss fight music playback.

---

<a id="unity-lifecycle--setup-fields-playdelay"></a>
#### `public float playDelay`

The delay in seconds before music starts playing automatically after initialization.
 Used in Start() and OnEnable() to postpone music playback. When greater than 0, the
 delay counts down in Update() before triggering playback. A value of 0 or less
 allows immediate playback if other conditions are met.

---

<a id="audio-system-management"></a>
## Audio System Management

<a id="audio-system-management-methods"></a>
### Methods

<a id="audio-system-management-methods-getinstance"></a>
#### `public static Sound GetInstance()`

Returns the singleton instance of the Sound class for global access to the audio
 system.

**Returns:**
- `Sound`: The single Sound instance managing all game audio

---

<a id="audio-system-management-methods-pause"></a>
#### `public static void Pause()`

Pauses all audio playback by deactivating the Sound instance GameObject. This stops
 all music, sound effects, and ambient sounds while preserving their state. The audio
 can be resumed later with Resume().

---

<a id="audio-system-management-methods-playannouncer"></a>
#### `public AudioSource PlayAnnouncer(AudioClip[] clips, float v, float pitch, float delay = 0f)`

Plays a random announcer sound from an array. Returns null if clips array is null or
 empty. Otherwise selects a random clip from the array and calls the single-clip
 overload with all parameters.

**Parameters:**
- **AudioClip[] clips**: Array of AudioClips to randomly select from
- **float v**: Volume level for playback
- **float pitch**: Pitch multiplier for playback
- **float delay = 0f**: Delay in seconds before playing (default 0)

**Returns:**
- `AudioSource`: The AudioSource playing the announcer sound, or null if clips array was invalid

---

<a id="audio-system-management-methods-playannouncer"></a>
#### `public AudioSource PlayAnnouncer(AudioClip clip, float v, float pitch, float delay = 0f)`

Plays an announcer sound with special audio settings. Positions the sound at the
 Sound instance position, or camera position if Sound instance is null. Creates the
 audio using PlayAudioClip with reverb and effects bypass enabled, marked as
 announcer sound, and never pooled. The created AudioSource is unparented and marked
 with DontDestroyOnLoad to persist across scene changes.

**Parameters:**
- **AudioClip clip**: The AudioClip to play
- **float v**: Volume level for playback
- **float pitch**: Pitch multiplier for playback
- **float delay = 0f**: Delay in seconds before playing (default 0)

**Returns:**
- `AudioSource`: The AudioSource playing the announcer sound, or null if unable to create

---

<a id="audio-system-management-methods-resume"></a>
#### `public static void Resume()`

Resumes audio playback after a pause by reactivating the Sound GameObject.
 Repositions the Sound transform to match the SortOfFollow camera position if
 available. If music was playing before the pause (musicOn is true) or boss pulse
 music was active, restarts the music playback from where it was paused.

---

<a id="audio-system-management-methods-setposition"></a>
#### `public static void SetPosition(Vector3 position)`

Updates the world position of the Sound instance GameObject. This affects the
 listener position for 3D audio calculations and determines where ambient sounds and
 music originate from. Typically called to follow the camera or player position for
 proper audio spatialization.

**Parameters:**
- **Vector3 position**: The new world position for the Sound system

---

<a id="audio-system-management-properties"></a>
### Properties

<a id="audio-system-management-properties-musicenabled"></a>
#### `public static bool MusicEnabled { get; set; }`

Gets whether music is enabled based on the player's music volume setting. Music is
 considered enabled if the volume is greater than 0.01f.

---

<a id="audio-system-management-fields"></a>
### Fields

<a id="audio-system-management-fields-instance"></a>
#### `protected static Sound instance`

Static reference to the singleton Sound instance. Set during Awake() and accessed
 globally via GetInstance(). Provides centralized access to all audio playback
 functionality throughout the game.

---

<a id="audio-system-management-fields-music"></a>
#### `public AudioSource music`

Main AudioSource component for background music playback. Created in Awake() with
 specific settings (looping, no doppler, priority 1). Handles standard music tracks,
 boss music, victory stings, and special music sequences.

---

<a id="music-playback--control"></a>
## Music Playback & Control

<a id="music-playback--control-methods"></a>
### Methods

<a id="music-playback--control-methods-fadeinlevelmusic"></a>
#### `public void FadeInLevelMusic()`

Fades in the level's intensity-based music system. Only executes if music volume is
 above 0.01f. Enables the music intensity system, stops all currently playing music
 tracks (low intensity, high intensity, and regular music), then calls FadeInMusic()
 to start the fade-in process.

---

<a id="music-playback--control-methods-fadeinmusic"></a>
#### `public void FadeInMusic()`

Starts fading in the music from silence to full volume. If music isn't already
 playing, calls PlayMusic() first. Sets playingMusicLoud to false, enables
 fadingInMusic, disables fadingOutMusic, and sets the fade speed to the player's
 music volume setting.

---

<a id="music-playback--control-methods-fademusic"></a>
#### `public void FadeMusic()`

Sets the static fading flag to true and disables automatic music playback. This
 appears to be a simplified fade control that affects the global music state.

---

<a id="music-playback--control-methods-fadeoutmusic"></a>
#### `public void FadeOutMusic()`

Starts fading out the currently playing music to silence. Only executes if music
 volume is above 0.01f. Enables fadingOutMusic, disables fadingInMusic, sets fade
 speed to half the player's music volume, and disables automatic music playback.

---

<a id="music-playback--control-methods-getbossmusicvolumem"></a>
#### `public float GetBossMusicVolumeM(AudioClip clip)`

Returns a volume multiplier specific to different boss music tracks. Alien boss
 music gets 1.6666x volume, Forest boss gets 1.28x, and all others get 1.1x. Also
 sets playingMusicLoud to false.

**Parameters:**
- **AudioClip clip**: The boss music clip to get volume multiplier for

**Returns:**
- `float`: Volume multiplier value between 1.1 and 1.6666

---

<a id="music-playback--control-methods-getvictorysting"></a>
#### `public AudioClip GetVictorySting()`

Gets the appropriate victory music clip based on the currently playing boss music.
 The method sets playingMusicLoud to false and returns specific victory clips for
 different boss themes (jungle, alien, forest, hell, charlie, delta). If no specific
 boss music is playing or if Map.MapData is null, returns the default victory sting
 clip.

**Returns:**
- `AudioClip`: The victory music AudioClip that corresponds to the current boss theme, or the default victory sting

---

<a id="music-playback--control-methods-isvictorystingplaying"></a>
#### `public static bool IsVictoryStingPlaying()`

Returns whether a victory sting (short celebratory music clip) is currently playing
 after defeating a boss or completing a level.

**Returns:**
- `bool`: True if victory music is playing, false otherwise

---

<a id="music-playback--control-methods-playdeathmusic"></a>
#### `public static void PlayDeathMusic()`

Static method that plays the death music clip when the player dies. Only plays if
 music volume is above 0.01f. Sets the music AudioSource to play the death clip
 non-looping at the player's configured music volume.

---

<a id="music-playback--control-methods-playmainmusic"></a>
#### `public void PlayMainMusic()`

Plays the main background music clip. Sets playingMusicLoud to false and only plays
 if music volume is above 0.01f. Configures the music AudioSource to play the
 musicClip in a loop at the player's configured music volume.

---

<a id="music-playback--control-methods-playmusic"></a>
#### `protected void PlayMusic()`

Main music playback method that handles all music selection logic. Checks map data
 for music type and theme, selects appropriate low/high intensity music clips based
 on level theme (Jungle, City, Hell, Desert, etc.), handles special cases like boss
 fights and BroDown mode, and configures volume multipliers for specific music types.
 Stops music if map specifies silence. Manages the dual-intensity music system for
 dynamic gameplay audio.

---

<a id="music-playback--control-methods-playvictorysting"></a>
#### `public static void PlayVictorySting()`

Static method that plays the victory music by calling the internal implementation on
 the singleton instance. This is a convenience wrapper for external classes to
 trigger victory music playback.

---

<a id="music-playback--control-methods-playvictorystinginternal"></a>
#### `public void PlayVictoryStingInternal()`

Internal method that plays the victory music. Sets playingMusicLoud to false and
 prevents multiple plays by checking isVictoryStingPlaying. Stops all intensity music
 tracks and boss pulse music, disables music intensity system, then plays the
 appropriate victory clip obtained from GetVictorySting() with volume adjusted by
 GetBossMusicVolumeM(). Sets the music to non-looping and resets all fade states.

---

<a id="music-playback--control-fields"></a>
### Fields

<a id="music-playback--control-fields-alertnesscounter"></a>
#### `protected float alertnessCounter`

Counter for tracking alertness or intensity level. Currently unused in the codebase
 - appears to be a placeholder for a music intensity or alert state system that was
 not implemented.

---

<a id="music-playback--control-fields-currentintensitymusicvolume"></a>
#### `protected float currentIntensityMusicVolume = 0.13f`

The current volume level for intensity-based music tracks (range 0-0.7f). This value
 can be adjusted during gameplay using PageUp/PageDown keys and is affected by fade
 in/out operations. It's multiplied by different factors for high intensity (0.6f)
 and low intensity (0.5f) music to create proper volume balance. During music fades,
 this value lerps towards the target volume at the rate specified by fadeSpeed.
 Default starting value is 0.13f but typically matches
 PlayerOptions.Instance.musicVolume.

---

<a id="music-playback--control-fields-deathclip"></a>
#### `public AudioClip deathClip`

Audio clip played when the player dies. Used by PlayDeathMusic() static method,
 plays once (not looped) at the current music volume setting.

---

<a id="music-playback--control-fields-fadespeed"></a>
#### `protected float fadeSpeed = 0.1f`

The rate at which music volume changes during fade in/out operations, measured in
 volume units per second. Default value is 0.1f for gradual fades. Can be set to
 specific values like 0.02f for very slow boss pulse fades, or to
 PlayerOptions.Instance.musicVolume for standard fades that complete in about 1
 second at full volume. Used by both fadingInMusic and fadingOutMusic to control
 transition smoothness.

---

<a id="music-playback--control-fields-fading"></a>
#### `protected static bool fading`

A static flag controlling global music fade-out behavior. When true, the main music
 volume decreases by 0.5f per second until it reaches 0.01f, then stops playing. This
 provides a quick fade-out effect used when transitioning between levels or game
 states. Unlike fadingOutMusic which uses a configurable fade speed, this always
 fades at a fixed rate. Set via the FadeMusic() method and affects all Sound
 instances.

---

<a id="music-playback--control-fields-fadinginmusic"></a>
#### `public bool fadingInMusic`

Controls whether music is currently fading in with configurable speed. When true,
 music volume increases from its current level up to the target volume at the rate
 specified by fadeSpeed. Automatically sets to false when the target volume is
 reached. Used for smooth music entrances after silence or when resuming from a faded
 state. Takes priority over fadingOutMusic when both would be active.

---

<a id="music-playback--control-fields-fadingoutmusic"></a>
#### `public bool fadingOutMusic`

Controls whether music is currently fading out with configurable speed. When true,
 both regular music and intensity music volumes decrease at the rate specified by
 fadeSpeed. This is used for smooth transitions when stopping music or switching
 tracks. Automatically set to false when fadingInMusic is activated. The fade
 continues until volume reaches zero or is interrupted by other music commands.

---

<a id="music-playback--control-fields-highalienclip"></a>
#### `public AudioClip highAlienClip`

High intensity music for Alien theme. Used as highIntensityMusicClip in SetMusic()
 when MusicType is Alien. Has a 1.25x volume multiplier for increased loudness.

---

<a id="music-playback--control-fields-highdesertclip"></a>
#### `public AudioClip highDesertClip`

Audio clip for high intensity desert theme music. Assigned to highIntensityMusicClip
 when MusicType.Desert is selected. Used as part of the dynamic music system that
 plays high intensity music during combat in desert environments.

---

<a id="music-playback--control-fields-highfactoryclip"></a>
#### `public AudioClip highFactoryClip`

High intensity music for Factory/Forest theme. Used as highIntensityMusicClip in
 SetMusic() when MusicType is Factory (typically for Forest and City theme levels).

---

<a id="music-playback--control-fields-highhellclip"></a>
#### `public AudioClip highHellClip`

High intensity music for Hell theme. Used as highIntensityMusicClip in SetMusic()
 when MusicType is Hell (for Hell-themed levels).

---

<a id="music-playback--control-fields-highintensitymusic"></a>
#### `protected AudioSource highIntensityMusic`

AudioSource for high-intensity music layer in the dynamic music system. Fades in
 during combat or high-action sequences based on
 StatisticsController.GetMusicIntensity(). Created in Awake() with volume at 66.6% of
 base music volume.

---

<a id="music-playback--control-fields-highintensitymusicclip"></a>
#### `protected AudioClip highIntensityMusicClip`

Current high intensity music clip selected based on the map's MusicType (jungle,
 factory, hell, desert, etc). This clip is assigned to the highIntensityMusic
 AudioSource and plays during combat situations. Volume is controlled by
 musicVolumeCaseSpecificMultiplier and intensity blending system.

---

<a id="music-playback--control-fields-highintensitytime"></a>
#### `public float highIntensityTime = 1.2f`

The remaining time in seconds to continue playing high intensity music after combat
 ends. When gameplay action triggers high intensity music, this timer is set (default
 1.2 seconds) and counts down. The high intensity track continues playing until both
 this timer reaches zero AND StatisticsController.GetMusicIntensity() returns 0. This
 creates a brief musical "cooldown" after action sequences, preventing jarring
 transitions when combat briefly pauses.

---

<a id="music-playback--control-fields-highjungleblueskyclip"></a>
#### `public AudioClip highJungleBlueSkyClip`

High intensity music for jungle blue sky theme. Used as highIntensityMusicClip in
 SetMusic() when MusicType is JungleBlueSky or as the default fallback music.

---

<a id="music-playback--control-fields-highjungleredskyclip"></a>
#### `public AudioClip highJungleRedSkyClip`

High intensity music for jungle red sky theme. Used as highIntensityMusicClip in
 SetMusic() when MusicType is JungleRedSky (typically for BurningJungle theme
 levels).

---

<a id="music-playback--control-fields-highoriginalmusicclip"></a>
#### `public AudioClip highOriginalMusicClip`

High intensity version of the original Broforce drums music. Used as
 highIntensityMusicClip in SetMusic() when MusicType is BroforceDrums (typically for
 Jungle theme levels).

---

<a id="music-playback--control-fields-isvictorystingplaying"></a>
#### `protected bool isVictoryStingPlaying`

Tracks whether a victory sting is currently playing. Prevents multiple victory
 stings from playing simultaneously and is checked by other systems (like Helicopter)
 to know when victory music is active. Set to true when PlayVictoryStingInternal() is
 called.

---

<a id="music-playback--control-fields-lowalienclip"></a>
#### `public AudioClip lowAlienClip`

Low intensity music for Alien theme. Used as lowIntensityMusicClip in SetMusic()
 when MusicType is Alien. Has a 1.25x volume multiplier for increased loudness.

---

<a id="music-playback--control-fields-lowdesertclip"></a>
#### `public AudioClip lowDesertClip`

Audio clip for low intensity desert theme music. Assigned to lowIntensityMusicClip
 when MusicType.Desert is selected. Used as part of the dynamic music system that
 plays low intensity music during calm moments in desert environments.

---

<a id="music-playback--control-fields-lowfactoryclip"></a>
#### `public AudioClip lowFactoryClip`

Low intensity music for Factory/Forest theme. Used as lowIntensityMusicClip in
 SetMusic() when MusicType is Factory (typically for Forest and City theme levels).

---

<a id="music-playback--control-fields-lowhellclip"></a>
#### `public AudioClip lowHellClip`

Low intensity music for Hell theme. Used as lowIntensityMusicClip in SetMusic() when
 MusicType is Hell (for Hell-themed levels).

---

<a id="music-playback--control-fields-lowintensitymusic"></a>
#### `protected AudioSource lowIntensityMusic`

AudioSource for low-intensity music layer in the dynamic music system. Plays during
 exploration or calm moments, fading out when action increases. Created in Awake()
 with volume at 50% of base music volume.

---

<a id="music-playback--control-fields-lowintensitymusicclip"></a>
#### `protected AudioClip lowIntensityMusicClip`

Current low intensity music clip selected based on the map's MusicType (jungle,
 factory, hell, desert, etc). This clip is assigned to the lowIntensityMusic
 AudioSource and plays during calm gameplay moments. Volume is controlled by
 musicVolumeCaseSpecificMultiplier and intensity blending system.

---

<a id="music-playback--control-fields-lowjungleblueskyclip"></a>
#### `public AudioClip lowJungleBlueSkyClip`

Low intensity music for jungle blue sky theme. Used as lowIntensityMusicClip in
 SetMusic() when MusicType is JungleBlueSky or as the default fallback music.

---

<a id="music-playback--control-fields-lowjungleredskyclip"></a>
#### `public AudioClip lowJungleRedSkyClip`

Low intensity music for jungle red sky theme. Used as lowIntensityMusicClip in
 SetMusic() when MusicType is JungleRedSky (typically for BurningJungle theme
 levels).

---

<a id="music-playback--control-fields-loworiginalmusicclip"></a>
#### `public AudioClip lowOriginalMusicClip`

Low intensity version of the original Broforce drums music. Used as
 lowIntensityMusicClip in SetMusic() when MusicType is BroforceDrums (typically for
 Jungle theme levels).

---

<a id="music-playback--control-fields-musicclip"></a>
#### `public AudioClip musicClip`

The main background music AudioClip for the current level or menu. This is the
 primary music track that plays during normal gameplay when not in boss fights or
 special sequences. Used by PlayMainMusic() and checked during automatic playback in
 Start() and OnEnable(). Can be null if no music is assigned.

---

<a id="music-playback--control-fields-musicon"></a>
#### `protected static bool musicOn = true`

A static flag indicating whether music is globally enabled in the game. This is
 toggled by the F2 key during gameplay and affects all music playback decisions. When
 false, no music will play regardless of other settings. When true, music plays
 according to volume settings and game state. Default value is true. Separate from
 the MusicEnabled property which checks player volume settings.

---

<a id="music-playback--control-fields-musicstarttime"></a>
#### `public float musicStartTime`

The timestamp in seconds where music playback should begin when starting a track.
 This allows music to start at a specific point rather than the beginning, useful for
 syncing music across level transitions or resuming after interruptions. Applied to
 the main music AudioSource via music.time when PlayMusic() is called. Default value
 is 0 (start from beginning).

---

<a id="music-playback--control-fields-musicvolumecasespecificmultiplier"></a>
#### `protected float musicVolumeCaseSpecificMultiplier = 1f`

Volume multiplier for music tracks based on the selected MusicType. Default is 1.0f
 for most types. Alien music uses 1.25f for higher volume. Applied to both low and
 high intensity music volumes.

---

<a id="music-playback--control-fields-overridevolumelevel"></a>
#### `public float overrideVolumeLevel = -1f`

An override multiplier for music volume that takes precedence over standard volume
 calculations. When greater than 0, music volume is clamped to this value times the
 player's music volume setting. Used for special scenarios like menu screens (0.43f
 volume cap). When -1 (default), no override is applied and normal volume
 calculations are used. This ensures certain music never plays too loudly regardless
 of player settings.

---

<a id="music-playback--control-fields-playingintensityintro"></a>
#### `protected bool playingIntensityIntro`

Indicates whether the music intensity system is playing intro versions of the
 intensity tracks. When true, switching between low and high intensity will play the
 tracks from the beginning rather than syncing timestamps. This flag is cleared after
 the first intensity switch occurs. Used to ensure music starts properly when the
 intensity system first activates, preventing mid-track jumps that could sound
 unnatural.

---

<a id="music-playback--control-fields-shopmusicelevatorjingle"></a>
#### `public AudioClip shopMusicElevatorJingle`

Elevator music jingle used in shop sequences
 (BossPulseType.ShopMusicElevatorJingle). Provides light background music for shop or
 elevator intermission scenes.

---

<a id="music-playback--control-fields-starspangledbanner"></a>
#### `public AudioClip starSpangledBanner`

The Star-Spangled Banner (US national anthem) music clip used for patriotic moments.
 Played during BossPulseType.StarSpangledBanner with playingMusicLoud flag set to
 true. Does not use boss pulse flag, indicating special ceremonial playback.

---

<a id="music-playback--control-fields-usemusicintensity"></a>
#### `protected bool useMusicIntensity`

Controls whether the dynamic music intensity system is active. When true, music
 switches between low and high intensity tracks based on gameplay action (via
 StatisticsController.GetMusicIntensity()). When false, standard single-track music
 plays instead. This is automatically set to true for most level music, false for
 boss fights, victory stings, and special music like BroDown mode. The intensity
 system allows seamless transitions between calm and action-packed musical moments.

---

<a id="music-playback--control-fields-victorysting"></a>
#### `public AudioClip victorySting`

Default audio clip for victory music. Used by GetVictorySting() as the fallback
 victory music when no boss-specific victory clip matches or when Map.MapData exists.
 Also used in PlaySpecialMusic().

---

<a id="ambient-sound-management"></a>
## Ambient Sound Management

<a id="ambient-sound-management-methods"></a>
### Methods

<a id="ambient-sound-management-methods-checkinitialambience"></a>
#### `private void CheckInitialAmbience()`

Checks if ambient sounds should start playing based on map data. Called early in
 initialization to set up environmental audio. Only switches ambience if not already
 playing and map data exists.

---

<a id="ambient-sound-management-methods-playambientsource"></a>
#### `private void PlayAmbientSource()`

Internal helper method that starts playing the currently selected ambient sound
 holder. Sets the background audio clip from the first sound in the holder's
 background array, starts playback, and marks ambient as playing.

---

<a id="ambient-sound-management-methods-playautomaticambient"></a>
#### `public void PlayAutomaticAmbient()`

Automatically selects and plays ambient background sounds based on the current level
 theme. Maps themes to specific ambient sound holders: Jungle/Forest use jungle
 ambience, City uses city sounds, Hell uses hell ambience, Desert uses desert sounds,
 etc. Starts the ambient background AudioSource with the selected sounds at zero
 volume for fade-in.

---

<a id="ambient-sound-management-methods-setambienttoaliencave"></a>
#### `public void SetAmbientToAlienCave()`

Sets the ambient background sounds to alien cave environment with otherworldly
 sounds and alien atmosphere. Includes direct audio source setup, playing immediately
 after assignment.

---

<a id="ambient-sound-management-methods-setambienttoburningjungle"></a>
#### `public void SetAmbientToBurningJungle()`

Sets the ambient background sounds to burning jungle environment (fire crackling,
 destruction sounds). Only changes if not already using burning jungle ambience.

---

<a id="ambient-sound-management-methods-setambienttocave"></a>
#### `public void SetAmbientToCave()`

Sets the ambient background sounds to cave environment (echoes, dripping water, cave
 ambience). Includes direct audio source setup, playing immediately after assignment.

---

<a id="ambient-sound-management-methods-setambienttocity"></a>
#### `public void SetAmbientToCity()`

Sets the ambient background sounds to city environment (traffic, urban noise). Only
 changes if not already using city ambience.

---

<a id="ambient-sound-management-methods-setambienttodesert"></a>
#### `public void SetAmbientToDesert()`

Sets the ambient background sounds to desert environment (wind, sand, sparse
 wildlife). Includes direct audio source setup, playing immediately after assignment.

---

<a id="ambient-sound-management-methods-setambienttoheavyrain"></a>
#### `public void SetAmbientToHeavyRain()`

Sets the ambient background sounds to heavy rain environment with more intense storm
 sounds. Includes direct audio source setup, playing immediately after assignment.

---

<a id="ambient-sound-management-methods-setambienttohell"></a>
#### `public void SetAmbientToHell()`

Sets the ambient background sounds to hell environment (demonic sounds, lava). Only
 changes if not already using hell ambience.

---

<a id="ambient-sound-management-methods-setambienttohellfirey"></a>
#### `public void SetAmbientToHellFirey()`

Sets the ambient background sounds to fiery hell variant with more intense fire and
 flame sounds. Only changes if not already using hell fiery ambience.

---

<a id="ambient-sound-management-methods-setambienttojungle"></a>
#### `public void SetAmbientToJungle()`

Sets the ambient background sounds to jungle environment (birds, insects, foliage).
 Only changes if not already using jungle ambience to avoid restarting sounds.

---

<a id="ambient-sound-management-methods-setambienttolightrain"></a>
#### `public void SetAmbientToLightRain()`

Sets the ambient background sounds to light rain environment. Includes direct audio
 source setup unlike other ambient setters, playing the rain sounds immediately after
 assignment.

---

<a id="ambient-sound-management-methods-stopambience"></a>
#### `public void StopAmbience()`

Completely stops all ambient background sounds by setting playingAmbient to false
 and clearing the current ambient sound holder reference.

---

<a id="ambient-sound-management-methods-stoprainambience"></a>
#### `public void StopRainAmbience()`

Specifically stops rain ambience (both light and heavy variants) and switches back
 to automatic ambient selection based on level theme. Only acts if currently playing
 rain sounds.

---

<a id="ambient-sound-management-methods-switchambienceto"></a>
#### `public void SwitchAmbienceTo(AmbienceType ambienceType)`

Central ambient sound switching method that routes to specific ambient setters based
 on the AmbienceType enum. Handles all ambient types including None, Auto, Jungle,
 City, Cave, Hell variants, Rain variants, and Desert. Stops ambience for None type,
 uses automatic selection for Auto type.

**Parameters:**
- **AmbienceType ambienceType**: The type of ambient sound environment to switch to

---

<a id="ambient-sound-management-fields"></a>
### Fields

<a id="ambient-sound-management-fields-ambiencestartdelay"></a>
#### `protected float ambienceStartDelay = 0.1f`

Delay in seconds before ambient sounds begin playing at level start. Defaults to
 0.1f seconds. Counts down in LateUpdate() and triggers CheckInitialAmbience() when
 it reaches zero, allowing other systems to initialize first.

---

<a id="ambient-sound-management-fields-ambiencevolume"></a>
#### `public float ambienceVolume = 0.6f`

The maximum volume level for ambient background sounds (range 0-1). This controls
 the volume ceiling that ambient sounds can reach when fading in. During gameplay,
 the ambient background AudioSource gradually increases its volume up to this value
 using a fade-in rate of 0.15f per second. Default value is 0.6f, making ambient
 sounds play at 60% of full volume to maintain proper audio balance with other game
 sounds.

---

<a id="ambient-sound-management-fields-ambientbackground"></a>
#### `protected AudioSource ambientBackground`

AudioSource for continuous ambient background sounds. Plays looping environmental
 audio from the active SoundHolderAmbient. Volume fades in over time (0.15f per
 second) when ambient is enabled and fades out when disabled.

---

<a id="ambient-sound-management-fields-ambienteffectdelay"></a>
#### `private float ambientEffectDelay`

The countdown timer in seconds until the next random ambient effect sound plays.
 When this reaches zero while ambient sounds are active, a random effect sound from
 the current SoundHolderAmbient is played with randomized stereo panning. After
 playing, the timer resets to a random value between 1 and 5 seconds. Only counts
 down when ambient is playing and the ambient effects AudioSource is not already
 playing a sound.

---

<a id="ambient-sound-management-fields-ambienteffects"></a>
#### `protected AudioSource ambientEffects`

AudioSource for occasional ambient effect sounds. Plays random one-shot effects from
 the active SoundHolderAmbient at randomized intervals (1-5 seconds) and stereo
 positions. Non-looping with 75% volume.

---

<a id="ambient-sound-management-fields-playingambient"></a>
#### `private bool playingAmbient`

Tracks whether ambient environmental sounds are currently playing. When true, the
 ambient background AudioSource is either playing or fading in, and ambient effect
 sounds (like random jungle noises) can trigger periodically. When false, any playing
 ambient sounds will fade out at 1.5f volume per second. This flag is set when
 changing ambience types (jungle, city, hell, etc.) and cleared when stopping
 ambience entirely.

---

<a id="ambient-sound-management-fields-soundholderambient"></a>
#### `private SoundHolderAmbient soundHolderAmbient`

The currently active ambient sound holder. Points to one of the specific ambient
 holders (jungle, city, etc.) based on the current level theme or manual selection.
 Used by PlayAmbientSource() to access background and effect clips.

---

<a id="ambient-sound-management-fields-soundholderambientcave"></a>
#### `public SoundHolderAmbient soundholderAmbientCave`

Ambient sound holder for cave environments. Contains echoing cave ambience with
 dripping water and other underground sounds. Activated via
 SwitchAmbienceTo(AmbienceType.Cave) or SetAmbientToCave().

---

<a id="ambient-sound-management-fields-soundholderambientcavealien"></a>
#### `public SoundHolderAmbient soundholderAmbientCaveAlien`

Ambient sound holder for alien cave environments. Contains otherworldly cave
 ambience with alien atmospheric sounds. Activated via
 SwitchAmbienceTo(AmbienceType.AlienCave) or SetAmbientToAlienCave().

---

<a id="ambient-sound-management-fields-soundholderambientcity"></a>
#### `public SoundHolderAmbient soundholderAmbientCity`

Ambient sound holder for city-themed levels. Contains background ambience and
 occasional effect sounds appropriate for urban environments. Automatically selected
 when playing City theme levels or manually via SetAmbientToCity().

---

<a id="ambient-sound-management-fields-soundholderambientdesert"></a>
#### `public SoundHolderAmbient soundholderAmbientDesert`

Ambient sound holder for desert environments. Contains wind and sand ambience
 appropriate for arid landscapes. Automatically selected for Desert theme levels or
 via SetAmbientToDesert().

---

<a id="ambient-sound-management-fields-soundholderambientheavyrain"></a>
#### `public SoundHolderAmbient soundholderAmbientHeavyRain`

Ambient sound holder for heavy rain atmosphere. Contains intense rain and storm
 sounds. Activated via SwitchAmbienceTo(AmbienceType.HeavyRain) or
 SetAmbientToHeavyRain(). Can be stopped with StopRainAmbience().

---

<a id="ambient-sound-management-fields-soundholderambienthell"></a>
#### `public SoundHolderAmbient soundholderAmbientHell`

Ambient sound holder for hell-themed levels. Contains demonic ambience with fire and
 brimstone sounds. Automatically selected for Hell theme levels or via
 SetAmbientToHell().

---

<a id="ambient-sound-management-fields-soundholderambienthellfirey"></a>
#### `public SoundHolderAmbient soundholderAmbientHellFirey`

Ambient sound holder for intense hell environments with heavy fire effects. Contains
 more aggressive hell ambience with prominent fire sounds. Activated via
 SwitchAmbienceTo(AmbienceType.HellFire) or SetAmbientToHellFirey().

---

<a id="ambient-sound-management-fields-soundholderambientjungle"></a>
#### `public SoundHolderAmbient soundholderAmbientJungle`

Ambient sound holder for jungle-themed levels. Contains background ambience (birds,
 insects) and occasional jungle effect sounds. Used for both Jungle and Forest
 themes. Selected automatically or via SetAmbientToJungle().

---

<a id="ambient-sound-management-fields-soundholderambientjungleburning"></a>
#### `public SoundHolderAmbient soundholderAmbientJungleBurning`

Ambient sound holder for burning jungle environments. Combines jungle ambience with
 fire crackling and burning sounds. Automatically selected for BurningJungle theme or
 via SetAmbientToBurningJungle().

---

<a id="ambient-sound-management-fields-soundholderambientrainy"></a>
#### `public SoundHolderAmbient soundholderAmbientRainy`

Ambient sound holder for light rain atmosphere. Contains rain background sounds and
 occasional thunder effects. Can be activated via SwitchAmbienceTo(AmbienceType.Rain)
 or SetAmbientToLightRain().

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-disablelowpass"></a>
#### `public static void DisableLowPass()`

Static helper method to disable the low pass audio filter effect. Safely checks for
 null instance and filter before disabling to avoid errors.

---

<a id="boss-music-system"></a>
## Boss Music System

<a id="boss-music-system-methods"></a>
### Methods

<a id="boss-music-system-methods-playbossfightmusic"></a>
#### `public void PlayBossFightMusic(BossMusicType bossMusicType = BossMusicType.Default)`

Plays boss fight music based on the specified type or map theme. Sets
 playingMusicLoud to false and only plays if music volume is above 0.01f and not
 already playing jungle boss music. When type is Default, selects music based on
 Map.MapData's theme or musicType (alien overrides theme). Otherwise uses the
 specified BossMusicType to select from available boss fight clips. Calls
 SetBossMusicVolume() to adjust volume, sets looping, and stops intensity music
 tracks.

**Parameters:**
- **BossMusicType bossMusicType = BossMusicType.Default**: The type of boss music to play, or Default to auto-select based on map

---

<a id="boss-music-system-methods-playbosspulse"></a>
#### `public void PlayBossPulse(BossPulseType type, bool fadeIn = false)`

Plays specific boss pulse music based on the BossPulseType. Only plays if music
 volume is above 0.01f. Disables automatic playback and sets various music state
 flags. Maps each BossPulseType to a specific AudioClip (e.g., Soldier to
 bossPulseDolf, Mech to bossPulseGoliath). Special handling for StarSpangledBanner
 (sets playingMusicLoud true), ChasedInHell and VictorySting (disables
 playingBossPulse). Supports fade-in with configurable fade speed. Stops intensity
 music tracks when switching to boss pulse.

**Parameters:**
- **BossPulseType type**: The type of boss pulse music to play, determining which AudioClip to use
- **bool fadeIn = false**: Whether to fade in the music from silence (default false)

---

<a id="boss-music-system-methods-setbossmusicvolume"></a>
#### `private void SetBossMusicVolume()`

Sets the volume for boss fight music based on the current clip and game mode. Final
 boss music plays at 1.0x player volume, deathmatch mode plays at 0.85x, and all
 other boss music plays at 1.15x player volume.

---

<a id="boss-music-system-fields"></a>
### Fields

<a id="boss-music-system-fields-bossfightclipalien"></a>
#### `public AudioClip bossFightClipAlien`

The boss fight music AudioClip for alien-themed boss encounters. Selected when
 PlayBossFightMusic() is called with BossMusicType.Alien. Creates an otherworldly
 atmosphere appropriate for alien boss battles with corresponding victory music.

---

<a id="boss-music-system-fields-bossfightclipcharlie"></a>
#### `public AudioClip bossFightClipCharlie`

Audio clip for the boss fight music in City/Charlie-themed levels. Selected in
 PlayBossFightMusic() when the level theme is City or when BossMusicType.Charlie is
 specified.

---

<a id="boss-music-system-fields-bossfightclipdelta"></a>
#### `public AudioClip bossFightClipDelta`

Audio clip for the boss fight music in BurningJungle/Delta-themed levels. Selected
 in PlayBossFightMusic() when the level theme is BurningJungle, BossMusicType.Delta,
 or BossMusicType.Desert is specified.

---

<a id="boss-music-system-fields-bossfightclipdesert"></a>
#### `public AudioClip bossFightClipDesert`

Audio clip for the boss fight music in Desert-themed levels. Currently not used in
 the code but appears to be intended for desert boss fights.

---

<a id="boss-music-system-fields-bossfightclipfinal"></a>
#### `public AudioClip bossFightClipFinal`

Audio clip for the final boss fight music. Selected in PlayBossFightMusic() when
 BossMusicType.Final is specified. Has special volume scaling in
 GetBossMusicRescaleAmount().

---

<a id="boss-music-system-fields-bossfightclipforest"></a>
#### `public AudioClip bossFightClipForest`

The boss fight music AudioClip for forest-themed boss encounters. Explicitly
 selected when PlayBossFightMusic() is called with BossMusicType.Forest. Provides
 variety in boss music based on environment theme with matching victory music.

---

<a id="boss-music-system-fields-bossfightcliphell"></a>
#### `public AudioClip bossFightClipHell`

Audio clip for the boss fight music in Hell-themed levels. Selected in
 PlayBossFightMusic() when the level theme is Hell or when BossMusicType.Hell is
 specified.

---

<a id="boss-music-system-fields-bossfightclipjungle"></a>
#### `public AudioClip bossFightClipJungle`

The boss fight music AudioClip specifically for jungle-themed boss encounters.
 Selected in PlayBossFightMusic() when the boss type is Default and the level theme
 or random selection chooses jungle. Has a corresponding victory clip in
 bossVictoryClipJungle.

---

<a id="boss-music-system-fields-bosspulsealien"></a>
#### `public AudioClip bossPulseAlien`

Boss pulse music for creepy alien encounters (BossPulseType.AlienCreepy). Played
 with looping enabled during battles with alien enemies that have a horror theme.

---

<a id="boss-music-system-fields-bosspulsealienepic"></a>
#### `public AudioClip bossPulseAlienEpic`

Boss pulse music for epic alien encounters (BossPulseType.Alien). Played with
 looping enabled during major alien boss battles.

---

<a id="boss-music-system-fields-bosspulsechasehell"></a>
#### `public AudioClip bossPulseChaseHell`

Special music for hell chase sequences (BossPulseType.ChasedInHell). Played without
 boss pulse flag, indicating it's more atmospheric than combat music.

---

<a id="boss-music-system-fields-bosspulsedolf"></a>
#### `public AudioClip bossPulseDolf`

Boss pulse music for Soldier type boss encounters. Also used as the default boss
 music when type is unspecified. Played with looping enabled during
 BossPulseType.Soldier encounters or as fallback.

---

<a id="boss-music-system-fields-bosspulseelevator"></a>
#### `public AudioClip bossPulseElevator`

Boss pulse music clip intended for elevator boss encounters. Currently unused in the
 codebase but available for future elevator sequences.

---

<a id="boss-music-system-fields-bosspulsegoliath"></a>
#### `public AudioClip bossPulseGoliath`

Boss pulse music for Mech type boss encounters (BossPulseType.Mech). Played with
 looping enabled during battles with mechanical boss enemies.

---

<a id="boss-music-system-fields-bosspulseheavy"></a>
#### `public AudioClip bossPulseHeavy`

Boss pulse music for War type boss encounters (BossPulseType.War). Played with
 looping enabled during intense war-themed boss battles.

---

<a id="boss-music-system-fields-bosspulsehelicockter"></a>
#### `public AudioClip bossPulseHelicockter`

Boss pulse music for helicopter encounters (BossPulseType.Helicockter). Also reused
 for BossPulseType.SatanicChant encounters. Played with looping enabled.

---

<a id="boss-music-system-fields-bosspulsemammoth"></a>
#### `public AudioClip bossPulseMammoth`

Boss pulse music for Tank type boss encounters (BossPulseType.Tank). Played with
 looping enabled during battles with tank or mammoth boss enemies.

---

<a id="boss-music-system-fields-bosspulsemuscletemple"></a>
#### `public AudioClip bossPulseMuscleTemple`

Boss pulse music for Muscle Temple encounters (BossPulseType.MuscleTemple). Played
 with looping enabled during muscle-themed temple boss battles.

---

<a id="boss-music-system-fields-bosspulsesatan"></a>
#### `public AudioClip bossPulseSatan`

Boss pulse music for Hell type boss encounters (BossPulseType.Hell). Played with
 looping enabled during battles with demonic or hell-themed bosses.

---

<a id="boss-music-system-fields-bosspulsesupersatan"></a>
#### `public AudioClip bossPulseSuperSatan`

Boss pulse music clip intended for super Satan boss encounters. Currently unused in
 the codebase but available for future boss types.

---

<a id="boss-music-system-fields-bosspulseswissarmy"></a>
#### `public AudioClip bossPulseSwissArmy`

Boss pulse music for BattleStation type encounters (BossPulseType.BattleStation).
 Played with looping enabled during complex multi-phase boss battles.

---

<a id="boss-music-system-fields-bosspulseterrorkockter"></a>
#### `public AudioClip bossPulseTerrorkockter`

Boss pulse music for Military type boss encounters (BossPulseType.Miltary). Played
 with looping enabled during battles with military-themed boss enemies.

---

<a id="boss-music-system-fields-bossvictoryclipalien"></a>
#### `public AudioClip bossVictoryClipAlien`

Audio clip for the victory music played after defeating an alien boss. Used by
 GetVictorySting() when the current music is bossFightClipAlien.

---

<a id="boss-music-system-fields-bossvictoryclipcharlie"></a>
#### `public AudioClip bossVictoryClipCharlie`

Audio clip for the victory music played after defeating a Charlie/City boss. Used by
 GetVictorySting() when the current music is bossFightClipCharlie.

---

<a id="boss-music-system-fields-bossvictoryclipdelta"></a>
#### `public AudioClip bossVictoryClipDelta`

Audio clip for the victory music played after defeating a Delta boss. Used by
 GetVictorySting() when the current music is bossFightClipDelta.

---

<a id="boss-music-system-fields-bossvictoryclipdesert"></a>
#### `public AudioClip bossVictoryClipDesert`

Audio clip for the victory music played after defeating a Desert boss. Currently not
 used in the code but appears to be intended for desert boss victories.

---

<a id="boss-music-system-fields-bossvictoryclipforest"></a>
#### `public AudioClip bossVictoryClipForest`

The victory music sting that plays after defeating a boss when bossFightClipForest
 was the active boss music. Used by GetVictorySting() to ensure the victory audio
 matches the forest theme established during the boss fight.

---

<a id="boss-music-system-fields-bossvictorycliphell"></a>
#### `public AudioClip bossVictoryClipHell`

Audio clip for the victory music played after defeating a Hell boss. Used by
 GetVictorySting() when the current music is bossFightClipHell.

---

<a id="boss-music-system-fields-bossvictoryclipjungle"></a>
#### `public AudioClip bossVictoryClipJungle`

The victory music sting that plays after defeating a boss when bossFightClipJungle
 was the active boss music. Retrieved by GetVictorySting() to provide
 theme-appropriate victory audio that matches the jungle boss fight music.

---

<a id="boss-music-system-fields-playingbosspulse"></a>
#### `protected bool playingBossPulse`

Indicates whether boss pulse music is currently playing. Boss pulse music is looping
 background music used during boss encounters or special sequences. When true, it
 affects music volume calculations and prevents intensity-based music switching.

---

<a id="boss-music-system-fields-playingmusicloud"></a>
#### `protected bool playingMusicLoud`

Indicates whether music should be played at increased volume. When true, music
 volume is multiplied by 1.25f. Used for dramatic sequences like the Star Spangled
 Banner or certain victory stings. Resets to false when switching to other music
 types.

---

<a id="sound-effects-playback"></a>
## Sound Effects Playback

<a id="sound-effects-playback-methods"></a>
### Methods

<a id="sound-effects-playback-methods-playsoundeffect"></a>
#### `public void PlaySoundEffect(AudioClip[] clips, float v)`

Plays a random sound effect from an array at the Sound instance's position. Returns
 immediately if array is empty. Otherwise selects a random clip and calls the
 single-clip overload with default pitch of 1.0.

**Parameters:**
- **AudioClip[] clips**: Array of AudioClips to randomly select from
- **float v**: Volume level for playback

---

<a id="sound-effects-playback-methods-playsoundeffect"></a>
#### `public void PlaySoundEffect(AudioClip[] clips, float v, float p)`

Plays a random sound effect from an array at the Sound instance's position with
 specified pitch. Returns immediately if array is empty. Otherwise selects a random
 clip and calls the single-clip overload with the specified pitch.

**Parameters:**
- **AudioClip[] clips**: Array of AudioClips to randomly select from
- **float v**: Volume level for playback
- **float p**: Pitch multiplier for playback

---

<a id="sound-effects-playback-methods-playsoundeffect"></a>
#### `public void PlaySoundEffect(AudioClip clip, float v)`

Plays a sound effect at the Sound instance's position with default pitch. Simply
 calls the pitch-enabled overload with a pitch value of 1.0.

**Parameters:**
- **AudioClip clip**: The AudioClip to play
- **float v**: Volume level for playback

---

<a id="sound-effects-playback-methods-playsoundeffect"></a>
#### `public void PlaySoundEffect(AudioClip clip, float v, float p)`

Plays a sound effect at the Sound instance's position. Returns if clip is null or
 hasPlayedEffectSound is true. Creates the sound using PlayAudioClip with the Sound
 instance position, disabling reverb bypass and marking as an announcer sound.
 Parents the created AudioSource to the Sound instance and sets hasPlayedEffectSound
 to prevent multiple plays in the same frame.

**Parameters:**
- **AudioClip clip**: The AudioClip to play
- **float v**: Volume level for playback
- **float p**: Pitch multiplier for playback

---

<a id="sound-effects-playback-methods-playsoundeffectat"></a>
#### `public AudioSource PlaySoundEffectAt(AudioClip[] clips, float v, Vector3 pos, float pitch = 1f, bool bypassReverb = true, bool bypassEffects = false, bool neverPool = false, float delay = 0f)`

Plays a random sound effect from an array of clips at a specific 3D position.
 Returns null if clips array is null or empty. Otherwise selects a random clip from
 the array and calls the single-clip overload with all provided parameters.

**Parameters:**
- **AudioClip[] clips**: Array of AudioClips to randomly select from
- **float v**: Volume level for playback
- **Vector3 pos**: 3D position where the sound should originate
- **float pitch = 1f**: Pitch multiplier (default 1.0)
- **bool bypassReverb = true**: Whether to bypass reverb zones (default true)
- **bool bypassEffects = false**: Whether to bypass audio effects (default false)
- **bool neverPool = false**: Whether to prevent pooling this sound (default false)
- **float delay = 0f**: Delay in seconds before playing (default 0)

**Returns:**
- `AudioSource`: The AudioSource playing the sound, or null if clips array was invalid

---

<a id="sound-effects-playback-methods-playsoundeffectat"></a>
#### `public AudioSource PlaySoundEffectAt(AudioClip clip, float v, Vector3 pos, float pitch = 1f, bool bypassReverb = true, bool bypassEffects = false, bool neverPool = false, float delay = 0f)`

Plays a sound effect at a specific 3D position. Returns null if clip is null or
 hasPlayedEffectSound is true (preventing multiple effect sounds in the same frame).
 Otherwise calls PlayAudioClip with the provided parameters to create a positioned
 sound effect.

**Parameters:**
- **AudioClip clip**: The AudioClip to play
- **float v**: Volume level for playback
- **Vector3 pos**: 3D position where the sound should originate
- **float pitch = 1f**: Pitch multiplier (default 1.0)
- **bool bypassReverb = true**: Whether to bypass reverb zones (default true)
- **bool bypassEffects = false**: Whether to bypass audio effects (default false)
- **bool neverPool = false**: Whether to prevent pooling this sound (default false)
- **float delay = 0f**: Delay in seconds before playing (default 0)

**Returns:**
- `AudioSource`: The AudioSource playing the sound, or null if unable to play

---

<a id="sound-effects-playback-methods-playsoundeffectspecial"></a>
#### `public void PlaySoundEffectSpecial(AudioClip[] clips, float v)`

Plays a special sound effect from an array, selecting randomly. Returns immediately
 if array is empty. This method appears to bypass the hasPlayedEffectSound check by
 calling the regular PlaySoundEffect method, allowing special sounds to play even if
 a regular effect has already played this frame.

**Parameters:**
- **AudioClip[] clips**: Array of AudioClips to randomly select from
- **float v**: Volume level for playback

---

<a id="sound-effects-playback-methods-playsoundeffectspecial"></a>
#### `public void PlaySoundEffectSpecial(AudioClip clip, float v)`

Plays a special sound effect that bypasses normal effect sound restrictions. Returns
 if clip is null. Creates the sound using PlayAudioClip at the Sound instance
 position with reverb bypass enabled. Parents the AudioSource to the Sound instance.
 Unlike regular PlaySoundEffect, this doesn't check or set hasPlayedEffectSound.

**Parameters:**
- **AudioClip clip**: The AudioClip to play
- **float v**: Volume level for playback

---

<a id="sound-effects-playback-fields"></a>
### Fields

<a id="sound-effects-playback-fields-achievementsoundclip"></a>
#### `public AudioClip achievementSoundClip`

Audio clip intended for achievement unlock notifications. Currently not used in the
 codebase - appears to be a placeholder for an achievement system that was not
 implemented or was removed.

---

<a id="sound-effects-playback-fields-brodownmusic"></a>
#### `public AudioClip brodownMusic`

Audio clip for the special music played during BroDown game mode. Used in SetMusic()
 when GameModeController.GameMode is BroDown, overriding normal level music.

---

<a id="sound-effects-playback-fields-chainjangles"></a>
#### `public AudioClip[] chainJangles`

Array of chain jangling sound effect clips. Currently unused in Sound.cs but likely
 used by chain-related game objects for ambient metal chain sounds.

---

<a id="sound-effects-playback-fields-chainsnap"></a>
#### `public AudioClip chainSnap`

Chain snapping/breaking sound effect clip. Currently unused in Sound.cs but likely
 triggered when chain objects break or snap in the game world.

---

<a id="sound-effects-playback-fields-givehalo"></a>
#### `public AudioClip giveHalo`

Halo giving sound effect clip. Currently unused in Sound.cs but may be triggered
 when players receive holy/angelic power-ups or halos.

---

<a id="sound-effects-playback-fields-hasplayedchargesound"></a>
#### `protected bool hasPlayedChargeSound`

A per-frame flag preventing multiple charging/power-up sound effects from playing
 simultaneously. Reset to false at the end of each LateUpdate cycle. Likely used by
 weapon charging systems or special ability code to ensure only one charge-up sound
 effect plays per frame, preventing audio distortion from overlapping charge sounds.

---

<a id="sound-effects-playback-fields-hasplayedcreaturesound"></a>
#### `protected bool hasPlayedCreatureSound`

A per-frame flag preventing multiple creature/enemy sound effects from playing
 simultaneously. Reset to false at the end of each LateUpdate cycle. While not used
 within the Sound class itself, this flag is likely checked by creature/enemy code
 before playing sounds like roars or death cries, ensuring only one creature sound
 plays per frame to avoid cacophony.

---

<a id="sound-effects-playback-fields-hasplayedeffectsound"></a>
#### `protected bool hasPlayedEffectSound`

A per-frame flag preventing multiple general sound effects from playing
 simultaneously. Set to true when PlaySoundEffect() or PlaySoundEffectAt()
 successfully plays a sound, preventing additional effect sounds that frame. Reset to
 false at the end of each LateUpdate cycle. This throttling prevents audio distortion
 from overlapping similar sounds and maintains clean audio output during intense
 action.

---

<a id="sound-effects-playback-fields-hasplayedexplosionsound"></a>
#### `protected bool hasPlayedExplosionSound`

A per-frame flag preventing multiple explosion sound effects from playing
 simultaneously. Reset to false at the end of each LateUpdate cycle. While not
 actively used in the current Sound class implementation, this flag is likely checked
 by other game systems before playing explosion sounds to avoid audio overload when
 multiple explosions occur in the same frame.

---

<a id="sound-effects-playback-fields-hasplayedherosound"></a>
#### `protected bool hasPlayedHeroSound`

A per-frame flag preventing multiple hero/player character sound effects from
 playing simultaneously. Reset to false at the end of each LateUpdate cycle (note:
 reset twice in the code, likely a minor bug). Expected to be checked by hero/bro
 code before playing sounds like grunts, special moves, or voice lines to maintain
 audio clarity.

---

<a id="sound-effects-playback-fields-hasplayedspeechsound"></a>
#### `protected bool hasPlayedSpeechSound`

A per-frame flag preventing multiple speech/dialogue sound effects from playing
 simultaneously. Reset to false at the end of each LateUpdate cycle. While not used
 within Sound class, this flag would be checked by dialogue or announcement systems
 to ensure only one speech clip plays per frame, preventing overlapping voice lines
 that would be unintelligible.

---

<a id="sound-effects-playback-fields-resurrectholy"></a>
#### `public AudioClip resurrectHoly`

Holy resurrection sound effect clip. Currently unused in Sound.cs but may be
 triggered by game events related to player resurrection or holy power-ups.

---

<a id="sound-effects-playback-fields-rogueforcebombardmentsiren"></a>
#### `public AudioClip rogueforceBombardmentSiren`

Audio clip for the bombardment warning siren. Note: This field references RogueForce
 content which is incomplete/unavailable in current game builds. The
 TimePressureBombardment system that would use this is disabled.

---

<a id="audio-source-pool-management"></a>
## Audio Source Pool Management

<a id="audio-source-pool-management-methods"></a>
### Methods

<a id="audio-source-pool-management-methods-getpoolclip"></a>
#### `private ReusableOneShotSound GetPoolClip()`

Retrieves a reusable audio source from the object pool. Returns null if the pool is
 empty. Otherwise takes the last item from _oneShotBank, removes it from the list,
 activates its GameObject, enables the component, and returns it for use.

**Returns:**
- `ReusableOneShotSound`: A ReusableOneShotSound from the pool, or null if pool is empty

---

<a id="audio-source-pool-management-methods-playaudioclip"></a>
#### `public AudioSource PlayAudioClip(AudioClip clip, Vector3 position, float volume, float pitch = 1f, bool bypassReverb = true, bool bypassEffects = false, float delay = 0f, bool announcerSound = false, bool neverPool = false)`

Core method for playing audio clips with full control over positioning and effects.
 Creates or retrieves an AudioSource (from pool unless neverPool is true), configures
 all audio properties including 3D positioning, pitch adjustment (with special
 handling for announcer sounds and low currentPitch values), rolloff settings, and
 bypass flags. For positioned sounds, calculates distance-based volume falloff and
 stereo panning relative to the camera. Handles delayed playback and automatic
 cleanup timing based on clip length. Announcer sounds get special settings with no
 distance falloff and higher priority.

**Parameters:**
- **AudioClip clip**: The AudioClip to play
- **Vector3 position**: 3D position for the sound
- **float volume**: Base volume level
- **float pitch = 1f**: Pitch multiplier (adjusted by currentPitch)
- **bool bypassReverb = true**: Whether to bypass reverb zones
- **bool bypassEffects = false**: Whether to bypass audio effects
- **float delay = 0f**: Delay before playing in seconds
- **bool announcerSound = false**: Whether this is an announcer sound with special settings
- **bool neverPool = false**: Whether to prevent pooling this AudioSource

**Returns:**
- `AudioSource`: The configured AudioSource, or null if unable to create

---

<a id="audio-source-pool-management-methods-repool"></a>
#### `public static void Repool(ReusableOneShotSound sound)`

Static method that returns a ReusableOneShotSound to the object pool. Adds the sound
 back to the singleton instance's _oneShotBank list for future reuse.

**Parameters:**
- **ReusableOneShotSound sound**: The ReusableOneShotSound to return to the pool

---

<a id="audio-source-pool-management-fields"></a>
### Fields

<a id="audio-source-pool-management-fields-oneshotbank"></a>
#### `private List<ReusableOneShotSound> _oneShotBank = new List<ReusableOneShotSound>(64)`

A pool of reusable audio source components for efficient sound effect playback.
 Initialized with 64 ReusableOneShotSound objects during Awake() to avoid runtime
 allocations. When playing a sound effect, an available source is pulled from this
 list, configured, and played. After the sound completes, it's returned to the pool
 via Repool(). This pooling system prevents garbage collection overhead from
 constantly creating/destroying GameObjects for short sound effects.

---

<a id="audio-source-pool-management-fields-oneshotpoolsize"></a>
#### `private const int OneShotPoolSize = 64`

Defines the maximum number of pooled audio sources for one-shot sound effects. This
 constant sets the size of the reusable audio source pool at 64, though the actual
 pooling implementation and usage of this value is not directly visible in the
 provided code. The pool system helps optimize performance by reusing audio sources
 instead of creating new ones.

---

<a id="volume--settings-control"></a>
## Volume & Settings Control

<a id="volume--settings-control-methods"></a>
### Methods

<a id="volume--settings-control-methods-dimmusic"></a>
#### `public void Dimmusic(float p)`

Temporarily dims the music volume for a specified duration. Sets the musicDimTime
 field which is used in Update to apply a volume reduction effect. The music volume
 gradually fades down and stays dimmed until the timer expires, creating a smooth
 ducking effect for emphasis on other audio.

**Parameters:**
- **float p**: The duration in seconds to keep the music dimmed

---

<a id="volume--settings-control-methods-lowpassfilter"></a>
#### `public static void LowPassFilter(float m, float duration)`

Applies a low-pass audio filter effect for a specified duration. Sets up the filter
 parameters and enables lowPassFading to create a muffled sound effect. The actual
 filtering is handled by RunLowPassFilter and continues until the duration expires.
 Commonly used for underwater effects or emphasis moments.

**Parameters:**
- **float m**: The filter intensity (0-1 range, where lower values create more muffling)
- **float duration**: How long in seconds to maintain the low-pass filter effect

---

<a id="volume--settings-control-methods-runlowpassfilter"></a>
#### `protected void RunLowPassFilter(float m)`

Configures and enables the low-pass filter with a target cutoff frequency based on
 the intensity parameter. When m is 1.0 or higher, sets the target frequency to
 10000Hz for minimal filtering. Lower m values reduce the target frequency
 proportionally (10000 * m), creating stronger muffling effects. Always enables the
 filter and sets lowPassFading to true to trigger gradual transitions.

**Parameters:**
- **float m**: The filter intensity multiplier (1.0 = minimal effect, lower values = more muffling)

---

<a id="volume--settings-control-methods-runpitch"></a>
#### `protected void RunPitch()`

Handles the gradual pitch shifting and low-pass filter effects over time. When
 shiftingPitch is active, smoothly transitions currentPitch toward desiredPitch at
 0.5 units per second. Applies the pitch to all music AudioSources (main, low
 intensity, high intensity) as (1 + currentPitch) / 2. Also manages the low-pass
 filter effect based on pitch and lowPassTimeOut, creating a muffled effect at
 extreme pitch values.

---

<a id="volume--settings-control-methods-setmusicvolume"></a>
#### `public void SetMusicVolume(float val)`

Sets the volume of the currently playing music based on player options. Updates the
 music AudioSource volume to match the PlayerOptions.Instance.musicVolume setting,
 clamped between 0 and 1. When not in a menu screen, also updates the
 currentIntensityMusicVolume field to track the gameplay music volume.

**Parameters:**
- **float val**: The volume value parameter (currently unused - method always uses PlayerOptions.Instance.musicVolume instead)

---

<a id="volume--settings-control-methods-setpitch"></a>
#### `public static void SetPitch(float p)`

Sets a target pitch value for gradual pitch shifting of all music tracks. Enables
 smooth pitch transitions by setting desiredPitch and activating the shiftingPitch
 flag. The actual pitch change occurs over time in RunPitch(), creating a
 time-slowing or time-speeding effect on the audio.

**Parameters:**
- **float p**: The target pitch value (1.0 is normal speed, lower values slow down, higher values speed up)

---

<a id="volume--settings-control-methods-setpitchnearinstant"></a>
#### `public static void SetPitchNearInstant(float p)`

Sets the pitch with a faster transition than SetPitch. Immediately adjusts
 currentPitch to 75% of the target value before enabling gradual shifting to the
 final pitch. Used for more responsive pitch changes while still maintaining some
 smoothness in the transition.

**Parameters:**
- **float p**: The target pitch value to transition to

---

<a id="volume--settings-control-methods-startdippingmusicvolume"></a>
#### `public void StartDippingMusicVolume(float m)`

Begins temporarily reducing the music volume by setting a multiplier value. This
 creates a "ducking" effect where music volume is lowered (typically during important
 sound effects or dialogue). The actual volume reduction is applied during Update
 when multiplying with dippingMusicVolumeM.

**Parameters:**
- **float m**: The volume multiplier to apply (0-1 range, where lower values reduce volume more)

---

<a id="volume--settings-control-methods-stopdippingmusicvolume"></a>
#### `public void StopDippingMusicVolume()`

Stops the music volume dipping effect by resetting the dippingMusicVolumeM
 multiplier back to 1.0. This restores the music to its normal volume level after a
 temporary reduction.

---

<a id="volume--settings-control-methods-suddenlowpass"></a>
#### `public static void SuddenLowPass(float m)`

Applies an immediate low-pass filter effect at the Sound instance's position. This
 is a convenience overload that calls the position-based version using the Sound
 transform position. Creates an instant muffled effect without gradual transition.

**Parameters:**
- **float m**: The filter intensity (0-1 range, where lower values create more muffling)

---

<a id="volume--settings-control-methods-suddenlowpass"></a>
#### `public static void SuddenLowPass(float m, Vector3 pos)`

Applies an immediate low-pass filter effect with distance-based attenuation. Only
 applies if useSuddenLowPass is enabled and not already fading. Calculates distance
 from the sound position to the effect position and reduces the filter intensity
 based on lowPassMinRange and lowPassMaxRange. Sets the audio low-pass filter cutoff
 frequency for an instant muffled effect, commonly used for explosions or impacts.

**Parameters:**
- **float m**: The base filter intensity (0-1 range)
- **Vector3 pos**: The world position where the effect originates (used for distance calculations)

---

<a id="volume--settings-control-fields"></a>
### Fields

<a id="volume--settings-control-fields-audiolowpass"></a>
#### `public AudioLowPassFilter audioLowPass`

Reference to the AudioLowPassFilter component used for muffled sound effects during
 explosions or dramatic moments. When enabled, this filter reduces high frequencies
 to create an underwater or shell-shocked audio effect. The cutoff frequency is
 dynamically adjusted between the target frequency and frequency loss values.
 Automatically disabled when the effect completes or when cutoff frequency exceeds
 3000Hz to save processing power.

---

<a id="volume--settings-control-fields-currentpitch"></a>
#### `protected float currentPitch = 1f`

Current pitch multiplier applied to music playback. Smoothly interpolates towards
 desiredPitch when shiftingPitch is true. Affects all music sources and some sound
 effects. Default is 1.0 (normal pitch).

---

<a id="volume--settings-control-fields-desiredpitch"></a>
#### `protected float desiredPitch = 1f`

Target pitch value that currentPitch should transition to. Used for smooth pitch
 shifting effects on music and sound. Default is 1.0 (normal pitch). Values below 1
 lower pitch, above 1 raise pitch.

---

<a id="volume--settings-control-fields-dippingmusicvolumem"></a>
#### `private float dippingMusicVolumeM = 1f`

Music volume multiplier for temporary volume reduction ("dipping"). Defaults to 1.0f
 (no reduction). Can be set via StartDippingMusicVolume() to reduce music during
 important sound effects or dialogue, then restored with StopDippingMusicVolume().

---

<a id="volume--settings-control-fields-lowpassfading"></a>
#### `protected bool lowPassFading`

Whether the low-pass filter is currently transitioning between frequencies. When
 true, the Update method interpolates lowPassFreqCurrent towards lowPassFreqTarget
 each frame. Set to false when the transition completes.

---

<a id="volume--settings-control-fields-lowpassfreqcurrent"></a>
#### `protected float lowPassFreqCurrent = 10000f`

Current low-pass filter cutoff frequency in Hz. Smoothly interpolates towards
 lowPassFreqTarget during filter fading. Higher values mean less filtering (more
 treble frequencies pass through). Default is 10000Hz (minimal filtering).

---

<a id="volume--settings-control-fields-lowpassfreqloss"></a>
#### `protected float lowPassFreqLoss`

Amount of frequency reduction applied to the low-pass filter cutoff. Subtracted from
 lowPassFreqCurrent when setting the actual filter cutoff frequency. Used for sudden
 low-pass effects like explosions. Gradually diminishes based on
 lowPassFrequencyJitterDampening.

---

<a id="volume--settings-control-fields-lowpassfreqtarget"></a>
#### `protected float lowPassFreqTarget = 10000f`

The target cutoff frequency in Hz for the low-pass filter effect. Default is 10000Hz
 (minimal filtering). During filter effects, this is set to lower values like 12500Hz
 for sudden impacts or calculated values for pitch-based filtering. The actual filter
 frequency lerps towards this target at different rates (5f/second when increasing,
 12f/second when decreasing) to create smooth transitions. Values below 3000Hz create
 heavily muffled audio.

---

<a id="volume--settings-control-fields-lowpassfrequencyjitterdampening"></a>
#### `public float lowPassFrequencyJitterDampening = 12f`

Dampening factor for reducing lowPassFreqLoss over time. Higher values cause the
 frequency loss to diminish more quickly, returning the audio to normal faster after
 sudden filter effects. Default is 12.

---

<a id="volume--settings-control-fields-lowpassm"></a>
#### `protected float lowPassM = 1f`

Multiplier for low-pass filter effects during timeout periods. Values between 0 and
 1 control filter intensity (0 = maximum filtering, 1 = no filtering). Gradually
 returns to 1 when lowPassTimeOut expires. Default is 1.

---

<a id="volume--settings-control-fields-lowpassmaxrange"></a>
#### `public float lowPassMaxRange = 300f`

Maximum effective range for sudden low-pass filter effects. Beyond this distance, no
 filtering is applied. Used with lowPassMinRange to create a gradual falloff zone
 where filter intensity decreases with distance. Default is 300 units.

---

<a id="volume--settings-control-fields-lowpassminrange"></a>
#### `public float lowPassMinRange = 160f`

Minimum distance in units before sudden low-pass effects begin to apply. Sounds
 within this range receive full filter effect. Used in conjunction with
 lowPassMaxRange to calculate distance-based filter falloff. Default is 160 units.

---

<a id="volume--settings-control-fields-lowpasstimeout"></a>
#### `protected float lowPassTimeOut`

Duration in seconds for temporary low-pass filter effects. When positive, maintains
 the low-pass filter with lowPassM multiplier. When reaching zero, the filter
 gradually returns to normal. Set to -1 to disable timeout-based filtering.

---

<a id="volume--settings-control-fields-musicdimtime"></a>
#### `protected float musicDimTime`

The remaining time in seconds for temporary music volume reduction (dimming). When
 greater than 0, music volume is reduced by a factor calculated as (1 -
 min(musicDimTime * 4, 0.9)), creating a quick dip in volume. Used for emphasis
 during special moments like announcements or dramatic effects. The dim effect
 gradually fades back to normal volume as the timer counts down to zero.

---

<a id="volume--settings-control-fields-shiftingpitch"></a>
#### `protected bool shiftingPitch`

Whether pitch is currently transitioning between values. When true, RunPitch
 interpolates currentPitch towards desiredPitch at 0.5 units per second. Also
 triggers low-pass filtering based on pitch value.

---

<a id="volume--settings-control-fields-usesuddenlowpass"></a>
#### `public bool useSuddenLowPass = true`

Whether sudden low-pass filter effects (like explosions) are enabled. When true,
 allows SuddenLowPass method to apply immediate frequency reduction based on distance
 from effect source. Default is true.

---

<a id="volume--settings-control-fields-wordtime"></a>
#### `protected float wordTime = 0.4f`

A timing constant set to 0.4 seconds, though it appears to be unused in the current
 implementation. Based on the field name and value, this was likely intended to
 control timing for speech or word-based audio effects, possibly for lip-sync or
 dialogue pacing. The field remains in the code but has no active references in the
 Sound class methods.

---
