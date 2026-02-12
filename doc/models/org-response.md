
# Org Response

*This model accepts additional fields of type Any.*

## Structure

`OrgResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `int` | Optional | Unique identifier of the Org. |
| `name` | `str` | Optional | Name of the Org. |
| `status` | [`Status`](../../doc/models/status.md) | Optional | Status of the Org. |
| `description` | `str` | Optional | Description of the Org. |
| `visibility` | [`Visibility1`](../../doc/models/visibility-1.md) | Optional | Visibility of the Org. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": 66,
  "name": "name8",
  "status": "ACTIVE",
  "description": "description8",
  "visibility": "SHOW",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

