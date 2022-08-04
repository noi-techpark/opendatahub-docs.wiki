## Authorization Code Flow (Standard Flow)
Redirect Based Access. Used on login via Browser.  
first step pass a valid redirect uri, client_id, grant_type=code.  
then use the code to get the token with grant_type=authorization_code.  

## Client Credentials (Service Account)
Service Account for Machine 2 Machine data exchange.  
`POST`
`grant_type: client_credentials`
`client_id: clientid`
`client_secret: clientsecret`

## Password Credentials ()
pass all infos and get the token directly
POST
grant_type: password
client_id: clientid
client_secret: clientsecret
username: username
password: password
