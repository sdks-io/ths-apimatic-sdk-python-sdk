
# Update Metadata Header Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateMetadataHeaderRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `headers_update` | [`List[HeaderUpdateInput]`](../../doc/models/header-update-input.md) | Required | List of header objects to update. |
| `org_identifier` | `str` | Optional | Unique ID or name of the organization. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "headers_update": [
    {
      "attributes": [
        {
          "name": "name4",
          "value": "value6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "identifier": "identifier4",
      "obj_identifier": "obj_identifier2",
      "type": "ACTION_OBJECT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "org_identifier": "org_identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

