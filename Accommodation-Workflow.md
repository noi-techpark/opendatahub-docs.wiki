The complete Accommodation data (rooms from sources LTS and HGV, Full Imagegallery with all Images, Availablity Search) is only returned when a valid Token with the right permssion is passed to ODH.
  
## Accommodation Base data (static information)
The Accommodation Base data is retrieved from LTS TIC Web.  
TIC Web is also passing the information which ID the Accommodation has on the HGV System. Not every Accommodation is available on the HGV System at the moment whe have approximately 10.000 Accommodations on LTS System and 2500 available on the HGV System.  
`"A0RID": "b99e6e565478234782adfsdsfa150b0b"` is the LTS ID  
`"HGVId": "12488",` is the HGV ID  
The Accommodation Base data does NOT include any pricing information.  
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
To avoid 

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

## Availability Search LTS

An Availability Search on the LTS System produces a Response where all available Accommodations on the LTS Systems in the requested period are included.
This means the Accommodation is available on request.
The Response includes (with detail:1)
* room prices
* room quantity
* room combinations (if more rooms are requested)
* descriptions
(Unfortunately the LTS Service is not returning Room Images)  
An online bookable  

How LTS and HGV Accommodations works together

FAQ:

**When is an Accommodation available on Booking Suedtirol**  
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

**Does an Accommodation have static prices**
The accommodation 

**The Accommodation has an image on Booking South Tyrol but not on ODH**

**I want a list of Accommodations that are not bookable on HGV**

**Suedtirol.info shows some room pricing information even when no availablity search is done**  
The static price information of the HGV Room is shown "PriceFrom"

**Strategy when to show rooms of which source?**

**Problems with different room information**
Accommodation is not available online but on request