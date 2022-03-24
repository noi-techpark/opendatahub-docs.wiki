## ODH Rate Limiting Api Requests

### Anonymous User
IP-Restrictions  
`5 Requests per second`
  
### Known User
The HTTP Referer is passed  
`10 Requests per second`
  
### Logged User
A valid Bearer Token is passed  
`20 Requests per second`