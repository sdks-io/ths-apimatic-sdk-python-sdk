
# Metadata Response

*This model accepts additional fields of type Any.*

## Structure

`MetadataResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | - |
| `id` | `str` | Required | - |
| `mtype` | `str` | Required, Constant | **Value**: `"LIVEBOARD"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id6",
  "type": "LIVEBOARD",
  "name": "name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

