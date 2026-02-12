# Authentication

```python
authentication_controller = client.authentication
```

## Class Name

`AuthenticationController`

## Methods

* [Get Current User Info](../../doc/controllers/authentication.md#get-current-user-info)
* [Get Current User Token](../../doc/controllers/authentication.md#get-current-user-token)
* [Get Custom Access Token](../../doc/controllers/authentication.md#get-custom-access-token)
* [Get Full Access Token](../../doc/controllers/authentication.md#get-full-access-token)
* [Get Object Access Token](../../doc/controllers/authentication.md#get-object-access-token)
* [Login](../../doc/controllers/authentication.md#login)
* [Logout](../../doc/controllers/authentication.md#logout)
* [Revoke Token](../../doc/controllers/authentication.md#revoke-token)
* [Validate Token](../../doc/controllers/authentication.md#validate-token)


# Get Current User Info

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Retrieves details of the current user session for the token provided in the request header.

Any ThoughtSpot user can access this endpoint and send an API request. The data returned in the API response varies according to user's privilege and object access permissions.

#### Endpoint URL

```python
def get_current_user_info(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`User`](../../doc/models/user.md).

## Example Usage

```python
result = authentication_controller.get_current_user_info()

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


# Get Current User Token

<span class="since-beta-tag">Version: 9.4.0.cl or later</span>

Retrieves details of the current session token for the bearer token provided in the request header.

This API endpoint does not create a new token. Instead, it returns details about the token, including the token string, creation time, expiration time, and the associated user.

Use this endpoint to introspect your current session token, debug authentication issues, or when a frontend application needs session token details.

Any ThoughtSpot user with a valid bearer token can access this endpoint and send an API request

#### Endpoint URL

```python
def get_current_user_token(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`GetTokenResponse`](../../doc/models/get-token-response.md).

## Example Usage

```python
result = authentication_controller.get_current_user_token()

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


# Get Custom Access Token

<span class="since-beta-tag">Version: 10.4.0.cl or later</span>

Gets an authentication token with custom rules and security attributes and creates a full session in ThoughtSpot for a given user. By default, the token obtained from ThoughtSpot remains valid for 5 mins.

To add a new user and assign privileges during auto creation, you need `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled, the `CONTROL_TRUSTED_AUTH`(**Can Enable or Disable Trusted Authentication**) privilege and edit access to the data source is required.

To assign security attributes with filter rules and Parameters to the JWT token, you'll need administrator privileges and edit access to the data source (Worksheet or Model). If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled, the `CONTROL_TRUSTED_AUTH`(**Can Enable or Disable Trusted Authentication**) privilege and edit access to the data source is required.

#### Usage guidelines

You can generate the token for a user by providing a `username` and `password`, or by using the cluster’s `secret_key`.

To generate a `secret_key` on your cluster, the administrator must enable [Trusted authentication](https://developers.thoughtspot.com/docs/?pageid=trusted-auth#trusted-auth-enable) in the **Develop** > **Customizations** > **Security Settings** page.

**Note**: When both `password` and `secret_key` are included in the API request, `password` takes precedence.

If Multi-Factor Authentication (MFA) is enabled on your instance, the API login request with basic authentication (`username`  and `password` ) returns an error. You can switch to token-based authentication with  `secret_key`  or contact ThoughtSpot Support for assistance.

##### Attribute-Based Access Control (ABAC) with tokens

To implement Attribute-Based Access Control (ABAC) and assign security entitlements to users during session creation, you can generate a token with custom filtering rules and Parameters in the `filter_rules` and `parameter_values` array respectively. These attributes can be configured to persist on a specific set of objects for user sessions initiated using the token. Once defined, the rules are added to the user's `access_control_properties` object, after which all sessions will use the persisted values.

Specify the object type as `LOGICAL_TABLE`.

For more information, see [ABAC via tokens Documentation](https://developers.thoughtspot.com/docs/api-authv2#_get_tokens_with_custom_rules_and_filter_conditions).

##### Just-in-time provisioning

For just-in-time user creation and provisioning, define the following attributes:

* `auto_create`
* `username`
* `display_name`
* `email`
* `groups`

Set `auto_create` to `true` if the user is not available in ThoughtSpot. If the user already exists in ThoughtSpot and the `auto_create` parameter is set to `true` in the API request, the user properties such as the display name, email, Org and group assignment will not be updated with new values. If `auto_create` is set to `true`, it won't create formula variables and hence won't be applicable for `variable_values`.

For more information, see [Just-in-time provisioning](https://developers.thoughtspot.com/docs/just-in-time-provisioning).

##### Important point to note

All options in the token creation APIs that define access to the content in ThoughtSpot will do so during the token creation and not when the token is being used for authentication. For example, `auto_create:true` will create the user when the authentication token is created. Persist options such as  `APPEND`, `REPLACE`, `RESET` will persist security parameters on the user profile when the token is created, while Persist option `NONE` will not persist anything but will be honoured in the session.

##### Formula Variables

Before using variables_values, variables must be created using Create Variable API with type as Formula_Variable (/api/rest/2.0/template/variables/create)
The persist_option RESET and NONE cannot be used when variable_values are provided in the request.
If you are working with variable_values, you must use other (APPEND, REPLACE) supported modes.
If you want to use RESET or NONE, do not pass any variable_values. In such cases, variable_values will remain unaffected.
When using object_id with variable_values, models are supported.

#### Endpoint URL

:information_source: **Note** This endpoint does not require authentication.

```python
def get_custom_access_token(self,
                           body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GetCustomAccessTokenRequest`](../../doc/models/get-custom-access-token-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AccessToken`](../../doc/models/access-token.md).

## Example Usage

```python
body = GetCustomAccessTokenRequest(
    username='username4',
    persist_option=PersistOption.REPLACE,
    validity_time_in_sec=300,
    auto_create=True
)

result = authentication_controller.get_custom_access_token(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. This could be due to missing or incorrect parameters. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. The request could not be authenticated. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. The user does not have permission to access this resource. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | An unexpected error occurred on the server. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Full Access Token

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets an authentication token and creates a full session in ThoughtSpot for a given user. By default, the token obtained from ThoughtSpot remains valid for 5 mins.

You can generate the token for a user by providing a `username` and `password`, or by using the cluster’s `secret_key` (for [Trusted authentication](https://developers.thoughtspot.com/docs/?pageid=trusted-auth#trusted-auth-enable)).

To generate a `secret_key` on your cluster, the administrator must enable **Trusted authentication** in the **Develop** > **Customizations** > **Security Settings** page. For more information, see [Trusted authentication](https://developers.thoughtspot.com/docs/?pageid=trusted-auth#trusted-auth-enable).

**Note**: When both `password` and `secret_key` are included in the API request, `password` takes precedence.

If Multi-Factor Authentication (MFA) is enabled on your instance, the API login request with basic authentication (`username`  and `password` ) returns an error. You can switch to token-based authentication with  `secret_key`  or contact ThoughtSpot Support for assistance.

#### Just-in-time provisioning

For just-in-time user creation and provisioning, define the following attributes:

* `auto_create`
* `username`
* `display_name`
* `email`
* `group_identifiers`

Set `auto_create` to `True` if the user is not available in ThoughtSpot. If the user already exists in ThoughtSpot and the `auto_create` parameter is set to `true`, the API call will update user properties like display name, email and group assignment.

For more information, see [Just-in-time provisioning](https://developers.thoughtspot.com/docs/just-in-time-provisioning).

To add a new user and assign privileges, you need `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled, the `CONTROL_TRUSTED_AUTH`(**Can Enable or Disable Trusted Authentication**) privilege is required.

#### Important point to note

All options in the token creation APIs changing the content in ThoughtSpot will do so during the token creation and not when the token is being used for authentication. For example, `auto_create:true` will create the user when the authentication token is created.

#### Endpoint URL

:information_source: **Note** This endpoint does not require authentication.

```python
def get_full_access_token(self,
                         body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GetFullAccessTokenRequest`](../../doc/models/get-full-access-token-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Token`](../../doc/models/token.md).

## Example Usage

```python
body = GetFullAccessTokenRequest(
    username='username4',
    validity_time_in_sec=300,
    auto_create=False
)

result = authentication_controller.get_full_access_token(body)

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


# Get Object Access Token

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets an authentication token that provides access to a specific metadata object. By default, the token obtained from ThoughtSpot remains valid for 5 mins.

You can generate the token for a user by providing a `username` and `password`, or by using the cluster’s `secret key` (for [Trusted authentication](https://developers.thoughtspot.com/docs/?pageid=trusted-auth#trusted-auth-enable)).

To generate a `secret_key` on your cluster, the administrator must enable **Trusted authentication** in the **Develop** > **Customizations** > **Security Settings** page.

**Note**: When both `password` and `secret_key` are included in the API request,  `password` takes precedence.

If Multi-Factor Authentication (MFA) is enabled on your instance, the API login request with basic authentication (`username`  and `password` ) returns an error. You can switch to token-based authentication with  `secret_key`  or contact ThoughtSpot Support for assistance.

#### Just-in-time provisioning

For just-in-time user creation and provisioning, define the following attributes:

* `auto_create`
* `username`
* `display_name`
* `email`
* `group_identifiers`

Set `auto_create` to `True` if the user is not available in ThoughtSpot. If the user already exists in ThoughtSpot and the `auto_create` parameter is set to `true`, the API call will update user properties like display name, email and group assignment.

For more information, see [Just-in-time provisioning](https://developers.thoughtspot.com/docs/just-in-time-provisioning).

To add a new user and assign privileges, you need `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled, the `CONTROL_TRUSTED_AUTH`(**Can Enable or Disable Trusted Authentication**) privilege is required.

#### Important point to note

All options in the token creation APIs changing the content in ThoughtSpot will do so during the token creation and not when the token is being used for authentication. For example, `auto_create:true` will create the user when the authentication token is created.

#### Endpoint URL

:information_source: **Note** This endpoint does not require authentication.

```python
def get_object_access_token(self,
                           body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GetObjectAccessTokenRequest`](../../doc/models/get-object-access-token-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Token`](../../doc/models/token.md).

## Example Usage

```python
body = GetObjectAccessTokenRequest(
    username='username4',
    validity_time_in_sec=300,
    auto_create=False
)

result = authentication_controller.get_object_access_token(body)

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


# Login

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Creates a login session for a ThoughtSpot user with Basic authentication.

In Basic authentication method, REST clients log in to ThoughtSpot using `username` and `password` attributes. On a multi-tenant cluster with Orgs, users can pass the ID of the Org in the API request to log in to a specific Org context.

**Note**: If Multi-Factor Authentication (MFA) is enabled on your instance, the API login request with basic authentication (`username`  and `password` ) returns an error. Contact ThoughtSpot Support for assistance.

A successful login returns a session cookie that can be used in your subsequent API requests.

#### Endpoint URL

```python
def login(self,
         body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`LoginRequest`](../../doc/models/login-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
body = LoginRequest(
    remember_me=False
)

result = authentication_controller.login(body)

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


# Logout

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Logs out a user from their current session.

#### Endpoint URL

```python
def logout(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
result = authentication_controller.logout()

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


# Revoke Token

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Revokes the authentication token issued for current user session.

The token of your current session expires when you make a call to the `/api/rest/2.0/auth/token/revoke` endpoint.
the users will not be able to access ThoughtSpot objects until a new token is obtained.

To restart your session, request for a new token from ThoughtSpot. See [Get Full Access Token](#/http/api-endpoints/authentication/get-full-access-token).

#### Endpoint URL

```python
def revoke_token(self,
                body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RevokeTokenRequest`](../../doc/models/revoke-token-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
body = RevokeTokenRequest()

result = authentication_controller.revoke_token(body)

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


# Validate Token

<span class="since-beta-tag">Version: 9.12.0.cl or later</span>

Validates the authentication token specified in the API request.

If your token is not valid, [Get a new token](#/http/api-endpoints/authentication/get-full-access-token).

#### Endpoint URL

```python
def validate_token(self,
                  body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ValidateTokenRequest`](../../doc/models/validate-token-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`TokenValidationResponse`](../../doc/models/token-validation-response.md).

## Example Usage

```python
body = ValidateTokenRequest(
    token='token0'
)

result = authentication_controller.validate_token(body)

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

