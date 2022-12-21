# How to copy a Dashboard from the default space to another

Dashboards cannot be shared across spaces in Kibana so they need to be copied. Best way is to do this via the api

* Find out the Dashboard ID in the URL (UUID)
* Export the Dashboard as json using the api  
`curl -u USER:PASSWORD https://KIBANAURL/api/kibana/dashboards/export?dashboard=DASHBOARDUUID > export.json`
* Import the Dashboard to another space using the api
`curl -H "Content-Type: application/json" -H "kbn-xsrf: true" -u USER:PASSWORD https://KIBANAURL/s/SPACE/api/kibana/dashboards/import --data-binary @export.json`

# How to reduce Index Sizes by Deleting unneded logs

Delete documents from index which matches a query  
`POST /indexname/_delete_by_query?wait_for_completion=false
{
  "query": {
    "match": {
      "field": "value"
    }
  }
}`

creates a task with an ID which can be viewed with
`GET /_tasks/taskid`  

After the deletion the index size remains the same, the documents are marked as deleted.  
Force merge the index. Means deleting all deleted records and reduce index to 1 segment (increases size) or n segments  
`POST /indexname/_forcemerge?max_num_segments=1`


# How to move indices from Instance A to Instance B

Install elastic dump  
`npm install elasticdump`  
Run this commands with all urls and basic auth user/pass   
* Import the mappings  
`elasticdump --input="http://user:pass@Source:port/Sourceindex" --output="http://user:pass@Destination:port/Destinationindex"  --type=mapping`
*  Import the index  
`elasticdump --input="http://user:pass@Source:port/Sourceindex" --output="http://user:pass@Destination:port/Destinationindex"  --type=data`  

# How to implement a hot - warm - cold tier architecture

The tier assignment can be defined in the Index Lifecycle Management (ILM)

## hot - tier = content tier
Primary storage where data is written into the indices
## warm - tier
After 60 days indices are moved to the warm tier
## cold - tier
After 396 days indices are moved to the cold tier
  
`GET /indexname/_settings`  
  
check tier preference "_tier_preference" : "data_cold,data_warm,data_hot"

# Backup Indexes to Amazon S3