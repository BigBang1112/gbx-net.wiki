In case your interested version isn't documented enough, you can try using the [FuGet Explorer](https://hub.docker.com/r/babysnakes/fugetgallery) and set the API diff version.

# 2.4.1

No breaking changes.

# 2.4.0

TODO

# 2.3.4

No breaking changes.

# 2.3.3

No breaking changes.

# 2.3.2

No breaking changes.

# 2.3.1

No breaking changes.

# 2.3.0

- `CGamePlayerProfile` `ProfileDescription` is now `Description`
- `CMotionEmitterLeaves.Chunk0804C001` has been removed (for some reason)
- `CPlugShader`:
  - `Flags` is now `RequirementFlags`
  - `short` `VisibleId` is now `ushort` `VisibleIdFlags`
- Deconstructors for `FakeFinishLine` and `FakeIsRaceRunning` have changed to use `uint` `Data`

# 2.2.2

- `CGameCtnCampaign` `ChallengeGroupsId` has been removed

# 2.2.1

- `CGameCtnBlockInfo` `IntroInfo` and `PodiumInfo` were made `CMwNod` from `CGamePodiumInfo` (mapping issues)
- `CPlugMediaClipList` `MediaClipFids` is now `External<>`

# 2.2.0

- `CGameCtnBlock` `PhyCharSpecialProperty` changed type from `CScenePhyCharSpecialProperty` to `CPlugCharPhySpecialProperty`, and with that, `CScenePhyCharSpecialProperty` was removed
- `CGameCtnBlockUnitInfo` `Clips*`, `CMwRefBuffer` `Nods`, `CPlugParticleEmitterModel` `ParticleEmitterSubModels` are now `External<>`
- `CGameCtnCampaign` `MapGroups` was renamed to `ChallengeGroups`
- `CGameCtnCollection` `Collection` type changed from `string?` to `Id?`
- Moved `CHmsSoundSource`'s `CMwNod AudioSound` to `CPlugSound PlugSound`
- `CPlugGameSkin`:
  - `Fids` -> `CustomizableFids`
  - `ParentPackDesc` -> `PainterTextureName`
  - `RelativeSkinDirectory` -> `DirName`
- `CPlugLight` `GxLightModel` renamed to `Light`
- `CPlugLight` `MotionManagers` renamed to `MotionManagerModels`
- `CSceneMessageHandler` `Script` renamed to `OnClickScript`

# 2.1.2

- `CGameCtnReplayRecord`:
  - `Game` was moved to `Ghosts[0].Validate_ExeVersion`
  - `Extras` was moved to unknown values
- `CGameCtnCollection`:
  - `CollectionIconFid` -> `IconSmallFid`
  - `HasCollectionIconFid` -> `IconSmallFid is not null`
  - `HasIconFid` -> `IconFid is not null`
  - `IconCollection` -> `IconSmallFullName`
  - `IconEnv` -> `IconFullName`
  - `MapFid` -> `MapFullName`
  - `MapCoordDesc`, `MapCoordElem`, `MapCoordIcon` are no longer nullable
- `CPlugEntRecordData.ReadWrite` moved to explicit `IReadableWritable` implementation
- Removed `ZLibDataAttribute`

# 2.1.1

- `GbxRefTable.ExternalData` has been removed (changed to `ExternalNodes`, which is a new solution to the problem)
- `CGameItemModel`: `Cameras` and `NadeoSkinFids` are wrapped to `External<>`

# 2.1.0

- All `IList` members have changed to the `List` class - this shouldn't break almost anything functionally
- `CGameCtnBlock` `Variant` and `SubVariant` are no longer nullable

# 2.0.9

No breaking changes.

# 2.0.8

- Changed `CPlugMaterialUserInst` `SurfaceGameplayId` from `byte` to `CPlugMaterialUserInst.GameplayId` and `SurfacePhysicId` to `CPlugSurface.MaterialId`

# 2.0.7

- `CGameCtnColection` `string DefaultZone` has changed to `DefaultZoneId`
  - `DefaultZone` is now of type `CGameCtnZone`
- `CGameCtnGhost` `Inputs` changed from `ImmutableArray` to `ImmutableList`
- `CGameCtnReplayRecord` `InterfaceScriptInfos` changed from `ImmutableArray` to `ImmutableList`

# 2.0.6

- `Gbx.Compress` and `Gbx.Decompress` methods do not return `bool` anymore
- `Gbx.Recompress` method has been removed
- Optional `includeUnassigned1` parameter from `CGameCtnChallenge.GetBlocks()` has been removed
- `CPlugTreeVisualMip` `Levels` has changed from `IDictionary<float, CPlugTree>` to `IList<Level>`

# 2.0.5

- Renamed `CPlugTree` `Translation` to `Location`

# 2.0.4

No breaking changes.

# 2.0.3

- `CGameCtnCollector` `0x009` `Version` has been removed
- `CGameCtnChallenge` `TMObjective_IsLapRace` and `IsLapRace` have been merged to `IsLapRace`
- `CGameCtnChallenge` `TMObjective_NbLaps` and `NbLaps` have been merged to `NbLaps` (could cause inexact behavior, report to me in case)

# 2.0.2

- Added more ways to construct `Ident`
  - `("", new(26), "")` for example does not work that well anymore.
  - For indexed collection, just do `("", 26, "")`, or for named one, go with `("", "", "")`
- Renamed `ClassManager.GetClassId` to `GetId`

# 2.0.1

`CGameBlockItem` has changed
  - `Dictionary<int, CPlugCrystal>` is now `IList<CGameBlockItem.Mobil>`
  - `Mobil` has `int Id` and `CPlugCrystal Crystal`

# 2.0.0

A LOT. For any problem not mentioned here, don't hesitate to hit me up on Discord.

- `FileRef` has changed to `PackDesc`
  - Constructor has changed: version was removed and checksum is `UInt256`
- `CGameCtnMediaBlock.Key` has changed to `IKey`

TODO

# 1.2.7

No breaking changes.

# 1.2.6

`Int4.Zero` returns `Int4` now.

# 1.2.5

Removed `Version` from `CGameItemModel` `0x009`.

# 1.2.4

In `CGameCtnChallenge`, changing `MapUid` or `HashedPassword` tweaks with `CRC32` now, which could be unexpected.

# 1.2.3

No breaking changes.

# 1.2.2

No breaking changes.

# 1.2.1

- Using GBX.NET reflection [on Blazor WebAssembly projects](https://learn.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/configure-trimmer?view=aspnetcore-7.0) or projects with enabled trimming can break. Consider [turning off trimming of GBX.NET in this case](https://github.com/BigBang1112/gbx-net#trimming-tree-shaking).

TODO

# 1.2.0

- `CGameCtnGhost.PlayerInputData` property `Inputs` now implicitly applies `StartOffset` to individual `Time`s of `IInput`
- `CGameGhost.Data`
  - Constructor requires two parameters, `byte[] ghostData` and `bool isOldData`
  - All `Read` methods have been privated
- `CGameItemModel.Cameras` - changed from `CMwNod?[]?` to `ExternalNode<CMwNod>[]?`
- `CGameObjectPhyModel` - changed a bunch of nullable properties to their not-nullable variant
- `CPlugEntRecordData` - replaced `Samples` with more exact solution, now there are multiple sample buffers inside `EntList` instead
- `CPlugShaderApply` - changed from `CPlugBitmapAddress?[]?` to `ExternalNode<CPlugBitmapAddress>[]?`
- `GameBoxHeader` is no longer immutable
- Removed `GBX.NET.Sample`
- Older class names have been replaced with newer class names, usually `CSceneVehicle...` to `CPlug`
- `GameBoxWriter.WriteBigInt` has changed signature
- `CPlugSolid2Model.MaterialUserInsts` renamed to `MaterialInsts` (as it's the exact name)

# 1.1.3

- Changed a lot of `CGameCtnReplayRecord` arrays to `IReadOnlyCollection` (I regret this change as you cannot index anymore, which I didn't know before)
  - `ControlEntries`
  - `Extras`
  - `Ghosts`
  - `InterfaceScriptInfos`
  - `SceneryVortexKeys`

# 1.1.2

- `CGameCtnGhost` property `LightTrailColor` type `Vec3?` has been changed to `Vec3`
- Made `Node.WriteAsync` internal (which should not have been public)

# 1.1.1

- `CGameCtnGhost.PlayerInputData`:
  - `InputChange` class has been changed to `TrackmaniaInputChange`
  - `TrackmaniaInputChange` property `IsRespawn` was changed to `Respawn`
- `CGameCtnCollector` property `Author` was changed to `Ident` (to apply namings considered from asserts in the code)
- `CGameCtnGhost.Data` property `NodeID` was changed to `SavedMobilClassId`

# 1.1.0

TODO