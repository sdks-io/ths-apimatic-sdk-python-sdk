
# Tag

*This model accepts additional fields of type Any.*

## Structure

`Tag`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | - |
| `id` | `str` | Required | - |
| `color` | `str` | Optional | - |
| `deleted` | `bool` | Optional | - |
| `hidden` | `bool` | Optional | - |
| `external` | `bool` | Optional | - |
| `deprecated` | `bool` | Optional | - |
| `creation_time_in_millis` | `float` | Optional | - |
| `modification_time_in_millis` | `float` | Optional | - |
| `author_id` | `str` | Optional | - |
| `modifier_id` | `str` | Optional | - |
| `owner_id` | `str` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "id": "id8",
  "color": "color8",
  "deleted": false,
  "hidden": false,
  "external": false,
  "deprecated": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

