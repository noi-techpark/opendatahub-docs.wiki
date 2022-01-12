The complete Accommodation data 
* all properties for Accommodation base data
* rooms from sources LTS and HGV, 
* full Imagegallery with all Images
* Availablity Search funtionality
is only returned when a valid Token with the right permission is passed to ODH.
  
## Accommodation Base data (static information)
The Accommodation Base data is retrieved from LTS TIC Web.  
TIC Web helds also the information which ID the Accommodation has on the HGV System.  
Not every Accommodation is available on the HGV System. At the moment whe have approximately 10.000 Accommodations on the LTS System and 2500 available on the HGV System.  
`"A0RID": "b99e6e565478234782adfsdsfa150b0b"` is the LTS ID  
`"HGVId": "12488",` is the HGV ID  
The Accommodation Base data does **NOT** include any pricing information.  
On Accommodation Base data all rooms that are available are listed in the section AccoRoomInfo with the information where this data comes from  example:   ```jsonAccoRoomInfo: [
{
Id: "30BA97D92CEDF6E641ASDF3E626",
Self: "https://tourism.opendatahub.bz.it/v1/AccommodationRoom/30BA97D92CEDF6E641ASDF3E626",
Source: "lts"
}]```

## Accommodation Room data (static information)
The Accommodation room data is retrieved from LTS TIC Web.  
For each Accommodation that is available on HGV also the room data of Source HGV is added to ODH.  
The room data of an Accommodation between this two sources can differ.  
Rooms from source "hgv" have a static Price information `"PriceFrom": 75` which is helpful to give an indication what the price range is.
Rooms from source "lts" does not have this information.  
To avoid confusion we recommend the strategy: Use rooms from source HGV for each Accommodation available on the HGV System, otherwise use rooms of source LTS.

## Availability Search HGV

An Availability Search on the HGV System produces a Response where all online bookable (Booking Southtyrol) Accommodations are listed. 
All available Accommodations in the requested period on the HGV System are returned and can be booked online.
An availablity search can be done 
The Response includes (with detail:1)
* room prices
* room quantity
* room combinations (if more rooms are requested)
* descriptions
* room images
* valid room combinations

## Availability Search LTS

An Availability Search on the LTS System produces a Response where all available Accommodations on the LTS Systems in the requested period are included.
This means the Accommodation is available on request (Inquiry, or by contacting the Accommodation).
The Response includes (with detail:1)
* room prices
* room quantity
* room combinations (if more rooms are requested)
* descriptions
* valid room combinations
  
**Note**: In difference to HGV Availabilitycheck the LTS Service is NOT returning Room Images  

## How LTS and HGV is syncing information
TIC Web and the HGV System is usually in sync

# FAQ:

### When is an Accommodation available on Booking Suedtirol  
An Accommodation is available on Booking Suedtirol when it has a
* HgvId
* `AccoBookingChannel: [
{
Id: "hgv",
Pos1ID: "2",
BookingId: "12700",
Portalname: "HGV Booking"
}
],
* IsBookable: true
ODH Requests which does this queries at example
https://tourism.opendatahub.bz.it/v1/Accommodation?rawfilter=isnotnull(HgvId)  
https://tourism.opendatahub.bz.it/v1/Accommodation?rawfilter=in(AccoBookingChannel.[*].Portalname,"HGV Booking")  
https://tourism.opendatahub.bz.it/v1/Accommodation?rawfilter=eq(IsBookable,true)

### Does an Accommodation have static prices
The accommodation base information itself has NO prices. 

### The Accommodation has an image on Booking South Tyrol but not on ODH
Syncing issue between ODH and LTS
Syncing issue between LTS and HGV

### I want a list of Accommodations that are not bookable on HGV
This query should do the trick
https://tourism.opendatahub.bz.it/v1/Accommodation?rawfilter=nin(AccoBookingChannel.[*].Portalname,%22HGV%20Booking%22)

### Suedtirol.info shows some room pricing information even when no availablity search is done
The static price information of the HGV Room is shown `"PriceFrom"`
  
### Strategy when to show rooms of which source?
If an accommodation is available on the HGV System we recommend to show the room information from source HGV.

### Problems with different sources room information
At example when an accommodation is not available for the requested period on the HGV System but it is available on request by the LTS Availability check, LTS returns all room information from the LTS System

### How is a the valid room combination calculated