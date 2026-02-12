
# Jwt Metadata Object

Metadata objects.

*This model accepts additional fields of type Any.*

## Structure

`JwtMetadataObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | - |
| `mtype` | [`Type10`](../../doc/models/type-10.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier2",
  "type": "LOGICAL_TABLE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

