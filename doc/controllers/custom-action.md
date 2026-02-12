# Custom Action

```python
custom_action_controller = client.custom_action
```

## Class Name

`CustomActionController`

## Methods

* [Create Custom Action](../../doc/controllers/custom-action.md#create-custom-action)
* [Delete Custom Action](../../doc/controllers/custom-action.md#delete-custom-action)
* [Search Custom Actions](../../doc/controllers/custom-action.md#search-custom-actions)
* [Update Custom Action](../../doc/controllers/custom-action.md#update-custom-action)


# Create Custom Action

<span class="since-beta-tag">Version: 9.6.0.cl or later</span>

Creates a custom action that appears as a menu action on a saved Answer or Liveboard visualization.

Requires `DEVELOPER` (**Has Developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

#### Usage Guidelines

The API lets you create the following types of custom actions:

* URL-based action  
  Allows pushing data to an external URL.
* Callback action  
  Triggers a callback to the host application and initiates a response payload on an embedded ThoughtSpot instance.

By default, custom actions are visible to only administrator or developer users. To make a custom action available to other users, and specify the groups in `group_identifiers`.

By default, the custom action is set as a _global_ action on all visualizations and saved Answers. To assign a custom action to specific Liveboard visualization, saved Answer, or Worksheet, set `visibility` to `false` in `default_action_config` property and specify the GUID or name of the object in `associate_metadata`.

For more information, see [Custom actions](https://developers.thoughtspot.com/docs/custom-action-intro).

#### Endpoint URL

```python
def create_custom_action(self,
                        body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCustomActionRequest`](../../doc/models/create-custom-action-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`ResponseCustomAction`](../../doc/models/response-custom-action.md).

## Example Usage

```python
body = CreateCustomActionRequest(
    name='name6',
    action_details=ActionDetailsInputCreate()
)

result = custom_action_controller.create_custom_action(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "action_details": {
    "CALLBACK": {
      "reference": "customaction"
    }
  },
  "default_action_config": {
    "visibility": true
  },
  "id": "3d3cad0f-e57b-4faa-8e24-da596c727ee0",
  "metadata_association": [],
  "name": "customactionsample",
  "user_groups": []
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Custom Action

<span class="since-beta-tag">Version: 9.6.0.cl or later</span>

Removes the custom action specified in the API request.

Requires `DEVELOPER` (**Has Developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

#### Endpoint URL

```python
def delete_custom_action(self,
                        custom_action_identifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `custom_action_identifier` | `str` | Template, Required | Unique ID or name of the custom action. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
custom_action_identifier = 'custom_action_identifier6'

result = custom_action_controller.delete_custom_action(custom_action_identifier)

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


# Search Custom Actions

<span class="since-beta-tag">Version: 9.6.0.cl or later</span>

Gets custom actions configured on the cluster.

Requires `DEVELOPER` (**Has Developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

#### Endpoint URL

```python
def search_custom_actions(self,
                         body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchCustomActionsRequest`](../../doc/models/search-custom-actions-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[ResponseCustomAction]`](../../doc/models/response-custom-action.md).

## Example Usage

```python
body = SearchCustomActionsRequest(
    include_group_associations=False,
    include_metadata_associations=False
)

result = custom_action_controller.search_custom_actions(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
[
  {
    "action_details": {
      "CALLBACK": {
        "reference": "LEDE"
      }
    },
    "default_action_config": {
      "visibility": true
    },
    "id": "c59262df-cf9e-4947-96fa-52d494688797",
    "name": "LEDE"
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Update Custom Action

<span class="since-beta-tag">Version: 9.6.0.cl or later</span>

Updates a custom action.

Requires `DEVELOPER` (**Has Developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

#### Usage Guidelines

The API allows you to modify the following properties:

* Name of the custom action
* Action availability to groups
* Association to metadata objects
* Authentication settings for a URL-based action

For more information, see [Custom actions](https://developers.thoughtspot.com/docs/custom-action-intro).

#### Endpoint URL

```python
def update_custom_action(self,
                        custom_action_identifier,
                        body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `custom_action_identifier` | `str` | Template, Required | Unique ID or name of the custom action. |
| `body` | [`UpdateCustomActionRequest`](../../doc/models/update-custom-action-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
custom_action_identifier = 'custom_action_identifier6'

body = UpdateCustomActionRequest(
    operation=Operation4.ADD
)

result = custom_action_controller.update_custom_action(
    custom_action_identifier,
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

