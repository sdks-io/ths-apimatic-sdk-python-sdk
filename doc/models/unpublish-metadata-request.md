
# Unpublish Metadata Request

*This model accepts additional fields of type Any.*

## Structure

`UnpublishMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `force` | `bool` | Optional | Force unpublishes the object. This will break all the dependent objects in the unpublished orgs. |
| `include_dependencies` | `bool` | Required | Should we unpublish all the dependencies for the objects specified.<br>The dependencies will be unpublished if no other published object is using it. |
| `metadata` | [`List[PublishMetadataListItem]`](../../doc/models/publish-metadata-list-item.md) | Required | Metadata objects. |
| `org_identifiers` | `List[str]` | Required | Unique ID or name of orgs. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "include_dependencies": false,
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
    "org_identifiers9"
  ],
  "force": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

