# Accommodation Workflow

The complete Accommodation data (rooms from sources LTS and HGV, Full Imagegallery with all Images) is only returned when a valid Token is passed to ODH.
  
## Accommodation Base data (static information)
The Accommodation Base data is retrieved from LTS TIC Web.  
TIC Web is also passing the information which ID the Accommodation has on the HGV System. Not every Accommodation is available on the HGV System at the moment whe have approximately 10.000 Accommodations on LTS System and 2500 available on the HGV System.
`"A0RID": "b99e6e565478234782adfsdsfa150b0b"` is the LTS ID  
`"HGVId": "12488",` is the HGV ID  
The Accommodation Base data does NOT include any pricing information.

## Accommodation Room data (static information)
The Accommodation Base data is retrieved from LTS TIC Web.
For each Accommodation that is available on HGV also the room data of Source HGV is added to ODH.



## Availability Search HGV

## Availability Search LTS

How LTS and HGV Accommodations works together

FAQ:

When is an Accommodation available on Booking Suedtirol

Does an Accommodation have static prices?

The Accommodation has an image on Booking South Tyrol but not on ODH

I want a list of Accommodations that are not bookable on HGV.

Suedtirol.info shows some room pricing information even when no availablity search is done