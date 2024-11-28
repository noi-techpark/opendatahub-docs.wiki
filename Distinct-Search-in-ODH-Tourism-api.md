# Endpoint:
https://api.tourism.testingmachine.eu/v1/Distinct (currently available on the Test instance, slow due to the DB on testing with little ressources)

# Parameters

## Required parameter
- `fields` --> (String) Pass one or more fields. The standard notation is used here [Common parameters, fields, language, searchfilter, excludenulloremptyvalues, updatefrom](https://github.com/noi-techpark/odh-docs/wiki/Common-parameters%2C-fields%2C-language%2C-searchfilter%2C-removenullvalues%2C-updatefrom#fields)]
- `odhtype` --> (String) Pass the odhtype/type where the search should be  done, the odhtypes are visible on https://tourism.api.opendatahub.bz.it/v1/MetaData or in the `_Meta` Property of each Object by the Property `Type`. 
```
"_Meta": {
"Id": "5CEA544EE3463...",
"Type": "accommodation",   -->Type
"Source": "noi",
"LastUpdate": "2024-03-06T16:45:06.2251485+00:00",
},
```
A valid odhtype should be passed otherwise the api returns an Error. 

Known Generic ODH parameters:

- `fields` --> (String) odh fieldsfilter Dinstict over this selected fields
- `rawfilter` --> (String) odh rawfilter
- `rawsort` --> (String) odh rawsort, the only constraint here is that we have to sort on selected fields
- `excludenulloremptyvalues` --> (Boolean) remove empty and null values from output default: false

## Examples

using on a simple string field  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=webcam&fields=Source  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=webcam&fields=_Meta.Source  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=odhactivitypoi&fields=Source
  
using on arrays  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=webcam&fields=PublishedOn.[*]  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=odhactivitypoi&fields=HasLanguage.[*]
  
using on arrays of objects (with array fields only one field is allowed)
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=odhactivitypoi&fields=Tags.[*].Id

Multiple Distinct fields (only with non-array fields)
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=webcam&fields=Source,OdhActive  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=odhactivitypoi&fields=Type,Source

Sorting  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=webcam&fields=Source&rawsort=Source  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=webcam&fields=Source&rawsort=-Source  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=odhactivitypoi&fields=Tags.[*].Id&rawsort=Tags.[*].Id

Multiple Sorting  
https://api.tourism.testingmachine.eu/v1/Distinct?odhtype=odhactivitypoi&fields=Source,SyncSourceInterface&rawsort=Source,-SyncSourceInterface  

result
```json
[
{
"PublishedOn.[*]": "idm-marketplace"
},
{
"PublishedOn.[*]": "suedtirol.info"
}
]
```

paged result
By adding pagenumber=1  the result is available paged and wrapped into the standard Result object.

```json
{
"TotalResults": 2,
"TotalPages": 1,
"CurrentPage": 1,
"PreviousPage": null,
"NextPage": null,
"Seed": null,
"Items": [
{
"PublishedOn.[*]": "idm-marketplace"
},
{
"PublishedOn.[*]": "suedtirol.info"
}
]
}
```


## Get As Array Parameter

By Adding the parameter `getasarray=true` the result is added into an Array without fieldnames.  
Example Response
```json
[
"noicommunitycategory",
"eventlocation",
"cuisinecodes",
"idmredactionalcategory",
"ltscategory",
"eventtopic",
"seattype",
"technologyfields",
"dishcodes",
"customtagging",
"categorycodes",
]
```
