WIP: not finished yet

## Removed Fields
* `CustomId`
* `PoiServices`
* `Type`
* `SubType`
* `PoiType`


## Deprecated Fields

* `SyncSourceInterface`
* `SyncUpdateMode`
* `GpsPoints`
* `OutdooractiveID`
* `OutdooractiveElevationID`
* `SmgId`
* `Difficulty`
* `SmgActive`
* `AreaId`
* `AdditionalPoiInfos`
* `ODHActivityPoiTypes`
* `LTSTags`
* `CopyrightChecked`
* `SmgTags`
* `OwnerRid`
* `ChildPoiIds`
* `MasterPoiIds`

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
* `DishRates`
* `CapacityCeremony`
* `Facilities`

## Specific changes for Pois from Source LTS

## Specific changes for Activities from Source LTS