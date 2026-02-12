
# Collection Metadata Item

Metadata item in a collection response.

*This model accepts additional fields of type Any.*

## Structure

`CollectionMetadataItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Optional | Type of the metadata object. |
| `identifiers` | [`List[CollectionEntityIdentifier]`](../../doc/models/collection-entity-identifier.md) | Optional | List of identifiers for this metadata type. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "type2",
  "identifiers": [
    {
      "identifier": "identifier8",
      "name": "name4",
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

