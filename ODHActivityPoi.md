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
### ODHActivityPoi - 

`Type, SubType, PoiType` deprecated fields, should not be used.  
`AdditionalPoiInfos.language.MainType, AdditionalPoiInfos.language.MainType and AdditionalPoiInfos.language.SubType` obsolete should not be used  
   
`ODHTags` Tagging, contains ODH categorization   
The Tagging can differ, it is up to the data consumer which Tagging he would use, we recommend to use ODH Tags  
  
`GpsPoints` should be used instead of deprecated `GpsInfo`
   
`AdditionalPoiInfos.language.Categories` useful to display categorization (some Tags are marked ad Categories to display and this Tags will be present here in all languages)  

## Filtering 

**All maintype/subtype Filter "under the hood" are filtering on the assigned Tags.** Every ODHActivityPoi can have multiple Tags association.
The Bitmask is only helpful do shorten the Parameter and allows filtering by certain type combinations.

### ODHActivityPoi

type --> Filters by ODHActivityPoi Maintypes. 
Find all available types on this list [ODHActivityPoi Main Types](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=eq(Type,%27Type%27)) and pass the key / bitmask 
  
subtype --> Additional Filtering by subtype. Only available if filtering by ONE type is active. Find all available keys on this list by passing the maintype key 

### ODHActivityPoi - Activity

On ODHActivityPoi all filters from Activity are available.   
activitytype --> Filters by the LTS categorization.  
Find all available categorizations on this list [LTS Activity Main Types](https://tourism.api.opendatahub.bz.it/v1/ActivityTypes?rawfilter=eq(Type,%27Type%27))  

### ODHActivityPoi - Poi

On ODHActivityPoi all filters from the Poi Endpoint are available.  
poitype --> Filters by the LTS categorization.  
Find all available categorizations on this list [LTS Poi Main Types](https://tourism.api.opendatahub.bz.it/v1/PoiTypes?rawfilter=eq(Type,%27Type%27))  
Simply Pass the Bitmask  
If poitype is passed, the subtype Filter can be used also for the subtypes defined in the list.  
  
Example, we filter on Shops (Bitmask 2) and Subtype Antiques (Bitmask 2) + Flowers (Bitmask 4)
poitype=2  
subtype=6  
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?poitype=2&subtype=6  
same as 
https://tourism.api.opendatahub.bz.it/v1/Poi?poitype=2&subtype=6  

### ODHActivityPoi - Gastronomy

On ODHActivityPoi all filters from Gastronomy are available.  
categorycodefilter --> Filters by the LTS Categories  
dishcodefilter--> Filters by the LTS Dish Codes  
ceremonycodefilter--> Filters by the LTS Ceremony Codes  
facilitycodefilter--> Filters by the LTS Facility Codes  
cuisinecodefilter--> Filters by the LTS Cuisine Codes  

Find all available categorizations for Gastronomies on this list https://tourism.api.opendatahub.bz.it/v1/GastronomyTypes
