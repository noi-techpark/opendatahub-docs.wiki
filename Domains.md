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