## General information

To access Opendatahub Tourism as an authorized user you need

Opendatahub uses Oauth2 Authentication on our Authentication Server Keycloak. 
The Authentication Server provides a Bearer Token with a certain validity.
This Bearer token has to be added on each request as a Authorization Header (Authorization Bearer tokeninformation).  
The endpoint to retrieve the token is https://auth.opendatahub.bz.it/auth/realms/noi/protocol/openid-connect/token
The scope to pass is "openid"

Currently Opendatahub Tourism uses two different types of accounts:


### Service Account (Oauth2 client_credentials flow)
  
Used for Machine2Machine communication.   
`client_id`  
`client_secret`  
`scope` 
has to be passed  
Of course you should got a valid client_id/client_secret from the Opendatahub Support.  
  
### Username / Password (Oauth2 password flow)
 
`username `  
`password`  
`client_id`  
`client_secret`  
`scope`  
has to be passed
Of course you should got a valid username/password/client_id/client_secret from the Opendatahub Support.  

## Tools to use

There are more possibilities to deal with Authorization

### Programmatically

### Swagger
Go to swagger -> Click "Authorize" -> Fill in your credentials and Login -> Close Popup -> Click "Try it out" and do your requests

### Command line using curl with the bearer token

Get the Token example:  
`curl -d "grant_type=password&username=USERNAME&password=PASSWORD&client_id=CLIENT_ID&client_secret=CLIENT_SECRE"  -X POST -H 'Accept: application/json' -H 'Content-Type: application/x-www-form-urlencoded' ENDPOINTURL` 
Use the token by retrieving ODH example:
`curl -H 'Authorization: Bearer BEARERTOKEN' -H 'Referer: REFERER' ODHURL`  

###  Postman
Checkout this howto to use postman: https://opendatahub.readthedocs.io/en/latest/howto/postman.html#getting-a-new-authorisation-token
