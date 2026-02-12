
# Publish Metadata List Item

*This model accepts additional fields of type Any.*

## Structure

`PublishMetadataListItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Required | Unique ID or name of the metadata. |
| `mtype` | [`Type19`](../../doc/models/type-19.md) | Optional | Type of metadata. Required if identifier is name. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier4",
  "type": "ANSWER",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

