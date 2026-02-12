
# Webhook Delete Failure

*This model accepts additional fields of type Any.*

## Structure

`WebhookDeleteFailure`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier of the webhook that failed to delete. |
| `name` | `str` | Required | Name of the webhook that failed to delete. |
| `error` | `str` | Required | Error message describing why the deletion failed. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id0",
  "name": "name0",
  "error": "error4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

