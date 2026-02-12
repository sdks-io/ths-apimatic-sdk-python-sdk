# Collections

```python
collections_controller = client.collections
```

## Class Name

`CollectionsController`

## Methods

* [Create Collection](../../doc/controllers/collections.md#create-collection)
* [Delete Collection](../../doc/controllers/collections.md#delete-collection)
* [Search Collections](../../doc/controllers/collections.md#search-collections)
* [Update Collection](../../doc/controllers/collections.md#update-collection)


# Create Collection

<span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Creates a new collection in ThoughtSpot.

Collections allow you to organize and group related metadata objects such as Liveboards, Answers, worksheets, and other data objects. You can also create nested collections (sub-collections) to build a hierarchical structure.

#### Supported operations

The API endpoint lets you perform the following operations:

* Create a new collection
* Add metadata objects (Liveboards, Answers, Logical Tables) to the collection
* Create nested collections by adding sub-collections

#### Endpoint URL

```python
def create_collection(self,
                     body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCollectionRequest`](../../doc/models/create-collection-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`Collection`](../../doc/models/collection.md).

## Example Usage

```python
body = CreateCollectionRequest(
    name='name6'
)

result = collections_controller.create_collection(body)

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


# Delete Collection

<span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Deletes one or more collections from ThoughtSpot.

#### Delete options

* **delete_children**: When set to `true`, deletes the child objects (metadata items) within the collection that the user has access to. Objects that the user does not have permission to delete will be skipped.
* **dry_run**: When set to `true`, performs a preview of the deletion operation without actually deleting anything. The response shows what would be deleted, allowing you to review before committing the deletion.

#### Response

The response includes:

* **metadata_deleted**: List of metadata objects that were successfully deleted
* **metadata_skipped**: List of metadata objects that were skipped due to lack of permissions or other constraints

#### Endpoint URL

```python
def delete_collection(self,
                     body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteCollectionRequest`](../../doc/models/delete-collection-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CollectionDeleteResponse`](../../doc/models/collection-delete-response.md).

## Example Usage

```python
body = DeleteCollectionRequest(
    collection_identifiers=[
        'collection_identifiers1'
    ],
    delete_children=False,
    dry_run=False
)

result = collections_controller.delete_collection(body)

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
| 404 | Resource not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Collections

<span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Gets a list of collections available in ThoughtSpot.

To get details of a specific collection, specify the collection GUID or name. You can also filter the API response based on the collection name pattern, author, and other criteria.

#### Search options

* **name_pattern**: Use '%' as a wildcard character to match collection names
* **collection_identifiers**: Search for specific collections by their GUIDs or names
* **include_metadata**: When set to `true`, includes the metadata objects within each collection in the response

**NOTE**: If the API returns an empty list, consider increasing the value of the `record_size` parameter. To search across all available collections, set `record_size` to `-1`.

#### Endpoint URL

```python
def search_collections(self,
                      body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchCollectionsRequest`](../../doc/models/search-collections-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CollectionSearchResponse`](../../doc/models/collection-search-response.md).

## Example Usage

```python
body = SearchCollectionsRequest(
    record_offset=0,
    record_size=10,
    include_metadata=False
)

result = collections_controller.search_collections(body)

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


# Update Collection

<span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Updates an existing collection in ThoughtSpot.

#### Supported operations

This API endpoint lets you perform the following operations:

* Update collection name and description
* Change visibility settings
* Add metadata objects to the collection (operation: ADD)
* Remove metadata objects from the collection (operation: REMOVE)
* Replace all metadata objects in the collection (operation: REPLACE)

#### Operation types

* **ADD**: Adds the specified metadata objects to the existing collection without removing current items
* **REMOVE**: Removes only the specified metadata objects from the collection
* **REPLACE**: Replaces all existing metadata objects with the specified items (default behavior)

#### Endpoint URL

```python
def update_collection(self,
                     collection_identifier,
                     body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `collection_identifier` | `str` | Template, Required | Unique GUID of the collection. Note: Collection names cannot be used as<br>identifiers since duplicate names are allowed. |
| `body` | [`UpdateCollectionRequest`](../../doc/models/update-collection-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
collection_identifier = 'collection_identifier8'

body = UpdateCollectionRequest(
    operation=Operation3.REPLACE
)

result = collections_controller.update_collection(
    collection_identifier,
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
| 404 | Resource not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

