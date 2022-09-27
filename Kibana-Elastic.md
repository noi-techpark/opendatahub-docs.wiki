# How to copy a Dashboard from the default space to another

Dashboards cannot be shared across spaces in Kibana so they need to be copied. Best way is to do this via the api

* Find out the Dashboard ID in the URL (UUID)
* Export the Dashboard as json using the api  
`curl -u USER:PASSWORD https://KIBANAURL/api/kibana/dashboards/export?dashboard=DASHBOARDUUID > export.json`
* Import the Dashboard to another space using the api
`curl -H "Content-Type: application/json" -H "kbn-xsrf: true" -u USER:PASSWORD https://KIBANAURL/s/SPACE/api/kibana/dashboards/import --data-binary @export.json`
