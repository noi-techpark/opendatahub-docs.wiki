## Domain Registration
All domains are registered by the NOI IT.  
If the DNS Hosting is made trough AWS Route 53 the Name Server of AWS has to be added in the Domain Registrar Configuration  
(Visible in Hosted Zones, Record Type NS).

## DNS Hosting
Done trough Route 53 AWS / Hosted Zones.  
Configure domain in proxy/caddy  
  
## External DNS Hosting
At example for a desired subdomain Add a CNAME to proxy.opendatahub.bz.it  / proxy02.opendatahub.bz.it  
Configure domain in proxy/caddy.

## Domain Transfer
Get the Domain Transfer Authorization Code.  
If needed disable Domain Transfer Lock.  

## E-Mails
E-Mails of our project domains (opendatahub.com, ...) are handled by an external service provider, who provides the mail infrastructure like SMTP server, etc.
Some handy tools to analyze the e-mail headers of e-mails which get detected as spam by spam filters:
* https://mxtoolbox.com/EmailHeaders.aspx 
* https://mha.azurewebsites.net/
* https://www.mail-tester.com/
