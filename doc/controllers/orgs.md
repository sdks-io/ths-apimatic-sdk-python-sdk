# Orgs

```python
orgs_controller = client.orgs
```

## Class Name

`OrgsController`

## Methods

* [Create Org](../../doc/controllers/orgs.md#create-org)
* [Delete Org](../../doc/controllers/orgs.md#delete-org)
* [Search Orgs](../../doc/controllers/orgs.md#search-orgs)
* [Update Org](../../doc/controllers/orgs.md#update-org)


# Create Org

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Creates an Org object.

To use this API, the [Orgs](https://docs.thoughtspot.com/cloud/latest/orgs-overview) feature must be enabled in your cluster.

Requires cluster administration (**Can administer Org**) privileges.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `ORG_ADMINISTRATION` (**Can manage Orgs**) privilege is required.

#### Endpoint URL

```python
def create_org(self,
              body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateOrgRequest`](../../doc/models/create-org-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`OrgResponse`](../../doc/models/org-response.md).

## Example Usage

```python
body = CreateOrgRequest(
    name='name6'
)

result = orgs_controller.create_org(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "id": 1980035173,
  "name": "test_org",
  "status": "ACTIVE",
  "description": "test_org",
  "visibility": "SHOW"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Org

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Deletes an Org object from the ThoughtSpot system.

Requires cluster administration (**Can administer Org**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `ORG_ADMINISTRATION` (**Can manage Orgs**) privilege is required.

When you delete an Org, all its users and objects created in that Org context are removed. However, if the users in the deleted Org also exists in other Orgs, they are removed only from the deleted Org.

#### Endpoint URL

```python
def delete_org(self,
              org_identifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifier` | `str` | Template, Required | ID or name of the Org |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
org_identifier = 'org_identifier2'

result = orgs_controller.delete_org(org_identifier)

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


# Search Orgs

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets a list of Orgs configured on the ThoughtSpot system. To get details of a specific Org, specify the Org ID or name. You can also pass parameters such as status, visibility, and user identifiers to get a specific list of Orgs.

Requires cluster administration (**Can administer Org**) privileges.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `ORG_ADMINISTRATION` (**Can manage Orgs**) privilege is required.

#### Endpoint URL

```python
def search_orgs(self,
               body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchOrgsRequest`](../../doc/models/search-orgs-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[OrgResponse]`](../../doc/models/org-response.md).

## Example Usage

```python
body = SearchOrgsRequest()

result = orgs_controller.search_orgs(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
[
  {
    "id": 0,
    "name": "Primary",
    "status": "ACTIVE",
    "description": "Primary Org",
    "visibility": "SHOW"
  },
  {
    "id": 583464508,
    "name": "test_org",
    "status": "ACTIVE",
    "description": "test_org",
    "visibility": "SHOW"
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


# Update Org

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Updates an Org object. You can modify Org properties such as name, description, and user associations.

Requires cluster administration (**Can administer Org**) privileges.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `ORG_ADMINISTRATION` (**Can manage Orgs**) privilege is required.

#### Endpoint URL

```python
def update_org(self,
              org_identifier,
              body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifier` | `str` | Template, Required | ID or name of the Org |
| `body` | [`UpdateOrgRequest`](../../doc/models/update-org-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
org_identifier = 'org_identifier2'

body = UpdateOrgRequest(
    operation=Operation6.ADD
)

result = orgs_controller.update_org(
    org_identifier,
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

