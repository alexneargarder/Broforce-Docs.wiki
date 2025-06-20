# Block

## Table of Contents
- [Unity Lifecycle & Setup](#unity-lifecycle--setup)
  - [Methods](#unity-lifecycle--setup-methods)
    - [DoEnabling](#unity-lifecycle--setup-methods-doenabling)
    - [FirstFrame](#unity-lifecycle--setup-methods-firstframe)
    - [FixedUpdate](#unity-lifecycle--setup-methods-fixedupdate)
    - [OnSpawned](#unity-lifecycle--setup-methods-onspawned)
    - [SecondFrame](#unity-lifecycle--setup-methods-secondframe)
    - [SetupRandomGenerators](#unity-lifecycle--setup-methods-setuprandomgenerators)
    - [ShouldEnable](#unity-lifecycle--setup-methods-shouldenable)
    - [Update](#unity-lifecycle--setup-methods-update)
  - [Fields](#unity-lifecycle--setup-fields)
    - [hasDoneFirstFrame](#unity-lifecycle--setup-fields-hasdonefirstframe)
    - [isSetup](#unity-lifecycle--setup-fields-issetup)
    - [startColliderEnabled](#unity-lifecycle--setup-fields-startcolliderenabled)
    - [startDestroyed](#unity-lifecycle--setup-fields-startdestroyed)
    - [startHealth](#unity-lifecycle--setup-fields-starthealth)
- [Combat & Damage](#combat--damage)
  - [Methods](#combat--damage-methods)
    - [Burn](#combat--damage-methods-burn)
    - [BurnCollapsePoint](#combat--damage-methods-burncollapsepoint)
    - [BurnSurroundingBlocks](#combat--damage-methods-burnsurroundingblocks)
    - [BurnSurroundingOil](#combat--damage-methods-burnsurroundingoil)
    - [CheckForMine](#combat--damage-methods-checkformine)
    - [Damage](#combat--damage-methods-damage)
    - [DamageInternal](#combat--damage-methods-damageinternal)
    - [ForceBurn](#combat--damage-methods-forceburn)
    - [PlayDeathSound](#combat--damage-methods-playdeathsound)
    - [RunBurnLogic](#combat--damage-methods-runburnlogic)
    - [SetAlight_Local](#combat--damage-methods-setalightlocal)
    - [Weaken](#combat--damage-methods-weaken)
  - [Fields](#combat--damage-fields)
    - [burnCounter](#combat--damage-fields-burncounter)
    - [burnDamage](#combat--damage-fields-burndamage)
    - [burnDurationCounter](#combat--damage-fields-burndurationcounter)
    - [burnTime](#combat--damage-fields-burntime)
    - [burnUnitsCounter](#combat--damage-fields-burnunitscounter)
    - [collapseBlocksAround](#combat--damage-fields-collapseblocksaround)
    - [collapseChance](#combat--damage-fields-collapsechance)
    - [collapseChanceMultiplier](#combat--damage-fields-collapsechancemultiplier)
    - [collapseDelayTime](#combat--damage-fields-collapsedelaytime)
    - [destroyCounter](#combat--damage-fields-destroycounter)
    - [explosive](#combat--damage-fields-explosive)
    - [flamable](#combat--damage-fields-flamable)
    - [flameCounter](#combat--damage-fields-flamecounter)
    - [heatable](#combat--damage-fields-heatable)
    - [lastDamageObject](#combat--damage-fields-lastdamageobject)
    - [shrapnelBitPrefab](#combat--damage-fields-shrapnelbitprefab)
    - [shrapnelPrefab](#combat--damage-fields-shrapnelprefab)
- [Block Configuration & Setup](#block-configuration--setup)
  - [Methods](#block-configuration--setup-methods)
    - [CheckDestroyed](#block-configuration--setup-methods-checkdestroyed)
    - [ReplaceBlockWith](#block-configuration--setup-methods-replaceblockwith)
    - [ResetBlock](#block-configuration--setup-methods-resetblock)
    - [SetPosition](#block-configuration--setup-methods-setposition)
    - [SetupBlock](#block-configuration--setup-methods-setupblock)
    - [UseLargePieces](#block-configuration--setup-methods-uselargepieces)
  - [Fields](#block-configuration--setup-fields)
    - [aboveBlock](#block-configuration--setup-fields-aboveblock)
    - [belowBlock](#block-configuration--setup-fields-belowblock)
    - [bounds](#block-configuration--setup-fields-bounds)
    - [canHaveWaterDrips](#block-configuration--setup-fields-canhavewaterdrips)
    - [canPersist](#block-configuration--setup-fields-canpersist)
    - [collumn](#block-configuration--setup-fields-collumn)
    - [groundLayer](#block-configuration--setup-fields-groundlayer)
    - [groundType](#block-configuration--setup-fields-groundtype)
    - [height](#block-configuration--setup-fields-height)
    - [initialColumn](#block-configuration--setup-fields-initialcolumn)
    - [initialRow](#block-configuration--setup-fields-initialrow)
    - [IsADestroyableDoodad](#block-configuration--setup-fields-isadestroyabledoodad)
    - [IsAlien](#block-configuration--setup-fields-isalien)
    - [IsBouncy](#block-configuration--setup-fields-isbouncy)
    - [originalPosition](#block-configuration--setup-fields-originalposition)
    - [persistThisBlockInstead](#block-configuration--setup-fields-persistthisblockinstead)
    - [replacementBlockType](#block-configuration--setup-fields-replacementblocktype)
    - [replaceOnCollapse](#block-configuration--setup-fields-replaceoncollapse)
    - [row](#block-configuration--setup-fields-row)
    - [size](#block-configuration--setup-fields-size)
    - [soundHolder](#block-configuration--setup-fields-soundholder)
- [Block Neighbor Access](#block-neighbor-access)
  - [Properties](#block-neighbor-access-properties)
    - [AboveBlock](#block-neighbor-access-properties-aboveblock)
    - [AboveIsEmpty](#block-neighbor-access-properties-aboveisempty)
    - [BelowBlock](#block-neighbor-access-properties-belowblock)
    - [BelowIsEmpty](#block-neighbor-access-properties-belowisempty)
    - [IsAboveTheSame](#block-neighbor-access-properties-isabovethesame)
    - [IsBelowTheSame](#block-neighbor-access-properties-isbelowthesame)
    - [IsLeftTheSame](#block-neighbor-access-properties-isleftthesame)
    - [IsRightTheSame](#block-neighbor-access-properties-isrightthesame)
    - [IsTopLeftTheSame](#block-neighbor-access-properties-istopleftthesame)
    - [IsTopRightTheSame](#block-neighbor-access-properties-istoprightthesame)
    - [LeftBlock](#block-neighbor-access-properties-leftblock)
    - [LeftIsEmpty](#block-neighbor-access-properties-leftisempty)
    - [RightBlock](#block-neighbor-access-properties-rightblock)
    - [RightIsEmpty](#block-neighbor-access-properties-rightisempty)
- [Block State & Query](#block-state--query)
  - [Methods](#block-state--query-methods)
    - [ActuallyCollapse](#block-state--query-methods-actuallycollapse)
    - [Collapse](#block-state--query-methods-collapse)
    - [CollapseForced](#block-state--query-methods-collapseforced)
    - [CollapseForced](#block-state--query-methods-collapseforced)
    - [DestroyBlockInternal](#block-state--query-methods-destroyblockinternal)
    - [EffectsCollapse](#block-state--query-methods-effectscollapse)
    - [EffectsDestroyed](#block-state--query-methods-effectsdestroyed)
    - [InformAboveBlockOfCollapse](#block-state--query-methods-informaboveblockofcollapse)
    - [InformSurroundingBlocksOfCollapse](#block-state--query-methods-informsurroundingblocksofcollapse)
    - [IsEdgeBlock](#block-state--query-methods-isedgeblock)
    - [IsSolid](#block-state--query-methods-issolid)
    - [IsSupported](#block-state--query-methods-issupported)
    - [NotBroken](#block-state--query-methods-notbroken)
    - [NotRolling](#block-state--query-methods-notrolling)
    - [SetActive](#block-state--query-methods-setactive)
    - [SetBelowBlockCollapsedVisuals](#block-state--query-methods-setbelowblockcollapsedvisuals)
    - [SetCollapsedAboveVisuals](#block-state--query-methods-setcollapsedabovevisuals)
    - [SetCollapsedVisuals](#block-state--query-methods-setcollapsedvisuals)
    - [SetCollapsedVisuals](#block-state--query-methods-setcollapsedvisuals)
    - [SetParachuteActive](#block-state--query-methods-setparachuteactive)
    - [UnstickOilParticles](#block-state--query-methods-unstickoilparticles)
- [Attachment & Support](#attachment--support)
  - [Methods](#attachment--support-methods)
    - [AttachAboveBlock](#attachment--support-methods-attachaboveblock)
    - [AttachBelowBlock](#attachment--support-methods-attachbelowblock)
    - [AttachMe](#attachment--support-methods-attachme)
    - [AttachMe](#attachment--support-methods-attachme)
    - [AttachMe](#attachment--support-methods-attachme)
    - [CrumbleBridge](#attachment--support-methods-crumblebridge)
    - [CrumbleBridges](#attachment--support-methods-crumblebridges)
    - [DelayedCollapseAbove](#attachment--support-methods-delayedcollapseabove)
    - [Push](#attachment--support-methods-push)
    - [RemoveMe](#attachment--support-methods-removeme)
    - [RunCollapseLogic](#attachment--support-methods-runcollapselogic)
    - [RunPushLogic](#attachment--support-methods-runpushlogic)
    - [SupportedByDoodad](#attachment--support-methods-supportedbydoodad)
  - [Fields](#attachment--support-fields)
    - [attachedObjects](#attachment--support-fields-attachedobjects)
    - [attachedObjectsBelow](#attachment--support-fields-attachedobjectsbelow)
    - [attachedObjectsLeft](#attachment--support-fields-attachedobjectsleft)
    - [attachedObjectsRight](#attachment--support-fields-attachedobjectsright)
    - [disturbed](#attachment--support-fields-disturbed)
    - [doodadAttachments](#attachment--support-fields-doodadattachments)
    - [fallingStructure](#attachment--support-fields-fallingstructure)
    - [mine](#attachment--support-fields-mine)
    - [spikes](#attachment--support-fields-spikes)
    - [supportedBy](#attachment--support-fields-supportedby)
- [Visual & Rendering](#visual--rendering)
  - [Methods](#visual--rendering-methods)
    - [AddBlockPiece](#visual--rendering-methods-addblockpiece)
    - [AddEdgePiece](#visual--rendering-methods-addedgepiece)
    - [AddForegroundDecorationPiece](#visual--rendering-methods-addforegrounddecorationpiece)
    - [AddForegroundDecorationPiece](#visual--rendering-methods-addforegrounddecorationpiece)
    - [AddForegroundPiece](#visual--rendering-methods-addforegroundpiece)
    - [AddForegroundPiece](#visual--rendering-methods-addforegroundpiece)
    - [AddObject](#visual--rendering-methods-addobject)
    - [Bloody](#visual--rendering-methods-bloody)
    - [Bloody](#visual--rendering-methods-bloody)
    - [Bloody](#visual--rendering-methods-bloody)
    - [CanBloody](#visual--rendering-methods-canbloody)
    - [CreateDecal](#visual--rendering-methods-createdecal)
    - [CreateFlames](#visual--rendering-methods-createflames)
    - [FindBackgroundBlockFirstCollumn](#visual--rendering-methods-findbackgroundblockfirstcollumn)
    - [FindBackgroundBlockLastCollumn](#visual--rendering-methods-findbackgroundblocklastcollumn)
    - [FindBackgroundBlockTopRow](#visual--rendering-methods-findbackgroundblocktoprow)
    - [FindBigBlockBottomRow](#visual--rendering-methods-findbigblockbottomrow)
    - [FindBigBlockFirstCollumn](#visual--rendering-methods-findbigblockfirstcollumn)
    - [FindBigBlockLastCollumn](#visual--rendering-methods-findbigblocklastcollumn)
    - [FindBigBlockTopRow](#visual--rendering-methods-findbigblocktoprow)
    - [FullBloody](#visual--rendering-methods-fullbloody)
    - [HideAbove](#visual--rendering-methods-hideabove)
    - [HideBackgroundMesh](#visual--rendering-methods-hidebackgroundmesh)
    - [HideBelow](#visual--rendering-methods-hidebelow)
    - [HideBottomDecoration](#visual--rendering-methods-hidebottomdecoration)
    - [HideBrokenEdges](#visual--rendering-methods-hidebrokenedges)
    - [HideCentre](#visual--rendering-methods-hidecentre)
    - [HideLeft](#visual--rendering-methods-hideleft)
    - [HideRight](#visual--rendering-methods-hideright)
    - [HideSideBrokenEdges](#visual--rendering-methods-hidesidebrokenedges)
    - [HideTopDecorationShowTopEdge](#visual--rendering-methods-hidetopdecorationshowtopedge)
    - [IncreaseDripRate](#visual--rendering-methods-increasedriprate)
    - [MakeAlienBlockCollapseEffects](#visual--rendering-methods-makealienblockcollapseeffects)
    - [MoveBottomEdgeToForeground](#visual--rendering-methods-movebottomedgetoforeground)
    - [MoveLeftEdgeToForeground](#visual--rendering-methods-moveleftedgetoforeground)
    - [MoveRightEdgeToForeground](#visual--rendering-methods-moverightedgetoforeground)
    - [MoveTopEdgeToForeground](#visual--rendering-methods-movetopedgetoforeground)
    - [Rustle](#visual--rendering-methods-rustle)
    - [ShowBackgroundMesh](#visual--rendering-methods-showbackgroundmesh)
    - [ShowBottomEdge](#visual--rendering-methods-showbottomedge)
    - [ShowBrokenBackground](#visual--rendering-methods-showbrokenbackground)
    - [ShowCentre](#visual--rendering-methods-showcentre)
    - [ShowLeftEdge](#visual--rendering-methods-showleftedge)
    - [ShowRightEdge](#visual--rendering-methods-showrightedge)
    - [ShowTopEdge](#visual--rendering-methods-showtopedge)
    - [SpawnSlimeDrip](#visual--rendering-methods-spawnslimedrip)
    - [SpawnWaterDrip](#visual--rendering-methods-spawnwaterdrip)
  - [Fields](#visual--rendering-fields)
    - [_bloodyTopCounter](#visual--rendering-fields-bloodytopcounter)
    - [addedObjects](#visual--rendering-fields-addedobjects)
    - [backgroundEdgeBroken](#visual--rendering-fields-backgroundedgebroken)
    - [backgroundMesh](#visual--rendering-fields-backgroundmesh)
    - [blocksOfTypeCollumns](#visual--rendering-fields-blocksoftypecollumns)
    - [blocksOfTypeRows](#visual--rendering-fields-blocksoftyperows)
    - [bloodSprayBottom](#visual--rendering-fields-bloodspraybottom)
    - [bloodSprayBottomBloodDrips](#visual--rendering-fields-bloodspraybottomblooddrips)
    - [bloodSprayBottomHidden](#visual--rendering-fields-bloodspraybottomhidden)
    - [bloodSprayBottomPiece](#visual--rendering-fields-bloodspraybottompiece)
    - [bloodSprayLeft](#visual--rendering-fields-bloodsprayleft)
    - [bloodSprayLeftHidden](#visual--rendering-fields-bloodspraylefthidden)
    - [bloodSprayLeftPiece](#visual--rendering-fields-bloodsprayleftpiece)
    - [bloodSprayRight](#visual--rendering-fields-bloodsprayright)
    - [bloodSprayRightHidden](#visual--rendering-fields-bloodsprayrighthidden)
    - [bloodSprayRightPiece](#visual--rendering-fields-bloodsprayrightpiece)
    - [bloodSprayTop](#visual--rendering-fields-bloodspraytop)
    - [bloodSprayTopHidden](#visual--rendering-fields-bloodspraytophidden)
    - [bloodSprayTopPiece](#visual--rendering-fields-bloodspraytoppiece)
    - [bloodyBottom](#visual--rendering-fields-bloodybottom)
    - [bloodyLeft](#visual--rendering-fields-bloodyleft)
    - [bloodyRight](#visual--rendering-fields-bloodyright)
    - [bloodyTop](#visual--rendering-fields-bloodytop)
    - [bottomEdge](#visual--rendering-fields-bottomedge)
    - [bottomEdgeBroken](#visual--rendering-fields-bottomedgebroken)
    - [centreObject](#visual--rendering-fields-centreobject)
    - [dropCustomParticleColor](#visual--rendering-fields-dropcustomparticlecolor)
    - [dropDirt](#visual--rendering-fields-dropdirt)
    - [firstBlockOfTypeCollumn](#visual--rendering-fields-firstblockoftypecollumn)
    - [firstBlockOfTypeRow](#visual--rendering-fields-firstblockoftyperow)
    - [forceCenterTileBackgroundMaterial](#visual--rendering-fields-forcecentertilebackgroundmaterial)
    - [forceCenterTileForegroundMaterial](#visual--rendering-fields-forcecentertileforegroundmaterial)
    - [forceEdgeBloodSeepageForegroundMaterial](#visual--rendering-fields-forceedgebloodseepageforegroundmaterial)
    - [forceEdgeForegroundMaterial](#visual--rendering-fields-forceedgeforegroundmaterial)
    - [foregroundCentreZOffset](#visual--rendering-fields-foregroundcentrezoffset)
    - [hasBloodPoolAbove](#visual--rendering-fields-hasbloodpoolabove)
    - [hasDoneSecondFrame](#visual--rendering-fields-hasdonesecondframe)
    - [hiddenBottom](#visual--rendering-fields-hiddenbottom)
    - [hiddenLeft](#visual--rendering-fields-hiddenleft)
    - [hiddenRight](#visual--rendering-fields-hiddenright)
    - [hiddenTop](#visual--rendering-fields-hiddentop)
    - [leftEdge](#visual--rendering-fields-leftedge)
    - [leftEdgeBroken](#visual--rendering-fields-leftedgebroken)
    - [lowerLeftPixelX](#visual--rendering-fields-lowerleftpixelx)
    - [lowerLeftPixelY](#visual--rendering-fields-lowerleftpixely)
    - [particleColor1](#visual--rendering-fields-particlecolor1)
    - [particleColor2](#visual--rendering-fields-particlecolor2)
    - [rightEdge](#visual--rendering-fields-rightedge)
    - [rightEdgeBroken](#visual--rendering-fields-rightedgebroken)
    - [sprite](#visual--rendering-fields-sprite)
    - [spriteOffset](#visual--rendering-fields-spriteoffset)
    - [tilingOffset](#visual--rendering-fields-tilingoffset)
    - [topEdge](#visual--rendering-fields-topedge)
    - [topEdgeBroken](#visual--rendering-fields-topedgebroken)
    - [useLargeMuralPieces](#visual--rendering-fields-uselargemuralpieces)
    - [useLargeWindowPieces](#visual--rendering-fields-uselargewindowpieces)
    - [waterDrips](#visual--rendering-fields-waterdrips)
- [Environmental Interaction](#environmental-interaction)
  - [Methods](#environmental-interaction-methods)
    - [AddSlime](#environmental-interaction-methods-addslime)
    - [AddSlime](#environmental-interaction-methods-addslime)
    - [Alert](#environmental-interaction-methods-alert)
    - [BounceOn](#environmental-interaction-methods-bounceon)
    - [GetSlimeXCentre](#environmental-interaction-methods-getslimexcentre)
    - [GetSlimeYCentre](#environmental-interaction-methods-getslimeycentre)
    - [HasSlime](#environmental-interaction-methods-hasslime)
    - [LandOn](#environmental-interaction-methods-landon)
    - [SpreadSteppedOnEffects](#environmental-interaction-methods-spreadsteppedoneffects)
    - [StandingOnBlock](#environmental-interaction-methods-standingonblock)
    - [StepOn](#environmental-interaction-methods-stepon)
    - [StepOn](#environmental-interaction-methods-stepon)
    - [StepOnBlock](#environmental-interaction-methods-steponblock)
    - [StepOnBlockForced](#environmental-interaction-methods-steponblockforced)
    - [StepOnBlockImmediate](#environmental-interaction-methods-steponblockimmediate)
    - [SteppedOnEffects](#environmental-interaction-methods-steppedoneffects)
  - [Properties](#environmental-interaction-properties)
    - [IsParachuteActive](#environmental-interaction-properties-isparachuteactive)
  - [Fields](#environmental-interaction-fields)
    - [immuneToSlime](#environmental-interaction-fields-immunetoslime)
    - [isOily](#environmental-interaction-fields-isoily)
    - [jiggleDoodads](#environmental-interaction-fields-jiggledoodads)
    - [oilPoolPlaced](#environmental-interaction-fields-oilpoolplaced)
    - [slimeCover](#environmental-interaction-fields-slimecover)
    - [stuckParticles](#environmental-interaction-fields-stuckparticles)
- [Networking & RPC](#networking--rpc)
  - [Methods](#networking--rpc-methods)
    - [Disturb](#networking--rpc-methods-disturb)
    - [Disturb](#networking--rpc-methods-disturb)
    - [DisturbNetworked](#networking--rpc-methods-disturbnetworked)
    - [DisturbNetworked](#networking--rpc-methods-disturbnetworked)
    - [PackState](#networking--rpc-methods-packstate)
    - [RegisterBlockOnNetwork](#networking--rpc-methods-registerblockonnetwork)
    - [UnpackState](#networking--rpc-methods-unpackstate)
  - [Fields](#networking--rpc-fields)
    - [replacementNID](#networking--rpc-fields-replacementnid)
- [Unity Event](#unity-event)
  - [Methods](#unity-event-methods)
    - [OnDisable](#unity-event-methods-ondisable)
    - [Rotate](#unity-event-methods-rotate)
- [Helper & Utility](#helper--utility)
  - [Methods](#helper--utility-methods)
    - [Destroy](#helper--utility-methods-destroy)
    - [PsuedoRandomNumber](#helper--utility-methods-psuedorandomnumber)
    - [PsuedoRandomValue](#helper--utility-methods-psuedorandomvalue)
  - [Fields](#helper--utility-fields)
    - [burnRandom](#helper--utility-fields-burnrandom)
    - [collapseBelow](#helper--utility-fields-collapsebelow)
    - [collapseRandom](#helper--utility-fields-collapserandom)
    - [effectsRandom](#helper--utility-fields-effectsrandom)
    - [groundHit](#helper--utility-fields-groundhit)
    - [named](#helper--utility-fields-named)
    - [pushForce](#helper--utility-fields-pushforce)
    - [random](#helper--utility-fields-random)
    - [sound](#helper--utility-fields-sound)
    - [soundVolume](#helper--utility-fields-soundvolume)
    - [t](#helper--utility-fields-t)

<a id="unity-lifecycle--setup"></a>
## Unity Lifecycle & Setup

<a id="unity-lifecycle--setup-methods"></a>
### Methods

<a id="unity-lifecycle--setup-methods-doenabling"></a>
#### DoEnabling

Updates the enabled state of this component based on ShouldEnable result. Optimizes
 performance by disabling blocks that don't need updates.

---

<a id="unity-lifecycle--setup-methods-firstframe"></a>
#### FirstFrame

Performs one-time initialization on the first frame after spawning. Caches sprite
 component and pixel data, deactivates all blood spray GameObjects, checks if the
 block should be destroyed based on collider state or health, hides broken edge
 visuals, gets sound instance, and stores initial state values (destroyed, collider
 enabled, health).

---

<a id="unity-lifecycle--setup-methods-fixedupdate"></a>
#### FixedUpdate

Unity FixedUpdate method for physics-timestep operations. Runs burn damage logic if
 the block is not destroyed.

---

<a id="unity-lifecycle--setup-methods-onspawned"></a>
#### OnSpawned

Called when the block is spawned into the game world. Initializes random generators,
 attachment lists, burn counter, layer masks, health values, grid position from
 transform position, and clears slime coverage. Also caches blood drip particle
 spawners if present.

---

<a id="unity-lifecycle--setup-methods-secondframe"></a>
#### SecondFrame

Placeholder for second frame initialization. Currently only sets a flag to prevent
 repeated execution but performs no other operations.

---

<a id="unity-lifecycle--setup-methods-setuprandomgenerators"></a>
#### SetupRandomGenerators

Initializes the block's random number generators using the block's position as a
 seed. Creates separate generators for general randomness, collapse behavior, burning
 effects, and visual effects, all seeded with position and networking random seed for
 deterministic behavior.

---

<a id="unity-lifecycle--setup-methods-shouldenable"></a>
#### ShouldEnable

Determines if this block component should be enabled based on current state. Returns
 true if burning, in destroy countdown, or being pushed.

**Returns:**
- True if the block needs active updates (burning, destroying, or being pushed)

---

<a id="unity-lifecycle--setup-methods-update"></a>
#### Update

Unity Update method that handles time-based block behavior. Processes destroy
 countdown after block is destroyed, manages oil particle unsticking, runs push force
 decay logic, and enables/disables the component based on current state.

---

<a id="unity-lifecycle--setup-fields"></a>
### Fields

<a id="unity-lifecycle--setup-fields-hasdonefirstframe"></a>
#### hasDoneFirstFrame

Tracks whether the block has completed its first frame of initialization. Set to
 true in FirstFrame method. Used to ensure one-time setup operations are performed.

---

<a id="unity-lifecycle--setup-fields-issetup"></a>
#### isSetup

Tracks whether the block has completed its initialization through SetupBlock method.
 Set to true at the end of SetupBlock after neighbor references, position, and bounds
 are configured.

---

<a id="unity-lifecycle--setup-fields-startcolliderenabled"></a>
#### startColliderEnabled

Stores the initial enabled state of the block's collider during FirstFrame
 initialization. Used by ResetBlock to restore the collider to its original state
 when resetting the block.

---

<a id="unity-lifecycle--setup-fields-startdestroyed"></a>
#### startDestroyed

Stores the initial destroyed state of the block during FirstFrame initialization.
 Used by ResetBlock to determine whether to restore the block as destroyed or active.

---

<a id="unity-lifecycle--setup-fields-starthealth"></a>
#### startHealth

Stores the initial health value of the block during FirstFrame initialization. Used
 by ResetBlock to restore the block to its original health value. Default value is 5.

---

<a id="combat--damage"></a>
## Combat & Damage

<a id="combat--damage-methods"></a>
### Methods

<a id="combat--damage-methods-burn"></a>
#### Burn

Processes fire damage to the block. Explosive blocks detonate immediately,
 flammable/oily blocks accumulate burn damage over time, heatable blocks increase
 temperature. Collapses block if burn damage exceeds threshold.

**Parameters:**
- **damgeObject** (`DamageObject`): The fire damage information (note spelling in parameter)

---

<a id="combat--damage-methods-burncollapsepoint"></a>
#### BurnCollapsePoint

Virtual method that calculates the burn damage threshold for collapse. Returns 3
 times the block's health in base implementation.

**Returns:**
- The amount of burn damage needed to collapse this block

---

<a id="combat--damage-methods-burnsurroundingblocks"></a>
#### BurnSurroundingBlocks

Spreads fire to adjacent blocks and oil particles. Calls Map.BurnBlocksAround to
 ignite neighboring blocks and BurnSurroundingOil for attached oil.

---

<a id="combat--damage-methods-burnsurroundingoil"></a>
#### BurnSurroundingOil

Ignites all oil particles stuck to this block. Iterates through stuckParticles list
 and calls SetAlight on each particle.

---

<a id="combat--damage-methods-checkformine"></a>
#### CheckForMine

Checks if this block has an attached mine and detonates it if the mine hasn't
 already exploded or been detonated. Uses RPC to ensure the detonation is
 synchronized across all clients in multiplayer.

---

<a id="combat--damage-methods-damage"></a>
#### Damage

Applies damage to the block from various damage sources. Handles special damage
 types (DestroyBackground, InstaGib, Fire, Plasma), creates blood effects for alien
 blocks, triggers burning for flammable blocks, plays defend sounds for projectile
 impacts, and processes standard damage.

**Parameters:**
- **damgeObject** (`DamageObject`): The damage information including type, amount, and forces (note spelling in parameter)

---

<a id="combat--damage-methods-damageinternal"></a>
#### DamageInternal

Applies damage to the block's health internally, potentially causing it to collapse
 if health reaches zero. Called by damage methods to handle the actual health
 reduction and collapse triggering.

**Parameters:**
- **damage** (`int`): The amount of damage to apply to the block's health.
- **xI** (`float`): The horizontal force/impulse from the damage source, passed to the collapse method.
- **yI** (`float`): The vertical force/impulse from the damage source, passed to the collapse method.

---

<a id="combat--damage-methods-forceburn"></a>
#### ForceBurn

Forces the block to burn immediately, bypassing normal ignition conditions. If the
 block is not destroyed and is burnable (flamable or oily), it starts burning with a
 random duration of 6-10 seconds. Increments burn damage and triggers collapse when
 burn damage exceeds BurnCollapsePoint(). For destroyed blocks, still processes heat
 buildup if heatable or triggers damage if explosive. Always calls DoEnabling() at
 the end.

---

<a id="combat--damage-methods-playdeathsound"></a>
#### PlayDeathSound

Plays the appropriate death sound effect when the block is destroyed. Volume varies
 based on the last damage type: 15% volume for Unholy damage, 60% for InstaGib
 damage, and full volume for all other damage types. Uses the soundHolder's
 deathSounds array and plays at the block's position. Initializes the sound instance
 if needed.

---

<a id="combat--damage-methods-runburnlogic"></a>
#### RunBurnLogic

Executes per-frame burning behavior for blocks on fire. Handles flame particle
 spawning, damage accumulation over time, burning nearby units and doodads, spreading
 fire to adjacent blocks, and automatic collapse when burn threshold reached.
 Different logic for flammable, oily, and heatable blocks.

---

<a id="combat--damage-methods-setalightlocal"></a>
#### SetAlight_Local

Sets this block on fire locally without networking. Only affects flammable or oily
 blocks that aren't destroyed. Initializes burn time and increments burn damage
 counter.

---

<a id="combat--damage-methods-weaken"></a>
#### Weaken

Reduces the block's health to 1, making it extremely fragile and susceptible to
 destruction from any damage. Used to create weakened blocks that will collapse from
 minimal damage.

---

<a id="combat--damage-fields"></a>
### Fields

<a id="combat--damage-fields-burncounter"></a>
#### burnCounter

Timer for spawning fire spread effects to nearby blocks. When it exceeds threshold
 (1f for normal, 0.1f for oily blocks), triggers fire spread.

---

<a id="combat--damage-fields-burndamage"></a>
#### burnDamage

The accumulated damage from burning. Increments when the block catches fire. When
 this exceeds BurnCollapsePoint minus 2, the block is destroyed.

---

<a id="combat--damage-fields-burndurationcounter"></a>
#### burnDurationCounter

Tracks the total elapsed time since the block started burning. Increments while
 burnTime is positive for flamable blocks.

---

<a id="combat--damage-fields-burntime"></a>
#### burnTime

The remaining time in seconds that the block will continue burning. Decreases each
 frame while burning. When it reaches zero, burning stops.

---

<a id="combat--damage-fields-burnunitscounter"></a>
#### burnUnitsCounter

Timer for burning damage to nearby units. When it exceeds 0.25f, calls
 Map.BurnUnitsAround to damage units near the burning block.

---

<a id="combat--damage-fields-collapseblocksaround"></a>
#### collapseBlocksAround

Flag controlling whether this block should trigger collapse of neighboring blocks
 when it collapses. Set to false temporarily during certain operations to prevent
 cascade effects. Defaults to true and is reset to true after collapse operations.

---

<a id="combat--damage-fields-collapsechance"></a>
#### collapseChance

Probability multiplier for collapse propagation to the above block. Value between 0
 and 1 that determines the chance of the above block collapsing when this block is
 destroyed. Used in conjunction with collapseRandom to determine collapse
 propagation. Defaults to 1.0 (100% chance).

---

<a id="combat--damage-fields-collapsechancemultiplier"></a>
#### collapseChanceMultiplier

Multiplier applied to the collapse chance when this block collapses blocks above it.
 Default is 0.5. Used in DelayedCollapseAbove to reduce the cascade probability as
 collapses propagate upward.

---

<a id="combat--damage-fields-collapsedelaytime"></a>
#### collapseDelayTime

Time in seconds to wait after destruction before allowing collapse effects. Default
 is 0.2 seconds. Used in ShouldEnable and Update to control when destroyed blocks
 trigger collapse of blocks above them.

---

<a id="combat--damage-fields-destroycounter"></a>
#### destroyCounter

Timer that tracks the delay before a destroyed block actually collapses. Counts up
 from 0 to collapseDelayTime after destruction. When it reaches collapseDelayTime,
 the block performs its actual collapse. Set to 100f for indestructible blocks to
 prevent collapse.

---

<a id="combat--damage-fields-explosive"></a>
#### explosive

Indicates whether this block explodes immediately when catching fire. When true,
 fire damage instantly triggers DamageInternal instead of gradual burning.

---

<a id="combat--damage-fields-flamable"></a>
#### flamable

Indicates whether this block can catch fire and burn when exposed to fire damage.
 When true, fire damage starts the burning process and increases burn damage over
 time.

---

<a id="combat--damage-fields-flamecounter"></a>
#### flameCounter

Timer for spawning visual flame effects. When it exceeds 0.05f, creates flame
 particles via EffectsController.

---

<a id="combat--damage-fields-heatable"></a>
#### heatable

Indicates whether this block spreads heat/fire to surrounding blocks when burning.
 When true and burning, the block calls Map.BurnBlocksAround to ignite adjacent
 blocks.

---

<a id="combat--damage-fields-lastdamageobject"></a>
#### lastDamageObject

Stores information about the most recent damage dealt to this block. Used to
 determine special behaviors based on damage type and source, affect visual and audio
 effects, and propagate damage information to attached doodads and collapsing blocks
 above.

---

<a id="combat--damage-fields-shrapnelbitprefab"></a>
#### shrapnelBitPrefab

Reference to the smaller Shrapnel prefab for minor debris effects. Set in Unity
 editor to define secondary debris particles.

---

<a id="combat--damage-fields-shrapnelprefab"></a>
#### shrapnelPrefab

Reference to the Shrapnel prefab to spawn when this block is destroyed. Set in Unity
 editor to define what type of debris this block creates.

---

<a id="block-configuration--setup"></a>
## Block Configuration & Setup

<a id="block-configuration--setup-methods"></a>
### Methods

<a id="block-configuration--setup-methods-checkdestroyed"></a>
#### CheckDestroyed

Checks if the block should be marked as destroyed based on its collider state or
 health. Sets destroyed flag and destroyCounter if the collider is null/disabled or
 health is 0 or less, then calls DoEnabling to update the block's state.

**Parameters:**
- **col** (`Collider`): Optional collider to check. If null, retrieves the collider from this GameObject.

---

<a id="block-configuration--setup-methods-replaceblockwith"></a>
#### ReplaceBlockWith

Replaces this block with a new block of the specified ground type while preserving
 position and connections. Creates a new block at the same grid position, sets up its
 connections to neighboring blocks, marks it as the persistent replacement, registers
 it in the network registry, and moves the current block forward in Z space. Updates
 the GameObject name to indicate the replacement.

**Parameters:**
- **groundType** (`GroundType`): The type of ground/terrain the new block should be.

---

<a id="block-configuration--setup-methods-resetblock"></a>
#### ResetBlock

Resets the block to its initial state for level restart or pooling. Restores health,
 clears burn/damage states, resets position, hides all blood effects, clears
 attachments, and re-enables components based on starting configuration.

---

<a id="block-configuration--setup-methods-setposition"></a>
#### SetPosition

Sets the block's position in the world based on its grid coordinates. Converts
 row/column grid coordinates to world position (multiplying by 16 units per grid
 cell) and updates both the transform position and internal X/Y values via SetXY.

**Parameters:**
- **row** (`int`): The row index in the block grid.
- **col** (`int`): The column index in the block grid.

---

<a id="block-configuration--setup-methods-setupblock"></a>
#### SetupBlock

Initializes the block with its grid position and neighbor references. Sets up the
 block's row/column coordinates, links it to adjacent blocks above and below, updates
 the GameObject name to include coordinates, and calculates world position bounds.

**Parameters:**
- **row** (`int`): The grid row position
- **collumn** (`int`): The grid column position (note spelling)
- **aboveBlock** (`Block`): Reference to the block above this one, can be null
- **belowBlock** (`Block`): Reference to the block below this one, can be null

---

<a id="block-configuration--setup-methods-uselargepieces"></a>
#### UseLargePieces

Configures the block to use large tile pieces for visual variety. Sets parameters
 for window and mural pieces that span multiple blocks.

**Parameters:**
- **firstCollumn** (`int`): The leftmost column of the large piece group.
- **firstRow** (`int`): The bottom row of the large piece group.
- **collumns** (`int`): Total number of columns the large piece spans.
- **rows** (`int`): Total number of rows the large piece spans.
- **randomOffset** (`int`): Random offset value for visual variation in tiling.
- **windowPieces** (`bool`): Whether to use large window piece variations.
- **muralPieces** (`bool`): Whether to use large mural piece variations.

---

<a id="block-configuration--setup-fields"></a>
### Fields

<a id="block-configuration--setup-fields-aboveblock"></a>
#### aboveBlock

Cached reference to the block directly above this one in the grid. Set during
 SetupBlock and used for collapse propagation, terrain matching, and determining if
 this block is exposed on top. When this block collapses, it propagates the collapse
 to the above block if conditions are met.

---

<a id="block-configuration--setup-fields-belowblock"></a>
#### belowBlock

Cached reference to the block directly below this one in the grid. Set during
 SetupBlock and maintains the bidirectional relationship between vertically adjacent
 blocks. Used for support checks and visual edge determination.

---

<a id="block-configuration--setup-fields-bounds"></a>
#### bounds

The rectangular bounds of this block in world space. Set during Setup to a 16x16
 unit rect at the block's position. Used for collision and spatial queries.

---

<a id="block-configuration--setup-fields-canhavewaterdrips"></a>
#### canHaveWaterDrips

Flag indicating whether this block can spawn water drip particle effects. When true
 and the block has no block below it, water drips can be created. Defaults to true.
 Used to control visual water drip effects on the underside of blocks.

---

<a id="block-configuration--setup-fields-canpersist"></a>
#### canPersist

Determines whether this block can be saved and restored during persistence
 operations. Default is true. Set to false for temporary or non-saveable blocks.

---

<a id="block-configuration--setup-fields-collumn"></a>
#### collumn

The current column position of this block in the grid. Represents the X coordinate
 in the block grid system. Set during initialization based on the block's transform
 position using Map.GetRow (sic). Used extensively for neighbor lookups, position
 calculations, and grid-based operations. Note the misspelling of "column" is
 consistent throughout the codebase.

---

<a id="block-configuration--setup-fields-groundlayer"></a>
#### groundLayer

Layer mask used for physics raycasts to detect ground and solid objects. Initialized
 in Awake to include "Ground", "LargeObjects", and "IndestructibleGround" layers.
 Used for collision detection and determining nearby solid objects.

---

<a id="block-configuration--setup-fields-groundtype"></a>
#### groundType

The type of terrain this block represents. Determines visual appearance, behavior,
 and interactions. Used extensively for terrain matching checks with neighbors,
 collapse behavior determination, and special case handling for different block types
 like bridges, alien eggs, barrels, etc. Defaults to GroundType.Earth.

---

<a id="block-configuration--setup-fields-height"></a>
#### height

Defines the vertical grid size of the block in rows. Default value is 1. Used for
 multi-row blocks that span more than one grid position vertically.

---

<a id="block-configuration--setup-fields-initialcolumn"></a>
#### initialColumn

The original column position when the block was first initialized. Stores the column
 value at initialization time for reference. Set during Awake to preserve the
 original grid position.

---

<a id="block-configuration--setup-fields-initialrow"></a>
#### initialRow

The original row position when the block was first initialized. Stores the row value
 at initialization time for reference. Set during Awake to preserve the original grid
 position.

---

<a id="block-configuration--setup-fields-isadestroyabledoodad"></a>
#### IsADestroyableDoodad

Indicates whether this block is actually a destroyable doodad rather than a standard
 terrain block. When true, special doodad destruction logic is used instead of normal
 block destruction.

---

<a id="block-configuration--setup-fields-isalien"></a>
#### IsAlien

Indicates whether this block is an alien-themed block. Affects visual appearance and
 behavior. Used to determine special alien block properties and interactions.

---

<a id="block-configuration--setup-fields-isbouncy"></a>
#### IsBouncy

Indicates whether this block has bouncy properties. When true, units that land on or
 hit this block will bounce off it. Used for special block types like trampolines.

---

<a id="block-configuration--setup-fields-originalposition"></a>
#### originalPosition

The original world position of the block when first initialized. Cached during Awake
 from the transform position. Used during the Reset method to restore the block to
 its initial position.

---

<a id="block-configuration--setup-fields-persistthisblockinstead"></a>
#### persistThisBlockInstead

Reference to an alternative block that should be persisted instead of this one. Used
 for block substitution during save/load operations. Hidden in inspector.

---

<a id="block-configuration--setup-fields-replacementblocktype"></a>
#### replacementBlockType

The type of block that should replace this block when it collapses or is destroyed.
 Defaults to GroundType.Empty. Used with replaceOnCollapse to transform blocks during
 destruction sequences.

---

<a id="block-configuration--setup-fields-replaceoncollapse"></a>
#### replaceOnCollapse

Whether this block should be replaced with replacementBlockType when it collapses.
 When true, the block transforms into the specified type during collapse instead of
 being destroyed. Set to false after replacement occurs.

---

<a id="block-configuration--setup-fields-row"></a>
#### row

The current row position of this block in the grid. Represents the Y coordinate in
 the block grid system. Set during initialization based on the block's transform
 position using Map.GetRow. Used extensively for neighbor lookups, position
 calculations, and grid-based operations throughout the block system.

---

<a id="block-configuration--setup-fields-size"></a>
#### size

Defines the horizontal grid size of the block in columns. Default value is 1. Used
 for multi-column blocks that span more than one grid position horizontally.

---

<a id="block-configuration--setup-fields-soundholder"></a>
#### soundHolder

Container for sound effects associated with this block. Used to play defend sounds
 when hit by certain damage types (bullets, blades) and death sounds when destroyed.
 The volume and specific sounds played depend on the context and damage type.

---

<a id="block-neighbor-access"></a>
## Block Neighbor Access

<a id="block-neighbor-access-properties"></a>
### Properties

<a id="block-neighbor-access-properties-aboveblock"></a>
#### AboveBlock

Gets the block above this block in the grid. Uses the Map.GetBlock method to
 retrieve the block at same column, row + 1.

**Returns:**
- The neighboring block above, or null if no block exists at that position.

---

<a id="block-neighbor-access-properties-aboveisempty"></a>
#### AboveIsEmpty

Checks if the above neighbor position is empty. A position is considered empty if
 the AboveBlock is null or destroyed, and also verifies the row is not at the top
 edge of the map (row < Map.MapData.Height - 1).

**Returns:**
- True if there is no block above or if the above block is destroyed (and not at map edge), false otherwise.

---

<a id="block-neighbor-access-properties-belowblock"></a>
#### BelowBlock

Gets the block below this block in the grid. Uses the Map.GetBlock method to
 retrieve the block at same column, row - 1.

**Returns:**
- The neighboring block below, or null if no block exists at that position.

---

<a id="block-neighbor-access-properties-belowisempty"></a>
#### BelowIsEmpty

Checks if the below neighbor position is empty. A position is considered empty if
 the BelowBlock is null or if the below block's destroyed flag is true.

**Returns:**
- True if there is no block below or if the below block is destroyed, false otherwise.

---

<a id="block-neighbor-access-properties-isabovethesame"></a>
#### IsAboveTheSame

Determines if the block above has the same ground type as this block. Compares the
 ground types using Map.IsTerrainTheSame.

**Returns:**
- True if the above neighbor exists and has the same groundType as this block, false otherwise.

---

<a id="block-neighbor-access-properties-isbelowthesame"></a>
#### IsBelowTheSame

Determines if the block below has the same ground type as this block. Compares the
 ground types using Map.IsTerrainTheSame.

**Returns:**
- True if the below neighbor exists and has the same groundType as this block, false otherwise.

---

<a id="block-neighbor-access-properties-isleftthesame"></a>
#### IsLeftTheSame

Determines if the block to the left has the same ground type as this block. Compares
 the ground types using Map.IsTerrainTheSame.

**Returns:**
- True if the left neighbor exists and has the same groundType as this block, false otherwise.

---

<a id="block-neighbor-access-properties-isrightthesame"></a>
#### IsRightTheSame

Determines if the block to the right has the same ground type as this block.
 Compares the ground types using Map.IsTerrainTheSame.

**Returns:**
- True if the right neighbor exists and has the same groundType as this block, false otherwise.

---

<a id="block-neighbor-access-properties-istopleftthesame"></a>
#### IsTopLeftTheSame

Determines if the block diagonally above and to the left has the same ground type as
 this block. Checks the position at column - 1, row + 1.

**Returns:**
- True if the diagonal top-left neighbor exists and has the same groundType as this block, false otherwise.

---

<a id="block-neighbor-access-properties-istoprightthesame"></a>
#### IsTopRightTheSame

Determines if the block diagonally above and to the right has the same ground type
 as this block. Checks the position at column + 1, row + 1.

**Returns:**
- True if the diagonal top-right neighbor exists and has the same groundType as this block, false otherwise.

---

<a id="block-neighbor-access-properties-leftblock"></a>
#### LeftBlock

Gets the block to the left of this block in the grid. Uses the Map.GetBlock method
 to retrieve the block at column - 1, same row.

**Returns:**
- The neighboring block to the left, or null if no block exists at that position.

---

<a id="block-neighbor-access-properties-leftisempty"></a>
#### LeftIsEmpty

Checks if the left neighbor position is empty. A position is considered empty if the
 LeftBlock is null or if the left block's destroyed flag is true.

**Returns:**
- True if there is no block to the left or if the left block is destroyed, false otherwise.

---

<a id="block-neighbor-access-properties-rightblock"></a>
#### RightBlock

Gets the block to the right of this block in the grid. Uses the Map.GetBlock method
 to retrieve the block at column + 1, same row.

**Returns:**
- The neighboring block to the right, or null if no block exists at that position.

---

<a id="block-neighbor-access-properties-rightisempty"></a>
#### RightIsEmpty

Checks if the right neighbor position is empty. A position is considered empty if
 the RightBlock is null or if the right block's destroyed flag is true.

**Returns:**
- True if there is no block to the right or if the right block is destroyed, false otherwise.

---

<a id="block-state--query"></a>
## Block State & Query

<a id="block-state--query-methods"></a>
### Methods

<a id="block-state--query-methods-actuallycollapse"></a>
#### ActuallyCollapse

Executes the actual collapse of the block. Can be called via RPC from network.
 Handles protection checks, destroyable doodad special cases, visual effects based on
 collapse chance, and triggers block destruction. Protected blocks are ignored.

**Parameters:**
- **xI** (`float`): The horizontal force/impulse for collapse effects.
- **yI** (`float`): The vertical force/impulse for collapse effects.
- **collapseBlocksAround** (`bool`): Whether to trigger collapse checks on neighboring blocks.

---

<a id="block-state--query-methods-collapse"></a>
#### Collapse

Initiates the collapse process for the block with a given chance. Handles network
 synchronization, special damage source cases (helicopter chaingun, Satan force field
 skip RPC), and execution delays for crush damage. Only collapses if not already
 destroyed and chance is greater than zero.

**Parameters:**
- **xI** (`float`): The horizontal force/impulse causing the collapse.
- **yI** (`float`): The vertical force/impulse causing the collapse.
- **chance** (`float`): The probability of collapse (0-1). Values less than 1 may cause partial collapse effects.

---

<a id="block-state--query-methods-collapseforced"></a>
#### CollapseForced

Forces the block to collapse with default parameters. Convenience method that calls
 CollapseForced with zero forces and 100% collapse chance.

---

<a id="block-state--query-methods-collapseforced"></a>
#### CollapseForced

Forces the block to collapse with specified parameters. Simply delegates to the
 standard Collapse method, used when collapse must happen regardless of normal
 conditions.

**Parameters:**
- **xI** (`float`): The horizontal force/impulse for the collapse.
- **yI** (`float`): The vertical force/impulse for the collapse.
- **chance** (`float`): The collapse chance (typically 1.0 for forced collapse).

---

<a id="block-state--query-methods-destroyblockinternal"></a>
#### DestroyBlockInternal

Handles the internal destruction process of the block. Disables colliders, clears
 health, updates visuals, handles parachute deactivation, destroys water drips,
 notifies statistics, triggers mine detonation if present, destroys attached slime,
 unsticks oil particles, and optionally informs surrounding blocks.

**Parameters:**
- **CollapseBlocksAround** (`bool`): Whether to inform surrounding blocks of this block's destruction, potentially triggering their collapse.

---

<a id="block-state--query-methods-effectscollapse"></a>
#### EffectsCollapse

Creates visual and audio effects when the block collapses but isn't completely
 destroyed. Spawns appropriate particle effects (alien, dirt, or custom colored)
 based on block type, plays collapse sound effects, and creates alien-specific
 collapse effects when applicable.

**Parameters:**
- **xI** (`float`): The horizontal force/impulse causing the collapse, affects particle direction.
- **yI** (`float`): The vertical force/impulse causing the collapse, affects particle direction.

---

<a id="block-state--query-methods-effectsdestroyed"></a>
#### EffectsDestroyed

Creates visual and audio effects when the block is completely destroyed. Similar to
 EffectsCollapse but with more particles and force, indicating complete destruction
 rather than just collapse.

**Parameters:**
- **xI** (`float`): The horizontal force/impulse from the destruction source.
- **yI** (`float`): The vertical force/impulse from the destruction source.
- **force** (`float`): The overall force of the destruction, affects particle velocity and spread.

---

<a id="block-state--query-methods-informaboveblockofcollapse"></a>
#### InformAboveBlockOfCollapse

Specifically notifies the block above that this block has collapsed. Uses both grid
 lookup and raycast fallback to find blocks directly above. Shows the bottom edge of
 the above block and triggers special behavior for oil tank blocks.

---

<a id="block-state--query-methods-informsurroundingblocksofcollapse"></a>
#### InformSurroundingBlocksOfCollapse

Notifies all neighboring blocks that this block has collapsed, triggering
 appropriate visual updates. Shows edges on adjacent blocks that are now exposed and
 specifically informs the block above which may need to collapse.

---

<a id="block-state--query-methods-isedgeblock"></a>
#### IsEdgeBlock

Determines if this block is at the edge of a structure by checking how many
 neighboring positions are occupied. Counts neighbors (including map boundaries as
 "occupied") and returns true if fewer than 4 sides have blocks.

**Returns:**
- True if the block has less than 4 occupied neighbor positions, indicating it's an edge block.

---

<a id="block-state--query-methods-issolid"></a>
#### IsSolid

Virtual method that determines if this block is solid for collision purposes.
 Returns true in base implementation, can be overridden by non-solid blocks.

**Returns:**
- True indicating the block is solid, false for non-solid variants

---

<a id="block-state--query-methods-issupported"></a>
#### IsSupported

Checks if this block is structurally supported and shouldn't fall. For falling
 structure blocks, verifies support by checking up to 3 blocks in each horizontal
 direction for solid blocks or blocks with support. Returns false if destroyed,
 damaged, or no supporting blocks are found within range.

**Returns:**
- True if the block has structural support, false if it should fall

---

<a id="block-state--query-methods-notbroken"></a>
#### NotBroken

Checks if this block is still intact (not broken). Returns true if health is above 0
 and the destroyed flag is false.

**Returns:**
- True if the block has health and is not destroyed, false otherwise

---

<a id="block-state--query-methods-notrolling"></a>
#### NotRolling

Virtual method that checks if the block is not rolling. Always returns true in base
 implementation, can be overridden by rolling block types.

**Returns:**
- True in base implementation, indicating the block is not rolling

---

<a id="block-state--query-methods-setactive"></a>
#### SetActive

Sets the active state of this block's GameObject. Virtual method that directly calls
 SetActive on the base GameObject. Derived blocks can override to perform additional
 activation/deactivation logic.

**Parameters:**
- **active** (`bool`): True to activate the GameObject, false to deactivate

---

<a id="block-state--query-methods-setbelowblockcollapsedvisuals"></a>
#### SetBelowBlockCollapsedVisuals

Updates visual state of the block below when this block collapses. Virtual method
 intended for override by derived classes that need special below-block handling.
 Base implementation is empty.

---

<a id="block-state--query-methods-setcollapsedabovevisuals"></a>
#### SetCollapsedAboveVisuals

Updates this block's visual state when the block above it has collapsed. Virtual
 method for derived classes to implement special visual changes. Base implementation
 is empty.

---

<a id="block-state--query-methods-setcollapsedvisuals"></a>
#### SetCollapsedVisuals

Sets the visual state of the block after it has collapsed. Disables the main
 renderer, hides all edge pieces and center, shows broken background visuals, hides
 side broken edges, and deactivates all added block pieces to show the block as
 destroyed.

---

<a id="block-state--query-methods-setcollapsedvisuals"></a>
#### SetCollapsedVisuals

Hides all visual components of the block when it has collapsed. Disables the
 renderer, hides all edge pieces, shows the broken background mesh, and deactivates
 any added objects like decorations.

---

<a id="block-state--query-methods-setparachuteactive"></a>
#### SetParachuteActive

Sets the parachute active state for this block. Virtual method that updates the
 IsParachuteActive property. Derived blocks can override to add visual or physics
 effects when parachute state changes.

**Parameters:**
- **active** (`bool`): True to activate the parachute, false to deactivate

---

<a id="block-state--query-methods-unstickoilparticles"></a>
#### UnstickOilParticles

Removes all oil particles that are stuck to this block. Called when the block is
 destroyed to ensure particles become unstuck and can fall/move freely. Maintains
 list integrity by removing invalid references.

---

<a id="attachment--support"></a>
## Attachment & Support

<a id="attachment--support-methods"></a>
### Methods

<a id="attachment--support-methods-attachaboveblock"></a>
#### AttachAboveBlock

Sets the reference to the block positioned above this one in the grid. Used for
 neighbor tracking and collapse mechanics.

**Parameters:**
- **above** (`Block`): The block positioned above this one.

---

<a id="attachment--support-methods-attachbelowblock"></a>
#### AttachBelowBlock

Sets the reference to the block positioned below this one in the grid. Used for
 neighbor tracking and support mechanics.

**Parameters:**
- **below** (`Block`): The block positioned below this one.

---

<a id="attachment--support-methods-attachme"></a>
#### AttachMe

Attaches a transform's gameObject to this block's list of other attachments.
 Overrides the base class method to add the object to the otherAttachments list for
 tracking attached entities.

**Parameters:**
- **trans** (`Transform`): The transform whose gameObject should be attached to this block.

---

<a id="attachment--support-methods-attachme"></a>
#### AttachMe

Attaches a slime ground cover entity to this block. The slime is added to the
 block's slimeCover list for tracking and will be destroyed when the block is
 destroyed.

**Parameters:**
- **slime** (`SlimeGroundCover`): The slime ground cover entity to attach to this block.

---

<a id="attachment--support-methods-attachme"></a>
#### AttachMe

Attaches a doodad to this block. Handles special cases for JiggleDoodads (added to
 separate list) and Spikes (stored in dedicated field). All doodads are added to the
 general doodadAttachments list.

**Parameters:**
- **doodad** (`Doodad`): The doodad to attach to this block.

---

<a id="attachment--support-methods-crumblebridge"></a>
#### CrumbleBridge

Override of base class crumble bridge method. Simply calls the base implementation.

**Parameters:**
- **chance** (`float`): The crumble chance passed to base method

---

<a id="attachment--support-methods-crumblebridges"></a>
#### CrumbleBridges

Sends crumble messages to adjacent bridge blocks. Raycasts left and right to find
 connected blocks, sends "CrumbleBridge" message, or directly calls method on
 adjacent grid blocks.

**Parameters:**
- **chance** (`float`): The probability that adjacent bridges will crumble (0-1)

---

<a id="attachment--support-methods-delayedcollapseabove"></a>
#### DelayedCollapseAbove

Triggers collapse of the block above this one based on collapse chance and block
 type compatibility. Checks extensive type matching rules, transfers damage source,
 and initiates collapse with multiplied chance. Skips alien eggs.

---

<a id="attachment--support-methods-push"></a>
#### Push

Applies a horizontal push force to the block. Accumulates force over time and
 enables the block for updates. Base implementation doesn't move blocks but stores
 force.

**Parameters:**
- **xINormalized** (`float`): The normalized horizontal push force to apply

**Returns:**
- Always returns false in base implementation

---

<a id="attachment--support-methods-removeme"></a>
#### RemoveMe

Removes a slime ground cover entity from this block's attachment list. Called when
 slime needs to be detached without destroying the block.

**Parameters:**
- **slime** (`SlimeGroundCover`): The slime ground cover entity to remove from this block.

---

<a id="attachment--support-methods-runcollapselogic"></a>
#### RunCollapseLogic

Executes post-destruction collapse behavior. Triggers collapse of block above if
 enabled, disturbs block below, crumbles adjacent bridges, and ensures
 collapseBlocksAround flag is set.

---

<a id="attachment--support-methods-runpushlogic"></a>
#### RunPushLogic

Gradually reduces push force over time. Decays positive and negative forces toward
 zero at 0.3 units per second, used for visual wobble effects.

---

<a id="attachment--support-methods-supportedbydoodad"></a>
#### SupportedByDoodad

Sets the doodad that is supporting this block. Used when blocks are held up by
 doodads rather than other blocks.

**Parameters:**
- **doodad** (`Doodad`): The doodad object that is supporting this block.

---

<a id="attachment--support-fields"></a>
### Fields

<a id="attachment--support-fields-attachedobjects"></a>
#### attachedObjects

Array of GameObjects attached to this block that move or are destroyed with it.
 General attachment array for objects not specific to a particular side.

---

<a id="attachment--support-fields-attachedobjectsbelow"></a>
#### attachedObjectsBelow

Array of GameObjects attached below this block. These objects are positioned
 relative to the block's bottom edge.

---

<a id="attachment--support-fields-attachedobjectsleft"></a>
#### attachedObjectsLeft

Array of GameObjects attached to the left side of this block. These objects are
 positioned relative to the block's left edge.

---

<a id="attachment--support-fields-attachedobjectsright"></a>
#### attachedObjectsRight

Array of GameObjects attached to the right side of this block. These objects are
 positioned relative to the block's right edge.

---

<a id="attachment--support-fields-disturbed"></a>
#### disturbed

Indicates whether this block has been disturbed from its stable state. Used by
 IsSupported method for fallingStructure blocks to determine stability.

---

<a id="attachment--support-fields-doodadattachments"></a>
#### doodadAttachments

List of doodad objects attached to this block. Stores references to decorative or
 functional doodads that are attached to this block. When the block collapses, it
 iterates through this list to set the lastDamageObject on each doodad and calls
 their Collapse method. The list is cleared when the block is reset via the Reset
 method.

---

<a id="attachment--support-fields-fallingstructure"></a>
#### fallingStructure

Indicates whether this block is part of a structure that can fall when unsupported.
 When true, IsSupported checks for structural integrity and support conditions.

---

<a id="attachment--support-fields-mine"></a>
#### mine

Reference to a Mine object attached to this block. Checked in DestroyBlockInternal()
 and CheckForMine() methods. When block is destroyed, calls Detonate(true) on the
 mine if it hasn't already exploded or been detonated. Uses RPC for networked
 detonation.

---

<a id="attachment--support-fields-spikes"></a>
#### spikes

Reference to a Spikes doodad specifically attached to this block. Set when
 AttachMe(Doodad) is called with a Spikes type doodad. Stored separately from general
 doodadAttachments list for quick access to spike-specific functionality.

---

<a id="attachment--support-fields-supportedby"></a>
#### supportedBy

Reference to a doodad that is supporting this block. Used to track support
 relationships between blocks and doodads. When this block collapses and has a
 supporting doodad, it calls the doodad's Collapse method and clears this reference.
 This field is checked in the IsSolid method to determine if the block counts as
 solid terrain.

---

<a id="visual--rendering"></a>
## Visual & Rendering

<a id="visual--rendering-methods"></a>
### Methods

<a id="visual--rendering-methods-addblockpiece"></a>
#### AddBlockPiece

Instantiates and configures a block piece based on its type. Background meshes are
 placed 12 units forward, centre tiles at 0.01 + foregroundCentreZOffset forward, and
 edge pieces 3 units backward. Applies forced materials if configured. Randomly
 selects from the provided prefab array and parents the piece to this block.

**Parameters:**
- **prefabs** (`BlockPiece[]`): Array of BlockPiece prefabs to randomly select from.
- **isBackgroundMesh** (`bool`): If true, creates a background mesh piece.
- **isCentreTile** (`bool`): If true, creates a centre tile piece.

**Returns:**
- The instantiated BlockPiece (backgroundMesh, centreObject, or a regular edge piece).

---

<a id="visual--rendering-methods-addedgepiece"></a>
#### AddEdgePiece

Creates an edge piece positioned 6 units forward. Applies forced edge materials if
 configured, including special bloody material for BloodSeepage components. Edge
 pieces are typically used for broken block borders.

**Parameters:**
- **prefabs** (`BlockPiece[]`): Array of BlockPiece prefabs to randomly select from.

**Returns:**
- The instantiated edge BlockPiece with configured materials.

---

<a id="visual--rendering-methods-addforegrounddecorationpiece"></a>
#### AddForegroundDecorationPiece

Creates a foreground decoration piece positioned 3 units backward. Default wrapper
 that calls the overloaded version with -3f Z offset.

**Parameters:**
- **prefabs** (`BlockPiece[]`): Array of BlockPiece prefabs to randomly select from.

**Returns:**
- The instantiated decoration BlockPiece.

---

<a id="visual--rendering-methods-addforegrounddecorationpiece"></a>
#### AddForegroundDecorationPiece

Creates a foreground decoration piece at a specified Z offset. Randomly selects from
 the prefab array and parents to this block. Virtual method that can be overridden by
 derived classes.

**Parameters:**
- **prefabs** (`BlockPiece[]`): Array of BlockPiece prefabs to randomly select from.
- **zOffset** (`float`): The Z-axis offset for positioning the piece.

**Returns:**
- The instantiated decoration BlockPiece.

---

<a id="visual--rendering-methods-addforegroundpiece"></a>
#### AddForegroundPiece

Creates a foreground decoration piece with a random Z offset between 1.94 and 2.0
 units forward. Wrapper method that calls AddForegroundPiece with calculated offset.

**Parameters:**
- **prefabs** (`BlockPiece[]`): Array of BlockPiece prefabs to randomly select from.

**Returns:**
- The instantiated foreground BlockPiece.

---

<a id="visual--rendering-methods-addforegroundpiece"></a>
#### AddForegroundPiece

Creates a foreground piece at a specified Z offset. Randomly selects from the prefab
 array and parents to this block. Used internally by other AddForegroundPiece
 methods.

**Parameters:**
- **prefabs** (`BlockPiece[]`): Array of BlockPiece prefabs to randomly select from.
- **zOffset** (`float`): The Z-axis offset for positioning the piece.

**Returns:**
- The instantiated foreground BlockPiece.

---

<a id="visual--rendering-methods-addobject"></a>
#### AddObject

Adds a BlockPiece to the list of additional objects attached to this block. These
 objects are managed separately from the standard attached objects arrays and are
 used for dynamic visual elements.

**Parameters:**
- **meshObject** (`BlockPiece`): The BlockPiece object to add to the block's addedObjects list.

---

<a id="visual--rendering-methods-bloody"></a>
#### Bloody

Applies blood spray visual effects to the block from a specific direction with the
 specified color. Calls the overloaded method with fully parameter set to false for
 partial blood coverage.

**Parameters:**
- **direction** (`DirectionEnum`): The direction from which the blood is applied (Up, Down, Left, or Right).
- **color** (`BloodColor`): The color of the blood effect (Red, Oil, Frozen, etc.).

---

<a id="visual--rendering-methods-bloody"></a>
#### Bloody

Applies blood spray visual effects to the block from a specific direction with
 control over full coverage. Handles activating blood spray GameObjects, updating
 sprite colors, applying blood to attached doodads and block pieces, creating oil
 pools when appropriate, and managing blood drip particle effects.

**Parameters:**
- **direction** (`DirectionEnum`): The direction from which the blood is applied (Up, Down, Left, or Right).
- **color** (`BloodColor`): The color of the blood effect (Red, Oil, Frozen, etc.).
- **fully** (`bool`): Whether to apply full blood coverage. For oil, this affects pool creation threshold.

---

<a id="visual--rendering-methods-bloody"></a>
#### Bloody

Applies blood spray effects based on a normal vector direction. Converts the vector
 to a cardinal direction and only applies blood if that side isn't already bloodied.
 Used for directional blood splatter from impacts.

**Parameters:**
- **normal** (`Vector3`): The normal vector indicating the direction of blood application.
- **color** (`BloodColor`): The color of the blood effect.

---

<a id="visual--rendering-methods-canbloody"></a>
#### CanBloody

Determines if the block can receive blood spray effects from a specific direction.
 Blood can only be applied from directions where there is no solid neighboring block,
 ensuring blood only appears on exposed surfaces.

**Parameters:**
- **direction** (`DirectionEnum`): The direction from which the blood would be applied (Up, Down, Left, or Right).

**Returns:**
- True if there is no solid block in the specified direction, false otherwise.

---

<a id="visual--rendering-methods-createdecal"></a>
#### CreateDecal

Creates a decal effect on the block based on the provided decal information.
 Currently only supports bloody decals, which are applied to both the block and any
 attached doodads. Checks if the block can be bloodied in the specified direction
 before applying.

**Parameters:**
- **decalInfo** (`DecalInfo`): Contains the type of decal (only Bloody supported), direction, and blood color information.

---

<a id="visual--rendering-methods-createflames"></a>
#### CreateFlames

Creates a flame visual effect at the block's position with specified direction
 offset. Used during burning to spawn fire particles.

**Parameters:**
- **direction** (`Vector3`): The directional offset for the flame effect, typically randomized within a 6-unit radius

---

<a id="visual--rendering-methods-findbackgroundblockfirstcollumn"></a>
#### FindBackgroundBlockFirstCollumn

Finds the leftmost column of a contiguous group of background blocks with the same
 ground type. Similar to FindBigBlockFirstCollumn but checks background terrain
 instead of foreground. Includes a safety counter of 200 iterations to prevent
 infinite loops.

**Parameters:**
- **c** (`int`): The starting column to search from.
- **currentGroundType** (`GroundType`): The ground type to match.

**Returns:**
- The leftmost column index of the contiguous background block group.

---

<a id="visual--rendering-methods-findbackgroundblocklastcollumn"></a>
#### FindBackgroundBlockLastCollumn

Finds the rightmost column of a contiguous group of background blocks with the same
 ground type. Similar to FindBigBlockLastCollumn but checks background terrain
 instead of foreground. Includes a safety counter of 200 iterations to prevent
 infinite loops.

**Parameters:**
- **c** (`int`): The starting column to search from.
- **currentGroundType** (`GroundType`): The ground type to match.

**Returns:**
- The rightmost column index of the contiguous background block group.

---

<a id="visual--rendering-methods-findbackgroundblocktoprow"></a>
#### FindBackgroundBlockTopRow

Finds the topmost row of a contiguous group of background blocks with the same
 ground type. Searches upward in the block's column until it finds a different ground
 type. Includes a safety counter of 200 iterations to prevent infinite loops.

**Parameters:**
- **r** (`int`): The starting row to search from.
- **currentGroundType** (`GroundType`): The ground type to match.

**Returns:**
- The topmost row index of the contiguous background block group.

---

<a id="visual--rendering-methods-findbigblockbottomrow"></a>
#### FindBigBlockBottomRow

Finds the bottommost row of a contiguous group of blocks with the same ground type.
 Searches downward from the given position until it finds a different ground type.
 Used for determining large tile piece boundaries. Includes a safety counter of 200
 iterations to prevent infinite loops.

**Parameters:**
- **c** (`int`): The column to search in.
- **r** (`int`): The starting row to search from.
- **currentGroundType** (`GroundType`): The ground type to match.

**Returns:**
- The bottommost row index of the contiguous block group.

---

<a id="visual--rendering-methods-findbigblockfirstcollumn"></a>
#### FindBigBlockFirstCollumn

Finds the leftmost column of a contiguous group of blocks with the same ground type.
 Searches left from the given column until it finds a different ground type or
 reaches the map edge. Used for determining large tile piece boundaries. Includes a
 safety counter of 200 iterations to prevent infinite loops.

**Parameters:**
- **c** (`int`): The starting column to search from.
- **currentGroundType** (`GroundType`): The ground type to match.

**Returns:**
- The leftmost column index of the contiguous block group.

---

<a id="visual--rendering-methods-findbigblocklastcollumn"></a>
#### FindBigBlockLastCollumn

Finds the rightmost column of a contiguous group of blocks with the same ground
 type. Searches right from the given column until it finds a different ground type or
 reaches the map width. Used for determining large tile piece boundaries. Includes a
 safety counter of 200 iterations to prevent infinite loops.

**Parameters:**
- **c** (`int`): The starting column to search from.
- **currentGroundType** (`GroundType`): The ground type to match.

**Returns:**
- The rightmost column index of the contiguous block group.

---

<a id="visual--rendering-methods-findbigblocktoprow"></a>
#### FindBigBlockTopRow

Finds the topmost row of a contiguous group of blocks with the same ground type.
 Searches upward from the given position until it finds a different ground type. Used
 for determining large tile piece boundaries. Includes a safety counter of 200
 iterations to prevent infinite loops.

**Parameters:**
- **c** (`int`): The column to search in.
- **r** (`int`): The starting row to search from.
- **currentGroundType** (`GroundType`): The ground type to match.

**Returns:**
- The topmost row index of the contiguous block group.

---

<a id="visual--rendering-methods-fullbloody"></a>
#### FullBloody

Applies full blood spray effects based on a normal vector direction. Similar to
 Bloody but ensures full coverage when applied. Converts the vector to a cardinal
 direction and only applies if that side isn't already bloodied.

**Parameters:**
- **normal** (`Vector3`): The normal vector indicating the direction of blood application.
- **color** (`BloodColor`): The color of the blood effect.

---

<a id="visual--rendering-methods-hideabove"></a>
#### HideAbove

Hides all visual elements on the top side of the block, including attached objects,
 blood sprays, edge pieces, and triggers doodad collapses. Sets hiddenTop flag to
 true, deactivates attachedObjects array and all top-side blood sprays/edges, calls
 HideOtherAttachments on base class, and triggers Collapse on all doodadAttachments
 with the current lastDamageObject.

---

<a id="visual--rendering-methods-hidebackgroundmesh"></a>
#### HideBackgroundMesh

Hides the background mesh visual component of this block by deactivating its
 GameObject. Used when the block needs to hide its background decoration.

---

<a id="visual--rendering-methods-hidebelow"></a>
#### HideBelow

Hides all visual elements on the bottom side of the block, including attached
 objects, blood sprays, and edge pieces. Sets hiddenBottom flag to true and
 deactivates all bottom-side GameObjects including attachedObjectsBelow array,
 bloodSprayBottom, bloodSprayBottomHidden, and bottomEdge.

---

<a id="visual--rendering-methods-hidebottomdecoration"></a>
#### HideBottomDecoration

Virtual method to hide bottom decorations on this block. Base implementation is
 empty. Derived block types can override to control visibility of bottom decorative
 elements.

---

<a id="visual--rendering-methods-hidebrokenedges"></a>
#### HideBrokenEdges

Hides all broken edge visuals including background and side edges. Deactivates
 backgroundEdgeBroken, updates its Z offset based on row/column position for visual
 variety, and calls HideSideBrokenEdges to hide all directional broken edges.

---

<a id="visual--rendering-methods-hidecentre"></a>
#### HideCentre

Hides the center object visual component of this block by deactivating its
 GameObject. Used when the block's center visual needs to be hidden.

---

<a id="visual--rendering-methods-hideleft"></a>
#### HideLeft

Hides all visual elements on the left side of the block, including attached objects,
 blood sprays, and edge pieces. Sets hiddenLeft flag to true and deactivates all
 left-side GameObjects including attachedObjectsLeft array, bloodSprayLeft,
 bloodSprayLeftHidden, and leftEdge.

---

<a id="visual--rendering-methods-hideright"></a>
#### HideRight

Hides all visual elements on the right side of the block, including attached
 objects, blood sprays, and edge pieces. Sets hiddenRight flag to true and
 deactivates all right-side GameObjects including attachedObjectsRight array,
 bloodSprayRight, bloodSprayRightHidden, and rightEdge.

---

<a id="visual--rendering-methods-hidesidebrokenedges"></a>
#### HideSideBrokenEdges

Hides all directional broken edge visuals (top, bottom, left, right). Deactivates
 the GameObjects for topEdgeBroken, bottomEdgeBroken, leftEdgeBroken, and
 rightEdgeBroken if they exist.

---

<a id="visual--rendering-methods-hidetopdecorationshowtopedge"></a>
#### HideTopDecorationShowTopEdge

Virtual method to hide top decorations while showing the top edge. Base
 implementation is empty. Derived block types can override to manage visibility of
 decorative elements versus structural edges.

---

<a id="visual--rendering-methods-increasedriprate"></a>
#### IncreaseDripRate

Increases the rate of water drips from this block by reducing the delay between
 drips. Only works if canHaveWaterDrips is true and there's no block below. If no
 drip exists, spawns a new water drip. Otherwise reduces the existing drip's delay by
 1 second (minimum 0.5 seconds).

---

<a id="visual--rendering-methods-makealienblockcollapseeffects"></a>
#### MakeAlienBlockCollapseEffects

Creates visual effects when an alien block collapses, including green blood gushes,
 slime particles, and optional alien particles. Spawns two blood gush effects in
 opposite directions, multiple slime particles with varying velocities, and alien
 particles if createParticles is true.

**Parameters:**
- **_x** (`float`): The X position where the effects should spawn.
- **_y** (`float`): The Y position where the effects should spawn.
- **xI** (`float`): The horizontal velocity influence for the effects.
- **yI** (`float`): The vertical velocity influence for the effects.
- **createParticles** (`bool`): Whether to create alien particle effects in addition to blood and slime (default true).

---

<a id="visual--rendering-methods-movebottomedgetoforeground"></a>
#### MoveBottomEdgeToForeground

Virtual method to move the bottom edge visual element to the foreground rendering
 layer. Base implementation is empty. Derived blocks can override to adjust edge
 rendering order.

---

<a id="visual--rendering-methods-moveleftedgetoforeground"></a>
#### MoveLeftEdgeToForeground

Virtual method to move the left edge visual element to the foreground rendering
 layer. Base implementation is empty. Derived blocks can override to adjust edge
 rendering order.

---

<a id="visual--rendering-methods-moverightedgetoforeground"></a>
#### MoveRightEdgeToForeground

Virtual method to move the right edge visual element to the foreground rendering
 layer. Base implementation is empty. Derived blocks can override to adjust edge
 rendering order.

---

<a id="visual--rendering-methods-movetopedgetoforeground"></a>
#### MoveTopEdgeToForeground

Virtual method to move the top edge visual element to the foreground rendering
 layer. Base implementation is empty. Derived blocks can override to adjust edge
 rendering order.

---

<a id="visual--rendering-methods-rustle"></a>
#### Rustle

Virtual method called when foliage or vegetation blocks need to animate rustling
 movement. Empty in base implementation, typically overridden by grass or bush
 blocks.

**Parameters:**
- **y** (`float`): The vertical rustling strength
- **x** (`float`): The horizontal rustling position
- **xI** (`float`): The horizontal rustling impulse/intensity

---

<a id="visual--rendering-methods-showbackgroundmesh"></a>
#### ShowBackgroundMesh

Shows the background mesh visual component of this block by activating its
 GameObject. Used to reveal background decoration when the block's foreground is
 damaged or destroyed.

---

<a id="visual--rendering-methods-showbottomedge"></a>
#### ShowBottomEdge

Shows the broken edge visual on the bottom side of the block if the block is not
 destroyed. Only activates bottomEdgeBroken GameObject if the block is still intact.

---

<a id="visual--rendering-methods-showbrokenbackground"></a>
#### ShowBrokenBackground

Shows the broken background edge visual and hides the main renderer when the block
 is damaged. Activates the backgroundEdgeBroken GameObject and disables the block's
 main Renderer component to show damage state.

---

<a id="visual--rendering-methods-showcentre"></a>
#### ShowCentre

Shows the center object visual component of this block by activating its GameObject.
 The center object typically represents the main visual element of the block.

---

<a id="visual--rendering-methods-showleftedge"></a>
#### ShowLeftEdge

Shows the broken edge visual on the left side of the block if the block is not
 destroyed. Only activates leftEdgeBroken GameObject if the block is still intact.

---

<a id="visual--rendering-methods-showrightedge"></a>
#### ShowRightEdge

Shows the broken edge visual on the right side of the block if the block is not
 destroyed. Only activates rightEdgeBroken GameObject if the block is still intact.

---

<a id="visual--rendering-methods-showtopedge"></a>
#### ShowTopEdge

Shows the broken edge visual on the top side of the block if the block is not
 destroyed. Only activates topEdgeBroken GameObject if the block is still intact.

---

<a id="visual--rendering-methods-spawnslimedrip"></a>
#### SpawnSlimeDrip

Spawns a slime drip particle effect beneath this block. Creates a new slime drip
 effect using EffectsController if one doesn't already exist. The drip is positioned
 8 units below the block with a random horizontal offset between -7 and 7 units, and
 has a random delay between 0.5 and 4 seconds.

---

<a id="visual--rendering-methods-spawnwaterdrip"></a>
#### SpawnWaterDrip

Spawns a water drip particle effect beneath this block. Creates a new water drip
 effect using EffectsController if one doesn't already exist. The drip is positioned
 8 units below the block with a random horizontal offset between -7 and 7 units, and
 has a random delay between 0.5 and 4 seconds.

---

<a id="visual--rendering-fields"></a>
### Fields

<a id="visual--rendering-fields-bloodytopcounter"></a>
#### _bloodyTopCounter

Counts the number of times blood has been applied to the top edge. When greater than
 7 and blood color is Oil, triggers oil pool placement below the block.

---

<a id="visual--rendering-fields-addedobjects"></a>
#### addedObjects

List of additional BlockPiece objects attached to this block for decorative or
 functional purposes. Initialized with capacity 8 in OnSpawned(). Objects added via
 AddObject() method. All pieces receive Bump() effects when stepped on and are
 deactivated when block collapses.

---

<a id="visual--rendering-fields-backgroundedgebroken"></a>
#### backgroundEdgeBroken

SpriteSM component for the broken background edge visual. Shown via
 ShowBrokenBackground() when block is damaged, hidden in HideBrokenEdges(). Z offset
 is adjusted based on row/column modulo 4 for visual variety when hiding.

---

<a id="visual--rendering-fields-backgroundmesh"></a>
#### backgroundMesh

Protected reference to the background mesh BlockPiece. Created by AddBlockPiece()
 when isBackgroundMesh is true, positioned 12 units forward in Z. Shown when block is
 damaged via ShowBackgroundMesh(), hidden via HideBackgroundMesh(). Uses
 forceCenterTileBackgroundMaterial if configured.

---

<a id="visual--rendering-fields-blocksoftypecollumns"></a>
#### blocksOfTypeCollumns

The total number of columns in a group of blocks of the same type. Set by
 UseLargePieces to define the width of tiled structures like buildings or walls.

---

<a id="visual--rendering-fields-blocksoftyperows"></a>
#### blocksOfTypeRows

The total number of rows in a group of blocks of the same type. Set by
 UseLargePieces to define the height of tiled structures like buildings or walls.

---

<a id="visual--rendering-fields-bloodspraybottom"></a>
#### bloodSprayBottom

GameObject for blood spray effect on the bottom side of the block. Activated when
 Bloody() is called with DirectionEnum.Down. Contains ParticleSpawner components
 cached in bloodSprayBottomBloodDrips for blood drip effects. Creates oil pools when
 bloodied with BloodColor.Oil.

---

<a id="visual--rendering-fields-bloodspraybottomblooddrips"></a>
#### bloodSprayBottomBloodDrips

Private array of ParticleSpawner components found in bloodSprayBottom's children.
 Cached during FirstFrame() if bloodSprayBottom exists. Used to create blood drip
 particle effects when bottom is bloodied, with emission rate and color adjusted
 based on BloodColor type.

---

<a id="visual--rendering-fields-bloodspraybottomhidden"></a>
#### bloodSprayBottomHidden

GameObject for hidden blood spray on bottom side. Deactivated in HideBelow() method
 along with regular bloodSprayBottom. Provides alternative blood visuals for specific
 block states or types where standard blood spray needs different positioning.

---

<a id="visual--rendering-fields-bloodspraybottompiece"></a>
#### bloodSprayBottomPiece

BlockPiece component for additional blood effects on the bottom side. Not directly
 referenced in visible code but follows pattern of other blood spray pieces. Likely
 used for layered blood visuals on complex blocks.

---

<a id="visual--rendering-fields-bloodsprayleft"></a>
#### bloodSprayLeft

GameObject for blood spray effect on the left side of the block. Activated when
 Bloody() is called with DirectionEnum.Left. Deactivated during FirstFrame()
 initialization and HideLeft(). Contains SpriteSM component for color changes.

---

<a id="visual--rendering-fields-bloodspraylefthidden"></a>
#### bloodSprayLeftHidden

GameObject for hidden blood spray on left side. Deactivated in HideLeft() method
 along with regular bloodSprayLeft. Provides alternative blood visuals for specific
 block states or types where standard blood spray needs different positioning.

---

<a id="visual--rendering-fields-bloodsprayleftpiece"></a>
#### bloodSprayLeftPiece

BlockPiece component for additional blood effects on the left side. Receives
 Bloody() calls with color and fully parameters when left side is bloodied. Cleaned
 via Unbloody() during blood removal. Used for blocks with complex edge geometry.

---

<a id="visual--rendering-fields-bloodsprayright"></a>
#### bloodSprayRight

GameObject for blood spray effect on the right side of the block. Activated when
 Bloody() is called with DirectionEnum.Right. Deactivated during FirstFrame()
 initialization and HideRight(). Contains SpriteSM component for color changes.

---

<a id="visual--rendering-fields-bloodsprayrighthidden"></a>
#### bloodSprayRightHidden

GameObject for hidden blood spray on right side. Deactivated in HideRight() method
 along with regular bloodSprayRight. Provides alternative blood visuals for specific
 block states or types where standard blood spray needs different positioning.

---

<a id="visual--rendering-fields-bloodsprayrightpiece"></a>
#### bloodSprayRightPiece

BlockPiece component for additional blood effects on the right side. Receives
 Bloody() calls with color and fully parameters when right side is bloodied. Cleaned
 via Unbloody() during blood removal. Used for blocks with complex edge geometry.

---

<a id="visual--rendering-fields-bloodspraytop"></a>
#### bloodSprayTop

GameObject for blood spray effect on the top side of the block. Activated when
 Bloody() is called with DirectionEnum.Up. Deactivated during FirstFrame()
 initialization and when cleaning blood. Contains SpriteSM component for color
 changes based on BloodColor parameter.

---

<a id="visual--rendering-fields-bloodspraytophidden"></a>
#### bloodSprayTopHidden

GameObject for hidden blood spray on top side. Deactivated in HideAbove() method
 along with regular bloodSprayTop. Provides alternative blood visuals for specific
 block states or types where standard blood spray needs different positioning.

---

<a id="visual--rendering-fields-bloodspraytoppiece"></a>
#### bloodSprayTopPiece

BlockPiece component for additional blood effects on the top side. Not directly
 referenced in visible code but follows pattern of other blood spray pieces. Likely
 used for layered blood visuals on complex blocks.

---

<a id="visual--rendering-fields-bloodybottom"></a>
#### bloodyBottom

Indicates whether the bottom edge of the block has blood visual effects applied. Set
 by Bloody() when blood hits from above (direction Down).

---

<a id="visual--rendering-fields-bloodyleft"></a>
#### bloodyLeft

Indicates whether the left edge of the block has blood visual effects applied. Set
 by Bloody() when blood hits from the right (direction Left).

---

<a id="visual--rendering-fields-bloodyright"></a>
#### bloodyRight

Indicates whether the right edge of the block has blood visual effects applied. Set
 by Bloody() when blood hits from the left (direction Right).

---

<a id="visual--rendering-fields-bloodytop"></a>
#### bloodyTop

Indicates whether the top edge of the block has blood visual effects applied. Set by
 Bloody() when blood hits from below (direction Up).

---

<a id="visual--rendering-fields-bottomedge"></a>
#### bottomEdge

Reference to the BlockPiece component representing the bottom edge visual of this
 block. Used for edge rendering and blood effects on the bottom side.

---

<a id="visual--rendering-fields-bottomedgebroken"></a>
#### bottomEdgeBroken

GameObject representing the broken bottom edge visual. Activated by ShowBottomEdge()
 when neighboring blocks are destroyed and this block remains intact. Hidden during
 HideSideBrokenEdges() and block initialization.

---

<a id="visual--rendering-fields-centreobject"></a>
#### centreObject

The main central visual BlockPiece of this block. Created by AddBlockPiece() when
 isCentreTile is true, positioned at 0.01f + foregroundCentreZOffset forward. Can be
 shown/hidden via ShowCentre() and HideCentre() methods. Uses
 forceCenterTileForegroundMaterial if configured.

---

<a id="visual--rendering-fields-dropcustomparticlecolor"></a>
#### dropCustomParticleColor

When true, uses custom particle colors (particleColor1 and particleColor2) instead
 of default colors when spawning collapse particles.

---

<a id="visual--rendering-fields-dropdirt"></a>
#### dropDirt

When true, the block spawns dirt particles when destroyed or collapsed. Checked in
 EffectsCollapse() and DestroyBlockInternal().

---

<a id="visual--rendering-fields-firstblockoftypecollumn"></a>
#### firstBlockOfTypeCollumn

The starting column position for a group of blocks of the same type. Set by
 UseLargePieces for blocks that are part of larger structures. Used to calculate
 relative position within a tiled pattern.

---

<a id="visual--rendering-fields-firstblockoftyperow"></a>
#### firstBlockOfTypeRow

The starting row position for a group of blocks of the same type. Set by
 UseLargePieces for blocks that are part of larger structures. Used to calculate
 relative position within a tiled pattern.

---

<a id="visual--rendering-fields-forcecentertilebackgroundmaterial"></a>
#### forceCenterTileBackgroundMaterial

Optional material override for center background tiles. Applied to backgroundMesh in
 AddBackgroundPiece() if not null.

---

<a id="visual--rendering-fields-forcecentertileforegroundmaterial"></a>
#### forceCenterTileForegroundMaterial

Optional material override for center foreground tiles. Applied to centreObject in
 AddForegroundPiece() if not null.

---

<a id="visual--rendering-fields-forceedgebloodseepageforegroundmaterial"></a>
#### forceEdgeBloodSeepageForegroundMaterial

Optional material override for blood seepage on edge pieces. Applied to BloodSeepage
 component's bloodyMaterial in AddForegroundPiece() and AddEdgePiece().

---

<a id="visual--rendering-fields-forceedgeforegroundmaterial"></a>
#### forceEdgeForegroundMaterial

Optional material override for edge foreground pieces. Applied in
 AddForegroundPiece() and AddEdgePiece() when not null.

---

<a id="visual--rendering-fields-foregroundcentrezoffset"></a>
#### foregroundCentreZOffset

Z-axis offset for foreground center pieces when the block is destroyed. Default is
 2.0. Used in AddForegroundCentrePiece to position destruction debris in front of the
 block.

---

<a id="visual--rendering-fields-hasbloodpoolabove"></a>
#### hasBloodPoolAbove

Flag indicating whether there is a blood pool effect on top of this block. Currently
 only set but not used in any game logic within the Block class itself.

---

<a id="visual--rendering-fields-hasdonesecondframe"></a>
#### hasDoneSecondFrame

Tracks whether the block has completed its second frame initialization. Set to true
 in SecondFrame() to prevent duplicate processing.

---

<a id="visual--rendering-fields-hiddenbottom"></a>
#### hiddenBottom

Indicates whether the bottom edge visuals are hidden. Set by HideBelow() to hide
 attached objects on the bottom edge when block is collapsed.

---

<a id="visual--rendering-fields-hiddenleft"></a>
#### hiddenLeft

Indicates whether the left edge visuals are hidden. Set by HideLeft() to hide
 attached objects on the left edge when block is collapsed.

---

<a id="visual--rendering-fields-hiddenright"></a>
#### hiddenRight

Indicates whether the right edge visuals are hidden. Set by HideRight() to hide
 attached objects on the right edge when block is collapsed.

---

<a id="visual--rendering-fields-hiddentop"></a>
#### hiddenTop

Indicates whether the top edge visuals are hidden. Set by HideAbove() to hide
 attached objects on the top edge when block is collapsed.

---

<a id="visual--rendering-fields-leftedge"></a>
#### leftEdge

Reference to the BlockPiece component representing the left edge visual of this
 block. Used for edge rendering when adjacent blocks are empty, blood effects
 application, and visual hiding when needed. Deactivated in HideLeft() and
 ShowLeftEdge().

---

<a id="visual--rendering-fields-leftedgebroken"></a>
#### leftEdgeBroken

GameObject representing the broken left edge visual. Activated by ShowLeftEdge()
 when the left neighboring block is destroyed and this block remains intact. Hidden
 during HideSideBrokenEdges() and block initialization.

---

<a id="visual--rendering-fields-lowerleftpixelx"></a>
#### lowerLeftPixelX

The X coordinate of the lower-left pixel in the sprite's texture. Cached from the
 sprite component's lowerLeftPixel.x value during Start. Used for sprite rendering
 calculations.

---

<a id="visual--rendering-fields-lowerleftpixely"></a>
#### lowerLeftPixelY

The Y coordinate of the lower-left pixel in the sprite's texture. Cached from the
 sprite component's lowerLeftPixel.y value during Start. Used for sprite rendering
 calculations. Defaults to 16.

---

<a id="visual--rendering-fields-particlecolor1"></a>
#### particleColor1

First custom color for collapse particles when dropCustomParticleColor is true.
 Passed to EffectsController.CreateDirtWhiteParticles().

---

<a id="visual--rendering-fields-particlecolor2"></a>
#### particleColor2

Second custom color for collapse particles when dropCustomParticleColor is true.
 Passed to EffectsController.CreateDirtWhiteParticles().

---

<a id="visual--rendering-fields-rightedge"></a>
#### rightEdge

Reference to the BlockPiece component representing the right edge visual of this
 block. Used for edge rendering when adjacent blocks are empty, blood effects
 application, and visual hiding when needed. Deactivated in HideRight() and
 ShowRightEdge().

---

<a id="visual--rendering-fields-rightedgebroken"></a>
#### rightEdgeBroken

GameObject representing the broken right edge visual. Activated by ShowRightEdge()
 when the right neighboring block is destroyed and this block remains intact. Hidden
 during HideSideBrokenEdges() and block initialization.

---

<a id="visual--rendering-fields-sprite"></a>
#### sprite

Reference to the SpriteSM component attached to this block. Cached during Start and
 used for sprite manipulation, offset calculations, and visual updates throughout the
 block's lifecycle.

---

<a id="visual--rendering-fields-spriteoffset"></a>
#### spriteOffset

The offset vector for the sprite's position relative to the block's transform.
 Cached from the sprite component's offset during Start. Used to maintain proper
 sprite positioning.

---

<a id="visual--rendering-fields-tilingoffset"></a>
#### tilingOffset

Random offset value used for texture tiling variations. Set by UseLargePieces to add
 visual variety to repeated block patterns. Helps prevent obvious tiling in large
 structures.

---

<a id="visual--rendering-fields-topedge"></a>
#### topEdge

Reference to the BlockPiece component representing the top edge visual of this
 block. Used for edge rendering and blood effects on the top side.

---

<a id="visual--rendering-fields-topedgebroken"></a>
#### topEdgeBroken

GameObject representing the broken top edge visual. Activated by ShowTopEdge() when
 neighboring blocks are destroyed and this block remains intact. Hidden during
 HideSideBrokenEdges() and block initialization.

---

<a id="visual--rendering-fields-uselargemuralpieces"></a>
#### useLargeMuralPieces

Indicates whether this block should use large mural piece prefabs when destroyed.
 Set by UseLargePieces method during block initialization. Used by derived classes to
 select appropriate destruction visuals.

---

<a id="visual--rendering-fields-uselargewindowpieces"></a>
#### useLargeWindowPieces

Indicates whether this block should use large window piece prefabs when destroyed.
 Set by UseLargePieces method during block initialization. Used by derived classes to
 select appropriate destruction visuals.

---

<a id="visual--rendering-fields-waterdrips"></a>
#### waterDrips

Particle spawner component for water or slime drip effects beneath the block.
 Created on demand when ShowWaterDrips or ShowSlimeDrips is called. Positioned 8
 units below the block with a random horizontal offset. Has a random delay between
 0.5 and 4 seconds.

---

<a id="environmental-interaction"></a>
## Environmental Interaction

<a id="environmental-interaction-methods"></a>
### Methods

<a id="environmental-interaction-methods-addslime"></a>
#### AddSlime

Adds a slime ground cover attachment to this block. The slime object is added to the
 internal slimeCover list but the base implementation doesn't perform any additional
 processing.

**Parameters:**
- **slime** (`SlimeGroundCover`): The SlimeGroundCover object to attach to this block

---

<a id="environmental-interaction-methods-addslime"></a>
#### AddSlime

Adds a specified amount of slime to an existing SlimeGroundCover on the specified
 side of this block. Searches through the slimeCover list for a slime attachment
 matching the given direction and adds slime to it if found.

**Parameters:**
- **slimeAmount** (`int`): The amount of slime to add to the existing coverage
- **direction** (`DirectionEnum`): The side of the block where the slime should be added

---

<a id="environmental-interaction-methods-alert"></a>
#### Alert

Virtual method to alert this block, typically used to trigger AI awareness or
 environmental reactions. Base implementation is empty. Derived block types can
 override to implement alert behaviors.

---

<a id="environmental-interaction-methods-bounceon"></a>
#### BounceOn

Virtual method called when something bounces on this block. Base implementation is
 empty. Derived block types can override to implement bounce reactions such as visual
 effects, sounds, or state changes.

---

<a id="environmental-interaction-methods-getslimexcentre"></a>
#### GetSlimeXCentre

Gets the X coordinate center position for slime placement on this block. Base
 implementation returns the block's X position regardless of direction. Derived
 blocks can override to provide direction-specific slime positioning.

**Parameters:**
- **direction** (`DirectionEnum`): The direction side of the block where slime is placed

**Returns:**
- The X coordinate for slime center position, defaults to block's X position

---

<a id="environmental-interaction-methods-getslimeycentre"></a>
#### GetSlimeYCentre

Gets the Y coordinate center position for slime placement on this block. Base
 implementation returns the block's Y position regardless of direction. Derived
 blocks can override to provide direction-specific slime positioning.

**Parameters:**
- **direction** (`DirectionEnum`): The direction side of the block where slime is placed

**Returns:**
- The Y coordinate for slime center position, defaults to block's Y position

---

<a id="environmental-interaction-methods-hasslime"></a>
#### HasSlime

Checks whether this block has slime coverage on the specified side. Searches through
 the slimeCover list for any SlimeGroundCover attachment with a matching direction.

**Parameters:**
- **direction** (`DirectionEnum`): The side of the block to check for slime coverage

**Returns:**
- True if slime coverage exists on the specified side, false otherwise

---

<a id="environmental-interaction-methods-landon"></a>
#### LandOn

Virtual method called when something lands on this block with a specified vertical
 velocity. Base implementation is empty. Derived block types can override to react to
 landing impacts based on the landing force.

**Parameters:**
- **yI** (`float`): The vertical velocity of the object landing on this block

---

<a id="environmental-interaction-methods-spreadsteppedoneffects"></a>
#### SpreadSteppedOnEffects

Spreads step effects to neighboring blocks. Default implementation is empty,
 designed to be overridden by derived classes that want to propagate step effects
 across multiple blocks.

**Parameters:**
- **direction** (`DirectionEnum`): The direction to spread the effect.
- **spreadCount** (`int`): The current spread distance from the source.

---

<a id="environmental-interaction-methods-standingonblock"></a>
#### StandingOnBlock

Called continuously while a unit is standing on this block. Default implementation
 is empty, designed to be overridden by derived classes for blocks that react to
 prolonged contact.

**Parameters:**
- **tvd** (`TestVanDammeAnim`): The unit standing on the block.
- **t** (`float`): The time or delta time parameter.

---

<a id="environmental-interaction-methods-stepon"></a>
#### StepOn

Called when a unit steps on this block. Triggers visual effects on the block by
 calling SteppedOnEffects with no specific direction and zero spread.

**Parameters:**
- **unit** (`TestVanDammeAnim`): The unit that stepped on the block.

---

<a id="environmental-interaction-methods-stepon"></a>
#### StepOn

Called when a grenade lands on this block. Triggers visual effects on the block by
 calling SteppedOnEffects with no specific direction and zero spread.

**Parameters:**
- **grenade** (`Grenade`): The grenade that landed on the block.

---

<a id="environmental-interaction-methods-steponblock"></a>
#### StepOnBlock

Generic method called when anything steps on this block. Triggers visual effects by
 calling SteppedOnEffects with no specific direction and zero spread.

---

<a id="environmental-interaction-methods-steponblockforced"></a>
#### StepOnBlockForced

Network-synchronized version of StepOnBlock that can be called via RPC. Marked with
 [AllowedRPC] attribute. Triggers visual effects by calling SteppedOnEffects with no
 specific direction and zero spread.

---

<a id="environmental-interaction-methods-steponblockimmediate"></a>
#### StepOnBlockImmediate

Immediately triggers step-on effects without any delay. Calls SteppedOnEffects with
 no specific direction and zero spread. Used when instant visual feedback is needed.

---

<a id="environmental-interaction-methods-steppedoneffects"></a>
#### SteppedOnEffects

Applies visual bump effects to all block pieces when something steps on the block.
 Iterates through all addedObjects (decorative pieces) and the topEdge piece, calling
 their Bump method to create movement/shake effects.

**Parameters:**
- **direction** (`DirectionEnum`): The direction of the impact that caused the step.
- **spreadCount** (`int`): How many blocks the effect has spread across (used for diminishing effects).

---

<a id="environmental-interaction-properties"></a>
### Properties

<a id="environmental-interaction-properties-isparachuteactive"></a>
#### IsParachuteActive

Gets or sets whether this block has an active parachute attachment. Virtual property
 that can be overridden by derived block types to implement parachute functionality
 for slowly falling blocks.

---

<a id="environmental-interaction-fields"></a>
### Fields

<a id="environmental-interaction-fields-immunetoslime"></a>
#### immuneToSlime

Determines whether this block is immune to slime coverage effects. When true, slime
 cannot attach to or spread onto this block.

---

<a id="environmental-interaction-fields-isoily"></a>
#### isOily

Indicates whether this block is covered in oil. Oily blocks can catch fire and
 spread flames. Affects fire propagation behavior.

---

<a id="environmental-interaction-fields-jiggledoodads"></a>
#### jiggleDoodads

List of jiggle doodads attached to this block. These doodads will jiggle when the
 block is disturbed. Cleared in OnSpawned and managed through attachment methods.

---

<a id="environmental-interaction-fields-oilpoolplaced"></a>
#### oilPoolPlaced

Reference to oil pool doodad placed below this block when hit by oil. Set in
 Bloody() when oil counter exceeds threshold.

---

<a id="environmental-interaction-fields-slimecover"></a>
#### slimeCover

List of slime ground cover objects attached to this block. Represents alien slime or
 other ground cover effects. Cleared in OnSpawned and managed dynamically.

---

<a id="environmental-interaction-fields-stuckparticles"></a>
#### stuckParticles

List of oil particles stuck to this block. These particles can be ignited when the
 block burns. Cleared in OnSpawned and managed as oil is applied to the block.

---

<a id="networking--rpc"></a>
## Networking & RPC

<a id="networking--rpc-methods"></a>
### Methods

<a id="networking--rpc-methods-disturb"></a>
#### Disturb

Handles disturbance of the block when called via RPC. Simply calls the base class
 Disturb implementation to trigger any physics or visual reactions.

---

<a id="networking--rpc-methods-disturb"></a>
#### Disturb

Handles the disturbance of this block, typically from explosions or other
 environmental effects. Marked with [AllowedRPC] attribute for network
 synchronization. Calls the base class Disturb implementation.

---

<a id="networking--rpc-methods-disturbnetworked"></a>
#### DisturbNetworked

Sends an RPC call to all players to disturb this block. Calls the Disturb method on
 all connected clients for synchronized physics reactions.

---

<a id="networking--rpc-methods-disturbnetworked"></a>
#### DisturbNetworked

Sends a network RPC call to disturb this block on all connected clients. Uses
 Networking.RPC to call the Disturb method across the network with PID.TargetAll.

---

<a id="networking--rpc-methods-packstate"></a>
#### PackState

Packs the block's state data for network synchronization. For FallingBlock instances
 that have moved from their initial position, serializes the current column, row, and
 rotation values. Called during network state transmission to sync block positions
 across clients.

**Parameters:**
- **stream** (`UnityStream`): The network stream to serialize the block state data into

**Returns:**
- The stream with the serialized state data, after calling base.PackState

---

<a id="networking--rpc-methods-registerblockonnetwork"></a>
#### RegisterBlockOnNetwork

Registers this block and all its child components with the networking system for
 multiplayer synchronization. Allocates deterministic IDs for the block transform,
 gameObject, replacement NID, all child BroforceObjects, and all child colliders
 (including their transforms).

---

<a id="networking--rpc-methods-unpackstate"></a>
#### UnpackState

Unpacks network state data to restore the block's synchronized position and
 rotation. Deserializes column, row, and rotation values from the stream and applies
 them to this FallingBlock instance. Used to apply state received from other clients.

**Parameters:**
- **stream** (`UnityStream`): The network stream containing the serialized block state data

**Returns:**
- The stream after deserialization, from base.UnpackState

---

<a id="networking--rpc-fields"></a>
### Fields

<a id="networking--rpc-fields-replacementnid"></a>
#### replacementNID

Network ID allocated for the replacement block that will be created when this block
 is replaced during collapse. Pre-allocated deterministically to ensure consistent
 network object creation across all clients.

---

<a id="unity-event"></a>
## Unity Event

<a id="unity-event-methods"></a>
### Methods

<a id="unity-event-methods-ondisable"></a>
#### OnDisable

Unity callback when the block GameObject is disabled. Currently empty but provides a
 hook for cleanup operations.

---

<a id="unity-event-methods-rotate"></a>
#### Rotate

Rotates the block by the specified direction. Currently empty implementation that
 can be overridden by derived block types that support rotation.

**Parameters:**
- **direction** (`int`): The direction to rotate (specific values depend on implementation).

---

<a id="helper--utility"></a>
## Helper & Utility

<a id="helper--utility-methods"></a>
### Methods

<a id="helper--utility-methods-destroy"></a>
#### Destroy

Empty private method that serves as a placeholder. The actual destruction logic is
 handled elsewhere in the Block class. This method exists but has no implementation.

---

<a id="helper--utility-methods-psuedorandomnumber"></a>
#### PsuedoRandomNumber

Generates a pseudo-random integer between 0 and max (inclusive) based on the block's
 grid position and game seed. Uses a deterministic formula to ensure consistent
 random numbers across game sessions with the same seed.

**Parameters:**
- **max** (`int`): The maximum value for the random number (inclusive)

**Returns:**
- A pseudo-random integer between 0 and max

---

<a id="helper--utility-methods-psuedorandomvalue"></a>
#### PsuedoRandomValue

Generates a pseudo-random value between 0 and 1 based on the block's grid position
 and game seed. Uses column * row * (seed + 1) to create deterministic random values
 that are consistent across game sessions with the same seed.

**Parameters:**
- **modulator** (`float`): The range modulator for the random value generation

**Returns:**
- A pseudo-random float value between 0 and 1

---

<a id="helper--utility-fields"></a>
### Fields

<a id="helper--utility-fields-burnrandom"></a>
#### burnRandom

Random number generator used for burn effects and flame particle positioning.
 Initialized in SetupRandomGenerators with a deterministic seed based on position.
 Used to create random burn counter delays and flame effect directions.

---

<a id="helper--utility-fields-collapsebelow"></a>
#### collapseBelow

Unused flag intended to track whether blocks below should collapse. Not implemented
 in current code.

---

<a id="helper--utility-fields-collapserandom"></a>
#### collapseRandom

Random number generator used for collapse chance calculations. Initialized in
 SetupRandomGenerators with a deterministic seed. Compared against collapseChance to
 determine if blocks above should collapse when this block is destroyed.

---

<a id="helper--utility-fields-effectsrandom"></a>
#### effectsRandom

Random number generator reserved for visual effects. Initialized in
 SetupRandomGenerators with a deterministic seed based on position. Currently
 initialized but not actively used in the base Block class.

---

<a id="helper--utility-fields-groundhit"></a>
#### groundHit

Raycast hit result used for detecting neighboring blocks. Used in
 ShowAboveBlockBottomEdge() and CrumbleBridges() for physics queries.

---

<a id="helper--utility-fields-named"></a>
#### named

Tracks whether the block's GameObject name has been set with grid coordinates.
 Prevents duplicate naming in Setup() method.

---

<a id="helper--utility-fields-pushforce"></a>
#### pushForce

Accumulated horizontal push force applied to the block. Modified by Push() method
 and processed in RunPushLogic().

---

<a id="helper--utility-fields-random"></a>
#### random

Random number generator for general block randomization. Initialized with a seed
 based on the block's position plus the networking random seed to ensure
 deterministic behavior across clients. Used for various random effects and
 calculations.

---

<a id="helper--utility-fields-sound"></a>
#### sound

Cached reference to Sound singleton instance. Initialized in Start() and used in
 PlayDeathSound() for audio playback.

---

<a id="helper--utility-fields-soundvolume"></a>
#### soundVolume

Volume multiplier for block destruction sounds. Used in PlayDeathSound() with
 different multipliers based on damage type (0.15x for Unholy, 0.6x for InstaGib).

---

<a id="helper--utility-fields-t"></a>
#### t

Delta time value clamped between 0 and 0.033334 seconds (approximately 30 FPS frame
 time). Updated each frame in Update method and used for time-based calculations to
 ensure consistent behavior regardless of actual framerate.

---
