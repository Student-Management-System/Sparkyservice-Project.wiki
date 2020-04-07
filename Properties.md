Note: The application must be restarted after changes are made.  

# application.properties
**Description**: This is the default properties file used by spring. It have to be in the classpath in order to run the application. 

Decides which settings profile should be used and it provides some necessary properties which are set during development

**Example**: 

```
spring.profiles.active=release
springdoc.version = 0.2
```
# application-release.properties

*Description*: The release profile is pre-defined in each release. It must be available on application startup and contains all necessary runtime settings.

Anything which is marked as "OPTIONAL" can be fully removed from the properties file
```
# Spring Database - MANDATORY
spring.datasource.driver-class-name = org.postgresql.Driver
spring.datasource.url = jdbc:postgresql://URL:5432/testdb
spring.datasource.username = test
spring.datasource.password = test
spring.datasource.continueOnError = true
spring.jpa.database-platform = org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto = create
spring.jpa.properties.show-sql = false
spring.jpa.properties.connection.pool_size = 5

# Zuul Routing - MANDATORY / OPTIONAL
zuul.routes.stmgmt.url=http://147.172.178.30:3000
zuul.routes.stmgmt.protectedBy = none
ribbon.eureka.enabled=false # MANDATORY

# Logging - OPTIONAL
debug=false
logging.level.root = INFO
logging.level.org.springframework.web = INFO
logging.level.org.hibernate = ERROR
logging.level.net.ssehub.sparkyservice = DEBUG
logging.level.org.springframework=ERROR
	
# LDAP - OPTIONAL
ldap.enabled = true
ldap.ad = false
ldap.urls= ldap://ldap.forumsys.com:389/
ldap.base.dn = dc=example,dc=com
ldap.domain = example.com
ldap.username = cn=read-only-admin,dc=example,dc=com
ldap.password = password
ldap.user.dn.pattern = uid={0}

# JWT - OPTIONAL/MANDATORY
jwt.secret = k3l2j4ljsy89/()213kjlA?#DAS"§31fdskj23&$%$(jkdasjldkj329)))jdskajf
jwt.token.header = Authorization
jwt.token.prefix = Bearer
jwt.token.type = JWT
jwt.token.issuer = sparkyservice-api
jwt.token.audience = sparkyservice-app

# inMemory - OPTIONAL
recovery.enabled = true
recovery.user = user
recovery.password = password
```

### Spring Datasource
- `spring.datasource.driver-class-name`: This application supports MySQL / MariaDB and Postgresql Drivers

### inMemory
- `recovery.enabled`: Only a single memory user at a time is supported. It can't be edited through the application have have full access to every controller.

### LDAP
- `ldap.ad`: Describes the LDAP implementation. Set it to "true" when the configured LDAP server is an Active Directory. Default value is `false`
- `ldap.urls`: Is Mandatory
- `ldap.domain`: Only used when `ldap.ad` is true
- `ldap.username` and `ldap.password`: Currently not used for `ldap.ad = true`
- `ldap.user.dn.pattern`: Is complete optional
- `ldap.base.dn`: Not used when ldap.ad is true. 

### Zuul Routing
In this section, it is possible to define routing paths. Define a new route entry by appending the prefix with the desired path: `zuul.routing.newpath.url=http://example.com`.

Through this, all connections from "thisproject.com/newpath" will be redirected to "example.com". This only works with a working protection setting.
The protections setting defines a set of users which are allowed to access a configured path. By appending the keyword `protectedBy` followed by a comma separated user list:

```
zuul.routes.stmgmt.protectedBy = test@MEMORY, test1@LDAP
```
Note: The realm of the user behind the "@" symbol must be provided. 

A user gets access to this path if he is authenticated with a JWT token described [here](Authentication-Process.md)

Supported options are:
- `none`
- `<name>@<realm>`
- Or just an empty setting. 

### JWT
- `jwt.token.issuer` and `jwt.token.audience` are optional