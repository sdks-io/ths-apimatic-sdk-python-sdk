
# Collection Delete Type Identifiers

Group of metadata objects identified by type.

*This model accepts additional fields of type Any.*

## Structure

`CollectionDeleteTypeIdentifiers`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Optional | Type of the metadata object (e.g., Collection, Worksheet, Table). |
| `identifiers` | [`List[GenericInfo]`](../../doc/models/generic-info.md) | Optional | List of metadata identifiers belonging to the given type. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "type2",
  "identifiers": [
    {
      "id": "id4",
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

