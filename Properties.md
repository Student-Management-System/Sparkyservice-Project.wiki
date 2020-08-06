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
# Server
server.port = 80
spring.application.name = sparkyservice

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

# JWT - MANDATORY
jwt.secret = k3l2j4ljsy89/()213kjlA?#DAS"§31fdskj23&$%$(jkdasjldkj329)))jdskajf
jwt.header = Authorization
jwt.prefix = Bearer
jwt.type = JWT
jwt.issuer = sparkyservice-api
jwt.audience = sparkyservice-app

# inMemory - OPTIONAL
recovery.enabled = true
recovery.user = user
recovery.password = password
```
# Server
| Property | Description | Status | Default Value
| --- | --- | --- | --- |
| server.port | Port to listen on | Optional | 8080 |

### Spring Datasource
| Property | Description | Status | Default Value
| --- | --- | --- | --- |
| spring.datasource.* | Database settings | Mandatory unless `jpa.hibernate.ddl-auto` is removed | \
| spring.datasource.driver-class-name | Defines the driver class which is used* | | \ 


*Supported Driver classes: `org.postgresql.Driver` and `org.mariadb.jdbc.Driver` 

*Supported Dialects: `org.hibernate.dialect.PostgreSQLDialect` and `org.hibernate.dialect.MariaDBDialect

### inMemory
| Property | Description | Status | Default Value
| --- | --- | --- | --- |
| recovery.enabled | Only a single memory user at a time is supported. | Boolean - Optional | false |
| recovery.user | Username which will be the `MEMORY` realm with full permissions | Optional | user |
| recovery.password | Password used for authentication | Mandatory when enabled | \ |

Note: The recovery user can access all application functions. The password can't be overridden through the local database nor any other administrator can demote this user. After the first setup you probably want to promote other users to the admin state and disable the recovery user afterwards in the settings.   

### LDAP
| Property | Description | Status | Default Value
| --- | --- | --- | --- |
| ldap.ad | Describes the underlying LDAP implementation. It should be true when Windows Active Directories are used | Optional | false |
| lda.urls | LDAP URL | Mandatory when LDAP enabled | \ |
| ldap.domain | LDAP full domain | Only used when ldap.ad is true | \ |
| ldap.username | Currently not used with AD | Optional | \ |
| ldap.password | Currently not used with AD | Optional | \ |
| ldap.user.dn.pattern | LDAP search pattern | Optional | \ |
| ldap.base.dn | | Mandatory when ldap.ad is false | \ |


### Zuul Routing
| Property | Description | Status | Default Value
| --- | --- | --- | --- |
| zuul.routes._CUSTOMROUTE_.url | Defines a new route. `/customroute` is route to the given value | Optional | \ |   
| zuu.routes._CUSTOMROUTE_.protectedBy | User list which are allowed to access the given path (here: `/customroute/**`) | Mandatory when URL is set | \ |

### Response with `URL`
In this section, it is possible to define routing paths. Define a new route entry by appending the prefix with the desired path: `zuul.routing.newpath.url=http://example.com`.

Through this, all connections from "thisproject.com/newpath" will be redirected to "example.com". This only works with a working protection setting.

To forward a request inside the same project (/web server) use the `forward:` modifier. Example:

```
zuul.routing.newpath.url=forward:/api/v0/authenticat
```

Further explanation of Proxy function under [[ Proxy ]]


### Protection with `protectedBy`
The protections setting defines a set of users which are allowed to access a configured path. By appending the keyword `protectedBy` followed by a comma separated user list:

```
zuul.routes.stmgmt.protectedBy = test@MEMORY,test1@LDAP
```
Note: The realm of the user behind the "@" symbol must be provided. No whitespaces are allowed.

A user gets access to this path if he is authenticated with a JWT token described [here](Authentication-Process.md)

Supported options are:
- `none`
- `<name>@<realm>`
- Or just an empty setting. 

### JWT
| Property | Description | Status | Default Value
| --- | --- | --- | --- |
| jwt.issuer | Arbitrary information about the token issuer | Optional | Empty |
| jwt.audience | Arbitrary information about the token issuer | Optional  | Empty |