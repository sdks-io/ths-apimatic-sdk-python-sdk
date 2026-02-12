
# Response Successful Entity

Unique ID of the worksheet.

*This model accepts additional fields of type Any.*

## Structure

`ResponseSuccessfulEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | - |
| `name` | `str` | Required | Name of the worksheet. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id0",
  "name": "name0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

