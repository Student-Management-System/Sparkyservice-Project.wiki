# Class Setup
## Maven
We use maven default naming convention. Each test with `IT` suffix is treated as integration test by maven. 

## SpringBoot init
Class decorator
```
@ExtendWith(SpringExtension.class)
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@TestPropertySource(locations = {"classpath:test-routing.properties"})
@AutoConfigureMockMvc
```
 
## Define integration test with Junit
To write an integration test use `@IntegrationTest` (net.ssehub.sparkyservice.api.testconf.IntegrationTest) as method decorator. 

# Database
To use a real database via docker, the class must extends `AbstractContainerTestDatabase`. 
A `postgresql` container is started before each test. 
In order to use this feature Docker must be installed.

Example command for ubuntu: `apt install docker` 