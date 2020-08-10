Sparkyservice contains a proxy features which forwards request to an underlying microservice. The proxy will handle each request except the requested address is one of the core features addresses. 

# Setup
*This is typically done by the system administrator*

### 1. Define a service

Set `zuul.routes.CUSTOMROUTE.url` in the server properties and replace all `CUSTOMROUTE` with the desired path.    
```
zuul.routes.CUSTOMROUTE.url = https://google.com
```
Replace CUSTOMROUTE with the desired route. `https://google.com`will be accessible under this path. For example `example.com/customroute/` will proxy the request to google.com. 

### 2. Define ACL

The proxy can protect specific paths and only redirect allowed users. An user must be a user as described in [[ User management ]]. A single user must set in the following format:  `username`@`usersRealm` 

```
zuul.routes.CUSTOMROUTE.protectedBy = test@MEMORY,test1@LDAP
```
Now only the "test" from "MEMORY" and test1 from "LDAP" is allowed to access.+

# Usage
### 1. Authentication

To authenticate as those users use a valid JWT token and use `Proxy-Authorization` header to authenticate. 