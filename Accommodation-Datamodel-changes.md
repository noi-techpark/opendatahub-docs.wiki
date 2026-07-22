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
* `Representation` -> moved to Mapping Section (Mapping.lts.representationMode Values can be ("full","minimal","none")

## Deprecated Fields that will be removed in the near future

* `MainLanguage` --> Info no more available
* `GastronomyId` --> This info is no more available from the new LTS interface
* `IsGastronomy` --> This info is no more available from the new LTS interface
* `Gpstype`,`Latitude`,`Longitude`,`Altitude`,`AltitudeUnitofMeasure` on Root level are deprecated use `GpsInfo`
* `GpsPoints` deprecated use `GpsInfo`
* `SmgTags` -> Obsolete refer to Tags
* `ODHTags` -> Obsolete refer to Tags
* `SmgActive` -> Obsolete refer to PublishedOn
* `ODHActive` -> Obsolete refer to PublishedOn
* `TourismVereinId` -> This is found into Mapping 'lts.tourismOrganization.rid'
* `AccoType`,`AccoTypeId` -> only use Information that is published into Tags
* `AccoCategory`,`AccoCategoryId` -> only use Information that is published into Tags
* `AccoBoards`,`BoardIds` -> only use Information that is published into Tags
* `AccoFeatures` -> only use Information that is published into Tags (not yet published on Tags)
* `AccoBadges`,`BadgeIds` -> to check if this is moved to Tags / AdditionalProperties
* `AccoThemes`,`ThemeIds` -> to check if this is moved to Tags / AdditionalProperties
* `SpecialFeaturesIds` -> to check if this is moved to Tags / AdditionalProperties
* `MarketingGroupIds` -> to check if this is moved to Tags / AdditionalProperties
* `IndependentData` -> to check if this is moved to AdditionalProperties
* `AccoHGVInfo`,`AccoLTSInfo` -> to check if this is moved to AdditionalProperties

## Fields that differs because of the Interface changes

### Accommodations

* `TrustYouScore` -> Corrected, example from 960.0 to 96.0
* `TagIds`,`Tags`  --> Added also Tags for accommodationmealplans
* `AccoDetail.LANG.Vat` --> This info is no more available from the new LTS interface
* `AccoDetail.LANG.Lastname` --> This info is no more available from the new LTS interface, used name2 to populate this field
* `AccoDetail.LANG.Firstname` --> This info is no more available from the new LTS interface, used name2 to populate this field
* `AccoDetail.LANG.NameAddition` --> This info is no more available from the new LTS interface, used name2 to populate this field
* `AccoOverview.Apartments` --> This info is no more available from the new LTS interface
* `AccoOverview.MaxPersons` --> This info is no more available from the new LTS interface
* `AccoOverview.TotalRooms` --> This info is no more available from the new LTS interface
* `AccoOverview.DoubleRooms` --> This info is no more available from the new LTS interface
* `AccoOverview.SingleRooms` --> This info is no more available from the new LTS interface
* `AccoOverview.TripleRooms` --> This info is no more available from the new LTS interface
* `AccoOverview.ApartmentBeds` --> This info is no more available from the new LTS interface
* `AccoOverview.QuadrupleRooms` --> This info is no more available from the new LTS interface
* `ImageGallery.ImageDesc` --> shifted to `ImageGallery.ImageTitle`
* `ImageGallery.ImageName` --> added LTS RID as ImageName
* `AccoProperties` --> More infos added like HasDorm,HasPitches
* `OperationSchedule` --> Info is populated from the new LTS interface
* `RatePlan` --> Info is populated from the new LTS Interface
* `Review.trustyou.Score` -> Info is populated from the new LTS Interface
* `Review.trustyou.State` -> Info is populated from the new LTS Interface is not more numeric has values ("rated","notRated","underValued")
* `Mapping.lts.representationMode` --> New field Info is populated from the new LTS Interface is not more numeric has this values ("full","minimal","none")

### Accommodation Rooms Source lts

* `Mapping` --> More infos available 
* `PriceFrom` --> More infos available
* `PriceFromPerUnit` --> More infos available 
* `Properties` --> More infos available like Baths, Toilets, DiningRooms, LivingRooms, SquareMeters, SleepingRooms
* `ImageGallery.ImageDesc` --> shifted to `ImageGallery.ImageTitle`
* `ImageGallery.ImageName` --> added LTS RID as ImageName
