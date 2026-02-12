
# Webhook Pagination

*This model accepts additional fields of type Any.*

## Structure

`WebhookPagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `record_offset` | `int` | Required | The starting record number from where the records are included. |
| `record_size` | `int` | Required | The number of records included in the response. |
| `total_count` | `int` | Required | Total number of webhook configurations available. |
| `has_more` | `bool` | Required | Indicates whether more records are available beyond the current response. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 196,
  "record_size": 204,
  "total_count": 102,
  "has_more": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

