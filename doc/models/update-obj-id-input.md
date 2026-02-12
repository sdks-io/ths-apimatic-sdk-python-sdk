
# Update Obj Id Input

Input for updating object ID of a metadata object.

*This model accepts additional fields of type Any.*

## Structure

`UpdateObjIdInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_identifier` | `str` | Optional | GUID or name of the metadata object. |
| `mtype` | [`Type16`](../../doc/models/type-16.md) | Optional | Type of metadata. Required if metadata_identifier is name of the object. |
| `current_obj_id` | `str` | Optional | Current object ID value. |
| `new_obj_id` | `str` | Required | New object ID value to set. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier4",
  "type": "ACTION_OBJECT",
  "current_obj_id": "current_obj_id2",
  "new_obj_id": "new_obj_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

