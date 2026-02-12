# System

```python
system_controller = client.system
```

## Class Name

`SystemController`

## Methods

* [Configure Communication Channel Preferences](../../doc/controllers/system.md#configure-communication-channel-preferences)
* [Configure Security Settings](../../doc/controllers/system.md#configure-security-settings)
* [Get System Config](../../doc/controllers/system.md#get-system-config)
* [Get System Information](../../doc/controllers/system.md#get-system-information)
* [Get System Override Info](../../doc/controllers/system.md#get-system-override-info)
* [Search Communication Channel Preferences](../../doc/controllers/system.md#search-communication-channel-preferences)
* [Search Security Settings](../../doc/controllers/system.md#search-security-settings)
* [Update System Config](../../doc/controllers/system.md#update-system-config)
* [Validate Communication Channel](../../doc/controllers/system.md#validate-communication-channel)


# Configure Communication Channel Preferences

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Configure communication channel preferences.

- Use `cluster_preferences` to update the default preferences for your ThoughtSpot application instance.
- If your instance has [Orgs](https://docs.thoughtspot.com/cloud/latest/orgs-overview), use `org_preferences` to specify Org-specific preferences that override the defaults.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, users with `APPLICATION_ADMINISTRATION` (**Can manage application settings**) privilege are also authorized to perform this action.

#### Endpoint URL

```python
def configure_communication_channel_preferences(self,
                                               body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ConfigureCommunicationChannelPreferencesRequest`](../../doc/models/configure-communication-channel-preferences-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
body = ConfigureCommunicationChannelPreferencesRequest()

result = system_controller.configure_communication_channel_preferences(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Configure Security Settings

<span class="since-beta-tag">Version: 26.2.0.cl or later</span>

Configure security settings for your ThoughtSpot application instance.

- Use `cluster_preferences` to update cluster-level security settings including CORS whitelisted URLs, CSP settings, SAML redirect URLs, partitioned cookies, and non-embed access configuration.
- Use `org_preferences` to configure Org-specific security settings. If your instance has [Orgs](https://docs.thoughtspot.com/cloud/latest/orgs-overview), this allows configuring CORS and non-embed access settings specific to the Org.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. Cluster-level SAML and script-src settings require `ADMINISTRATION` privilege.
See [Security Settings](https://developers.thoughtspot.com/docs/security-settings) for more details.

#### Endpoint URL

```python
def configure_security_settings(self,
                               body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ConfigureSecuritySettingsRequest`](../../doc/models/configure-security-settings-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
body = ConfigureSecuritySettingsRequest()

result = system_controller.configure_security_settings(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get System Config

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Retrieves the current configuration details of the cluster. If the request is successful, the API returns a list configuration settings applied on the cluster.

Requires `ADMINISTRATION`(**Can administer ThoughtSpot**) privilege to view these complete configuration settings of the cluster.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `SYSTEM_INFO_ADMINISTRATION` (**Can view system activities**) privilege is required.

This API does not require any parameters to be passed in the request.

#### Endpoint URL

```python
def get_system_config(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SystemConfig`](../../doc/models/system-config.md).

## Example Usage

```python
result = system_controller.get_system_config()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "onboarding_content_url": "",
  "saml_enabled": false,
  "okta_enabled": false
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get System Information

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets system information such as the release version, locale, time zone, deployment environment, date format, and date time format of the cluster.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privileges.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `SYSTEM_INFO_ADMINISTRATION` (**Can view system activities**) privilege is required.

This API does not require any parameters to be passed in the request.

#### Endpoint URL

```python
def get_system_information(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SystemInfo`](../../doc/models/system-info.md).

## Example Usage

```python
result = system_controller.get_system_information()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "id": "local",
  "name": "local",
  "release_version": "test",
  "time_zone": "America/Los_Angeles",
  "locale": "",
  "date_format": "MM/dd/yyyy",
  "api_version": "v1",
  "type": "SW",
  "environment": "DEV",
  "license": "EAE",
  "date_time_format": "MM/dd/yyyy h:mm a",
  "time_format": "HH:mm:ss",
  "system_user_id": "67e15c06-d153-4924-a4cd-ff615393b60f",
  "super_user_id": "0f0dd0f7-7411-4195-a4aa-0dc6b58413c9",
  "hidden_object_id": "31745bb4-defd-4e8b-8de9-8fd01db78827",
  "system_group_id": "179d8867-cf36-4a8d-a019-63a226fd3196",
  "tsadmin_user_id": "59481331-ee53-42be-a548-bd87be6ddd4a",
  "admin_group_id": "d0326b56-ef23-4c8a-8327-a30e99bcc72b",
  "all_tables_connection_id": "bfc6feb4-8dac-402c-8ae8-78b43d318777",
  "all_user_group_id": "b25ee394-9d13-49e3-9385-cd97f5b253b4",
  "accept_language": "undefined",
  "all_user_group_member_user_count": 13,
  "logical_model_version": 43
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get System Override Info

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Gets a list of configuration overrides applied on the cluster.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `APPLICATION_ADMINISTRATION` (**Can manage application settings**) privilege is required.

This API does not require any parameters to be passed in the request.

#### Endpoint URL

```python
def get_system_override_info(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SystemOverrideInfo`](../../doc/models/system-override-info.md).

## Example Usage

```python
result = system_controller.get_system_override_info()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Communication Channel Preferences

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Fetch communication channel preferences.

- Use `cluster_preferences` to fetch the default preferences for your ThoughtSpot application instance.
- If your instance has [Orgs](https://docs.thoughtspot.com/cloud/latest/orgs-overview), use `org_preferences` to fetch any Org-specific preferences that override the defaults.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, users with `APPLICATION_ADMINISTRATION` (**Can manage application settings**) privilege are also authorized to perform this action.

#### Endpoint URL

```python
def search_communication_channel_preferences(self,
                                            body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchCommunicationChannelPreferencesRequest`](../../doc/models/search-communication-channel-preferences-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommunicationChannelPreferencesResponse`](../../doc/models/communication-channel-preferences-response.md).

## Example Usage

```python
body = SearchCommunicationChannelPreferencesRequest()

result = system_controller.search_communication_channel_preferences(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "cluster_preferences": [
    {
      "event_type": "LIVEBOARD_SCHEDULE",
      "channels": [
        "WEBHOOK"
      ]
    }
  ],
  "org_preferences": [
    {
      "org": {
        "id": "583464508",
        "name": "test_org"
      },
      "preferences": [
        {
          "event_type": "LIVEBOARD_SCHEDULE",
          "channels": [
            "EMAIL"
          ]
        }
      ]
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Security Settings

<span class="since-beta-tag">Version: 26.2.0.cl or later</span>

Fetch security settings for your ThoughtSpot application instance.

- Use `scope: CLUSTER` to retrieve cluster-level security settings, including CORS and CSP allowlists, SAML redirect URLs, and settings that control access to non-embedded pages.
- Use `scope: ORG` to retrieve Org-level security settings. If your instance has [Orgs](https://docs.thoughtspot.com/cloud/latest/orgs-overview), this returns CORS and non-embed access settings specific to the Org.
- If `scope` is not specified, returns both cluster and Org-specific settings based on user privileges.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege.
See [Security Settings](https://developers.thoughtspot.com/docs/security-settings) for more details.

#### Endpoint URL

```python
def search_security_settings(self,
                            body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchSecuritySettingsRequest`](../../doc/models/search-security-settings-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SecuritySettingsResponse`](../../doc/models/security-settings-response.md).

## Example Usage

```python
body = SearchSecuritySettingsRequest()

result = system_controller.search_security_settings(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "cluster_preferences": {
    "enable_partitioned_cookies": false,
    "cors_whitelisted_urls": [
      "example.com"
    ],
    "csp_settings": {
      "connect_src_urls": [
        "https://connect.example.com"
      ],
      "font_src_urls": [
        "https://font.example.com"
      ],
      "visual_embed_hosts": [
        "https://embed.example.com"
      ],
      "iframe_src_urls": [
        "https://embed.example.com"
      ],
      "img_src_urls": [
        "https://img.example.com"
      ],
      "script_src_urls": {
        "enabled": true,
        "urls": [
          "https://script.example.com"
        ]
      },
      "style_src_urls": [
        "https://style.example.com"
      ]
    },
    "saml_redirect_urls": [
      "https://saml.example.com"
    ],
    "non_embed_access": {
      "block_full_app_access": true
    }
  },
  "org_preferences": [
    {
      "org": {
        "id": 0,
        "name": "Primary"
      },
      "cors_whitelisted_urls": [
        "https://cors.example.com"
      ],
      "non_embed_access": {
        "block_full_app_access": true,
        "groups_with_access": [
          {
            "id": "1234567890",
            "name": "Group Name"
          }
        ]
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Update System Config

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Updates the current configuration of the cluster. You must send the configuration data in JSON format.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privileges.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `APPLICATION_ADMINISTRATION` (**Can manage application settings**) privilege is required.

#### Endpoint URL

```python
def update_system_config(self,
                        body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateSystemConfigRequest`](../../doc/models/update-system-config-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
body = UpdateSystemConfigRequest(
    configuration=jsonpickle.decode('{"key1":"val1","key2":"val2"}')
)

result = system_controller.update_system_config(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Validate Communication Channel

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Validates a communication channel configuration to ensure it is properly set up and can receive events.

- Use `channel_type` to specify the type of communication channel to validate (e.g., WEBHOOK).
- Use `channel_identifier` to provide the unique identifier or name for the communication channel.
- Use `event_type` to specify the event type to validate for this channel.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. For webhook channels, users with `CAN_MANAGE_WEBHOOKS` (**Can manage webhooks**) privilege are also authorized to perform this action.

#### Endpoint URL

```python
def validate_communication_channel(self,
                                  body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ValidateCommunicationChannelRequest`](../../doc/models/validate-communication-channel-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommunicationChannelValidateResponse`](../../doc/models/communication-channel-validate-response.md).

## Example Usage

```python
body = ValidateCommunicationChannelRequest(
    channel_identifier='channel_identifier8'
)

result = system_controller.validate_communication_channel(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

