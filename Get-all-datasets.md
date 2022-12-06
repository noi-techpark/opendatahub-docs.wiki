# Tourism Datasets

Get all available Tourism Datasets at the Opendatahub Tourism api startingpoint  
https://tourism.api.opendatahub.bz.it/v1

## Response

- `Id`: ODH Identifier
- `ApiIdentifier` : The endpoint where data is available
- `OdhType` : ODH Type of the data
- `ApiDescription` : Short Description what the dataset contains
- `License` : Data is available under what licenses
- `SwaggerUrl` : Link to swagger whith additional documentation of the parameter use
- `ApiUrl` : Endpoint URL with Filter precompiled
- `Self` : Link to the data
- `_Meta` : Link to the data
- `Output` : Link to the data
- `Sources` : Link to the data
- `Self` : Link to the data

```json
[
 {
  "Id": "it.bz.opendatahub.odhactivitypoi",
  "ApiIdentifier": "ODHActivityPoi",
  "OdhType": "odhactivitypoi",
  "Description": "Activities Pois and Gastronomies of South Tyrol from various Data Sources (LTS, Suedtirol Wein, Siag, IDM...)",
  "License": "CC0/Proprietary",
  "SwaggerUrl": "https://tourism.api.opendatahub.bz.it/swagger/index.html#/ODHActivityPoi",
  "Self": "https://tourism.api.opendatahub.bz.it/v1/ODHActivityPoi"
 }
]
```