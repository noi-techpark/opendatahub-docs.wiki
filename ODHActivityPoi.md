# How to use the ODHActivityPoi Endpoint

ODHActivityPoi contains data from different data Providers (LTS, Siag, IDM, Suedtirol Wine, etc...).  

The source is identified by the field
```javascript
_Meta: {
    Id: "xxxxxxx",
    Source: "idm",
    ....
}
```
### ODHActivityPoi - important infos about fields

Deprecated fields:  
`Type, SubType, PoiType` deprecated, should not be used.  
`AdditionalPoiInfos.language.MainType, AdditionalPoiInfos.language.SubType and AdditionalPoiInfos.language.PoiType` deprecated should not be used  
`GpsInfo` is deprecated use `GpsPoints`  
`Source` is deprecated use `_Meta.Source`  
`AreaId `is deprecated use `AreaIds`  
`SmgTags `is deprecated use `ODHTags`  
`SmgActive` is deprecated use `PublishedOn`  

Instead of using the deprecated "Types" we strongly recommend to rely on the multiple categorization defined by Tagging:  

`ODHTags` Categorization of the ODHActivityPoi  
`AdditionalPoiInfos.[language].Categories` Categorization to show (some Tags are marked as Categories to display and this Tags will be present here in all languages)  
   
## Filtering 

**Bitmask Type Filters**:  
_type_  
_subtype_  
_level3type_  

All type/subtype/level3type/(activitytype/poitype) Filter **"under the hood"** are filtering on the assigned Tags. This works because **The ODHActivityPoiTypes/ActivityType/PoiType id/key and the ODHTag id are identical**.  
Every ODHActivityPoi can have multiple Tags association. 
The Bitmask is only helpful to shorten the Parameter and allows filtering by certain type combinations. The type/activitytype/poitype/subtype/level3type filter is here for compatibility reasons. All can be done also with the filters for odhtags. We strongly recommend to use the odhtagfilters.

**Tagging Filters**:  
_odhtagfilter_       Multiple Tag ids allowed, separated by "," OR conjunction  
_odhtagfilter_and_   Multiple Tag ids allowed, separated by "," AND conjunction
  
Can be used together. 

### ODHActivityPoi Bitmask Type Filters

type --> Filters by ODHActivityPoi main types. 
Find all available types on this list [ODHActivityPoi Main Types](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=eq(Type,"Type")) and pass the bitmask 
  
subtype --> Additional Filtering by subtype. Only available if filtering by ONE type is active. Find all available keys on this list by passing the maintype key.  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,"SubType"),eq(Parent,"TYPEKEY"))  
  
Example:  
All SubTypes from Type: Wellness Entspannung
[ODHActivityPoi Subtype - Wellness Entspannung](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,"SubType"),eq(Parent,"Wellness%20Entspannung")))  
  
level3type  --> Additional Filtering by level 3 type. Only available if filtering by ONE type and ONE subtype is active. Find all available keys on this list by passing by passing the subtypekey.  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,"PoiType"),eq(Parent,"SUBTYPEKEY"))
  
Example:  
All Level 3 Types from Subtype Wandern
[ODHActivityPoi Level 3 Type - Wandern](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,"PoiType"),eq(Parent,"Wandern")))

## Filtering Examples:

### Using type / subtype / level3type filters
 
_I want to filter on all ODHActivityPois of Type "Winter"_  
Using the ODHActivityPoiTypes Main Types Bitmask:  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?type=2
  
_I want to filter on all ODHActivityPois of Type "Winter" or "Sommer"_  
Using the ODHActivityPoiTypes Main Types Bitmask (adding values 2 + 4 = 6):  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?type=6
  
_I want to filter on all ODHActivityPois of Type "Winter" and Subtype "Snowparks"_  
Using the ODHActivityPoiTypes Main Types Bitmask 2 and Subtype Bitmask 128:  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?type=2&subtype=128
  
_I want to filter on all ODHActivityPois of Type "Winter" and Subtype "Snowparks" or "Eislaufen"_  
Using the ODHActivityPoiTypes Main Types Bitmask 2 and Subtype Bitmasks 4 + 128 = 132:  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?type=2&subtype=132
  
_I want to filter on all ODHActivityPois of Type "Sommer" and Subtype "Wandern" and Level3type "Waalwege"_  
Using the ODHActivityPoiTypes Main Types Bitmask 4 and Subtype Bitmask 1 and level3type = 8:  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?type=4&subtype=1&level3type=8
  
### Using odhtag / odhtagand filters

Still look on the Type Lists and simply pass the id/key of the type to the odhtagfilters.  
  
_I want to filter on all ODHActivityPois of Type "Winter"_  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?odhtagfilter=winter
  
_I want to filter on all ODHActivityPois of Type "Winter" or "Sommer"_  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?odhtagfilter=winter,sommer
  
_I want to filter on all ODHActivityPois of Type "Winter" and Subtype "Snowparks"_  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?odhtagfilter_and=winter,snowparks
  
_I want to filter on all ODHActivityPois of Type "Winter" and Subtype "Snowparks" or "Eislaufen"_  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?odhtagfilter_and=winter&odhtagfilter=snowparks,eislaufen
  
_I want to filter on all ODHActivityPois of Type "Sommer" and Subtype "Wandern" and Level3type "Waalwege"_  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?odhtagfilter_and=sommer,wandern,waalwege
  
### ODHActivityPoi - Additional Filters (Legacy, here for Compatibility reasons see [Endpoint Migration Guide](https://github.com/noi-techpark/odh-docs/wiki/Endpoint-Migration-Guide))

LTS Activities
activitytype --> Filters by the LTS Activity categorization.   
Find all available categorizations on this list [LTS Activity Types](https://tourism.api.opendatahub.bz.it/v1/ActivityTypes)  
(Filters works like the ODHActivityPoi Bitmask Type Filters explained above)

LTS Pois
poitype --> Filters by the LTS categorization.  
Find all available categorizations on this list [LTS Poi Main Types](https://tourism.api.opendatahub.bz.it/v1/PoiTypes)   
(Filters works like the ODHActivityPoi Bitmask Type Filters explained above)

LTS Gastronomies
categorycodefilter --> Filters by the LTS Categories  
dishcodefilter--> Filters by the LTS Dish Codes  
ceremonycodefilter--> Filters by the LTS Ceremony Codes  
facilitycodefilter--> Filters by the LTS Facility Codes  
cuisinecodefilter--> Filters by the LTS Cuisine Codes  

Find all available categorizations for LTS Gastronomies on this list [GastronomyTypes](https://tourism.api.opendatahub.bz.it/v1/GastronomyTypes)
