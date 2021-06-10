# Endpoints:
https://tourism.api.opendatahub.bz.it/v1/Filter  
https://tourism.api.opendatahub.bz.it/v1/Find

# Parameters

## Required parameter
term  --> (String) Search Term  
language --> (String) de,it,en ... by default en is searched  

## Optional parameters
odhtype --> (String) Pass the odhtypes where the search is done, the odhtypes are visible on https://tourism.api.opendatahub.bz.it/v1/ Simply comma separate the desired odhtype where the search should be done  
searchbasetext --> (Boolean) The Base Text is also searched in addition to the Title Text. This slows done significantly the performance  
filteronfields --> (String) Comma separated, pass custom fields where the search should be done at example "ContactInfos.en.CompanyName"  
limitto --> (Number) By default search results are limited to 5 results per searched entity, can be increased here  

Known Generic ODH parameters:

fields --> (String) odh fieldsfilter Display other fields in the search result
rawfilter --> (String) odh rawfilter
rawsort --> (String) odh rawsort
removenullvalues --> (Boolean) remove null values from output default: false

## Explanation

The search is done by default over the odh entities
-accommodation
-odhactivitypoi
-event
-region
-skiarea
-tourismassociation
-webcam
-venue

By Default, the "Title" field of each Entity is searched. The Title fields can differ at example an Accommodation has Title field in "AccoDetail.en.Name", an ODHActivityPoi has the field "Detail.de.Title"

Response:
The response shows an overview of totalresults, and results per searched entity
As search results: the Id, the Type, the Title field and a Link to the relative Data
 are shown

example

`{`
`totalResults: 15,`
`detailedResults: {`
`accommodation: 1,`
`odhactivitypoi: 5,`
`event: 5,`
`region: 1,`
`skiarea: 0,`
`tourismassociation: 0,`
`webcam: 3,`
`venue: 0`
`},`
`Items: [`
`{`
`Id: "AF3EA703C8563631497597C0ADAF75B6",`
`AccoDetail.en.Name: "Appartement Drei Zinnen/Three Peaks",`
`_Meta.Type: "accommodation",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/Accommodation/AF3EA703C8563631497597C0ADAF75B6"`
`},`
`{`
`Id: "smgpoi4da19b2b1328127fc062fb79f6f435a5",`
`Detail.en.Title: "11 Toblach/Dobbiaco: Round View of the Three Peaks/Landro",`
`_Meta.Type: "odhactivitypoi",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi/smgpoi4da19b2b1328127fc062fb79f6f435a5"`
`},`
`{`
`Id: "smgpoi142dbfabb10ac7226c435ce85a38694e",`
`Detail.en.Title: "2 peaks in one day – Windspitz and Mittager",`
`_Meta.Type: "odhactivitypoi",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi/smgpoi142dbfabb10ac7226c435ce85a38694e"`
`},`
`{`
`Id: "smgpoia925543d5b7ddf792bcd6cee24ea5092",`
`Detail.en.Title: "4 Peaks Alta Badia",`
`_Meta.Type: "odhactivitypoi",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi/smgpoia925543d5b7ddf792bcd6cee24ea5092"`
`},`
`{`
`Id: "smgpoiec73e28e771a21c431a7f8b5b931007e",`
`Detail.en.Title: "Aglsspitz peak",`
`_Meta.Type: "odhactivitypoi",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi/smgpoiec73e28e771a21c431a7f8b5b931007e"`
`},`
`{`
`Id: "smgpoi77721c54a31bf95aa9be480a62073c14",`
`Detail.en.Title: "Am Joch peak in Terenten",`
`_Meta.Type: "odhactivitypoi",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi/smgpoi77721c54a31bf95aa9be480a62073c14"`
`},`
`{`
`Id: "0CE668469A1445A58A658607B9D6C92E",`
`Detail.en.Title: "11-peaks-tour",`
`_Meta.Type: "event",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/Event/0CE668469A1445A58A658607B9D6C92E"`
`},`
`{`
`Id: "A38AFFC5D8F34DF69F083A4190E1BC16",`
`Detail.en.Title: "Three peaks Plose tour - Panoramic Tour of the Dolomites",`
`_Meta.Type: "event",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/Event/A38AFFC5D8F34DF69F083A4190E1BC16"`
`},`
`{`
`Id: "A7D33466ED1F4333A1FB930B90650018",`
`Detail.en.Title: "ahrntalaktiv | Glacier Tour onto Magerstein Peak (3,273 m)",`
`_Meta.Type: "event",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/Event/A7D33466ED1F4333A1FB930B90650018"`
`},`
`{`
`Id: "7B9A7942DD9B485C9C0938705DEA33F5",`
`Detail.en.Title: "Alpine Peak Hike",`
`_Meta.Type: "event",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/Event/7B9A7942DD9B485C9C0938705DEA33F5"`
`},`
`{`
`Id: "2D7A2ABB68C54FAE9A1F820E6DF11FCE",`
`Detail.en.Title: "Alpine Peak Hike",`
`_Meta.Type: "event",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/Event/2D7A2ABB68C54FAE9A1F820E6DF11FCE"`
`},`
`{`
`Id: "D2633A1FC24E11D18F1B006097B8970B",`
`Detail.en.Title: "Dolomites Region Three Peaks",`
`_Meta.Type: "region",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/Region/D2633A1FC24E11D18F1B006097B8970B"`
`},`
`{`
`Id: "35E94B6FD06236A01D33CFFA02E67FC9",`
`Webcamname.en: "Three Peaks",`
`_Meta.Type: "webcam",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/WebcamInfo/35E94B6FD06236A01D33CFFA02E67FC9"`
`},`
`{`
`Id: "1F223A149DBF4487A283A49AEEFDD256",`
`Webcamname.en: "View of the Three Peaks",`
`_Meta.Type: "webcam",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/WebcamInfo/1F223A149DBF4487A283A49AEEFDD256"`
`},`
`{`
`Id: "A5903C2E9F21E82D68D9BB183128F45D",`
`Webcamname.en: "Kronplatz / Peak",`
`_Meta.Type: "webcam",`
`Self: "https://tourism.api.opendatahub.bz.it/v1/WebcamInfo/A5903C2E9F21E82D68D9BB183128F45D"`
`}`
`]`