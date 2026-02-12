
# Metadata Search Response

Metadata Search Response Object.

*This model accepts additional fields of type Any.*

## Structure

`MetadataSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_id` | `str` | Optional | Unique identifier of the metadata. |
| `metadata_name` | `str` | Optional | Name of the metadata. |
| `metadata_type` | [`MetadataType`](../../doc/models/metadata-type.md) | Required | Type of the metadata. |
| `metadata_obj_id` | `str` | Optional | Custom identifier of the metadata.<br>(Available from 10.8.0.cl onwards) |
| `dependent_objects` | `Any` | Optional | Details of dependent objects of the metadata objects. |
| `incomplete_objects` | `List[Any]` | Optional | Details of incomplete information of the metadata objects if any. |
| `metadata_detail` | `Any` | Optional | Complete details of the metadata objects. |
| `metadata_header` | `Any` | Optional | Header information of the metadata objects. |
| `visualization_headers` | `List[Any]` | Optional | Visualization header information of the metadata objects. |
| `stats` | `Any` | Optional | Stats of the metadata object. Includes views, favorites, last_accessed. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_id": "metadata_id6",
  "metadata_name": "metadata_name6",
  "metadata_type": "CONNECTION",
  "metadata_obj_id": "metadata_obj_id6",
  "dependent_objects": {
    "key1": "val1",
    "key2": "val2"
  },
  "incomplete_objects": [
    {
      "key1": "val1",
      "key2": "val2"
    },
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

