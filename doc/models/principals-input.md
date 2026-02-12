
# Principals Input

*This model accepts additional fields of type Any.*

## Structure

`PrincipalsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Required | Unique ID or name of the principal object such as a user or group. |
| `mtype` | [`Type4`](../../doc/models/type-4.md) | Optional | Principal type. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier8",
  "type": "USER",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

