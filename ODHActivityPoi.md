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

`Type, SubType, PoiType` deprecated, should not be used.  
`AdditionalPoiInfos.language.MainType, AdditionalPoiInfos.language.MainType and AdditionalPoiInfos.language.SubType` deprecated should not be used  


Instead we strongly recommend to rely on the multiple categorization defined by Tagging:  

`ODHTags` Categorization of the ODHActivityPoi  
`AdditionalPoiInfos.[language].Categories` Categorization to show (some Tags are marked ad Categories to display and this Tags will be present here in all languages)  

GpsInfo
  
`GpsPoints` should be used instead of deprecated `GpsInfo`
   
## Filtering 

type  
activitytype  
poitype  
subtype  
level3type  

odhtagfilter

**All type/subtype/level3type Filter "under the hood" are filtering on the assigned Tags.** Every ODHActivityPoi can have multiple Tags association.
The Bitmask is only helpful do shorten the Parameter and allows filtering by certain type combinations.

### ODHActivityPoi

type --> Filters by ODHActivityPoi Maintypes. 
Find all available types on this list [ODHActivityPoi Main Types](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=eq(Type,"Type")) and pass the key / bitmask 
  
subtype --> Additional Filtering by subtype. Only available if filtering by ONE type is active. Find all available keys on this list by passing the maintype key  https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,"SubType"),eq(Parent,"TYPEKEY"))  

[ODHActivityPoi - Kultur Sehenswürdigkeiten](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,%27SubType%27),eq(Parent,%27Kultur%20Sehensw%C3%BCrdigkeiten%27)))  
[ODHActivityPoi - Wellness Entspannung](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,%27SubType%27),eq(Parent,%27Wellness%20Entspannung%27)))  
[ODHActivityPoi - Essen Trinken](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,%27SubType%27),eq(Parent,%27Essen%20Trinken%27)))  
[ODHActivityPoi - Sommer](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,%27SubType%27),eq(Parent,%27Sommer%27)))  
[ODHActivityPoi - Winter](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,%27SubType%27),eq(Parent,%27Winter%27)))  
[ODHActivityPoi - Anderes](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,%27SubType%27),eq(Parent,%27Anderes%27)))  
[ODHActivityPoi - Mobilität](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,%27SubType%27),eq(Parent,%27Mobilität%27)))  
[ODHActivityPoi - Geschäfte und Dienstleister](https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,%27SubType%27),eq(Parent,%27Geschäfte und Dienstleister%27)))  

level3type  --> Additional Filtering by level 3 type. Only available if filtering by ONE type and ONE subtype is active. Find all available keys on this list by passing by passing the subtypekey. https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,"PoiType"),eq(Parent,"SUBTYPEKEY"))
  
Example:  
All Level 3 Types from Subtype Wandern
https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoiTypes?rawfilter=and(eq(Type,"PoiType"),eq(Parent,"Wandern"))

Filtering Example:

I want to filter on all ODHActivityPois of Type 


### Filters for Compatibility

activitytype --> Filters by the LTS Activity categorization.   
Find all available categorizations on this list [LTS Activity Main Types](https://tourism.api.opendatahub.bz.it/v1/ActivityTypes?rawfilter=eq(Type,%27Type%27))  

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
