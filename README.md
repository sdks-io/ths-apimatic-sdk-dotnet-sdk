
# Getting Started with ThoughtSpot Public REST API

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package ThsApimaticSdkSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/ThsApimaticSdkSDK/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| BaseUrl | `string` | *Default*: `"https://localhost:443"` |
| Environment | [`Environment`](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/log-builder.md) | Represents the logging configuration builder for API calls |
| BearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using Microsoft.Extensions.Logging;
using ThoughtSpotPublicRestApi.Standard;
using ThoughtSpotPublicRestApi.Standard.Authentication;

namespace ConsoleApp;

ThoughtSpotPublicRestApiClient client = new ThoughtSpotPublicRestApiClient.Builder()
    .BearerAuthCredentials(
        new BearerAuthModel.Builder(
            "AccessToken"
        )
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(ThoughtSpotPublicRestApi.Standard.Environment.Production)
    .BaseUrl("https://localhost:443")
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

### Configuration-Based Initialization

```csharp
using ThoughtSpotPublicRestApi.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = ThoughtSpotPublicRestApiClient
    .FromConfiguration(configuration.GetSection("ThoughtSpotPublicRestApi"));
```

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Connection Configurations](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/connection-configurations.md)
* [Custom Action](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/custom-action.md)
* [Custom Calendars](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/custom-calendars.md)
* [Email Customization](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/email-customization.md)
* [Version Control](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/version-control.md)
* [AI](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/ai.md)
* [Authentication](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/authentication.md)
* [Collections](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/collections.md)
* [Connections](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/connections.md)
* [Data](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/data.md)
* [DBT](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/dbt.md)
* [Groups](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/groups.md)
* [Jobs](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/jobs.md)
* [Log](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/log.md)
* [Metadata](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/metadata.md)
* [Orgs](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/orgs.md)
* [Reports](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/reports.md)
* [Roles](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/roles.md)
* [Schedules](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/schedules.md)
* [Security](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/security.md)
* [System](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/system.md)
* [Tags](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/tags.md)
* [Users](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/users.md)
* [Variable](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/variable.md)
* [Webhooks](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/controllers/webhooks.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/ths-apimatic-sdk-dotnet-sdk/tree/1.0.0/doc/api-helper.md)

