## Authorization Code Flow (Standard Flow)
Redirect Based Access. Used on login via Browser
first step pass a valid redirect uri, client_id, grant_type=code
then use the code to get the token with grant_type=authorization_code

## Client Credentials (Service Account)
Service Account for Machine 2 Machine data exchange
only client_id, client_secret needed

## Password Credentials ()
pass all infos and get the token directly

