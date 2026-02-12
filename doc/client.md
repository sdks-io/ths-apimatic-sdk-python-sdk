
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| base_url | `str` | *Default*: `"https://localhost:443"` |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| http_client_instance | `Union[Session, HttpClientProvider]` | The Http Client passed from the sdk user for making requests |
| override_http_client_configuration | `bool` | The value which determines to override properties of the passed Http Client from the sdk user |
| http_call_back | `HttpCallBack` | The callback value that is invoked before and after an HTTP call is made to an endpoint |
| timeout | `float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `int` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| backoff_factor | `float` | A backoff factor to apply between attempts after the second try. <br> **Default: 2** |
| retry_statuses | `Array of int` | The http statuses on which retry is to be done. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array of string` | The http methods on which retry is to be done. <br> **Default: ["GET", "PUT"]** |
| proxy_settings | [`ProxySettings`](../doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](../doc/logging-configuration.md) | The SDK logging configuration for API calls |
| bearer_auth_credentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The credential object for OAuth 2 Bearer token |

The API client can be initialized as follows:

## Code-Based Client Initialization

```python
import logging

from thoughtspotpublicrestapi.configuration import Environment
from thoughtspotpublicrestapi.http.auth.oauth_2 import BearerAuthCredentials
from thoughtspotpublicrestapi.logging.configuration.api_logging_configuration import LoggingConfiguration
from thoughtspotpublicrestapi.logging.configuration.api_logging_configuration import RequestLoggingConfiguration
from thoughtspotpublicrestapi.logging.configuration.api_logging_configuration import ResponseLoggingConfiguration
from thoughtspotpublicrestapi.thoughtspotpublicrestapi_client import ThoughtspotpublicrestapiClient

client = ThoughtspotpublicrestapiClient(
    bearer_auth_credentials=BearerAuthCredentials(
        access_token='AccessToken'
    ),
    environment=Environment.PRODUCTION,
    base_url='https://localhost:443',
    logging_configuration=LoggingConfiguration(
        log_level=logging.INFO,
        request_logging_config=RequestLoggingConfiguration(
            log_body=True
        ),
        response_logging_config=ResponseLoggingConfiguration(
            log_headers=True
        )
    )
)
```

## Environment-Based Client Initialization

```python
from thoughtspotpublicrestapi.thoughtspotpublicrestapi_client import ThoughtspotpublicrestapiClient

# Specify the path to your .env file if it’s located outside the project’s root directory.
client = ThoughtspotpublicrestapiClient.from_environment(dotenv_path='/path/to/.env')
```

See the [Environment-Based Client Initialization](../doc/environment-based-client-initialization.md) section for details.

## ThoughtSpot Public REST API Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| ai | Gets AiController |
| authentication | Gets AuthenticationController |
| collections | Gets CollectionsController |
| connection_configurations | Gets ConnectionConfigurationsController |
| connections | Gets ConnectionsController |
| custom_action | Gets CustomActionController |
| custom_calendars | Gets CustomCalendarsController |
| data | Gets DataController |
| dbt | Gets DbtController |
| email_customization | Gets EmailCustomizationController |
| groups | Gets GroupsController |
| jobs | Gets JobsController |
| log | Gets LogController |
| metadata | Gets MetadataController |
| orgs | Gets OrgsController |
| reports | Gets ReportsController |
| roles | Gets RolesController |
| schedules | Gets SchedulesController |
| security | Gets SecurityController |
| system | Gets SystemController |
| tags | Gets TagsController |
| users | Gets UsersController |
| variable | Gets VariableController |
| version_control | Gets VersionControlController |
| webhooks | Gets WebhooksController |

