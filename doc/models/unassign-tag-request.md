
# Unassign Tag Request

*This model accepts additional fields of type Any.*

## Structure

`UnassignTagRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[TagMetadataTypeInput]`](../../doc/models/tag-metadata-type-input.md) | Required | Metadata objects. |
| `tag_identifiers` | `List[str]` | Required | GUID or name of the tag. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "type": "ANSWER",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "tag_identifiers": [
    "tag_identifiers6",
    "tag_identifiers5",
    "tag_identifiers4"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

