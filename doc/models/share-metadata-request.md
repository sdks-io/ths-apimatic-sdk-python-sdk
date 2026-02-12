
# Share Metadata Request

*This model accepts additional fields of type Any.*

## Structure

`ShareMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_type` | [`MetadataType6`](../../doc/models/metadata-type-6.md) | Optional | Type of metadata. Required if identifier in metadata_identifies is a name.<br><br>1. Liveboard<br>2. Answers<br>3. LOGICAL_TABLE for any data object such as table, worksheet or view.<br>4. LOGICAL_COLUMN<br>5. Connection |
| `metadata_identifiers` | `List[str]` | Optional | Unique ID or name of metadata objects. Note: All the names should belong to same metadata_type |
| `metadata` | [`List[ShareMetadataTypeInput]`](../../doc/models/share-metadata-type-input.md) | Optional | Metadata details for sharing objects. |
| `permissions` | [`List[SharePermissionsInput]`](../../doc/models/share-permissions-input.md) | Required | Permission details for sharing the objects. |
| `visualization_identifiers` | `List[str]` | Optional | Options to specify details of Liveboard. First Liveboard encountered in payload is considered to be the corresponding Liveboard. |
| `emails` | `List[str]` | Optional | Email IDs to which notifications will be sent. |
| `message` | `str` | Required | Message to be included in notification. |
| `enable_custom_url` | `bool` | Optional | Sends object URLs in the customized format in email notifications.<br><br>**Default**: `False` |
| `notify_on_share` | `bool` | Optional | Flag to notify user when any object is shared.<br><br>**Default**: `True` |
| `has_lenient_discoverability` | `bool` | Optional | Flag to make the object discoverable.<br><br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "permissions": [
    {
      "principal": {
        "identifier": "identifier2",
        "type": "USER",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "share_mode": "NO_ACCESS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "emails": null,
  "message": "message2",
  "enable_custom_url": false,
  "notify_on_share": true,
  "has_lenient_discoverability": false,
  "metadata_type": "LIVEBOARD",
  "metadata_identifiers": [
    "metadata_identifiers9"
  ],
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
  "visualization_identifiers": [
    "visualization_identifiers0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

