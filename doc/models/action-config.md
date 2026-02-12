
# Action Config

Specify that the association is enabled for the metadata object

*This model accepts additional fields of type Any.*

## Structure

`ActionConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `position` | `str` | Optional | Position of the Custom action on the Metadata object. Earlier naming convention: context. |
| `visibility` | `bool` | Optional | Visibility of the metadata association with custom action. Earlier naming convention: enabled |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "position": "position8",
  "visibility": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

