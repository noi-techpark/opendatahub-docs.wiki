# Overview
This wiki section contains suggestions for query tweaking, API usage and some specific information on datasets. 

It is considered as an additional information source to the main documentation on [[https://docs.opendatahub.com/en/latest/datasets.html#datasets-in-the-tourism-domain]].

Information about specific Logic or Parameters used in the Content API can be found here:
[[Tourism Logic & Parameter]]

## Usage information
* [[How do I get an authorization token for API?]]  
  All Infos about getting more data from Open data Hub if i have valid credentials

* [[How is the Token handled by the Open Data Hub Content Api?]]  
  How Open Data Hub responds to expired/invalid tokens

* [[Which license has the dataset?]]  
  Where is the License Information in the data structure

* [[Dataset Type]]  
  What is the Dataset Type in the Content api

* [[Common Structures]]  
  Common structures (_Meta, LicenseInfo ...) all datasets offers

* [[Common parameters, fields, language, searchfilter, removenullvalues, updatefrom]]  
  How to use the custom filtering/sorting Open Data Hub Content api offers

* [[Using rawfilter and rawsort on the Open Data Hub Content Api]]  
  How to use the custom filtering/sorting Open Data Hub Content api offers

* [[Using tagfilter on the Open Data Hub Content Api]]  
  How to use the tagfilter Open Data Hub Content api offers

* [[The seed parameter]]  
  How to use the seed parameter for random sorting

* [[Search over all Entities in Open Data Hub Content api]]  
  How to use the api to find data over all different Open Data Hub datatypes

* [[Distinct Search in Open Data Hub Content api]]  
  How to use the Distinct aggregation search

* [[Deprecated Api in Open Data Hub Content api]]  
  How to use the Deprecated api

* [[Geoshapes Api and Geo Converter]]  
  How to use Geo Shapes Api and the Geo Converter

* [[Geosorting and Locationfilter usage]]  
  How to use Geosorting and Location Filter on Open Data Hub Content api

* [[Location Endpoint]]  
  How to use the Location Endpoint to populate Location Filter

* [[Using datefilters on the Tourism Api]]  
  How to use the date filters Open Data Hub Content api offers

* [[Export data to csv format]]  
  How to export json data into csv

* [[Getting Data as JsonLD / schema.org]]  
  How to get Data in in modelled in schema.org Format as JsonLD

* [[Push data to Publisher]]  
  How to Push multiple data to a specific Publisher

* [[Http Referer]]  
  How, and why a HTTP Referer Header should be passed in each Open Data Hub Call

* [[Api Quota]]  
  How does Open Data Hub Api Rate Limiting Works

* [[Open Data Hub Imageresizer]]  
  How does Open Data Hub ImageResizer works

* [[How a bitmask filter works]]  
  How to deal with a bitmask filter

## Dataset specific information 

* [[Get all datasets]] <br>
  Get all available Tourism Datasets at the Open Data Hub Content API startingpoint  

### Deprecated Endpoints and fields

* [[Deprecated Endpoints and fields]]  
  Overview of all Deprecated Endpoints and Fields

### Common Structures

* [[Operationschedule Format]] <br>
  How are openingtimes stored on Open Data Hub Content Api

* ODHTags <br>
  - [[ODHTags (Deprecated)]] How can i filter Data by ODHTags (Deprecated)
  - [[Tags]] How can i filter Data by Tags
  - [[Tags Migration Guide]] Differences between the Deprecated ODHTags Endpoint and the new Tag Endpoint


### Accommodation
* [[Accommodation Workflow]] <br>
  Informations about the Accommodation base data, room data, availablity search etc..

### ODHActivityPoi
* [[ODHActivityPoi]] <br>
  Informations about how to use the ODHActivityPoi endpoint, how filters should be used etc..

### DataModel Changes

* [[Generic Datamodel changes]] <br>
  Generic Changes in the Datamodel, Deprecated fields

* [[Events Datamodel changes]] <br>
  Changes in the Event Datamodel by using the new LTS Interface

* [[ODHActivityPoi Datamodel changes]] <br>
  Changes in the ODHActivityPoi Datamodel

* [[Accommodation Datamodel changes]] <br>
  Changes in the Accommodation Datamodel

* [[Suedtirol Wine Pois and WineAwards Datamodel changes]] <br>
  Changes in the Suedtirol Wine Pois and WineAwards Datamodel



### Migration Guides

* [[Endpoint Migration Guide]] <br>
  Use ODHActivityPoi Endpoint instead of the legacy Activity, Poi, Gastronomy Endpoints

* [[EventShort to Event Migration guide]] <br>
  The obsolete Endpoint EventShort will be integrated into the Event Endpoint, full migration guide here

* [[Migration-Status-and-where-the-Data-can-be-edited]] <br>
  Migration status

### Inserting Data with the Databrowser

* [[How to insert Events]] <br>
  Use the Databrowser to manually insert Events



## Frequently asked questions

* [[I get CORS errors by using the open data hub api]]  

* [[How a Postgres dump can be imported in my local Database]]  
 
* [[How to get a Image from a http url as https content|FAQ How to get a Image from a http url as https content]]  

* [[Availability and License of images|FAQ Availability and License of images]]  

* [[What caused no data availability with source “trevi”|FAQ What caused no data availability with source “trevi”]]  

* [[WeatherCode. Enumeration of weather scenarios|FAQ WeatherCode. Enumeration of weather scenarios]]  

* [[Can a data record in the Open Data Hub be sorted?|FAQ Can a data record in the Open Data Hub be sorted?]]  

* [[Prefix of IDs (Examples: GASTRO, smgpoi)|FAQ Prefix of IDs (Examples: GASTRO, smgpoi)]]  

* [[When are venues active?|FAQ When are venues active?]]  

* [[What is the total count of lodging structures?|FAQ What is the total count of lodging structures?]]  

* [[Can company details be shared with third parties?|FAQ Can company details be shared with third parties?]]  

* [[How is WineAward related content created?|FAQ How is WineAward related content created?]]  

* [[Where and how are new smgtag/odhtags created?|FAQ Where and how are new smgtag/odhtags created?]]  

* [[Who can modify Badges?|FAQ Who can modify Badges?]]  

* [[How do Activities and Pois sync between TIC Web and Open Data Hub?|FAQ How do Activities and Pois sync between TIC Web and Open Data Hub?]]  #

* [[Total count of lodging structures]] How total count of lodging structures from LTS is composed