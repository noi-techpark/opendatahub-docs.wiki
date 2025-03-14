## Removed Fields

Some fields where removed, which are not used anymore

* `Pdf` not used and needed anymore
* `Ranc` not used anymore, the Ranc info is Stored in the Publisher
* `PayMet` not used anymore
* `Type` not used anymore
* `GrpEvent` not used anymore
* `LTSTags` not used anymore will be included in Tags (type _eventcategory_)
* `Hashtag` not used anymore will be included in Tags (type _eventtag_)
* `EventDate`
  * `GpsEast` not used anymore
  * `GpsNorth` not used anymore
  * `InscriptionTill` not used anymore
  * `EventDateAdditionalTime` not used anymore
* `EventPrices` use EventVariants
* `EventBenefit` not used anymore
* `EventCrossSelling` not used anymore
* `EventDescAdditional` not used anymore
* `EventOperationScheduleOverview` not used anymore
* `NextBeginDate` unneded can be calculated out of EventDates / EventDatesBegin

## Deprecated Fields

Deprecated fields are there for Compatibility reasons will be removed after a certain period

* `EventCalculatedDay`
* `EventPrice` Obsolete, use EventVariants
* `ODHTags` will be deprecated soon, switch to `Tags`
* `OdhActive`not used anymore, please use `PublishedOn`
* `EventBooking` the properties `BookableTo, BookableFrom, AccommodationAssignment` are not provided anymore, the Booking Urls can be found in EventUrls (type _bookingUrl_) 
* `ClassificationRID` will be included in Tags (type _eventclassification_)
* `Topics` / `TopicRids` will be included in Tags (type _eventcategory_)
* `Gpstype`,`Latitude`,`Longitude`,`Altitude`,`AltitudeUnitofMeasure` on Root level are deprecated use `GpsInfo`
* `Ticket` Obsolete, use EventProperty.TicketRequired
* `SignOn` Obsolete, use EventProperty.RegistrationRequired
* `OrgRID` Obsolete, use EventProperty.EventOrganizerId
* `EventAdditionalInfos`
   * `Mplace` obsolete use Meetingpoint
   * `Reg` obsolete use Registration

## New Fields

* `EventUrls` Includes BookingUrls (type _bookingUrl_), Includes UrlAlias(type _urlAlias_), Includes Urls (type _urls_)
* `EventAdditionalInfos`
   * `WhatToBring`
   * `MeetingPoint`
   * `Registration`
   * `Location`
   * `ServiceDescription`
   * `CancellationModality`
* `EventDate`
   * `EventVariantIDs`
   * `EventCalculatedDays` Representation of EventCalculatedDay (deprecated) as List
   * `EventDateTicketInfo`
   * `IsCancelled`
   * `EventDateOpeningInfo`
   * `EventCalculatedDay`
      * `SoldOut`
      * `AvailabilityLow`
      * `AvailabilityCalculatedValue`
      * `EventDateCalculatedDayVariant`
* `EventProperty`
* `EventVariants`
* `EventDate`

## Changes



## Special Logic

### Date Range Synced

### Publisher Resorting
To have the Publisher IDM 'C9475CF585664B2887DE543481182A2D' on first position in EventPublisher a special sort is implemented

