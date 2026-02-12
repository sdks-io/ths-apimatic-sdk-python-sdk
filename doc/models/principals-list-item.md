
# Principals List Item

*This model accepts additional fields of type Any.*

## Structure

`PrincipalsListItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Required | Unique ID or name of the user or group. |
| `mtype` | `str` | Required | Principal type. Valid values are |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier4",
  "type": "type2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

