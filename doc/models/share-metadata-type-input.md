
# Share Metadata Type Input

*This model accepts additional fields of type Any.*

## Structure

`ShareMetadataTypeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`Type21`](../../doc/models/type-21.md) | Optional | Type of metadata.<br><br>Type of metadata. Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `identifier` | `str` | Required | Unique ID or name of the metadata object. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "ANSWER",
  "identifier": "identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

