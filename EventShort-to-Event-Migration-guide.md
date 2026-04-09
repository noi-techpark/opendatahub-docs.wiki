<!--
SPDX-FileCopyrightText: NOI Techpark <digital@noi.bz.it>

SPDX-License-Identifier: CC0-1.0
-->

# Mitigation Guide 

The goal was to kill the 'EventShort' endpoint and let everything depend on the 'Event' endpoint. To allow this it was necessar to adapt the APIs of 'EventShort' to the APIs of 'Event'.

## Fiels

'Event' and 'EventShort' have different structures with different field names. To reuse the existing structure it was necessari to adapt the code to the new field names.

#### <b>Event start date</b>
Old field
```
RoomStartDate
```
New field :
```
EventDate.FromUTC
```

#### <b>Event end date</b>
Old field
```
RoomEndDate
```
New field :
```
EventDate.ToUTC
```

#### <b>subTitle</b>
Old field
```
Subtitle
```
New field :
```
EventDate.EventDateAdditionalInfo.en.Description
```

#### <b>companyName</b>
Old field
```
CompanyName
```
New field :
```
OrganizerInfos.en.CompanyName
```

#### <b>webAddress</b>
Old field
```
EventWebAddress
```
New field :
```
contactinfo.en.Url
```

#### <b>Room</b>

In the "Event" endpoint the id of the room is stored as an alfanumeric string. Through an http request to the Venues collector it is possible to find the name of the room corrisponding to the id.

Old field
```
SpaceDesc
```
New field :
```
EventData.VenueRoomDetailsIds
```

## Query parameters
The 'Event' endpoint has also different query parameters. Parameters changed : 

#### <b>Location </b>
Old field
```
eventlocation
```
New field :
```
tagfilter
```

#### <b>Start date</b>
Old field
```
startdate
```
New field :
```
begindate
```

#### <b>Sorting</b>
Old field
```
sortorder
```
New field :
```
sort
```

#### <b>Fields addes</b>

```
["active", "true"],
["optimizedates", "true"],
["denormalize", "true"],
```

## API

#### <b>Base</b>
To retrieve the current events a request is sent to the endoint : 
```
"https://tourism.api.opendatahub.testingmachine.eu/v1/Event?"
```

#### <b>Venues</b>
To obtain the room name of an event it will be sent a request to the endoint : 
```
"https://tourism.api.opendatahub.testingmachine.eu/v1/Venue?"
```
It ensures that the name of a room can be retrieved dynamically