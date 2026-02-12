
# Metadata Association Item

*This model accepts additional fields of type Any.*

## Structure

`MetadataAssociationItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action_config` | [`ActionConfig`](../../doc/models/action-config.md) | Required | Specify that the association is enabled for the metadata object |
| `identifier` | `str` | Required | Unique ID or name of the metadata. |
| `mtype` | `str` | Required | Type of metadata.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "action_config": {
    "position": "position8",
    "visibility": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "identifier": "identifier2",
  "type": "type0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

