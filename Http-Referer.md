## Why a Http Referer should be passed
ODH has an advanced logging system.  
When anonymous Calls are done we need a resource to assign the calls.  
So passing a HTTP Header "Referer" helps us on creating statistics, or in the future helps you to see the amount of calls done by a single resource.

## What should be passed
Normally the Http Header "Referer" is the URL of the webpage where the call starts.  
Often Frameworks are adding it automatically, it also occurs that frameworks is adding a wrong Referer (a.e. localhost).  
In this case the Http Header should be send manually.

## Alternatives (Tourism API only)
If for certain reasons a framework does not allow to set a Http Header (maybe some used frameworks in Android/Ios Applications have this restriction), a parameter `Referer` with an unique Resource identifier (a.e ApplicationTestIOS) should be passed.  
However the standard is to send the Http Header, this should be an exception when it is not possible.
  