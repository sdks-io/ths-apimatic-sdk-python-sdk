
# Update Collection Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateCollectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | Name of the collection. |
| `description` | `str` | Optional | Description of the collection. |
| `metadata` | [`List[CollectionMetadataInput]`](../../doc/models/collection-metadata-input.md) | Optional | Metadata objects to add, remove, or replace in the collection. |
| `operation` | [`Operation3`](../../doc/models/operation-3.md) | Optional | Type of update operation. Default operation type is REPLACE.<br><br>**Default**: `"REPLACE"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "REPLACE",
  "name": "name2",
  "description": "description2",
  "metadata": [
    {
      "type": "LIVEBOARD",
      "identifiers": [
        "identifiers2",
        "identifiers3",
        "identifiers4"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

