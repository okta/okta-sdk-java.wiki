# Default SDK Configuration Source Order

Values found in later locations override values found in earlier locations:

1. `classpath:com/okta/sdk/config/okta.yaml`
1. `classpath:okta.yaml`
1. `$HOME/.okta/okta.yaml`
1. Environment Variables (with dot notation converted to uppercase + underscores)
1. JVM System Properties
1. Programmatically i.e. `Clients.builder()`

# Spring Configuration

If you are using the [Okta Spring Boot Starter](/okta/okta-spring-boot) configuration properties are loaded via Spring's environment in this order: 

1. `$HOME/.okta/okta.yaml`
1. `$HOME/.okta/okta.yml`
1. Standard [Spring Boot External Config](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html) resolution


