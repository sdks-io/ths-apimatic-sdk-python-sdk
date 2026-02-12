
# Column Security Rule Source Table

*This model accepts additional fields of type Any.*

## Structure

`ColumnSecurityRuleSourceTable`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | The unique identifier of the source table |
| `name` | `str` | Required | The name of the source table |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

