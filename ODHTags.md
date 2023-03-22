Most of ODH Data has an array where all Tags are stored:  
`
"ODHTags": [
{
"Id": "bikeguides",
"Self": "https://tourism.api.opendatahub.bz.it/v1/ODHTag/bikeguides"
}
]
`

It iss possible to filter on this Tags with the **odhtagfilter**  

## Get all available ODHTags

Retrieve all Tags
`https://tourism.api.opendatahub.bz.it/v1/ODHTag`

Retrieve all Tags for a certain datatype (accommodation, activity, poi, odhactivitypoi, package, gastronomy, event, article, common .. etc..)  
-available for the datatype ODH activity & poi  
`https://tourism.api.opendatahub.bz.it/v1/ODHTag?validforentity=odhactivitypoi`

It is also possible to use the fields filter to get only the information that is for interest  
example:  
If you want to only select what is for interest in this call use the fields filter (Here only the Id and the Tagname in de is retrieved)  
`https://tourism.api.opendatahub.bz.it/v1/ODHTag?validforentity=odhactivitypoi&fields=Id,TagName.de`

## Use the ODHTag Ids to filter the Endpoints

Then use the Id of the Tags to filter with

Simply pass the Tag Id to the `odhtagfilter`  
Example on the ODHActivityPoi Endpoint:  
`https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?odhtagfilter=bikeguides`
Use more tags  
`https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi?odhtagfilter=bikeguides,brennereien`
The filter allows only to filter on more tags with an OR conjunction

