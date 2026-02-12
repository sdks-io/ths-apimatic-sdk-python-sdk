
# Delete Collection Request

*This model accepts additional fields of type Any.*

## Structure

`DeleteCollectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `collection_identifiers` | `List[str]` | Required | Unique GUIDs of collections to delete. Note: Collection names cannot be<br>used as identifiers since duplicate names are allowed. |
| `delete_children` | `bool` | Optional | Flag to delete child objects of the collection that the user has access to.<br><br>**Default**: `False` |
| `dry_run` | `bool` | Optional | Preview deletion without actually deleting. When set to true, returns<br>what would be deleted without performing the actual deletion.<br><br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "collection_identifiers": [
    "collection_identifiers9",
    "collection_identifiers0",
    "collection_identifiers1"
  ],
  "delete_children": false,
  "dry_run": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

