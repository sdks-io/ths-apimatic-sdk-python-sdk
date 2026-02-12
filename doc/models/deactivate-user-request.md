
# Deactivate User Request

*This model accepts additional fields of type Any.*

## Structure

`DeactivateUserRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_identifier` | `str` | Required | Unique ID or name of the user. |
| `base_url` | `str` | Required | Base url of the cluster. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "user_identifier": "user_identifier8",
  "base_url": "base_url6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

