
# Default Action Config Input Create

Default Custom action configuration. This includes the custom action's visibility across all visualizations and Answers. By default, a custom action is added to all visualizations and Answers.

*This model accepts additional fields of type Any.*

## Structure

`DefaultActionConfigInputCreate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `visibility` | `bool` | Optional | Custom action is available on all visualizations. Earlier naming convention: LOCAL/GLOBAL. TRUE signifies GLOBAL for backward compatibility.<br>Default: true<br><br>**Default**: `True` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "visibility": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

