
# Response Failed Entity

Unique ID of the failed worksheet.

*This model accepts additional fields of type Any.*

## Structure

`ResponseFailedEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | - |
| `name` | `str` | Required | Name of the worksheet that failed to convert. |
| `error` | `str` | Required | Error details related to the failed conversion. |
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

