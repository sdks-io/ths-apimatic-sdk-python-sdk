
# Liveboard Options Input

Options to specify details of Liveboard.

*This model accepts additional fields of type Any.*

## Structure

`LiveboardOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `visualization_identifiers` | `List[str]` | Required | Unique ID or name of visualizations. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "visualization_identifiers": [
    "visualization_identifiers2",
    "visualization_identifiers3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

