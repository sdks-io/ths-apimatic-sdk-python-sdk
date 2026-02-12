
# Publish Metadata Request

*This model accepts additional fields of type Any.*

## Structure

`PublishMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[PublishMetadataListItem]`](../../doc/models/publish-metadata-list-item.md) | Required | Metadata objects to be published. |
| `org_identifiers` | `List[str]` | Required | Unique ID or name of orgs to which metadata objects should be published. |
| `skip_validation` | `bool` | Optional | Skip validations of objects to be published. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "org_identifiers": [
    "org_identifiers9",
    "org_identifiers0",
    "org_identifiers1"
  ],
  "skip_validation": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

