
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| BaseUrl | `string` | *Default*: `"https://localhost:443"` |
| Environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](../doc/log-builder.md) | Represents the logging configuration builder for API calls |
| BearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

## Code-Based Initialization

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

## Configuration-Based Initialization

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

See the [Configuration-Based Initialization](../doc/configuration-based-initialization.md) section for details.

## ThoughtSpot Public REST APIClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| AiController | Gets AiController controller. |
| AuthenticationController | Gets AuthenticationController controller. |
| CollectionsController | Gets CollectionsController controller. |
| ConnectionConfigurationsController | Gets ConnectionConfigurationsController controller. |
| ConnectionsController | Gets ConnectionsController controller. |
| CustomActionController | Gets CustomActionController controller. |
| CustomCalendarsController | Gets CustomCalendarsController controller. |
| DataController | Gets DataController controller. |
| DbtController | Gets DbtController controller. |
| EmailCustomizationController | Gets EmailCustomizationController controller. |
| GroupsController | Gets GroupsController controller. |
| JobsController | Gets JobsController controller. |
| LogController | Gets LogController controller. |
| MetadataController | Gets MetadataController controller. |
| OrgsController | Gets OrgsController controller. |
| ReportsController | Gets ReportsController controller. |
| RolesController | Gets RolesController controller. |
| SchedulesController | Gets SchedulesController controller. |
| SecurityController | Gets SecurityController controller. |
| MSystemController | Gets MSystemController controller. |
| TagsController | Gets TagsController controller. |
| UsersController | Gets UsersController controller. |
| VariableController | Gets VariableController controller. |
| VersionControlController | Gets VersionControlController controller. |
| WebhooksController | Gets WebhooksController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| BaseUrl | BaseUrl value. | `string` |
| BearerAuthCredentials | Gets the credentials to use with BearerAuth. | [`IBearerAuthCredentials`](auth/oauth-2-bearer-token.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the ThoughtSpot Public REST APIClient using the values provided for the builder. | `Builder` |

## ThoughtSpot Public REST APIClient Builder Class

Class to build instances of ThoughtSpot Public REST APIClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `BaseUrl(string baseUrl)` | BaseUrl value. | `Builder` |
| `BearerAuthCredentials(Action<BearerAuthModel.Builder> action)` | Sets credentials for BearerAuth. | `Builder` |

