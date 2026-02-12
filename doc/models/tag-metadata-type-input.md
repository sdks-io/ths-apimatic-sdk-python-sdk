
# Tag Metadata Type Input

*This model accepts additional fields of type Any.*

## Structure

`TagMetadataTypeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`Type13`](../../doc/models/type-13.md) | Optional | Type of metadata.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier.<br><br>1. LIVEBOARD<br>2. ANSWERS<br>3. LOGICAL_TABLE for any data object such as table, worksheet or view.<br>4. LOGICAL_COLUMN for a column of any data object such as tables, worksheets or views. |
| `identifier` | `str` | Required | Unique ID or name of the metadata. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LIVEBOARD",
  "identifier": "identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

