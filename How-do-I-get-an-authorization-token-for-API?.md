## General information

Guide to access Opendatahub Tourism as an authorized user.  
  
Opendatahub uses Oauth2 Authentication on our Authentication Server Keycloak. 
The Authentication Server provides a Bearer Token with a certain validity.  
This Bearer token has to be added on each request as a Authorization Header (Authorization Bearer tokeninformation).  
The endpoint to retrieve the token is https://auth.opendatahub.bz.it/auth/realms/noi/protocol/openid-connect/token  
The scope to pass is `openid`
  
Currently Opendatahub Tourism uses two different types of accounts:

### Service Account (Oauth2 client_credentials flow)
  
Used for Machine2Machine communication.  
`grant_type=client_credentials`  
`client_id`  
`client_secret`  
`scope`  
has to be passed  
Of course you should have a valid client_id/client_secret from the Opendatahub Support.  
  
### Username / Password (Oauth2 password flow)
`grant_type=password` 
`username `  
`password`  
`client_id`  
`client_secret`  
`scope`  
has to be passed  
Of course you should got a valid username/password/client_id/client_secret from the Opendatahub Support.  
  
## Tools to use

There are more possibilities to access the data with the authorization token

### Programmatically
Retrieve the Bearer Token and add it to your request Headers in your code.  
  
### Swagger
Go to swagger -> Click "Authorize" -> Fill in all your credentials and Login -> Close Popup -> Click "Try it out" and do your requests.  
The Bearer Token is automatically added. But be careful if the token expires a Re-Login is needed.  
  
### Command line using curl with the bearer token
  
Get the Token example:  
`curl -d "grant_type=password&username=USERNAME&password=PASSWORD&client_id=CLIENT_ID&client_secret=CLIENT_SECRET"  -X POST -H 'Accept: application/json' -H 'Content-Type: application/x-www-form-urlencoded' ENDPOINTURL`  
Use the token by retrieving ODH example:  
`curl -H 'Authorization: Bearer BEARERTOKEN' -H 'Referer: REFERER' ODHURL`  

###  Postman
Use the "Authorization" Tab on Postman. Set "Type" to "Oauth 2.0". Choose the right grant_type and fill in all credentials.  
Try "Get new Access Token" and if a valid Token is retrieved, "Use Token" will add the token to the header.  
Also here like on swagger, if the token has become invalid, renew it with "Get new Access Token".