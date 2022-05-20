WIP: Describe Behaviour of the ODH Datefilters

## DateFilter

Usually we have the parameters
`startdate`  
`enddate`

### Behaviour of the filter (WIP)

Simple 
`(DB_begindate >= PASSED_startdate AND DB_begindate <= PASSED_enddate) OR (DB_enddate >= PASSED_stardate AND DB_enddate <= PASSED_enddate)`  
In Behaviour (used on EventShort Endpoint)
`(DB_enddate >= PASSED_startdate AND DB_begindate <= PASSED_enddate)`  
News Behaviour (used on Articles Endpoint) 
`(DB_enddate >= PASSED_startdate AND DB_begindate <= PASSED_startdate)`  
Other  
`(DB_begindate >= PASSED_startdate AND DB_enddate <= PASSED_enddate)`  
