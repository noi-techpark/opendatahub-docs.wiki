# Open Data Hub – Deprecated / Removed Fields


This document consolidates the deprecated and removed field information. 
Fields that are **generic** (apply to all/most entity types) are listed once in the Generic section; fields specific to **Accommodations**, **Events**, or **ODHActivityPoi (Activities / Pois / Gastronomies)** are listed in their own sections, with generic duplicates removed from them.

---

## 1. Deprecated Endpoints

| Endpoint | Note |
|---|---|
| `v1/EventShort` | Migrated to `Event` |
| `v1/ODHTag` | — |
| `v1/AccommodationTypes` | — |
| `v1/AccommodationFeatures` | — |
| `v1/EventTopics` | — |
| `v1/ODHActivityPoiTypes` | — |
| `v1/VenueTypes` | — |

---

## 2. Generic Datamodel — Deprecated Fields

These fields recur across nearly all entity types (Accommodations, Events, ODHActivityPoi, etc.) and are deprecated at the generic/root level:
_(Kept for compatibility, will be removed until Begin of 2027)_

| Field | Replacement / Note |
|---|---|
| `Gpstype`, `Latitude`, `Longitude`, `Altitude`, `AltitudeUnitofMeasure` (root level) | Use `GpsInfo` |
| `GpsPoints` | Use `GpsInfo` |
| `SmgTags` | Obsolete, refer to `Tags` |
| `ODHTags` | Obsolete, refer to `Tags` |
| `SmgActive` | Obsolete, refer to `PublishedOn` |
| `ODHActive` | Obsolete, refer to `PublishedOn` |

> All four fields/groups above (`GpsInfo`-related, `SmgTags`, `ODHTags`, `SmgActive`/`ODHActive`) also appear individually on the Events, ODHActivityPoi, and Accommodation pages — they are **not repeated below** since they're already covered here.

---

## 3. Accommodations — Deprecated / Removed Fields

### 3.1 Removed Fields
_(No longer used at all)_

| Field | Replacement / Note |
|---|---|
| `TrustYouID` | Moved to `Review.trustyou` |
| `TrustYouScore` | Moved to `Review.trustyou` |
| `TrustYouResults` | Moved to `Review.trustyou` |
| `TrustYouActive` | Moved to `Review.trustyou` |
| `TrustYouState` | Moved to `Review.trustyou` |
| `HasApartment` | Moved to `AccoProperties` |
| `HasRoom` | Moved to `AccoProperties` |
| `IsCamping` | Moved to `AccoProperties` |
| `IsGastronomy` | Moved to `AccoProperties` |
| `IsBookable` | Moved to `AccoProperties` |
| `IsAccommodation` | Moved to `AccoProperties` |
| `TVMember` | Moved to `AccoProperties` |
| `HgvId` | Accommodation ID on the HGV System; use `Mapping` instead |
| `Representation` | Moved to Mapping section: `Mapping.lts.representationMode` (values: `full`, `minimal`, `none`) |

### 3.2 Deprecated Fields
_(Kept for compatibility, will be removed until Begin of 2027)_

| Field | Replacement / Note |
|---|---|
| `MainLanguage` | Info no longer available |
| `GastronomyId` | Info no longer available from the new LTS interface |
| `IsGastronomy` | Info no longer available from the new LTS interface |
| `TourismVereinId` | Found in `Mapping.lts.tourismOrganization.rid` |
| `AccoType`, `AccoTypeId` | Use info published in `Tags` only |
| `AccoCategory`, `AccoCategoryId` | Use info published in `Tags` only |
| `AccoBoards`, `BoardIds` | Use info published in `Tags` only |
| `AccoFeatures` | Use info published in `Tags` only (not yet published on Tags) |
| `AccoBadges`, `BadgeIds` | To check if moved to `Tags` / `AdditionalProperties` |
| `AccoThemes`, `ThemeIds` | To check if moved to `Tags` / `AdditionalProperties` |
| `SpecialFeaturesIds` | To check if moved to `Tags` / `AdditionalProperties` |
| `MarketingGroupIds` | To check if moved to `Tags` / `AdditionalProperties` |
| `IndependentData` | To check if moved to `AdditionalProperties` |
| `AccoHGVInfo`, `AccoLTSInfo` | To check if moved to `AdditionalProperties` |

*(Generic root-level GPS fields, `SmgTags`, `ODHTags`, `SmgActive`, `ODHActive` also deprecated here — see Section 1.)*

---

## 4. Events — Removed / Deprecated Fields

### 4.1 Removed Fields
_(No longer used at all)_

| Field | Note |
|---|---|
| `Pdf` | Not used/needed anymore |
| `Ranc` | Info now stored in the Publisher |
| `PayMet` | Not used anymore |
| `Type` | Not used anymore |
| `GrpEvent` | Not used anymore |
| `LTSTags` | Will be included in `Tags` (type *eventcategory*) |
| `Hashtag` | Will be included in `Tags` (type *eventtag*) |
| `EventDate.GpsEast` | Not used anymore |
| `EventDate.GpsNorth` | Not used anymore |
| `EventDate.InscriptionTill` | Not used anymore |
| `EventDate.EventDateAdditionalTime` | Not used anymore |
| `EventPrices` | Use `EventVariants` |
| `EventBenefit` | Not used anymore |
| `EventCrossSelling` | Not used anymore |
| `EventDescAdditional` | Not used anymore |
| `EventOperationScheduleOverview` | Not used anymore |
| `NextBeginDate` | Unneeded — can be calculated from `EventDates` / `EventDatesBegin` |

### 4.2 Deprecated Fields
_(Kept for compatibility, will be removed until Begin of 2027)_

| Field | Replacement / Note |
|---|---|
| `EventDate.EventCalculatedDay` | Replaced by `EventCalculatedDays` |
| `EventPrice` | Obsolete, use `EventVariants` |
| `ODHTags` | Will be deprecated soon, switch to `Tags` |
| `OdhActive` | Not used anymore, use `PublishedOn` |
| `EventBooking` (`BookableTo`, `BookableFrom`, `AccommodationAssignment`) | No longer provided; booking URLs now in `EventUrls` (type *bookingUrl*) |
| `ClassificationRID` | Will be included in `Tags` (type *eventclassification*) |
| `Topics` / `TopicRids` | Will be included in `Tags` (type *eventcategory*) |
| `Ticket` | Obsolete, use `EventProperty.TicketRequired` |
| `SignOn` | Obsolete, use `EventProperty.RegistrationRequired` |
| `OrgRID` | Obsolete, use `EventProperty.EventOrganizerId` |
| `EventAdditionalInfos.Mplace` | Obsolete, use `Meetingpoint` |
| `EventAdditionalInfos.Reg` | Obsolete, use `Registration` |

*(Generic root-level GPS fields (`Gpstype`, `Latitude`, `Longitude`, `Altitude`, `AltitudeUnitofMeasure`) are also deprecated here — see Section 1.)*

---

## 5. ODHActivityPoi (Activities, Pois, Gastronomies) — Removed / Deprecated Fields

### 5.1 Removed Fields
_(No longer used at all)_

| Field | Replacement / Note |
|---|---|
| `CustomId` | Moved to `Mapping` |
| `SmgId` | Moved to `Mapping` |
| `Type` | Obsolete, refer to `Tags` |
| `SubType` | Obsolete, refer to `Tags` |
| `PoiType` | Obsolete, refer to `Tags` |
| `AdditionalPoiInfos.MainType` | Obsolete |
| `AdditionalPoiInfos.SubType` | Obsolete |
| `AdditionalPoiInfos.PoiType` | Obsolete |
| `Highlight` | Obsolete |
| `OwnerRid` | Moved to `Mapping` |
| `ChildPoiIds` | Moved to `Mapping` |
| `MasterPoiIds` | Moved to `Mapping` |
| `PoiServices` | Obsolete |
| `ODHActivityPoiTypes` | Obsolete |
| `LocationInfo.AreaInfo` | Obsolete, refer to the `AreaId` array |

### 5.2 Deprecated Fields
_(Kept for compatibility, will be removed until Begin of 2027)_

| Field | Replacement / Note |
|---|---|
| `PoiProperty` | Obsolete |
| `SyncSourceInterface` | Obsolete |
| `SyncUpdateMode` | Obsolete |
| `GpsPoints` | Obsolete, refer to `GpsInfo` |
| `OutdooractiveID` | Moved to `Mapping` |
| `OutdooractiveElevationID` | Moved to `Mapping` |
| `Difficulty` | Present in `Ratings` |
| `LTSTags` | Obsolete, refer to `Tags` |
| `CopyrightChecked` | Obsolete |

*(Generic `SmgTags` and `SmgActive` are also deprecated here — see Section 1.)*

### 5.3 Root-level fields moving to `AdditionalProperties`

The following stay in the root object temporarily (for compatibility) but will move into the appropriate `AdditionalProperties` object:

| Field |
|---|
| `AgeFrom` |
| `AgeTo` |
| `AltitudeDifference` |
| `AltitudeHighestPoint` |
| `AltitudeLowestPoint` |
| `AltitudeSumUp` |
| `AltitudeSumDown` |
| `DistanceDuration` |
| `DistanceLength` |
| `Highlight` |
| `IsOpen` |
| `IsPrepared` |
| `RunToValley` |
| `IsWithLigth` |
| `HasRentals` |
| `LiftAvailable` |
| `FeetClimb` |
| `BikeTransport` |
| `WayNumber` |
| `Number` |
| `HasFreeEntrance` |
| `CategoryCodes` |
| `DishRates` |
| `CapacityCeremony` |
| `Facilities` |
| `MaxSeatingCapacity` |

#### Gastronomies (Source LTS)
| Field | New location |
|---|---|
| `CategoryCodes` | `Tags` / `AdditionalProperties.GastronomyLtsDataProperties` |
| `DishRates` | `Tags` / `AdditionalProperties.GastronomyLtsDataProperties` |
| `CapacityCeremony` | `Tags` / `AdditionalProperties.GastronomyLtsDataProperties` |
| `Facilities` | `Tags` / `AdditionalProperties.GastronomyLtsDataProperties` |
| `MaxSeatingCapacity` | `AdditionalProperties.GastronomyLtsDataProperties` |

#### Pois (Source LTS)
| Field | New location |
|---|---|
| `AgeFrom` | `AdditionalProperties.PoiAgeDataProperties` |
| `AgeTo` | `AdditionalProperties.PoiAgeDataProperties` |
| `IsOpen` | `AdditionalProperties.PoiLtsDataProperties` |
| `HasFreeEntrance` | `AdditionalProperties.PoiLtsDataProperties` |

#### Activities (Source LTS)
| Field | New location |
|---|---|
| `AltitudeDifference` | `AdditionalProperties.ActivityLtsDataProperties` |
| `AltitudeHighestPoint` | `AdditionalProperties.ActivityLtsDataProperties` |
| `AltitudeLowestPoint` | `AdditionalProperties.ActivityLtsDataProperties` |
| `AltitudeSumUp` | `AdditionalProperties.ActivityLtsDataProperties` |
| `AltitudeSumDown` | `AdditionalProperties.ActivityLtsDataProperties` |
| `DistanceDuration` | `AdditionalProperties.ActivityLtsDataProperties` |
| `DistanceLength` | `AdditionalProperties.ActivityLtsDataProperties` |
| `Highlight` | `AdditionalProperties.ActivityLtsDataProperties` |
| `IsOpen` | `AdditionalProperties.ActivityLtsDataProperties` |
| `IsPrepared` | `AdditionalProperties.ActivityLtsDataProperties` |
| `RunToValley` | `AdditionalProperties.ActivityLtsDataProperties` |
| `IsWithLigth` | `AdditionalProperties.ActivityLtsDataProperties` |
| `HasRentals` | `AdditionalProperties.ActivityLtsDataProperties` |
| `LiftAvailable` | `AdditionalProperties.ActivityLtsDataProperties` |
| `FeetClimb` | `AdditionalProperties.ActivityLtsDataProperties` |
| `BikeTransport` | `AdditionalProperties.ActivityLtsDataProperties` |
| `WayNumber` | `AdditionalProperties.ActivityLtsDataProperties` |
| `Number` | `AdditionalProperties.ActivityLtsDataProperties` |

---

## 6. Planned Changes during 2027

### 6.1 Geo Field

**Geo field:** `GpsInfo` will be replaced by a new `Geo` field. The main change is structural: `GpsInfo` is an **array**, `Geo` will be a **dictionary** keyed by `Gpstype` (e.g. `position`), so a specific gps point can be accessed directly instead of filtered out of a list.
**`GpsInfo` and `Geo` will coexist until End of 2027.**

```jsonc
// GpsInfo (current – array)
"GpsInfo": [
  {
    "Default": true,
    "Gpstype": "position",
    "Altitude": 987.0,
    "Geometry": "POINT (11.36671 46.766858)",
    "Latitude": 46.766858,
    "Longitude": 11.36671,
    "AltitudeUnitofMeasure": "m"
  }
],

// Geo (future – dictionary, keyed by Gpstype)
"Geo": {
  "position": {
    "Default": true,
    "Gpstype": "position",
    "Altitude": 987.0,
    "Geometry": "POINT (11.36671 46.766858)",
    "Latitude": 46.766858,
    "Longitude": 11.36671,
    "AltitudeUnitofMeasure": "m"
  }
},
```

Some entities already expose the `Geo` field today (interface `IGeoAware`):

| Endpoint | 
|---|
| `District` |
| `Municipality` |
| `Region` |
| `MetaRegion` |
| `TourismAssociation` |
| `SkiArea` |
| `SkiRegion`  |
| `Announcement` |
| `UrbanGreen` |
| `Trip` |
| `SpatialData` |

## Notes

- "Deprecated" fields remain available for a compatibility period; "Removed" fields are being phased out entirely or already gone.