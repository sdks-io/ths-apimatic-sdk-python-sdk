# Groups

```python
groups_controller = client.groups
```

## Class Name

`GroupsController`

## Methods

* [Create User Group](../../doc/controllers/groups.md#create-user-group)
* [Delete User Group](../../doc/controllers/groups.md#delete-user-group)
* [Import User Groups](../../doc/controllers/groups.md#import-user-groups)
* [Search User Groups](../../doc/controllers/groups.md#search-user-groups)
* [Update User Group](../../doc/controllers/groups.md#update-user-group)


# Create User Group

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Creates a group object in ThoughtSpot.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

#### About groups

Groups in ThoughtSpot are used by the administrators to define privileges and organize users based on their roles and access requirements. To know more about groups and privileges, see [ThoughtSpot Product Documentation](https://docs.thoughtspot.com/cloud/latest/groups-privileges).

#### Supported operations

The API endpoint lets you perform the following operations:

* Assign privileges
* Add users
* Define sharing visibility
* Add sub-groups
* Assign a default Liveboard

#### Endpoint URL

```python
def create_user_group(self,
                     body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateUserGroupRequest`](../../doc/models/create-user-group-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`UserGroupResponse`](../../doc/models/user-group-response.md).

## Example Usage

```python
body = CreateUserGroupRequest(
    name='name6',
    display_name='display_name6',
    mtype=Type29.LOCAL_GROUP,
    visibility=Visibility5.SHARABLE
)

result = groups_controller.create_user_group(body)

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


# Delete User Group

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Removes the specified group object from the ThoughtSpot system.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

#### Endpoint URL

```python
def delete_user_group(self,
                     group_identifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `group_identifier` | `str` | Template, Required | GUID or name of the group. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
group_identifier = 'group_identifier8'

result = groups_controller.delete_user_group(group_identifier)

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


# Import User Groups

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Imports group objects from external databases into ThoughtSpot.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

During the import operation:

* If the specified group is not available in ThoughtSpot, it will be added to ThoughtSpot.
* If `delete_unspecified_groups` is set to `true`, the groups not specified in the API request, excluding administrator and system user groups, are deleted.
* If the specified groups are already available in ThoughtSpot, the object properties of these groups are modified and synchronized as per the input data in the API request.

A successful API call returns the object that represents the changes made in the ThoughtSpot system.

#### Endpoint URL

```python
def import_user_groups(self,
                      body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ImportUserGroupsRequest`](../../doc/models/import-user-groups-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`ImportUserGroupsResponse`](../../doc/models/import-user-groups-response.md).

## Example Usage

```python
body = ImportUserGroupsRequest(
    delete_unspecified_groups=False,
    dry_run=True
)

result = groups_controller.import_user_groups(body)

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


# Search User Groups

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets a list of user group objects from the ThoughtSpot system.

To get details of a specific user group, specify the user group GUID or name. You can also filter the API response based on User ID, Org ID, Role ID, type of group, sharing visibility, privileges assigned to the group, and the Liveboard IDs assigned to the users in the group.

Available to all users. Users with `ADMINISTRATION` (**Can administer ThoughtSpot**) privileges can view all users properties.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

**NOTE**: If you do not get precise results, try setting `record_size` to `-1` and `record_offset` to `0`.

#### Endpoint URL

```python
def search_user_groups(self,
                      body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchUserGroupsRequest`](../../doc/models/search-user-groups-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[UserGroupResponse]`](../../doc/models/user-group-response.md).

## Example Usage

```python
body = SearchUserGroupsRequest(
    record_offset=0,
    record_size=10,
    include_users=True,
    include_sub_groups=True
)

result = groups_controller.search_user_groups(body)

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


# Update User Group

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Updates the properties of a group object in ThoughtSpot.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

#### Supported operations

This API endpoint lets you perform the following operations in a single API request:

* Edit [privileges](https://developers.thoughtspot.com/docs/?pageid=api-user-management#group-privileges)
* Add or remove users
* Change sharing visibility settings
* Add or remove sub-groups
* Assign a default Liveboard  or update the existing settings

#### Endpoint URL

```python
def update_user_group(self,
                     group_identifier,
                     body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `group_identifier` | `str` | Template, Required | GUID or name of the group. |
| `body` | [`UpdateUserGroupRequest`](../../doc/models/update-user-group-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
group_identifier = 'group_identifier8'

body = UpdateUserGroupRequest(
    operation=Operation5.REPLACE
)

result = groups_controller.update_user_group(
    group_identifier,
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

