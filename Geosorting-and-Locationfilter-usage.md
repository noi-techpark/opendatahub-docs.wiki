# Filtering ODH by Location

## Geosorting Functionality

`latitude`: GeoFilter Latitude Format ex. '46.624975'  
`latitude`: GeoFilter Longitude Format ex. '11.369909'  
`radius`: Radius to Search in Meters. Only Object withhin the given point and radius are returned and sorted by distance. 

example call  #
https://tourism.opendatahub.bz.it/v1/ODHActivityPoi?latitude=46.624975&longitude=11.369909&radius=2000

Note: An active geofilter overwrites a rawsort Parameter

## Location Filter locfilter

Get all available locations  

https://tourism.opendatahub.bz.it/v1/Location?showall=true

Use `typ`+ `id` and pass as `locfilter` 

example call  
Get all ODHActivityPois in Tourismarea Ritten
https://tourism.opendatahub.bz.it/v1/ODHActivityPoi?locfilter=tvs522822D451CA11D18F1400A02427D15E

## Area Filter ODHActivity Poi 

Special Case on ODHActivityPoi it is also possible to filter on areas and skiareas

