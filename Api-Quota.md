You might have seen error code `429` with the following error response:
```json
{
  "hint": "https://github.com/noi-techpark/odh-docs/wiki/Api-Quota",
  "message": "You have exhausted your API Request Quota",
  "policy": "[see below]"
}
```

This is because you used all your calls that you were allowed to use.

At the moment we have the following limitations in place:
- Api Requests / Second
- ... others might follow if needed

## Api Requests / Second

The following policies explain, how many calls you can make.

### Policies

4 policies exist:

#### 1) Anonymous
You are not logged in and you didn't send a `referer` header

You get therefore restriction per IP and query path: `5 Requests per second`
  
#### 2) Referer
The HTTP Referer is passed  

`10 Requests per second`
  
#### 3) Authenticated: BASIC
A valid Bearer Token is passed  

`20 Requests per second`

#### 4) Authenticated: ADVANCED
A valid Bearer Token is passed  

`50 Requests per second`

#### 5) Authenticated: PREMIUM
A valid Bearer Token is passed  

`100 Requests per second`

#### 6) No Restriction
A valid Bearer Token as ADMIN

`infinite Requests per second`

### Need help?

Write to [help@opendatahub.bz.it](mailto:help@opendatahub.bz.it)