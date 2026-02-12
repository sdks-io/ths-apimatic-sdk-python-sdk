
# Response Incomplete Entity

Unique ID of the incomplete worksheet.

*This model accepts additional fields of type Any.*

## Structure

`ResponseIncompleteEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | - |
| `name` | `str` | Required | Name of the incomplete worksheet. |
| `error` | `str` | Required | Error details related to the incomplete conversion. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "error": "error6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

