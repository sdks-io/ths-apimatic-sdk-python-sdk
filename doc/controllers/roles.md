# Roles

```python
roles_controller = client.roles
```

## Class Name

`RolesController`

## Methods

* [Create Role](../../doc/controllers/roles.md#create-role)
* [Delete Role](../../doc/controllers/roles.md#delete-role)
* [Search Roles](../../doc/controllers/roles.md#search-roles)
* [Update Role](../../doc/controllers/roles.md#update-role)


# Create Role

<span class="since-beta-tag">Version: 9.5.0.cl or later</span>

Creates a Role object in ThoughtSpot.

Available only if [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance. To create a Role, the `ROLE_ADMINISTRATION` (**Can manage roles**) privilege is required.

#### Endpoint URL

```python
def create_role(self,
               body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateRoleRequest`](../../doc/models/create-role-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`RoleResponse`](../../doc/models/role-response.md).

## Example Usage

```python
body = CreateRoleRequest(
    name='name6',
    read_only=False
)

result = roles_controller.create_role(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid parameters. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Internal error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Role

<span class="since-beta-tag">Version: 9.5.0.cl or later</span>

Deletes a Role object from the ThoughtSpot system.

Available only if [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance. To delete a Role, the `ROLE_ADMINISTRATION` (**Can manage roles**) privilege is required.

#### Endpoint URL

```python
def delete_role(self,
               role_identifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `role_identifier` | `str` | Template, Required | Unique ID or name of the Role. ReadOnly roles cannot be deleted. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
role_identifier = 'role_identifier6'

result = roles_controller.delete_role(role_identifier)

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
| 500 | Internal error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Roles

<span class="since-beta-tag">Version: 9.5.0.cl or later</span>

Gets a list of Role objects from the ThoughtSpot system.

Available if [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance. To search for Roles, the `ROLE_ADMINISTRATION` (**Can manage roles**) privilege is required.

To get details of a specific Role object, specify the GUID or name. You can also filter the API response based on user group and Org identifiers, privileges assigned to the Role, and deprecation status.

#### Endpoint URL

```python
def search_roles(self,
                body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchRolesRequest`](../../doc/models/search-roles-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[SearchRoleResponse]`](../../doc/models/search-role-response.md).

## Example Usage

```python
body = SearchRolesRequest()

result = roles_controller.search_roles(body)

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
| 500 | Internal error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Update Role

<span class="since-beta-tag">Version: 9.5.0.cl or later</span>

Updates the properties of a Role object.

Available only if [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance. To update a Role, the `ROLE_ADMINISTRATION` (**Can manage roles**) privilege is required.

#### Endpoint URL

```python
def update_role(self,
               role_identifier,
               body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `role_identifier` | `str` | Template, Required | Unique ID or name of the Role. |
| `body` | [`UpdateRoleRequest`](../../doc/models/update-role-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`RoleResponse`](../../doc/models/role-response.md).

## Example Usage

```python
role_identifier = 'role_identifier6'

body = UpdateRoleRequest(
    name='name6'
)

result = roles_controller.update_role(
    role_identifier,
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

