
# Share Permissions Input

*This model accepts additional fields of type Any.*

## Structure

`SharePermissionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `principal` | [`PrincipalsInput`](../../doc/models/principals-input.md) | Required | - |
| `share_mode` | [`ShareMode1`](../../doc/models/share-mode-1.md) | Required | Type of access to the shared object |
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
  "share_mode": "READ_ONLY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

