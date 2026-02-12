
# Metadata List Item Input

*This model accepts additional fields of type Any.*

## Structure

`MetadataListItemInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | Unique ID or name of the metadata. |
| `obj_identifier` | `str` | Optional | CustomObjectId of the metadata. |
| `name_pattern` | `str` | Optional | A pattern to match the case-insensitive name of the metadata object. User % for a wildcard match. |
| `mtype` | [`Type3`](../../doc/models/type-3.md) | Optional | Type of metadata. Required if the name of the object is set as identifier. This attribute is optional when the object GUID is specified as identifier.<br><br>1. Liveboard<br>2. Answers<br>3. LOGICAL_TABLE for any data object such as table, worksheet or view.<br>4. LOGICAL_COLUMN for a column of any data object such as table, worksheet or view.<br>5. CONNECTION for creating or modify data connections.<br>6. TAG for tag objects.<br>7. USER for user objects.<br>8. USER_GROUP for group objects.<br>9. LOGICAL_RELATIONSHIP for table or worksheet joins. A join combines from one or several data object by using matching values<br>10. INSIGHT_SPEC for SpotIQ objects |
| `subtypes` | [`List[Subtype]`](../../doc/models/subtype.md) | Optional | List of subtype of metadata. Applies for LOGICAL_TABLE type with the following valid values.<br><br>1. ONE_TO_ONE_LOGICAL<br>2. WORKSHEET<br>3. PRIVATE_WORKSHEET.<br>4. USER_DEFINED.<br>5. AGGR_WORKSHEET.<br>6. SQL_VIEW <br/>  <span class="since-beta-tag">Version: 10.11.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier4",
  "obj_identifier": "obj_identifier2",
  "name_pattern": "name_pattern2",
  "type": "LOGICAL_TABLE",
  "subtypes": [
    "USER_DEFINED",
    "AGGR_WORKSHEET",
    "SQL_VIEW"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

