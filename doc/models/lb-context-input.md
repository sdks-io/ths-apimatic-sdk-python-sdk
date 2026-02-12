
# Lb Context Input

*This model accepts additional fields of type Any.*

## Structure

`LbContextInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `liveboard_identifier` | `str` | Required | Unique identifier of the liveboard. |
| `visualization_identifier` | `str` | Required | Unique identifier of the visualization. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "liveboard_identifier": "liveboard_identifier8",
  "visualization_identifier": "visualization_identifier0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

