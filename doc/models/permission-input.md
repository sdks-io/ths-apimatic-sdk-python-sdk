
# Permission Input

Details of users or groups.

*This model accepts additional fields of type Any.*

## Structure

`PermissionInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `principal` | [`PrincipalsInput`](../../doc/models/principals-input.md) | Required | - |
| `share_mode` | [`ShareMode`](../../doc/models/share-mode.md) | Required | Object share mode. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "principal": {
    "identifier": "identifier2",
    "type": "USER",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "share_mode": "MODIFY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

