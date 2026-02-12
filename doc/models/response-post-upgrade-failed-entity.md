
# Response Post Upgrade Failed Entity

Unique ID of the worksheet that failed post-upgrade.

*This model accepts additional fields of type Any.*

## Structure

`ResponsePostUpgradeFailedEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | - |
| `name` | `str` | Required | Name of the worksheet that failed post-upgrade. |
| `error` | `str` | Required | Error details related to the post-upgrade failure. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id8",
  "name": "name8",
  "error": "error2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

