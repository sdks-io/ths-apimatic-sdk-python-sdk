
# Assign Change Author Request

*This model accepts additional fields of type Any.*

## Structure

`AssignChangeAuthorRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[AuthorMetadataTypeInput]`](../../doc/models/author-metadata-type-input.md) | Required | GUID or name of the metadata object. |
| `user_identifier` | `str` | Required | GUID or name of the user who you want to assign as the author. |
| `current_owner_identifier` | `str` | Optional | GUID or name of the current author.  When defined, the metadata objects<br>authored by the specified owner are filtered for the API operation. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "type": "LIVEBOARD",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "user_identifier": "user_identifier0",
  "current_owner_identifier": "current_owner_identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

