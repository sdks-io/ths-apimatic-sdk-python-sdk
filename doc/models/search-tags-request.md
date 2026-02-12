
# Search Tags Request

*This model accepts additional fields of type Any.*

## Structure

`SearchTagsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tag_identifier` | `str` | Optional | Name or Id of the tag. |
| `name_pattern` | `str` | Optional | A pattern to match case-insensitive name of the Tag object. |
| `color` | `str` | Optional | Color of the tag. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "tag_identifier": "tag_identifier6",
  "name_pattern": "name_pattern0",
  "color": "color0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

