
# Metadata Input

*This model accepts additional fields of type Any.*

## Structure

`MetadataInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | - |
| `mtype` | [`Type23`](../../doc/models/type-23.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier4",
  "type": "LIVEBOARD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

