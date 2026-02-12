
# Exclude Metadata List Item Input

*This model accepts additional fields of type Any.*

## Structure

`ExcludeMetadataListItemInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Required | Unique ID or name of the metadata. |
| `mtype` | [`Type5`](../../doc/models/type-5.md) | Required | Type of metadata. Required if the name of the object is set as identifier. This attribute is optional when the object GUID is specified as identifier.<br><br>1. Liveboard<br>2. Answers<br>3. LOGICAL_TABLE for any data object such as table, worksheet or view<br>4. LOGICAL_COLUMN for a column of any data object such as table, worksheet or view<br>5. CONNECTION for connection objects<br>6. TAG for tag objects<br>7. USER for user objects<br>8. USER_GROUP for group objects<br>9. LOGICAL_RELATIONSHIP for table or worksheet joins. A join combines from one or several data object by using matching values.<br>10. INSIGHT_SPEC for SpotIQ objects |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier2",
  "type": "LIVEBOARD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

