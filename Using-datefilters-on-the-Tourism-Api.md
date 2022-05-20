WIP: Describe Behaviour of the ODH Datefilters

## DateFilter

Usually we have the parameters
`startdate`  
`enddate`

### Behaviour of the filter (WIP)

Simple   
all events that begins after or equal the passed startdate and ends before or equal the passed enddate  
`(DB_begindate >= PASSED_startdate AND DB_begindate <= PASSED_enddate) OR (DB_enddate >= PASSED_startdate AND DB_enddate <= PASSED_enddate)`  

In Behaviour (used on EventShort Endpoint)  
all events that ends after the startdate and begins before enddate (All events that practically are ongoing in the passed range)
`(DB_enddate >= PASSED_startdate AND DB_begindate <= PASSED_enddate)`  

Other  
`(DB_begindate >= PASSED_startdate AND DB_enddate <= PASSED_enddate)`  
