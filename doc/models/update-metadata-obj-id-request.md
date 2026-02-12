
# Update Metadata Obj Id Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateMetadataObjIdRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[UpdateObjIdInput]`](../../doc/models/update-obj-id-input.md) | Required | List of metadata objects to update their object IDs. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "metadata_identifier": "metadata_identifier2",
      "type": "ACTION_OBJECT",
      "current_obj_id": "current_obj_id4",
      "new_obj_id": "new_obj_id4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

