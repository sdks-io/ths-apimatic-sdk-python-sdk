
# Liveboard Options

Options to specify details of Liveboard.

*This model accepts additional fields of type Any.*

## Structure

`LiveboardOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `visualization_identifiers` | `List[str]` | Required | Unique ID or name of visualizations. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "visualization_identifiers": [
    "visualization_identifiers0",
    "visualization_identifiers1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

