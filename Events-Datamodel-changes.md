## Removed Fields

Some fields where removed, which are not used anymore

* `Pdf` not used and needed anymore
* `Ranc` not used anymore, the Ranc info is Stored in the Publisher
* `PayMet` not used anymore
* `Type` not used anymore
* `GrpEvent` not used anymore
* `EventDate.[].GpsEast` not used anymore
* `EventDate.[].GpsNorth` not used anymore
* `EventPrices` use EventVariants
* `EventBenefit` not used anymore
* `EventCrossSelling`
* `EventDescAdditional`
* `EventOperationScheduleOverview`

## Deprecated Fields

Deprecated fields are there for Compatibility reasons will be removed after a certain period

* EventCalculatedDay
* EventPrice
* ODHTags
* OdhActive
* `EventBooking` the properties `BookableTo, BookableFrom, AccommodationAssignment` are not provided anymore, the Booking Urls can be found in EventUrls (type _bookingUrl_) 

## New Fields

* `EventUrls` Includes BookingUrls (type _bookingUrl_), Includes UrlAlias(type _urlAlias_), Includes Urls (type _urls_)
* `EventAdditionalInfos.language.WhatToBring`
* `EventAdditionalInfos.language.MeetingPoint`
* `EventAdditionalInfos.language.Registration`
* `EventAdditionalInfos.language.Location`
* `EventAdditionalInfos.language.ServiceDescription`
* `EventAdditionalInfos.language.CancellationModality`
* `EventProperty`
* `EventVariants`
* `EventVariants`
* `EventVariants`

## Changes



## Special Logic

### Publisher Resorting
To have the Publisher IDM ''

