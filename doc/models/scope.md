
# Scope

*This model accepts additional fields of type Any.*

## Structure

`Scope`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `access_type` | `str` | Required | Object access scope type. |
| `org_id` | `int` | Optional | Unique identifier of the metadata. |
| `metadata_id` | `str` | Optional | Unique identifier of the Org. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "access_type": "access_type4",
  "org_id": 242,
  "metadata_id": "metadata_id0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

