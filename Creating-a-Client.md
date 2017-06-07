The easiest way to get started is to create a config file `~/.okta/okta.yaml` that contains your organization URL and API token:
``` yaml
okta:
  client:
    token: <your-super-secret-api-token>
    orgUrl: https://dev-123456.oktapreview.com
```

Now that you have define the two require fields, you can create a client with a single line of code:

``` java
Client client = Clients.builder().build();
```

Or you can configure these attributes programmatically as well:

``` java
Client client = Clients.builder()
        .setClientCredentials(new TokenClientCredentials("<your-super-secret-api-token>"))
        .setOrgUrl("https://dev-123456.oktapreview.com)
        .build();
```

Now that you have a client, start using it:
``` java
client.listUsers()
```

## Additional Properties

Configuration values are discovered in a hierarchical manor (where each layer can overwrite the previous)
1.) default values
2.) classpath:okta.yaml
3.) ~/.okta/okta.yaml
4.) Environment variables
5.) System properties
6.) Programmatically

### okta.yaml Reference:

``` yaml
okta:
  client:
    token: <string>
    orgUrl: <string>
    connectionTimeout: <int - # of seconds>
    proxy:
      port: <int>
      host: <string>
      username: <string>
      password: <string>
```

### System Property Reference:

``` ini
okta.client.token: <string>
okta.client.orgUrl: <string>
okta.client.connectionTimeout: <int - # of seconds>
okta.client.proxy.port: <int>
okta.client.proxy.host: <string>
okta.client.proxy.username: <string>
okta.client.proxy.password: <string>
```

### Environment Variables Reference:

``` ini
OKTA_CLIENT_TOKEN: <string>
OKTA_CLIENT_ORGURL: <string>
OKTA_CLIENT_CONNECTIONTIMEOUT: <int - # of seconds>
OKTA_CLIENT_PROXY_PORT: <int>
OKTA_CLIENT_PROXY_HOST: <string>
OKTA_CLIENT_PROXY_USERNAME: <string>
OKTA_CLIENT_PROXY_PASSWORD: <string>
```