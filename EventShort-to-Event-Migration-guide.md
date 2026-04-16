<!--
SPDX-FileCopyrightText: NOI Techpark <digital@noi.bz.it>

SPDX-License-Identifier: CC0-1.0
-->

# Migration Guide 

The objective is to migrate the responsibilities of the *EventShort* endpoint to the *Event* endpoint, ensuring that all services depend exclusively on the latter. To enable this transition, it was necessary to align and adapt the *EventShort* APIs to make them fully compatible with the *Event* APIs.

In the *EventShort* endpoint, events can contain multiple values for the *RoomBooked* field. This allows a single event to take place in different rooms on different dates. 
The web component would retrieve an event from the *EventShort* endpoint and, for each *RoomBooked* value, create a record which was then displayed. This resulted in multiple records being displayed for the same event.
To avoid this, HTTP requests were made to the *EventShort/GetbyRoomBooked* endpoint, which created the various records separately so that, with the correct query parameters, it returned only one record, which was then displayed correctly.

In the *Event* endpoint we have the same situation. Intead of multiple *RoomBooked* entries, there are multiple *EventDate*. To obtain only the required record, the query parameter `denormalize` was added.
When the query parameter `denormalize=true` is used, an Event with multiple *EventDates* is taken, and one Event is created for each *EventDate* record.
The data model remains the same, except that only one record is present in *EventDates*.
The web component uses only the record filtered by the query parameters.
The concept applied through  `denormalize` can be extended  to any array-based structure, thus offering greater portability.

## Fields

The *Event* and *EventShort* entities have different data structures and use different field names. In order to reuse the existing structure, it was necessary to update the code to accommodate the new field names.

| Old Field| New Field |
|-------------------------|----------|
| `RoomStartDate` | `EventDate.FromUTC` |
| `RoomEndDate` | `EventDate.ToUTC` |
| `Subtitle` | `EventDate.EventDateAdditionalInfo.en.Description` |
| `EventWebAddress` | `contactinfo.en.Url` |
| `SpaceDesc` | `EventData.VenueRoomDetailsIds` |

#### <b>Room</b>

In the *Event* endpoint, the room ID is stored as an alphanumeric string. By sending an HTTP request to the *Venues* collector, it is possible to retrieve the room name corresponding to that ID.

## Query parameters
The Event endpoint also introduces different query parameters. The parameters that have changed are:

| Old Field | New Field | Type |
|-------------------------|----------|----------|
| `eventlocation` | `tagfilter` | `string` : `eventlocation:xxx`  |
| `startdate` | `begindate` | `timestamp` |
| `sortorder` | `sort` | `string` |
| `-` | `active` | `boolean` |
| `-` | `optimizedates` | `boolean` |
| `-` | `denormalize` | `boolean` |

## API

#### <b>Base</b>
To retrieve the current events, a request is sent to the endoint : 
```
"https://tourism.api.opendatahub.com/v1/Event?"
```

#### <b>Venues</b>
To obtain the room name of an event, a request is sent to the endpoint: : 
```
"https://tourism.api.opendatahub.com/v1/Venue?"
```
This ensures that the room name can be retrieved dynamically