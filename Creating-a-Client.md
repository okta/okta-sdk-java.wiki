WIP 
``` java
Client client = Clients.builder().build();
```

``` java
Client client = Clients.builder()
        .setClientCredentials(new TokenClientCredentials("my-secret-api-key"))
        .build();
```