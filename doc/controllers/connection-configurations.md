# Connection Configurations

```python
connection_configurations_controller = client.connection_configurations
```

## Class Name

`ConnectionConfigurationsController`

## Methods

* [Connection Configuration Search](../../doc/controllers/connection-configurations.md#connection-configuration-search)
* [Create Connection Configuration](../../doc/controllers/connection-configurations.md#create-connection-configuration)
* [Delete Connection Configuration](../../doc/controllers/connection-configurations.md#delete-connection-configuration)
* [Update Connection Configuration](../../doc/controllers/connection-configurations.md#update-connection-configuration)


# Connection Configuration Search

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Gets connection configuration objects.

Requires `DATAMANAGEMENT` (**Can manage data**) and edit permissions to the connection object, or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**) privilege is required.

#### Usage guidelines

* To get a list of all configurations available in the ThoughtSpot system, send the API request with only the connection name or GUID in the request body.
* To fetch details of a configuration object, specify the configuration object name or GUID.

#### Endpoint URL

```python
def connection_configuration_search(self,
                                   body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ConnectionConfigurationSearchRequest`](../../doc/models/connection-configuration-search-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[ConnectionConfigurationResponse]`](../../doc/models/connection-configuration-response.md).

## Example Usage

```python
body = ConnectionConfigurationSearchRequest(
    connection_identifier='connection_identifier2'
)

result = connection_configurations_controller.connection_configuration_search(body)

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


# Create Connection Configuration

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Creates an additional configuration to an existing connection to a data warehouse.

Requires `DATAMANAGEMENT` (**Can manage data**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**) privilege is required.

#### Usage guidelines

* A JSON map of configuration attributes in `configuration`. The following example shows the configuration attributes:

```
 {
   "user":"DEV_USER",
   "password":"TestConn123",
   "role":"DEV",
   "warehouse":"DEV_WH"
  }
```

* If the `policy_type` is `PRINCIPALS`, then `policy_principals` is a required field.
* If the `policy_type` is `PROCESSES`, then `policy_processes` is a required field.
* If the `policy_type` is `NO_POLICY`, then `policy_principals` and `policy_processes` are not required fields.

#### Parameterized Connection Support

For parameterized connections that use OAuth authentication, only the same_as_parent and policy_process_options  attributes are allowed in the API request. These attributes are not applicable to connections that are not parameterized.

#### Endpoint URL

```python
def create_connection_configuration(self,
                                   body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateConnectionConfigurationRequest`](../../doc/models/create-connection-configuration-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`ConnectionConfigurationResponse`](../../doc/models/connection-configuration-response.md).

## Example Usage

```python
body = CreateConnectionConfigurationRequest(
    name='name6',
    connection_identifier='connection_identifier2',
    configuration=jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
    same_as_parent=False,
    authentication_type=AuthenticationType.SERVICE_ACCOUNT,
    policy_type=PolicyType1.NO_POLICY
)

result = connection_configurations_controller.create_connection_configuration(body)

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


# Delete Connection Configuration

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Deletes connection configuration objects.

Requires `DATAMANAGEMENT` (**Can manage data**) and edit permissions to the connection object, or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**) privilege is required.

#### Endpoint URL

```python
def delete_connection_configuration(self,
                                   body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteConnectionConfigurationRequest`](../../doc/models/delete-connection-configuration-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
body = DeleteConnectionConfigurationRequest(
    configuration_identifier='configuration_identifier6',
    connection_identifier='connection_identifier2'
)

result = connection_configurations_controller.delete_connection_configuration(body)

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


# Update Connection Configuration

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Updates a connection configuration object.

Requires `DATAMANAGEMENT` (**Can manage data**) and edit permissions to the connection object, or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**) privilege is required.

#### Supported operations

This API endpoint lets you perform the following operations in a single API request:

* Edit the name or description of the configuration
* Edit the configuration properties
* Edit the `policy_type`
* Edit the type of authentication
* Enable or disable a configuration

#### Parameterized Connection Support

For parameterized oauth based connections, only the `same_as_parent` and `policy_process_options` attributes are allowed. These attributes are not applicable to connections that are not parameterized.

**NOTE**: When updating a configuration where `disabled` is `true`, you must reset `disabled` to `true` in your update request payload. If not explicitly set again, the API will default `disabled` to `false`.

#### Endpoint URL

```python
def update_connection_configuration(self,
                                   configuration_identifier,
                                   body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `configuration_identifier` | `str` | Template, Required | Unique ID or name of the configuration. |
| `body` | [`UpdateConnectionConfigurationRequest`](../../doc/models/update-connection-configuration-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
configuration_identifier = 'configuration_identifier2'

body = UpdateConnectionConfigurationRequest(
    connection_identifier='connection_identifier2',
    same_as_parent=False,
    disable=False
)

result = connection_configurations_controller.update_connection_configuration(
    configuration_identifier,
    body
)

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

