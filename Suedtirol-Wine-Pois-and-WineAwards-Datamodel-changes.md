## Suedtirol Wine Pois

Endpoint ODHActivityPoi

### How to filter the Data

* publishedon --> The PublishedOn Filter can be used to retreive all data that are for interest of a data consumer. The Publisher is only added if the data is Active.

### Deprecated fields

This field are deprecated and should not be used since they will be removed in the near future

* OdhActive --> use PublishedOn
* ODHTags --> use TagIds/Tags
* CustomId --> use Mapping
* Type --> use TagIds/Tags
* SubType --> use TagIds/Tags
* PoiType --> use TagIds/Tags
* SmgActive --> use PublishedOn
* SmgTags  --> use TagIds/Tags
* PoiProperty  --> moved to AdditionalProperties.SuedtirolWeinCompanyDataProperties
* PoiServices  --> moved to AdditionalProperties.SuedtirolWeinCompanyDataProperties
* AdditionalPoiInfos --> no more needed

### AdditionalProperties.SuedtirolWeinCompanyDataProperties

All relevant information from PoiProperty and PoiServices is now found in the AdditionalProperties.SuedtirolWeinCompanyDataProperties.
Fields are now in the right format (string, numbers) and Multilanguage fields are stored as Dictionarys

* H1  --> Multilanguage Dictionary string
* H2  --> Multilanguage Dictionary string
* Quote  --> Multilanguage Dictionary string
* Wines
* IsWinery --> boolean
* HasVisits --> boolean
* HasBiowine --> boolean
* IsAnteprima --> boolean
* QuoteAuthor  --> Multilanguage Dictionary string
* IsVinumHotel --> boolean
* IsWineSummit --> boolean
* HasOnlineshop --> boolean
* HasOvernights --> boolean
* IsWineStories --> boolean
* OnlineShopurl  --> Multilanguage Dictionary string
* CompanyHoliday
* HasDirectSales --> boolean
* SocialsTwitter  --> Multilanguage Dictionary string
* SocialsYoutube  --> Multilanguage Dictionary string
* SocialsFacebook  --> Multilanguage Dictionary string
* SocialsLinkedIn  --> Multilanguage Dictionary string
* SocialsInstagram  --> Multilanguage Dictionary string
* SocialsPinterest  --> Multilanguage Dictionary string
* SocialsTiktok  --> Multilanguage Dictionary string
* HasAccommodation --> boolean
* IsSkyalpsPartner --> boolean
* DeliveryServiceUrl  --> Multilanguage Dictionary string
* HasDeliveryservice --> boolean
* OpeningtimesGuides
* OpeningtimesWineshop
* H1SparklingWineproducer
* H2SparklingWineproducer
* OpeningtimesGastronomie
* ImageSparklingWineproducer
* IsSparklingWineassociation --> boolean
* DescriptionSparklingWineproducer


## Suedtirol Wine WineAwards

Endpoint WineAward

