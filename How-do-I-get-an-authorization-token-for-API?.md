## How to get a token general information

To access Opendatahub Tourism as an authorized user you need

Opendatahub uses Oauth2 Authentication on our Authentication Server Keycloak. 
The Authentication Server provides a Bearer Token with a certain validity.
This Bearer token has to be added on each request as a Authorization Header (Authorization Bearer tokeninformation).  
The endpoint to retrieve the token is https://auth.opendatahub.bz.it/auth/realms/noi/protocol/openid-connect/token

Currently Opendatahub Tourism uses two different types of accounts:


### Service Account (Oauth2 client_credentials flow)
  
Used for Machine2Machine communication. 
Simply pass `client_id` and `client_secret` to retrieve the token.  
Of course you should got a valid client_id/client_secret from the Opendatahub Support.  
  
### Username / Password (Oauth2 password flow)
  

## Tools to use

There are mainly three possibilities
1. Swagger
Go to swagger -> Click "Authorize" -> Fill in your credentials and Login -> Close Popup -> Click "Try it out" and do your requests

2. Command line using curl with the bearer token

3. Postman
Checkout this howto to use postman: https://opendatahub.readthedocs.io/en/latest/howto/postman.html#getting-a-new-authorisation-token
