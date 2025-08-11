WIP: not finished yet

## Field to be Removed shortly
* `CustomId` -> If needed it is moved to Mapping
* `SmgId` -> If needed it is moved to Mapping
* `Type` -> Obsolete refer to Tags
* `SubType` -> Obsolete refer to Tags
* `PoiType` -> Obsolete refer to Tags
* `Highlight` -> Obsolete
* `OwnerRid` -> If needed it is moved to Mapping
* `ChildPoiIds` -> If needed it is moved to Mapping
* `MasterPoiIds` -> If needed it is moved to Mapping
* `PoiServices` -> Obsolete
* `ODHActivityPoiTypes` -> Obsolete


## Deprecated Fields that will be removed

* `PoiProperty` -> Obsolete
* `SyncSourceInterface` -> Obsolete
* `SyncUpdateMode` -> Obsolete
* `GpsPoints` -> Obsolete rfer to GpsInfo
* `OutdooractiveID` -> If needed it is moved to Mapping
* `OutdooractiveElevationID` -> If needed it is moved to Mapping
* `Difficulty` -> Found in Ratings 
* `AreaId` -> Obsolete refer to LocationInfo
* `AdditionalPoiInfos.MainType` -> Obsolete
* `AdditionalPoiInfos.SubType` -> Obsolete
* `AdditionalPoiInfos.PoiType` -> Obsolete
* `LTSTags` -> Obsolete refer to Tags
* `CopyrightChecked` -> Obsolete
* `SmgTags` -> Obsolete refer to Tags
* `SmgActive` -> Obsolete refer to PublishedOn

## Properties changes

The following properties from the root object will move to 
ODHActivityPoiProperties

* `AgeFrom`
* `AgeTo`
* `MaxSeatingCapacity`
* `AltitudeDifference`
* `AltitudeHighestPoint`
* `AltitudeLowestPoint`
* `AltitudeSumUp`
* `AltitudeSumDown`
* `DistanceDuration`
* `DistanceLength`
* `Highlight`
* `IsOpen`
* `IsPrepared`
* `RunToValley`
* `IsWithLigth`
* `HasRentals`
* `HasFreeEntrance`
* `LiftAvailable`
* `FeetClimb`
* `BikeTransport`
* `WayNumber`
* `Number`

## Specific changes for Gastronomies from Source LTS

* `CategoryCodes` -> available in the Tags section
* `DishRates` -> available in the Tags section
* `CapacityCeremony` -> available in the Tags section
* `Facilities` -> available in the Tags section

## Specific changes for Pois from Source LTS

## Specific changes for Activities from Source LTS