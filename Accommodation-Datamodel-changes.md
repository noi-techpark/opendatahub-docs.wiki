WIP: not finished yet

## Field to be Removed shortly
* `TrustYouID` -> moved to Review.trustyou
* `TrustYouScore` -> moved to Review.trustyou
* `TrustYouResults` -> moved to Review.trustyou
* `TrustYouActive` -> moved to Review.trustyou
* `TrustYouState` -> moved to Review.trustyou
* `HasApartment` -> moved to AccoProperties
* `HasRoom` -> moved to AccoProperties
* `IsCamping` -> moved to AccoProperties
* `IsGastronomy` -> moved to AccoProperties
* `IsBookable` -> moved to AccoProperties
* `IsAccommodation` -> moved to AccoProperties
* `TVMember` -> moved to AccoProperties
* `HgvId` -> Accommodation ID on the HGV System, use Mapping instead

## Deprecated Fields that will be removed

* `Gpstype`,`Latitude`,`Longitude`,`Altitude`,`AltitudeUnitofMeasure` on Root level are deprecated use `GpsInfo`
* `SmgTags` -> Obsolete refer to Tags
* `SmgActive` -> Obsolete refer to PublishedOn
* `AccoType`,`AccoTypeId` -> to define if only used into Tags
* `AccoType`,`AccoCategoryId` -> to define if only used into Tags
* `AccoType`,`AccoTypeId` -> to define if only used into Tags