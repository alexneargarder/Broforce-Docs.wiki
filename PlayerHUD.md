# PlayerHUD

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [Awake](#unity-lifecycle--setup-methods-awake)
    - [Hide](#unity-lifecycle--setup-methods-hide)
    - [LateUpdate](#unity-lifecycle--setup-methods-lateupdate)
    - [Setup](#unity-lifecycle--setup-methods-setup)
    - [SetupFuelGuage](#unity-lifecycle--setup-methods-setupfuelguage)
    - [SetupIcons](#unity-lifecycle--setup-methods-setupicons)
    - [Show](#unity-lifecycle--setup-methods-show)
    - [Start](#unity-lifecycle--setup-methods-start)
  - [Fields](#unity-lifecycle--setup-fields)
    - [currentCameraOrthographicSize](#unity-lifecycle--setup-fields-currentcameraorthographicsize)
    - [currentScreenHeight](#unity-lifecycle--setup-fields-currentscreenheight)
    - [currentScreenWidth](#unity-lifecycle--setup-fields-currentscreenwidth)
    - [hidden](#unity-lifecycle--setup-fields-hidden)
    - [player](#unity-lifecycle--setup-fields-player)
    - [playerBorderPadding](#unity-lifecycle--setup-fields-playerborderpadding)
    - [playerNum](#unity-lifecycle--setup-fields-playernum)
    - [wasMoving](#unity-lifecycle--setup-fields-wasmoving)
- [Player State Display](#player-state-display)
  - [Methods](#player-state-display-methods)
    - [GoToDoubleAvatarMode](#player-state-display-methods-gotodoubleavatarmode)
    - [HideFaceHugger](#player-state-display-methods-hidefacehugger)
    - [SetAvatar](#player-state-display-methods-setavatar)
    - [SetAvatarAngry](#player-state-display-methods-setavatarangry)
    - [SetAvatarBounceDown](#player-state-display-methods-setavatarbouncedown)
    - [SetAvatarBounceUp](#player-state-display-methods-setavatarbounceup)
    - [SetAvatarCalm](#player-state-display-methods-setavatarcalm)
    - [SetAvatarDead](#player-state-display-methods-setavatardead)
    - [SetAvatarFire](#player-state-display-methods-setavatarfire)
    - [SetAvatarFireFrame](#player-state-display-methods-setavatarfireframe)
    - [SetAvatarFrame](#player-state-display-methods-setavatarframe)
    - [SetAvatarSpecialFrame](#player-state-display-methods-setavatarspecialframe)
    - [SetChevBroliosHeartGrenadeMaterials](#player-state-display-methods-setchevbroliosheartgrenadematerials)
    - [SetFuel](#player-state-display-methods-setfuel)
    - [SetGrenadeMaterials](#player-state-display-methods-setgrenadematerials)
    - [SetGrenadeMaterials](#player-state-display-methods-setgrenadematerials)
    - [SetGrenades](#player-state-display-methods-setgrenades)
    - [SetGrenadesOriginalCount](#player-state-display-methods-setgrenadesoriginalcount)
    - [SetLives](#player-state-display-methods-setlives)
    - [SetTags](#player-state-display-methods-settags)
    - [SetWins](#player-state-display-methods-setwins)
    - [ShowFaceHugger](#player-state-display-methods-showfacehugger)
    - [ShowFreeLife](#player-state-display-methods-showfreelife)
    - [StopUsingSpecialFrame](#player-state-display-methods-stopusingspecialframe)
    - [SwitchAvatarAndGrenadeMaterial](#player-state-display-methods-switchavatarandgrenadematerial)
  - [Fields](#player-state-display-fields)
    - [alienPheromones](#player-state-display-fields-alienpheromones)
    - [ashIcon](#player-state-display-fields-ashicon)
    - [avatar](#player-state-display-fields-avatar)
    - [avatarFacingDirection](#player-state-display-fields-avatarfacingdirection)
    - [AvatarOffsetAngry](#player-state-display-fields-avataroffsetangry)
    - [AvatarOffsetCalm](#player-state-display-fields-avataroffsetcalm)
    - [AvatarOffsetDead](#player-state-display-fields-avataroffsetdead)
    - [AvatarOffsetFire](#player-state-display-fields-avataroffsetfire)
    - [AvatarOffsetSpecial](#player-state-display-fields-avataroffsetspecial)
    - [AvatarSize](#player-state-display-fields-avatarsize)
    - [AvatarSpecialSize](#player-state-display-fields-avatarspecialsize)
    - [avatarWidth](#player-state-display-fields-avatarwidth)
    - [babroracusIcon](#player-state-display-fields-babroracusicon)
    - [bladeIcon](#player-state-display-fields-bladeicon)
    - [boondockIcon](#player-state-display-fields-boondockicon)
    - [brobocopIcon](#player-state-display-fields-brobocopicon)
    - [brocheteIcon](#player-state-display-fields-brocheteicon)
    - [brocIcon](#player-state-display-fields-brocicon)
    - [brocketeerIcon](#player-state-display-fields-brocketeericon)
    - [brodellWalkerIcon](#player-state-display-fields-brodellwalkericon)
    - [brodenIcon](#player-state-display-fields-brodenicon)
    - [broDreddIcon](#player-state-display-fields-brodreddicon)
    - [broffyIcon](#player-state-display-fields-broffyicon)
    - [broGummerIcon](#player-state-display-fields-brogummericon)
    - [broHardIcon](#player-state-display-fields-brohardicon)
    - [broHeartIcon](#player-state-display-fields-brohearticon)
    - [broInBlackIcon](#player-state-display-fields-broinblackicon)
    - [broLeeIcon](#player-state-display-fields-broleeicon)
    - [broMaxIcon](#player-state-display-fields-bromaxicon)
    - [brominatorIcon](#player-state-display-fields-brominatoricon)
    - [brommandoIcon](#player-state-display-fields-brommandoicon)
    - [bronanIcon](#player-state-display-fields-bronanicon)
    - [brondleFlyIcon](#player-state-display-fields-brondleflyicon)
    - [broneyRossIcon](#player-state-display-fields-broneyrossicon)
    - [broniversalIcon](#player-state-display-fields-broniversalicon)
    - [bronnarIcon](#player-state-display-fields-bronnaricon)
    - [caseyBrobackIcon](#player-state-display-fields-caseybrobackicon)
    - [cherryIcon](#player-state-display-fields-cherryicon)
    - [chevBroliosHeartIcon](#player-state-display-fields-chevbrolioshearticon)
    - [chevBroliosIcon](#player-state-display-fields-chevbroliosicon)
    - [colJamesIcon](#player-state-display-fields-coljamesicon)
    - [controllerContainer](#player-state-display-fields-controllercontainer)
    - [controllerSecondColorSprites](#player-state-display-fields-controllersecondcolorsprites)
    - [controllerSprites](#player-state-display-fields-controllersprites)
    - [damageMultiplierText](#player-state-display-fields-damagemultipliertext)
    - [demolitionBroIcon](#player-state-display-fields-demolitionbroicon)
    - [desperabroIcon](#player-state-display-fields-desperabroicon)
    - [direction](#player-state-display-fields-direction)
    - [dirtyHarryIcon](#player-state-display-fields-dirtyharryicon)
    - [doubleBroGrenades](#player-state-display-fields-doublebrogrenades)
    - [ellenIcon](#player-state-display-fields-ellenicon)
    - [faceHugger1](#player-state-display-fields-facehugger1)
    - [faceHugger2](#player-state-display-fields-facehugger2)
    - [flexPowerIcon](#player-state-display-fields-flexpowericon)
    - [freeLifeText](#player-state-display-fields-freelifetext)
    - [fuelM](#player-state-display-fields-fuelm)
    - [fuelSprite](#player-state-display-fields-fuelsprite)
    - [fuelSpriteHeight](#player-state-display-fields-fuelspriteheight)
    - [fuelSpriteWidth](#player-state-display-fields-fuelspritewidth)
    - [fuelWarningTime](#player-state-display-fields-fuelwarningtime)
    - [grenadeCount](#player-state-display-fields-grenadecount)
    - [grenadeIcons](#player-state-display-fields-grenadeicons)
    - [grenadeOriginalCount](#player-state-display-fields-grenadeoriginalcount)
    - [haleIcon](#player-state-display-fields-haleicon)
    - [heroType](#player-state-display-fields-herotype)
    - [indianaBronesIcon](#player-state-display-fields-indianabronesicon)
    - [killCountText](#player-state-display-fields-killcounttext)
    - [leeBroxIcon](#player-state-display-fields-leebroxicon)
    - [livesText](#player-state-display-fields-livestext)
    - [mcBroverIcon](#player-state-display-fields-mcbrovericon)
    - [mechDropIcon](#player-state-display-fields-mechdropicon)
    - [nameBackground](#player-state-display-fields-namebackground)
    - [nameText](#player-state-display-fields-nametext)
    - [nebroIcon](#player-state-display-fields-nebroicon)
    - [noNameBackground](#player-state-display-fields-nonamebackground)
    - [originalLowerLeftPixel](#player-state-display-fields-originallowerleftpixel)
    - [originalPixelDimensions](#player-state-display-fields-originalpixeldimensions)
    - [pipContainer](#player-state-display-fields-pipcontainer)
    - [pipSprites](#player-state-display-fields-pipsprites)
    - [playerFrame](#player-state-display-fields-playerframe)
    - [plusText](#player-state-display-fields-plustext)
    - [predabroIcon](#player-state-display-fields-predabroicon)
    - [rambroIcon](#player-state-display-fields-rambroicon)
    - [scorpionBroIcon](#player-state-display-fields-scorpionbroicon)
    - [secondAvatar](#player-state-display-fields-secondavatar)
    - [seedText](#player-state-display-fields-seedtext)
    - [SetToDead](#player-state-display-fields-settodead)
    - [showFaceHugger](#player-state-display-fields-showfacehugger)
    - [snakeIcon](#player-state-display-fields-snakeicon)
    - [steroids](#player-state-display-fields-steroids)
    - [tankBroIcon](#player-state-display-fields-tankbroicon)
    - [tankBroTankIcon](#player-state-display-fields-tankbrotankicon)
    - [textBackground](#player-state-display-fields-textbackground)
    - [theBrodeIcon](#player-state-display-fields-thebrodeicon)
    - [theBrofessionalIcon](#player-state-display-fields-thebrofessionalicon)
    - [theBrolanderIcon](#player-state-display-fields-thebrolandericon)
    - [timebroIcon](#player-state-display-fields-timebroicon)
    - [tollBroadIcon](#player-state-display-fields-tollbroadicon)
    - [trentIcon](#player-state-display-fields-trenticon)
    - [xebroIcon](#player-state-display-fields-xebroicon)
- [Perk System](#perk-system)
  - [Methods](#perk-system-methods)
    - [AddPerkToHUD](#perk-system-methods-addperktohud)
    - [DoesPerkAlreadyExistOnHUD](#perk-system-methods-doesperkalreadyexistonhud)
    - [RefreshPerkOrdering](#perk-system-methods-refreshperkordering)
    - [RemovePerkFromHUD](#perk-system-methods-removeperkfromhud)
  - [Fields](#perk-system-fields)
    - [distBetweenPerks](#perk-system-fields-distbetweenperks)
    - [perkHUDParent](#perk-system-fields-perkhudparent)
    - [perkHUDPrefab](#perk-system-fields-perkhudprefab)
    - [perkUIItems](#perk-system-fields-perkuiitems)
- [Special Effects & Feedback](#special-effects--feedback)
  - [Methods](#special-effects--feedback-methods)
    - [FlashAvatar](#special-effects--feedback-methods-flashavatar)
    - [FlashAvatarCoroutine](#special-effects--feedback-methods-flashavatarcoroutine)
    - [FlashSpecialIcons](#special-effects--feedback-methods-flashspecialicons)
    - [FlashSpecialIconsDisappear](#special-effects--feedback-methods-flashspecialiconsdisappear)
    - [FlashSpecialIconsNormal](#special-effects--feedback-methods-flashspecialiconsnormal)
    - [FlashSpecialIconsRed](#special-effects--feedback-methods-flashspecialiconsred)
  - [Fields](#special-effects--feedback-fields)
    - [isUsingSpecialFrame](#special-effects--feedback-fields-isusingspecialframe)
    - [specialCounter](#special-effects--feedback-fields-specialcounter)
    - [specialFrame](#special-effects--feedback-fields-specialframe)
    - [specialFrameTime](#special-effects--feedback-fields-specialframetime)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [SetGrenadeMaterials](#helper--utility-methods-setgrenadematerials)
    - [SetGrenadeOffset](#helper--utility-methods-setgrenadeoffset)
    - [SetPosition](#helper--utility-methods-setposition)
    - [SetSpacing](#helper--utility-methods-setspacing)
    - [UpdateControllerInfo](#helper--utility-methods-updatecontrollerinfo)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-awake"></a>
#### `protected void Awake()`

Initializes core HUD components before Start. Stores original avatar sprite
 properties for later restoration after special animations, initializes fuel gauge
 dimensions if present, and hides the face hugger indicator. Called once when the
 GameObject is created.

---

<a id="unity-lifecycle--setup-methods-hide"></a>
#### `public void Hide()`

Hides the entire HUD by deactivating its GameObject. Sets the hidden flag to true to
 track visibility state. Used when HUD should be completely invisible, such as during
 cutscenes or when the player is not active.

---

<a id="unity-lifecycle--setup-methods-lateupdate"></a>
#### `protected void LateUpdate()`

Updates HUD state and positioning every frame after all Update calls. Monitors
 screen resolution changes and camera orthographic size to reposition HUD elements,
 handles F12 key press to hide HUD, manages HUD visibility based on game state and
 map editing mode, updates avatar state when player character dies, sets player name
 if not already set, manages special frame animations and timing, updates damage
 multiplier display for procedural generation mode, refreshes controller information,
 and updates flex power icon display based on current power-up type.

---

<a id="unity-lifecycle--setup-methods-setup"></a>
#### `public void Setup(int lives, int playerNum)`

Configures the complete HUD for a specific player. Positions HUD in the appropriate
 screen corner based on player number (0-3), sets up avatar facing direction,
 initializes grenade/special icons, configures player-specific text displays
 (lives/wins), sets player color frame, handles flex power icon visibility, manages
 online/offline name display differences, and establishes proper UI hierarchy under
 the UI camera.

**Parameters:**
- **int lives**: Initial number of lives to display (used in Campaign mode)
- **int playerNum**: Player index (0-3) determining HUD position: 0=bottom-left, 1=bottom-right, 2=top-left, 3=top-right

---

<a id="unity-lifecycle--setup-methods-setupfuelguage"></a>
#### `protected void SetupFuelGuage()`

Configures the fuel gauge sprite anchor and size based on HUD direction. Left-facing
 HUDs (-1) anchor the fuel gauge to the middle-right so it grows leftward.
 Right-facing HUDs (1) anchor to middle-left so it grows rightward. Sets the gauge to
 its defined width and height, then hides it initially since most bros use grenades
 instead of fuel.

---

<a id="unity-lifecycle--setup-methods-setupicons"></a>
#### `protected void SetupIcons(SpriteSM[] icons, int direction, bool doubleAvatar)`

Positions an array of icons (typically grenade icons) in a horizontal row. Icons are
 spaced 10 units apart with an 18-unit offset from the avatar. For double avatar
 mode, adds an additional 6-unit offset in the direction. All icons are positioned at
 z=2 with y=-0.1. Direction determines whether icons extend left (-1) or right (1)
 from the avatar.

**Parameters:**
- **SpriteSM[] icons**: Array of sprite icons to position
- **int direction**: -1 for left-facing HUD, 1 for right-facing HUD
- **bool doubleAvatar**: True if showing two avatars, adds extra spacing

---

<a id="unity-lifecycle--setup-methods-show"></a>
#### `public void Show()`

Shows the HUD by activating its GameObject. Clears the hidden flag to indicate the
 HUD is visible. Used to restore HUD visibility after it has been hidden.

---

<a id="unity-lifecycle--setup-methods-start"></a>
#### `protected void Start()`

Completes HUD initialization after Awake. Sets up the fuel gauge display, clears
 name text field, configures seed display for procedural generation test builds, and
 deactivates unused UI elements. Called after all Awake methods have been called.

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-currentcameraorthographicsize"></a>
#### `protected float currentCameraOrthographicSize = 128f`

Cached orthographic size of the UI camera. Defaults to 128 which is the standard UI
 camera size. Updated by SetPosition() when HUD is repositioned. Compared against
 current UI camera orthographic size in LateUpdate() to detect camera zoom changes
 that require HUD repositioning. Ensures HUD scales properly with camera adjustments.

---

<a id="unity-lifecycle--setup-fields-currentscreenheight"></a>
#### `protected int currentScreenHeight`

Cached screen height in pixels used to detect resolution changes. Updated by
 SetPosition() method when HUD repositioning occurs. Compared against Screen.height
 in LateUpdate() to determine when screen resolution has changed and HUD elements
 need to be repositioned. Works with currentScreenWidth to ensure HUD remains
 properly positioned across different display resolutions.

---

<a id="unity-lifecycle--setup-fields-currentscreenwidth"></a>
#### `protected int currentScreenWidth`

Cached screen width in pixels used to detect resolution changes. Updated by
 SetPosition() method when HUD repositioning occurs. Compared against Screen.width in
 LateUpdate() to determine when screen resolution has changed and HUD elements need
 to be repositioned. Part of the resolution change detection system along with
 currentScreenHeight and currentCameraOrthographicSize.

---

<a id="unity-lifecycle--setup-fields-hidden"></a>
#### `private bool hidden`

Indicates whether the HUD is currently hidden. Set to true when F12 is pressed or
 when in map editing mode. When true, prevents grenade count updates and other HUD
 operations. Restored to false when HUD display conditions are met again.

---

<a id="unity-lifecycle--setup-fields-player"></a>
#### `private Player player`

Reference to the Player object that owns this HUD. Set during Setup() by accessing
 HeroController.players array at playerNum index. Used to check player-specific
 states like flex powers and online ownership. May be null if player disconnects or
 before Setup() is called. Primary link between HUD display and actual player game
 state for real-time updates.

---

<a id="unity-lifecycle--setup-fields-playerborderpadding"></a>
#### `public float playerBorderPadding = 10f`

Padding in pixels added to the player frame border when displayed. Applied to both
 width and height when sizing the player frame around name/no-name backgrounds.
 Default value: 10 pixels.

---

<a id="unity-lifecycle--setup-fields-playernum"></a>
#### `protected int playerNum = -1`

Index identifying which player (0-3) this HUD belongs to. Initialized to -1
 indicating unassigned. Set during Setup() method and determines HUD positioning:
 0=bottom-left, 1=bottom-right, 2=top-left, 3=top-right. Used throughout the class to
 access player-specific data from HeroController arrays and determine UI layout
 direction (even numbers face right, odd numbers face left).

---

<a id="unity-lifecycle--setup-fields-wasmoving"></a>
#### `protected bool wasMoving`

Tracks whether the HUD was repositioning in the previous frame due to screen size
 changes or camera orthographic size changes. Used to optimize SetPosition() calls by
 only updating when transitioning from moving to stationary state.

---

<a id="player-state-display"></a>
## Player State Display

<a id="player-state-display-methods"></a>
### Methods

<a id="player-state-display-methods-gotodoubleavatarmode"></a>
#### `public void GoToDoubleAvatarMode(Material avatar1, Material avatar2)`

Switches the HUD to display two avatars side by side for two-player bros like
 BoondockBros. Returns immediately if avatar sprites are null. Sets materials for
 both avatars, activates and positions the second avatar 12 units to the side and 2
 units down from the first, configures second avatar size and facing direction, and
 updates UI spacing to accommodate both avatars.

**Parameters:**
- **Material avatar1**: Material for the first/primary avatar
- **Material avatar2**: Material for the second avatar

---

<a id="player-state-display-methods-hidefacehugger"></a>
#### `public void HideFaceHugger()`

Hides the face hugger overlay from the avatar display. Sets the showFaceHugger flag
 to false, resets the avatar sprite to show the normal face position (y=64), and
 deactivates the face hugger sprite GameObject.

---

<a id="player-state-display-methods-setavatar"></a>
#### `public void SetAvatar(Material avatarMaterial)`

Changes the avatar display to show a different character. Hides any face hugger
 overlay, updates the renderer's material, recalculates texture coordinates for the
 new sprite sheet, resets sprite properties to original values, maintains proper
 facing direction, and triggers a 1-second flash effect. Also ensures the secondary
 avatar is hidden for single-character bros.

**Parameters:**
- **Material avatarMaterial**: The material containing the character's avatar sprite sheet

---

<a id="player-state-display-methods-setavatarangry"></a>
#### `public void SetAvatarAngry(bool useFirstAvatar)`

Sets the avatar sprite to display the angry/shouting expression frame (x=32). Only
 updates if not currently showing a special animation frame. Preserves the current Y
 coordinate of the sprite's lower left pixel.

**Parameters:**
- **bool useFirstAvatar**: True to update the primary avatar, false for secondary avatar

---

<a id="player-state-display-methods-setavatarbouncedown"></a>
#### `public void SetAvatarBounceDown(bool useFirstAvatar)`

Sets the avatar sprite to display one pixel lower than normal (y=63) to create a
 bounce down effect. Preserves the current X coordinate of the sprite. If face hugger
 is shown, also moves the face hugger sprite down by the same amount to maintain
 alignment.

**Parameters:**
- **bool useFirstAvatar**: True to update the primary avatar, false for secondary avatar

---

<a id="player-state-display-methods-setavatarbounceup"></a>
#### `public void SetAvatarBounceUp(bool useFirstAvatar)`

Restores the avatar sprite to normal height position (y=64) after a bounce.
 Preserves the current X coordinate of the sprite. If face hugger is shown, also
 restores the face hugger sprite position to maintain alignment with the avatar.

**Parameters:**
- **bool useFirstAvatar**: True to update the primary avatar, false for secondary avatar

---

<a id="player-state-display-methods-setavatarcalm"></a>
#### `public void SetAvatarCalm(bool useFirstAvatar)`

Sets the avatar sprite to display the calm/neutral expression frame (x=0). Only
 updates if not currently showing a special animation frame. Also clears the
 SetToDead flag when called. Preserves the current Y coordinate of the sprite's lower
 left pixel.

**Parameters:**
- **bool useFirstAvatar**: True to update the primary avatar, false for secondary avatar

---

<a id="player-state-display-methods-setavatardead"></a>
#### `public void SetAvatarDead(bool useFirstAvatar)`

Sets the avatar sprite to display the dead/unconscious expression frame (x=96). If
 currently showing a special animation, stops it first. Sets the SetToDead flag to
 true and updates the specified avatar's sprite position. Preserves the current Y
 coordinate.

**Parameters:**
- **bool useFirstAvatar**: True to update the primary avatar, false for secondary avatar

---

<a id="player-state-display-methods-setavatarfire"></a>
#### `public void SetAvatarFire(bool useFirstAvatar)`

Sets the avatar sprite to display the firing/action expression frame (x=64). Only
 updates if not currently showing a special animation frame. Preserves the current Y
 coordinate of the sprite's lower left pixel.

**Parameters:**
- **bool useFirstAvatar**: True to update the primary avatar, false for secondary avatar

---

<a id="player-state-display-methods-setavatarfireframe"></a>
#### `public void SetAvatarFireFrame(int frame)`

Sets the avatar to display a specific animation frame, typically used for firing
 animations. Only updates the primary avatar and only if not currently showing a
 special animation frame. Frame position is calculated as frame number * 32 pixels
 horizontally.

**Parameters:**
- **int frame**: The frame index to display (0-based)

---

<a id="player-state-display-methods-setavatarframe"></a>
#### `internal void SetAvatarFrame(int avatarFrame)`

Sets the avatar to display a specific frame by index. Handles both normal frames
 (32-pixel wide) and special animation frames (64-pixel wide). For normal frames, x
 position is avatarFrame * 32; for special frames, x position is 128 + avatarFrame *
 64. Always sets y position to 64. Only affects the primary avatar sprite.

**Parameters:**
- **int avatarFrame**: The frame index to display

---

<a id="player-state-display-methods-setavatarspecialframe"></a>
#### `public void SetAvatarSpecialFrame(float time)`

Starts a special avatar animation sequence using a 64-pixel wide sprite frame.
 Triggers grenade icon disappearance flash, schedules icon restoration after the
 animation time plus 0.33 seconds, switches avatar to use special frame at x=128 with
 double width (64 pixels), adjusts sprite offset by 16 pixels in facing direction,
 sets special animation flags and resets frame counter.

**Parameters:**
- **float time**: Duration in seconds for the special animation

---

<a id="player-state-display-methods-setchevbroliosheartgrenadematerials"></a>
#### `public void SetChevBroliosHeartGrenadeMaterials()`

Sets all grenade icons to display ChevBrolios' special heart-shaped grenade icon.
 Used when ChevBrolios performs specific actions that transform his standard grenades
 into heart grenades.

---

<a id="player-state-display-methods-setfuel"></a>
#### `public void SetFuel(float fuelM, bool red)`

Updates the fuel gauge display to show current fuel level. Hides all grenade icons
 when showing fuel, sets the fuel sprite width based on fuel percentage and avatar
 facing direction, handles fuel warning by flashing red color for 0.25 seconds when
 red parameter is true, and activates the fuel gauge sprite. Only updates sprite size
 if fuel value has changed from previous state.

**Parameters:**
- **float fuelM**: Fuel level as a multiplier (0.0 to 1.0 representing empty to full)
- **bool red**: True to trigger red warning flash, typically when fuel is critically low

---

<a id="player-state-display-methods-setgrenadematerials"></a>
#### `public void SetGrenadeMaterials(PockettedSpecialAmmoType type)`

Updates grenade icons to display special ammo type icons instead of standard
 grenades. Resets grenade offset to 0 and sets appropriate icon material based on the
 special ammo type: Airstrike uses brodellWalkerIcon, Timeslow uses timebroIcon,
 RemoteControlCar uses bronnarIcon, MechDrop uses mechDropIcon, AlienPheromones uses
 alienPheromones icon, and Steroids uses steroids icon.

**Parameters:**
- **PockettedSpecialAmmoType type**: The special ammo type to display icons for

---

<a id="player-state-display-methods-setgrenadematerials"></a>
#### `public void SetGrenadeMaterials(HeroType type)`

Updates all grenade icon materials to match the specified hero type. Each bro has
 unique grenade/special icons that match their theme. Handles special cases like
 AshBrolliams requiring a 4-pixel offset, DoubleBroSeven using unique icons for each
 grenade slot, editor override for testing specific bros, and defaults to rambroIcon
 for unspecified hero types. Also handles TankBroTank as a special case.

**Parameters:**
- **HeroType type**: The hero type whose grenade icons should be displayed

---

<a id="player-state-display-methods-setgrenades"></a>
#### `public void SetGrenades(int grenades)`

Updates the grenade count display by showing/hiding grenade icons. Only updates if
 the count has changed and the HUD is not hidden. Hides the fuel gauge when showing
 grenades and triggers the normal icon display refresh. Resets fuel gauge value to -1
 to indicate grenades are active.

**Parameters:**
- **int grenades**: Current number of grenades to display (0-6 typically)

---

<a id="player-state-display-methods-setgrenadesoriginalcount"></a>
#### `public void SetGrenadesOriginalCount(int grenades)`

Stores the original grenade count for the current character. This value is used when
 flashing grenade icons to show the maximum capacity versus current count.

**Parameters:**
- **int grenades**: The character's maximum grenade capacity

---

<a id="player-state-display-methods-setlives"></a>
#### `public void SetLives(int lives)`

Updates the lives text display with localized formatting. Uses the localization
 manager to get the appropriate "LIVES" text in the current language, then formats it
 with the lives count. Falls back to hardcoded "LIVES" text if localization manager
 is not available.

**Parameters:**
- **int lives**: Number of lives to display

---

<a id="player-state-display-methods-settags"></a>
#### `public void SetTags(int tags)`

Updates the kill count text display showing player tags/kills. Only updates if the
 killCountText component exists. Displays in format "TAGS [number]" without
 localization support.

**Parameters:**
- **int tags**: Number of tags/kills to display

---

<a id="player-state-display-methods-setwins"></a>
#### `public void SetWins(int wins)`

Updates the wins text display with localized formatting. Uses the same text field as
 lives but shows "WINS" instead for competitive game modes. Retrieves localized
 "WINS" text if available, otherwise uses hardcoded English text.

**Parameters:**
- **int wins**: Number of round wins to display

---

<a id="player-state-display-methods-showfacehugger"></a>
#### `public void ShowFaceHugger()`

Shows the face hugger indicator on the player's avatar. Currently empty
 implementation - the actual face hugger display logic appears to be handled
 elsewhere in the codebase.

---

<a id="player-state-display-methods-showfreelife"></a>
#### `public void ShowFreeLife()`

Displays the free life notification bubble and flashes the primary avatar for 1
 second. Called when the player receives an extra life pickup. The bubble animation
 is restarted if already showing.

---

<a id="player-state-display-methods-stopusingspecialframe"></a>
#### `public void StopUsingSpecialFrame()`

Stops the special avatar animation and returns to normal 32-pixel wide frames. Only
 executes if currently in special frame mode and avatar exists. Resets sprite
 position to x=0, restores standard 32-pixel width, removes the 16-pixel offset,
 restores original avatar size with proper facing direction, and clears the special
 frame flag.

---

<a id="player-state-display-methods-switchavatarandgrenadematerial"></a>
#### `public void SwitchAvatarAndGrenadeMaterial(HeroType type)`

Updates both the avatar and grenade icons when switching to a different bro. Hides
 secondary avatar for single-character bros, updates avatar material using
 HeroController's material database, recalculates texture coordinates and sprite
 dimensions, maintains proper facing direction, updates spacing for double-avatar
 bros if needed, and updates grenade icons to match the new character type.

**Parameters:**
- **HeroType type**: The hero type to switch the display to

---

<a id="player-state-display-fields"></a>
### Fields

<a id="player-state-display-fields-alienpheromones"></a>
#### `public Material alienPheromones`

Material containing the special ammo icon for Alien Pheromones. Applied when special
 ammo type is AlienPheromones via SetGrenadeMaterials() in SetPockettedSpecialAmmo().
 Displays an alien attraction-themed icon for this special ammunition type that
 affects alien behavior.

---

<a id="player-state-display-fields-ashicon"></a>
#### `public Material ashIcon`

Material for Ash Brolliams' special ability icon. Used to display the boomstick
 special icon in the HUD when playing as Ash Brolliams. Assigned to grenade icon
 slots when SetGrenadeMaterials is called with HeroType.AshBrolliams. Uses a 4-pixel
 offset for proper display.

---

<a id="player-state-display-fields-avatar"></a>
#### `public SpriteSM avatar`

Primary sprite component displaying the current bro's face/avatar. Supports multiple
 expression frames: calm (x=0), angry (x=32), firing (x=64), dead (x=96), and special
 animations (x=128+). Material is swapped when changing characters. Size and facing
 direction adjusted based on HUD position. Can display bounce animations and color
 flashing effects.

---

<a id="player-state-display-fields-avatarfacingdirection"></a>
#### `protected int avatarFacingDirection = 1`

Direction multiplier for avatar sprite facing and UI element growth direction. Value
 of 1 faces right (players 0 and 2), value of -1 faces left (players 1 and 3). Set
 during Setup() to match the direction field. Applied to avatar width, fuel gauge
 width, and special animation offsets to ensure all visual elements face the correct
 direction based on HUD corner position.

---

<a id="player-state-display-fields-avataroffsetangry"></a>
#### `private const float AvatarOffsetAngry = 32f`

Sprite sheet Y-offset for angry avatar state. Value: 32 pixels (second row).

---

<a id="player-state-display-fields-avataroffsetcalm"></a>
#### `private const float AvatarOffsetCalm = 0f`

Sprite sheet Y-offset for calm avatar state. Value: 0 pixels (first row).

---

<a id="player-state-display-fields-avataroffsetdead"></a>
#### `private const float AvatarOffsetDead = 96f`

Sprite sheet Y-offset for dead avatar state. Value: 96 pixels (fourth row).

---

<a id="player-state-display-fields-avataroffsetfire"></a>
#### `private const float AvatarOffsetFire = 64f`

Sprite sheet Y-offset for firing avatar state. Value: 64 pixels (third row).

---

<a id="player-state-display-fields-avataroffsetspecial"></a>
#### `private const float AvatarOffsetSpecial = 128f`

Sprite sheet Y-offset for special ability avatar frames. Value: 128 pixels (fifth
 row). These frames use larger sprite dimensions (64x64 instead of 32x32).

---

<a id="player-state-display-fields-avatarsize"></a>
#### `private const float AvatarSize = 32f`

Standard width and height in pixels for regular avatar sprites. Value: 32 pixels.

---

<a id="player-state-display-fields-avatarspecialsize"></a>
#### `private const float AvatarSpecialSize = 64f`

Width and height in pixels for special avatar frames (such as special abilities).
 Value: 64 pixels.

---

<a id="player-state-display-fields-avatarwidth"></a>
#### `protected float avatarWidth = 32.1f`

Base width of the avatar sprite in pixels. Defaults to 32.1 pixels which is slightly
 larger than the standard 32-pixel sprite to avoid edge artifacts. Captured from
 avatar.width during Setup() and used as the base width for avatar display.
 Multiplied by avatarFacingDirection to flip the sprite horizontally. Doubled to 64
 pixels during special frame animations.

---

<a id="player-state-display-fields-babroracusicon"></a>
#### `public Material babroracusIcon`

Material containing the grenade icon sprite for B.A. Broracus. Applied when hero
 type is BaBroracus via SetGrenadeMaterials(). Features grenade artwork matching the
 A-Team inspired character's style.

---

<a id="player-state-display-fields-bladeicon"></a>
#### `public Material bladeIcon`

Material containing the grenade icon sprite for Broblade. Applied when hero type is
 Blade via SetGrenadeMaterials(). Features unique grenade artwork matching the
 vampire hunter character's arsenal, likely styled as stakes or special
 vampire-hunting grenades.

---

<a id="player-state-display-fields-boondockicon"></a>
#### `public Material boondockIcon`

Material for The Boondock Bros' special ability icon. Used to display the dual
 pistols special icon in the HUD when playing as The Boondock Bros. Assigned to
 grenade icon slots when SetGrenadeMaterials is called with HeroType.BoondockBros.

---

<a id="player-state-display-fields-brobocopicon"></a>
#### `public Material brobocopIcon`

Material for Brobocop's special ability icon. Used to display the targeting system
 special icon in the HUD when playing as Brobocop. Assigned to grenade icon slots
 when SetGrenadeMaterials is called with HeroType.Brobocop.

---

<a id="player-state-display-fields-brocheteicon"></a>
#### `public Material brocheteIcon`

Material for Brochete's special ability icon. Used to display the machete special
 icon in the HUD when playing as Brochete. Assigned to grenade icon slots when
 SetGrenadeMaterials is called with HeroType.Brochete.

---

<a id="player-state-display-fields-brocicon"></a>
#### `public Material brocIcon`

Material for Broc's special ability icon. Used to display the steroid rage special
 icon in the HUD when playing as Broc. Assigned to grenade icon slots when
 SetGrenadeMaterials is called with HeroType.Broc.

---

<a id="player-state-display-fields-brocketeericon"></a>
#### `public Material brocketeerIcon`

Material containing the grenade icon sprite for The Brocketeer. Applied when hero
 type is TheBrocketeer via SetGrenadeMaterials(). Shows rocket or jetpack-themed
 explosive icon matching the Rocketeer-inspired character's aerial capabilities.

---

<a id="player-state-display-fields-brodellwalkericon"></a>
#### `public Material brodellWalkerIcon`

Material containing the grenade icon sprite for Brodell Walker. Applied for both the
 BrodellWalker hero type and the Airstrike special ammo type. Contains airstrike
 beacon or flare-themed icon matching the Chuck Norris-inspired character's special
 ability.

---

<a id="player-state-display-fields-brodenicon"></a>
#### `public Material brodenIcon`

Material containing the grenade icon sprite for Broden. Applied when hero type is
 Broden via SetGrenadeMaterials(). Features explosive icon themed around the
 Odin-inspired character's Norse mythology and godly powers.

---

<a id="player-state-display-fields-brodreddicon"></a>
#### `public Material broDreddIcon`

Material for Bro Dredd's special ability icon. Used to display the lawgiver special
 icon in the HUD when playing as Bro Dredd. Assigned to grenade icon slots when
 SetGrenadeMaterials is called with HeroType.BroDredd.

---

<a id="player-state-display-fields-broffyicon"></a>
#### `public Material broffyIcon`

Material containing the grenade icon sprite for Broffy. Applied when hero type is
 Broffy via SetGrenadeMaterials(). Shows vampire-themed explosive icon matching the
 Buffy the Vampire Slayer-inspired character's supernatural hunting theme.

---

<a id="player-state-display-fields-brogummericon"></a>
#### `public Material broGummerIcon`

Material containing the grenade icon sprite for Bro Gummer. Applied when hero type
 is BroGummer via SetGrenadeMaterials(). Shows survivalist or underground
 creature-themed explosive icon matching the Tremors-inspired character's monster
 hunting background.

---

<a id="player-state-display-fields-brohardicon"></a>
#### `public Material broHardIcon`

Material for Bro Hard's special ability icon. Used to display the zipline special
 icon in the HUD when playing as Bro Hard. Assigned to grenade icon slots when
 SetGrenadeMaterials is called with HeroType.BroHard.

---

<a id="player-state-display-fields-brohearticon"></a>
#### `public Material broHeartIcon`

Material containing the grenade icon sprite for Brove Heart. Applied when hero type
 is BroveHeart via SetGrenadeMaterials(). Features medieval-themed explosive icon
 matching the Braveheart-inspired character's historical Scottish warrior aesthetic.

---

<a id="player-state-display-fields-broinblackicon"></a>
#### `public Material broInBlackIcon`

Material for Brononymous (Bro In Black)'s special ability icon. Used to display the
 neuralyzer special icon in the HUD when playing as Brononymous. Assigned to grenade
 icon slots when SetGrenadeMaterials is called with HeroType.Brononymous.

---

<a id="player-state-display-fields-broleeicon"></a>
#### `public Material broLeeIcon`

Material containing the grenade icon sprite for Bro Lee. Applied when hero type is
 BroLee via SetGrenadeMaterials(). Shows martial arts-themed explosive icon matching
 the Bruce Lee-inspired character's kung fu fighting style.

---

<a id="player-state-display-fields-bromaxicon"></a>
#### `public Material broMaxIcon`

Material containing the grenade icon sprite for Bro Max. While defined in the class,
 this icon is not currently mapped to any hero type in the switch statement. Intended
 for the Mad Max-inspired character's grenade display when implemented.

---

<a id="player-state-display-fields-brominatoricon"></a>
#### `public Material brominatorIcon`

Material for The Brominator's special ability icon. Used to display the time travel
 special icon in the HUD when playing as The Brominator. Assigned to grenade icon
 slots when SetGrenadeMaterials is called with HeroType.Brominator.

---

<a id="player-state-display-fields-brommandoicon"></a>
#### `public Material brommandoIcon`

Material containing the grenade icon sprite for Brommando. Applied when hero type is
 Brommando via SetGrenadeMaterials(). Contains unique grenade artwork matching the
 Commando-inspired character's military theme.

---

<a id="player-state-display-fields-bronanicon"></a>
#### `public Material bronanIcon`

Material for Bronan the Brobarian's special ability icon. Used to display the sword
 throw special icon in the HUD when playing as Bronan. Assigned to grenade icon slots
 when SetGrenadeMaterials is called with HeroType.BronanTheBrobarian.

---

<a id="player-state-display-fields-brondleflyicon"></a>
#### `public Material brondleFlyIcon`

Material containing the grenade icon sprite for Brondle Fly. Applied when hero type
 is BrondleFly via SetGrenadeMaterials(). Shows insect or mutation-themed explosive
 icon matching The Fly-inspired character's grotesque transformation abilities.

---

<a id="player-state-display-fields-broneyrossicon"></a>
#### `public Material broneyRossIcon`

Material for Broney Ross' special ability icon. Used to display the cluster grenade
 special icon in the HUD when playing as Broney Ross. Assigned to grenade icon slots
 when SetGrenadeMaterials is called with HeroType.BroneyRoss.

---

<a id="player-state-display-fields-broniversalicon"></a>
#### `public Material broniversalIcon`

Material for Broniversal Soldier's special ability icon. Used to display the
 resurrection special icon in the HUD when playing as Broniversal Soldier. Assigned
 to grenade icon slots when SetGrenadeMaterials is called with
 HeroType.BroniversalSoldier.

---

<a id="player-state-display-fields-bronnaricon"></a>
#### `public Material bronnarIcon`

Material for Bronnar Jensen's special ability icon. Used to display the minigun
 special icon in the HUD when playing as Bronnar Jensen. Assigned to grenade icon
 slots when SetGrenadeMaterials is called with HeroType.BronnarJensen.

---

<a id="player-state-display-fields-caseybrobackicon"></a>
#### `public Material caseyBrobackIcon`

Material containing the grenade icon sprite for Casey Broback. Applied when hero
 type is CaseyBroback via SetGrenadeMaterials(). Features chef or kitchen-themed
 explosive icon matching the Under Siege-inspired character's cook background.

---

<a id="player-state-display-fields-cherryicon"></a>
#### `public Material cherryIcon`

Material for Cherry Broling's special ability icon. Used to display the homing
 projectile special icon in the HUD when playing as Cherry Broling. Assigned to
 grenade icon slots when SetGrenadeMaterials is called with HeroType.CherryBroling.

---

<a id="player-state-display-fields-chevbrolioshearticon"></a>
#### `public Material chevBroliosHeartIcon`

Material containing the special heart-themed grenade icon for Chev Brolios. Applied
 via SetChevBroliosHeartGrenadeMaterials() method, typically when the character is in
 a special powered-up state. Shows a heart-shaped explosive representing his unique
 cardiac condition.

---

<a id="player-state-display-fields-chevbroliosicon"></a>
#### `public Material chevBroliosIcon`

Material containing the standard grenade icon sprite for Chev Brolios. Applied when
 hero type is ChevBrolios via SetGrenadeMaterials(). Features high-voltage or
 adrenaline-themed explosive icon matching the Crank-inspired character's
 electrically charged nature.

---

<a id="player-state-display-fields-coljamesicon"></a>
#### `public Material colJamesIcon`

Material for Colonel James Broddock's special ability icon. Used to display the
 airstrike special icon in the HUD when playing as Col. James Broddock. Assigned to
 grenade icon slots when SetGrenadeMaterials is called with
 HeroType.ColJamesBroddock.

---

<a id="player-state-display-fields-controllercontainer"></a>
#### `public GameObject controllerContainer`

Container GameObject for controller visual indicators. Positioned based on HUD side
 with offsets relative to center position. Even-numbered players (0,2) position at
 positive X offset (90 + avatar offset), odd-numbered players (1,3) at negative X
 offset (-90 - avatar offset). Y position fixed at -9.5. Made inactive during Setup()
 and may be activated to show controller connection status or input indicators.

---

<a id="player-state-display-fields-controllersecondcolorsprites"></a>
#### `public SpriteSM[] controllerSecondColorSprites`

Secondary array of sprites for controller indicators, used for two-color or layered
 controller visualizations. Provides additional visual elements that can be overlaid
 or alternated with controllerSprites for more complex controller state displays.
 Currently unused but maintained for future controller indicator implementations.

---

<a id="player-state-display-fields-controllersprites"></a>
#### `public SpriteSM[] controllerSprites`

Array of sprites for displaying controller input or connection indicators. Primary
 sprite set that can show various controller states or button prompts. Each sprite in
 the array can represent different controller elements or states. Currently unused in
 implementation but preserved for potential controller visualization features. Works
 in conjunction with controllerSecondColorSprites for two-tone displays.

---

<a id="player-state-display-fields-damagemultipliertext"></a>
#### `public TextMesh damageMultiplierText`

Text mesh showing the current damage multiplier percentage in procedural generation
 mode. Displays the modified BroDamage value from player 0's ValueOrchestrator as a
 percentage (e.g., "150%"). Updated every frame in LateUpdate when
 ProcGenGameMode.UseProcGenRules is true. Empty in standard game modes.

---

<a id="player-state-display-fields-demolitionbroicon"></a>
#### `public Material demolitionBroIcon`

Material containing the grenade icon sprite for Demolition Bro. Applied when hero
 type is DemolitionBro via SetGrenadeMaterials(). Features construction or
 demolition-themed explosive icon matching the character's expertise in controlled
 explosions.

---

<a id="player-state-display-fields-desperabroicon"></a>
#### `public Material desperabroIcon`

Material containing the grenade icon sprite for Desperabro. Applied when hero type
 is Desperabro via SetGrenadeMaterials(). Features mariachi or Mexican-themed
 explosive icon matching the Desperado-inspired character's style.

---

<a id="player-state-display-fields-direction"></a>
#### `public int direction = 1`

Determines the HUD layout direction and element facing. Value of 1 positions HUD
 elements extending rightward (players 0 and 2), value of -1 positions elements
 extending leftward (players 1 and 3). Affects avatar facing, text alignment, icon
 positioning, fuel gauge growth direction, and overall HUD layout.

---

<a id="player-state-display-fields-dirtyharryicon"></a>
#### `public Material dirtyHarryIcon`

Material containing the grenade icon sprite for Dirty Harriette. Applied when hero
 type is DirtyHarry via SetGrenadeMaterials(). Features .44 Magnum or police-themed
 explosive icon matching the Dirty Harry-inspired character's law enforcement
 background.

---

<a id="player-state-display-fields-doublebrogrenades"></a>
#### `public Material[] doubleBroGrenades`

Array of material textures for displaying multiple grenade types when playing as
 DoubleBro Seven. Each material represents a different grenade icon that can be shown
 in the HUD. Used in conjunction with SetupDoubleBroGrenades() to display the
 appropriate grenade type icons. Materials are applied to grenadeIcons array elements
 based on the current grenade selection.

---

<a id="player-state-display-fields-ellenicon"></a>
#### `public Material ellenIcon`

Material for Ellen Ripbro's special ability icon. Used to display the mech loader
 special icon in the HUD when playing as Ellen Ripbro. Assigned to grenade icon slots
 when SetGrenadeMaterials is called with HeroType.EllenRipbro.

---

<a id="player-state-display-fields-facehugger1"></a>
#### `public SpriteSM faceHugger1`

Sprite overlay showing alien face hugger attached to the player's avatar. Currently
 has incomplete implementation - ShowFaceHugger() is empty while HideFaceHugger()
 exists. Moves vertically with avatar during bounce animations. Lower left pixel
 position used to control visibility state. Hidden by default in Awake().

---

<a id="player-state-display-fields-facehugger2"></a>
#### `public SpriteSM faceHugger2`

Secondary face hugger sprite, likely intended for two-player bros or additional face
 hugger effects. Currently unused in the codebase - no methods reference this sprite.
 Exists as infrastructure for potential face hugger mechanics on secondary avatars.

---

<a id="player-state-display-fields-flexpowericon"></a>
#### `public SpriteSM flexPowerIcon`

Sprite icon indicating active flex power (special ability from flexercise pickups).
 Shows different icon frames based on power type: Air Jump (x=64), Invulnerability
 (x=32), Golden Light (x=0), Teleport (x=96). Visibility toggled based on
 player.HasFlexPower(). Position flipped based on HUD direction. Updated every frame
 in LateUpdate.

---

<a id="player-state-display-fields-freelifetext"></a>
#### `public ReactionBubble freeLifeText`

ReactionBubble component that displays "FREE LIFE!" notification when collecting
 extra lives. Position is configured during Setup() based on player number with
 different X offsets and vertical directions. Triggered by ShowFreeLife() method
 which also flashes the avatar. Setup positions: P0(36,1), P1(-36,1), P2(36,-1),
 P3(-36,-1).

---

<a id="player-state-display-fields-fuelm"></a>
#### `protected float fuelM`

Normalized fuel amount (0.0 to 1.0) for fuel-based weapons like flamethrowers. Value
 of -1 indicates fuel display is not active. Updated by SetFuel() method and used to
 scale the fuel gauge sprite width. When fuel is displayed, grenade icons are hidden
 and this value determines the visual fill level of the fuel bar. Multiplied by
 fuelSpriteWidth and avatarFacingDirection to calculate actual display width.

---

<a id="player-state-display-fields-fuelsprite"></a>
#### `public SpriteSM fuelSprite`

Sprite component for the fuel gauge bar displayed for fuel-based weapons. Initially
 configured in SetupFuelGuage() with anchor point based on HUD direction. Width is
 dynamically adjusted based on fuelM value to show remaining fuel. Color changes to
 red during fuel warning state. Hidden when player uses grenades instead of
 fuel-based weapons.

---

<a id="player-state-display-fields-fuelspriteheight"></a>
#### `protected float fuelSpriteHeight = 10f`

Height of the fuel gauge sprite in pixels. Defaults to 10 pixels and can be
 overridden by the actual sprite height during Awake() if fuelSprite is assigned.
 Remains constant during gameplay while width varies with fuel level. Used in
 SetupFuelGuage() and SetFuel() to maintain consistent gauge dimensions.

---

<a id="player-state-display-fields-fuelspritewidth"></a>
#### `protected float fuelSpriteWidth`

Base width of the fuel gauge sprite in pixels. Captured from fuelSprite.width during
 Awake() initialization. Used as the maximum width when calculating fuel gauge
 display size. Multiplied by fuelM (0-1) to show current fuel level, creating a
 visual bar that shrinks as fuel depletes.

---

<a id="player-state-display-fields-fuelwarningtime"></a>
#### `protected float fuelWarningTime`

Timestamp when the fuel warning state was triggered, indicating low fuel. Used to
 control the duration of the red fuel gauge warning effect. When fuel runs low and
 the red parameter is true in SetFuel(), this is set to current time. The gauge
 flashes red for 0.25 seconds after this timestamp before returning to normal white
 color.

---

<a id="player-state-display-fields-grenadecount"></a>
#### `protected int grenadeCount = -1`

Current number of grenades the player has remaining. Initialized to -1 to indicate
 unset state. Updated by SetGrenades() method and used by FlashSpecialIconsNormal()
 to determine which grenade icons to display. When set to 0, typically indicates the
 player is using fuel-based weapons instead of grenades. Controls visibility of
 grenade icon sprites in the HUD.

---

<a id="player-state-display-fields-grenadeicons"></a>
#### `public SpriteSM[] grenadeIcons`

Array of sprites displaying available grenades or special ammo. Icons are
 shown/hidden based on current grenade count. Materials are swapped to match current
 bro's grenade type. Supports flashing effects for warnings. Hidden when fuel gauge
 is active. Positioned in a horizontal row with 10-unit spacing, starting 18 units
 from avatar (24 for double avatar mode).

---

<a id="player-state-display-fields-grenadeoriginalcount"></a>
#### `protected int grenadeOriginalCount = 3`

The initial number of grenades when starting a level or respawning. Defaults to 3,
 which is the standard grenade count for most bros. This value is used as a reference
 for resetting grenade counts and may be modified for specific characters or game
 modes that start with different grenade amounts.

---

<a id="player-state-display-fields-haleicon"></a>
#### `public Material haleIcon`

Material for Hale The Bro's special ability icon. Used to display the shield special
 icon in the HUD when playing as Hale Caesar. Assigned to grenade icon slots when
 SetGrenadeMaterials is called with HeroType.HaleTheBro.

---

<a id="player-state-display-fields-herotype"></a>
#### `public HeroType heroType`

Stores the current hero type being displayed in the HUD. Updated by
 SwitchAvatarAndGrenadeMaterial() when changing characters. Used to track which bro's
 avatar and grenade icons are currently shown. Important for maintaining HUD state
 when switching between different playable characters.

---

<a id="player-state-display-fields-indianabronesicon"></a>
#### `public Material indianaBronesIcon`

Material for Indiana Brones' special ability icon. Used to display the whip special
 icon in the HUD when playing as Indiana Brones. Assigned to grenade icon slots when
 SetGrenadeMaterials is called with HeroType.IndianaBrones.

---

<a id="player-state-display-fields-killcounttext"></a>
#### `public TextMesh killCountText`

Text mesh component for displaying player kill count or tags in certain game modes.
 Updated by the SetTags() method to show "TAGS [number]" format. May be null if the
 HUD variant doesn't include kill tracking. Positioned relative to the main HUD based
 on direction.

---

<a id="player-state-display-fields-leebroxicon"></a>
#### `public Material leeBroxIcon`

Material for Lee Broxmas' special ability icon. Used to display the kick special
 icon in the HUD when playing as Lee Broxmas. Assigned to grenade icon slots when
 SetGrenadeMaterials is called with HeroType.LeeBroxmas.

---

<a id="player-state-display-fields-livestext"></a>
#### `public TextMesh livesText`

Text mesh component displaying the player's remaining lives in campaign mode or
 round wins in competitive modes. Updated by SetLives() and SetWins() methods with
 localized text. Position and alignment are adjusted based on HUD direction and
 avatar mode.

---

<a id="player-state-display-fields-mcbrovericon"></a>
#### `public Material mcBroverIcon`

Material for McBrover's special ability icon. Used to display the turkey special
 icon in the HUD when playing as McBrover. Assigned to grenade icon slots when
 SetGrenadeMaterials is called with HeroType.McBrover.

---

<a id="player-state-display-fields-mechdropicon"></a>
#### `public Material mechDropIcon`

Material containing a mech drop beacon icon. While defined in the class, this icon
 is not currently used in any hero or special ammo type switch statements. Likely
 intended for a mech-summoning special ability or power-up that was not fully
 implemented.

---

<a id="player-state-display-fields-namebackground"></a>
#### `public SpriteSM nameBackground`

Sprite background for the player name display in online multiplayer modes. Wider
 than noNameBackground to accommodate player names. Only visible when not in offline
 mode. Position is flipped for odd-numbered players to maintain consistent corner
 layouts. Used to calculate spacing offsets for other UI elements.

---

<a id="player-state-display-fields-nametext"></a>
#### `public TextMesh nameText`

Text mesh displaying the player's name in uppercase for online multiplayer. Hidden
 in offline mode. Text alignment and anchor point depend on HUD direction:
 left-aligned for right-side players, right-aligned for left-side players. Updated in
 LateUpdate if empty. Position adjusted for double avatar mode with extra spacing.

---

<a id="player-state-display-fields-nebroicon"></a>
#### `public Material nebroIcon`

Material for Nebro's special ability icon. Used to display the sword special icon in
 the HUD when playing as Nebro (The Matrix). Assigned to grenade icon slots when
 SetGrenadeMaterials is called with HeroType.Nebro.

---

<a id="player-state-display-fields-nonamebackground"></a>
#### `public SpriteSM noNameBackground`

Sprite background used when player names are not displayed (offline mode). Smaller
 than nameBackground since it doesn't need to accommodate text. Position is flipped
 for odd-numbered players. Used as the reference size for the player color frame
 overlay. Always visible in offline modes.

---

<a id="player-state-display-fields-originallowerleftpixel"></a>
#### `protected Vector2 originalLowerLeftPixel`

Stores the original lower left pixel coordinates of the avatar sprite. Used to
 restore the avatar to its default sprite sheet position after temporary
 modifications (such as face hugger overlay or special frames).

---

<a id="player-state-display-fields-originalpixeldimensions"></a>
#### `protected Vector2 originalPixelDimensions`

Stores the original pixel dimensions of the avatar sprite. Used to restore the
 avatar to its default size after temporary modifications (such as special frames
 that use different sprite sizes).

---

<a id="player-state-display-fields-pipcontainer"></a>
#### `public GameObject pipContainer`

Container GameObject for "pip" indicators, likely used for showing player input
 device or connection status dots. Positioned with slight offset from controller
 container: X at ±99.5 (based on HUD side), Y at -8.5, Z at -2. Deactivated during
 Setup() and intended for showing small indicator elements. The term "pip" typically
 refers to small dots or markers in UI design.

---

<a id="player-state-display-fields-pipsprites"></a>
#### `public SpriteSM[] pipSprites`

Array of small indicator sprites (pips) for displaying connection or device status.
 Each sprite can represent different states through visibility or color changes.
 Contained within pipContainer and positioned as a group. Currently unused in
 implementation but structure suggests use for showing multiple state indicators in a
 row, such as controller connection lights.

---

<a id="player-state-display-fields-playerframe"></a>
#### `public SpriteSM playerFrame`

Colored frame overlay that surrounds the player's HUD background. Tinted with the
 player's assigned color (set via SetColor) to visually distinguish between players.
 Sized to be slightly larger than the background sprite with playerBorderPadding
 added. Positioned to match either nameBackground or noNameBackground depending on
 online/offline mode.

---

<a id="player-state-display-fields-plustext"></a>
#### `public Plus1Text plusText`

Plus1Text component for displaying pickup notifications and score bonuses. Setup
 called during HUD initialization. Position varies based on HUD direction: x=36 for
 right-facing HUDs, x=-13 for left-facing HUDs. Always positioned at y=12.7, z=-4 to
 appear above other HUD elements.

---

<a id="player-state-display-fields-predabroicon"></a>
#### `public Material predabroIcon`

Material containing the grenade icon sprite for Predabro. Applied when hero type is
 Predabro via SetGrenadeMaterials(). Features alien technology-themed explosive icon
 matching the Predator-inspired character's advanced weaponry aesthetic.

---

<a id="player-state-display-fields-rambroicon"></a>
#### `public Material rambroIcon`

Material containing the grenade icon sprite for Rambro. Used as the default grenade
 icon material when hero type is not specifically handled. Applied to all grenade
 icon sprites via SetGrenadeMaterials(). Contains the standard grenade sprite used by
 the original Rambo-inspired character.

---

<a id="player-state-display-fields-scorpionbroicon"></a>
#### `public Material scorpionBroIcon`

Material containing the grenade icon sprite for Scorpion Bro. Applied when hero type
 is ScorpionBro via SetGrenadeMaterials(). Features ninja or hellfire-themed
 explosive icon matching the Mortal Kombat-inspired character's supernatural
 abilities.

---

<a id="player-state-display-fields-secondavatar"></a>
#### `public SpriteSM secondAvatar`

Secondary avatar sprite used for two-player bros like the Boondock Bros. Hidden by
 default and only activated via GoToDoubleAvatarMode(). Positioned 12 units
 horizontally and 2 units below the primary avatar. Supports same expression states
 as primary avatar. Deactivated when switching to single-character bros.

---

<a id="player-state-display-fields-seedtext"></a>
#### `public TextMesh seedText`

Text mesh displaying the procedural generation seed in test builds. Shows "Seed:
 [number]" format when ProcGenGameMode.ProcGenTestBuild is true. Hidden and
 deactivated in non-test builds. Used for debugging and reproducing specific
 procedurally generated levels during development.

---

<a id="player-state-display-fields-settodead"></a>
#### `private bool SetToDead`

Tracks whether the avatar is currently displaying the dead state. When true, the
 avatar shows the death sprite. Set by SetAvatarDead() and cleared by SetAvatar()
 methods.

---

<a id="player-state-display-fields-showfacehugger"></a>
#### `public bool showFaceHugger`

Controls whether the face hugger overlay sprite is displayed on the avatar. When
 true, an additional sprite is rendered over the avatar. Set to false by
 HideFaceHugger() and SetAvatar() methods.

---

<a id="player-state-display-fields-snakeicon"></a>
#### `public Material snakeIcon`

Material for Snake Broskin's special ability icon. Used to display the cardboard box
 special icon in the HUD when playing as Snake Broskin. Assigned to grenade icon
 slots when SetGrenadeMaterials is called with HeroType.SnakeBroSkin.

---

<a id="player-state-display-fields-steroids"></a>
#### `public Material steroids`

Material containing the special ammo icon for Steroids. Applied when special ammo
 type is Steroids via SetGrenadeMaterials() in SetPockettedSpecialAmmo(). Shows a
 strength-enhancing themed icon for this power-up ammunition that boosts character
 abilities.

---

<a id="player-state-display-fields-tankbroicon"></a>
#### `public Material tankBroIcon`

Material containing the grenade icon sprite for Tank Bro. Applied when hero type is
 TankBro via SetGrenadeMaterials(). Features military tank-themed explosive icon for
 the vehicle-based character's standard grenade form.

---

<a id="player-state-display-fields-tankbrotankicon"></a>
#### `public Material tankBroTankIcon`

Material containing the grenade icon sprite for Tank Bro's tank form. Applied when
 hero type is TankBroTank via SetGrenadeMaterials(). Shows heavy ordnance or tank
 shell icon representing the transformed state's more powerful explosive capability.

---

<a id="player-state-display-fields-textbackground"></a>
#### `public SpriteSM textBackground`

Background sprite for the lives/wins text display area. Width is flipped negative
 for left-facing HUDs to mirror the sprite. Positioned at x=32 (right-facing) or
 x=-32 (left-facing) from avatar. Provides contrast background for lives and name
 text. Size remains constant but orientation changes based on HUD direction.

---

<a id="player-state-display-fields-thebrodeicon"></a>
#### `public Material theBrodeIcon`

Material containing the grenade icon sprite for The Brode. Applied when hero type is
 TheBrode via SetGrenadeMaterials(). Features unique grenade artwork themed to match
 The Dude character from The Big Lebowski, typically showing bowling-themed explosive
 imagery.

---

<a id="player-state-display-fields-thebrofessionalicon"></a>
#### `public Material theBrofessionalIcon`

Material containing the grenade icon sprite for The Brofessional. Applied when hero
 type is TheBrofessional via SetGrenadeMaterials(). Contains precise,
 professional-looking explosive icon matching the Leon/The Professional-inspired
 character's methodical style.

---

<a id="player-state-display-fields-thebrolandericon"></a>
#### `public Material theBrolanderIcon`

Material containing the grenade icon sprite for The Brolander. Applied when hero
 type is TheBrolander via SetGrenadeMaterials(). Contains immortal-themed explosive
 icon matching the Highlander-inspired character's eternal warrior nature.

---

<a id="player-state-display-fields-timebroicon"></a>
#### `public Material timebroIcon`

Material for Time Bro's special ability icon. Used to display the time slow special
 icon in the HUD when playing as Time Bro Van Damme. Assigned to grenade icon slots
 when SetGrenadeMaterials is called with HeroType.TimeBroVanDamme.

---

<a id="player-state-display-fields-tollbroadicon"></a>
#### `public Material tollBroadIcon`

Material for Toll Broad's special ability icon. Used to display the explosive
 special icon in the HUD when playing as Toll Broad. Assigned to grenade icon slots
 when SetGrenadeMaterials is called with HeroType.TollBroad.

---

<a id="player-state-display-fields-trenticon"></a>
#### `public Material trentIcon`

Material for Trent Broser's special ability icon. Used to display the knife throw
 special icon in the HUD when playing as Trent Broser. Assigned to grenade icon slots
 when SetGrenadeMaterials is called with HeroType.TrentBroser.

---

<a id="player-state-display-fields-xebroicon"></a>
#### `public Material xebroIcon`

Material containing the grenade icon sprite for Xebro. Applied when hero type is
 Xebro via SetGrenadeMaterials(). Shows alien-themed explosive icon matching the
 xenomorph-inspired character's extraterrestrial nature.

---

<a id="perk-system"></a>
## Perk System

<a id="perk-system-methods"></a>
### Methods

<a id="perk-system-methods-addperktohud"></a>
#### `public GameObject AddPerkToHUD(BasePerk perkData)`

Adds a perk icon to the HUD display or increments the counter if the perk already
 exists. For duplicate perks, shows multiplier text (x2, x3, etc.). For active perks,
 displays kill progress (e.g., "2/5"). Creates new perk UI element from prefab, sets
 the appropriate icon material, adds to perk list, and refreshes the display ordering
 to ensure active perks appear first.

**Parameters:**
- **BasePerk perkData**: The perk data containing name, icon material, and type information

**Returns:**
- `GameObject`: The GameObject representing the perk in the HUD (either newly created or existing)

---

<a id="perk-system-methods-doesperkalreadyexistonhud"></a>
#### `private GameObject DoesPerkAlreadyExistOnHUD(string name)`

Searches the current perk UI items list to find if a perk with the specified name
 already exists in the HUD. Used to prevent duplicate perk icons and instead
 increment counters on existing ones.

**Parameters:**
- **string name**: The name of the perk to search for

**Returns:**
- `GameObject`: The GameObject of the existing perk if found, null if not present in HUD

---

<a id="perk-system-methods-refreshperkordering"></a>
#### `private void RefreshPerkOrdering()`

Reorganizes perk icons in the HUD to maintain consistent ordering. Active perks
 (those showing kill progress with "/" in their text) are moved to the front of the
 display. Updates local positions of all perk icons with appropriate spacing, with
 active perks getting additional negative X offset (-12) to visually distinguish them
 from passive perks.

---

<a id="perk-system-methods-removeperkfromhud"></a>
#### `public void RemovePerkFromHUD(BasePerk perk)`

Removes a perk from the HUD display or decrements its counter if multiple instances
 exist. For single instances or active perks, completely removes the icon and
 destroys the GameObject. For stacked perks showing multipliers, decrements the
 counter (x3 becomes x2, x2 becomes empty text). Refreshes perk ordering after
 removal to maintain proper layout.

**Parameters:**
- **BasePerk perk**: The perk to remove, must have its iconObject field set to the HUD GameObject

---

<a id="perk-system-fields"></a>
### Fields

<a id="perk-system-fields-distbetweenperks"></a>
#### `public float distBetweenPerks`

Horizontal spacing distance between perk icons in the HUD display. Used by
 RefreshPerkOrdering() to position perks in a row. Active perks (showing kill
 progress) get an additional -12 unit offset. Multiplied by the child index to create
 evenly spaced perk icon layout.

---

<a id="perk-system-fields-perkhudparent"></a>
#### `public Transform perkHUDParent`

Transform serving as the parent container for all perk icon GameObjects in the HUD.
 Child perk objects are instantiated under this transform by AddPerkToHUD(). Used for
 organizing the perk display hierarchy and managing perk icon positioning through
 RefreshPerkOrdering().

---

<a id="perk-system-fields-perkhudprefab"></a>
#### `public GameObject perkHUDPrefab`

Prefab template for creating perk icon displays in the HUD. Instantiated by
 AddPerkToHUD() for each unique perk. Contains MeshRenderer for the perk icon
 material and TextMesh for showing stack counts (x2, x3) or kill progress (2/5).
 Cloned instances are named after their perk type.

---

<a id="perk-system-fields-perkuiitems"></a>
#### `private List<GameObject> perkUIItems = new List<GameObject>()`

Dynamic list of GameObjects representing active perk icons displayed in the HUD.
 Each GameObject contains the perk icon sprite and optional counter text for
 kill-based perks. Items are added by AddPerkToHUD() when perks are acquired and
 removed by RemoveKillBasedPerkFromHUD() when perks expire or are used. List is
 reordered by RefreshPerkOrdering() to prioritize active perks with counters.
 Initialized as empty list to avoid null reference issues.

---

<a id="special-effects--feedback"></a>
## Special Effects & Feedback

<a id="special-effects--feedback-methods"></a>
### Methods

<a id="special-effects--feedback-methods-flashavatar"></a>
#### `public void FlashAvatar(float flashTime, bool primaryAvatar)`

Starts a coroutine to flash the avatar sprite with alternating tint colors. Only
 executes if the HUD GameObject is active in the hierarchy. Typically used for visual
 feedback when gaining extra lives or taking damage.

**Parameters:**
- **float flashTime**: Duration in seconds for the flashing effect
- **bool primaryAvatar**: True to flash the main avatar, false to flash the secondary avatar (for two-player bros)

---

<a id="special-effects--feedback-methods-flashavatarcoroutine"></a>
#### `private IEnumerator FlashAvatarCoroutine(float flashTime, bool primaryAvatar)`

Coroutine that performs the avatar flashing effect by cycling through different tint
 colors on the avatar's material. Alternates between dark grey (0.33), medium grey
 (default), light grey (0.7), and back to medium grey in 0.033-second intervals
 (roughly 30 FPS). Continues cycling until the specified flash time expires.

**Parameters:**
- **float flashTime**: Total duration to flash the avatar in seconds
- **bool primaryAvatar**: True to flash the main avatar renderer, false for secondary avatar

**Returns:**
- `IEnumerator`: IEnumerator for coroutine execution

---

<a id="special-effects--feedback-methods-flashspecialicons"></a>
#### `public void FlashSpecialIcons()`

Initiates a timed sequence to flash the grenade/special icons as a visual warning or
 feedback effect. Uses Invoke to schedule a pattern of red and normal color states
 over 1.1 seconds: red at 0.001s, normal at 0.2s, red at 0.4s, normal at 0.6s, red at
 0.8s, and finally normal at 1.0s and 1.1s. Commonly used when special ammo is
 depleted or unavailable.

---

<a id="special-effects--feedback-methods-flashspecialiconsdisappear"></a>
#### `protected void FlashSpecialIconsDisappear()`

Immediately hides all grenade icons by deactivating their GameObjects. Used as part
 of special move animations or when transitioning between different special ammo
 types.

---

<a id="special-effects--feedback-methods-flashspecialiconsnormal"></a>
#### `protected void FlashSpecialIconsNormal()`

Restores grenade icons to their normal display state based on current grenade count.
 Shows icons for available grenades in white color and hides icons for used grenades.
 Ensures all icons are properly colored white whether visible or hidden.

---

<a id="special-effects--feedback-methods-flashspecialiconsred"></a>
#### `protected void FlashSpecialIconsRed()`

Sets all grenade icons to red color as part of the flashing sequence. In procedural
 generation mode, shows up to 6 icons; otherwise shows icons up to the original
 grenade count. Hides any icons beyond the limit and ensures hidden icons are reset
 to white color for future use.

---

<a id="special-effects--feedback-fields"></a>
### Fields

<a id="special-effects--feedback-fields-isusingspecialframe"></a>
#### `protected bool isUsingSpecialFrame`

Flag indicating whether a special avatar animation is currently playing. Set to true
 by UseSpecialAvatarFrame() when starting victory animations or other special
 sequences. When true, LateUpdate() handles animation frame progression and timing.
 Set to false by StopUsingSpecialFrame() when animation completes or is interrupted.
 Controls which sprite sheet region is used for avatar display.

---

<a id="special-effects--feedback-fields-specialcounter"></a>
#### `protected float specialCounter`

Frame timing accumulator for special avatar animations. Incremented by deltaTime
 each frame while special animation plays. When it exceeds 0.033 seconds
 (approximately 30 FPS), advances to the next animation frame and resets the counter.
 Ensures special animations play at consistent speed regardless of actual game
 framerate. Only used when isUsingSpecialFrame is true and specialFrame is less than
 5.

---

<a id="special-effects--feedback-fields-specialframe"></a>
#### `protected int specialFrame`

Current frame index (0-5) in the special avatar animation sequence. Reset to 0 when
 starting a new special animation via UseSpecialAvatarFrame(). Incremented in
 LateUpdate() based on specialCounter timing. Passed to SetAvatarFrame() to update
 the sprite's texture coordinates. Animation stops advancing after reaching frame 5,
 holding on the final frame until specialFrameTime expires.

---

<a id="special-effects--feedback-fields-specialframetime"></a>
#### `public float specialFrameTime`

Duration in seconds for special avatar animations like victory poses. Set when
 UseSpecialAvatarFrame() is called to trigger a special animation sequence.
 Decremented each frame in LateUpdate() while animation plays. When it reaches zero
 or below, StopUsingSpecialFrame() is called to restore the normal avatar display.
 Public to allow external systems to trigger timed avatar animations.

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-setgrenadematerials"></a>
#### `private void SetGrenadeMaterials(Material mat)`

Sets all grenade icon sprites to use the same material. Applies the material to the
 renderer component of each grenade icon in the array. Used internally by the public
 SetGrenadeMaterials methods to apply the chosen icon material to all grenade slots.

**Parameters:**
- **Material mat**: The material to apply to all grenade icons

---

<a id="helper--utility-methods-setgrenadeoffset"></a>
#### `private void SetGrenadeOffset(float offset)`

Applies a horizontal offset to all grenade icons, used for certain characters whose
 grenade icons need special positioning. Even-numbered players apply positive offset,
 odd-numbered players apply negative offset to maintain visual consistency with their
 HUD side. The offset is applied to all grenade icons in the doubleBroGrenades array
 length.

**Parameters:**
- **float offset**: Pixel offset to apply (positive moves right, negative moves left)

---

<a id="helper--utility-methods-setposition"></a>
#### `protected void SetPosition()`

Calculates and sets the HUD position based on current screen dimensions and camera
 settings. Positions are determined by player number: player 0 at bottom-left, player
 1 at bottom-right, player 2 at top-left, player 3 at top-right. Takes into account
 camera rect height, screen aspect ratio, level title offset for bottom HUDs, and
 updates the direction field to control sprite facing (-1 for right side players).
 Caches current screen and camera values to detect when repositioning is needed.

---

<a id="helper--utility-methods-setspacing"></a>
#### `private void SetSpacing(bool doubleAvatar)`

Adjusts UI element spacing and alignment based on avatar mode and HUD direction. In
 online mode, accounts for wider name background. For right-facing HUDs: positions
 elements to the right with left alignment. For left-facing HUDs: positions elements
 to the left with right alignment and flips background sprite. Double avatar mode
 adds extra spacing to text elements. Updates positions for text background, lives
 text, name text, controller indicator, pip container, plus text, and grenade icons.

**Parameters:**
- **bool doubleAvatar**: True when displaying two avatars, increases spacing between elements

---

<a id="helper--utility-methods-updatecontrollerinfo"></a>
#### `private void UpdateControllerInfo()`

Updates controller-related information for the HUD. Currently only checks if the
 player ID belongs to the local player before performing any updates. Implementation
 appears incomplete as the method returns immediately after the ownership check.

---
