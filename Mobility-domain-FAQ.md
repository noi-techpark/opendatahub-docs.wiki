# Frequent questions

## How can I give access to closed data to a specific user?

1) To get a user account we have two possibilities:
    1) Let the user create an account on any of our services, for example on [Analytics](https://auth.opendatahub.bz.it/auth/realms/noi/protocol/openid-connect/registrations?client_id=odh-mobility-analytics&redirect_uri=https%3A%2F%2Fanalytics.opendatahub.bz.it%2F&response_type=code&scope=openid)
    2) Create one on [Keycloak / Users](https://auth.opendatahub.bz.it/auth/admin/master/console/#/realms/noi/users)
2) Go to [Keycloak / Users](https://auth.opendatahub.bz.it/auth/admin/master/console/#/realms/noi/users)
3) Open your user and go to `Role Mappings`
4) Under `Client Roles` search for `odh-mobility-v2`
5) Select or remove roles

We have different roles. Find their description as follows:
1) Go to [Keycloak / Clients](https://auth.opendatahub.bz.it/auth/admin/master/console/#/realms/noi/clients)
2) Open `odh-mobility-v2` 
3) Go to `Roles`. As you see, we have two categories of roles:
    1) Prefix = `BDP_`, is used to show closed data
    2) Prefix = `ODH_ROLE`, is used to assign a specific quota or payment plan to a person

> To avoid outdated documentation, we do not list all roles here

## How can I define a new role?

A ROLE is a permission to access certain closed data. You can think of it as a group to which a 
user might belong to, to see more data.

Which data is available for a certain role is defined inside our [Mobility API / ACL rules](https://github.com/noi-techpark/it.bz.opendatahub.api.mobility-ninja/tree/main/src/main/resources/acl-rules).

Per default all data is closed, if you want to make it an `Open Dataset`, add to `GUEST.sql`, otherwise add to the 
different role definitions.

For example, if you would like to create a new role called `LAIMBURG`, do the following:
1) Go to [Keycloak / Clients](https://auth.opendatahub.bz.it/auth/admin/noi/console/#/realms/noi/clients)
2) Then to "Roles > Add Role"
3) Add a role prefixed with `BDP_` and a description for it: `BDP_LAIMBURG` 
4) Create a new file in [Mobility API / ACL rules] with name `LAIMBURG.sql` (all uppercase)
5) Inside that file create an SQL statement which gets added to a SQL WHERE clause afterwards. Make sure to surround that statement with `(` and `)`... see other files in that folder for some examples

Example for `LAIMBURG.sql`:
```sql
-- Laimburg can see all data with origin = laimburg
(
    s.origin = 'laimburg'
)
```

Hint: See our [swagger specs](https://swagger.opendatahub.bz.it/?url=https://mobility.api.opendatahub.bz.it/v2/apispec#/Mobility%20V2/get_v2__representation___stationTypes___dataTypes__latest) to understand prefixes of query columns, here `s` stands for `station` for example

[Mobility API / ACL rules]:https://github.com/noi-techpark/it.bz.opendatahub.api.mobility-ninja/tree/main/src/main/resources/acl-rules
