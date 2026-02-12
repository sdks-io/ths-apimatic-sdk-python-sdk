
# Create Collection Request

*This model accepts additional fields of type Any.*

## Structure

`CreateCollectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the collection. |
| `description` | `str` | Optional | Description of the collection. |
| `metadata` | [`List[CollectionMetadataInput]`](../../doc/models/collection-metadata-input.md) | Optional | Metadata objects to add to the collection. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "description": "description6",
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
    },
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
    },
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

