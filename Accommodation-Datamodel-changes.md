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
* `ODHTags` -> Obsolete refer to Tags
* `SmgActive` -> Obsolete refer to PublishedOn
* `ODHActive` -> Obsolete refer to PublishedOn
* `AccoType`,`AccoTypeId` -> to define if only used into Tags
* `AccoCategory`,`AccoCategoryId` -> to define if only used into Tags
* `AccoBoards`,`BoardIds` -> to define if only used into Tags
* `AccoBadges`,`BadgeIds` -> to define if only used into Tags
* `AccoThemes`,`ThemeIds` -> to define if only used into Tags
* `MarketingGroupIds` -> to define if only used into Tags
* `AccoType`,`SpecialFeaturesIds` -> to define if only used into Tags
* `AccoType`,`ThemeIds` -> to define if only used into Tags
* `TourismVereinId`
* `MainLanguage`

## Fields that differs because of the Interface changes

* `Review.trustyou.Score` ->
* `Review.trustyou.State` ->
* `Mapping.lts.representationMode` -->
* `TagIds` -->
* `RatePlan` -->
* `AccoDetail.LANG.Vat` -->
* `AccoDetail.LANG.Lastname` -->
* `AccoDetail.LANG.Firstname` -->
* `AccoDetail.LANG.NameAddition` -->
* `AccoOverview.Apartments` -->
* `AccoOverview.MaxPersons` -->
* `AccoOverview.TotalRooms` -->
* `AccoOverview.DoubleRooms` -->
* `AccoOverview.SingleRooms` -->
* `AccoOverview.TripleRooms` -->
* `AccoOverview.ApartmentBeds` -->
* `AccoOverview.QuadrupleRooms` -->
* `GastronomyId` -->
* `ImageGallery.ImageDesc` --> shifted to `ImageGallery.ImageTitle`
* `ImageGallery.ImageName` -->
* `IsGastronomy` -->
* `AccoProperties` -->
* `OperationSchedule` -->
* `ImageGallery.Height` -->
* `ImageGallery.Height` -->
* `ImageGallery.Height` -->

