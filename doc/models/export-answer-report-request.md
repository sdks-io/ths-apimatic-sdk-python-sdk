
# Export Answer Report Request

*This model accepts additional fields of type Any.*

## Structure

`ExportAnswerReportRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_identifier` | `str` | Optional | Unique ID or name of the metadata object. |
| `session_identifier` | `str` | Optional | Unique ID of the answer session. |
| `generation_number` | `int` | Optional | Generation number of the answer session. |
| `file_format` | [`FileFormat`](../../doc/models/file-format.md) | Optional | Export file format.<br><br>**Default**: `"CSV"` |
| `runtime_filter` | `Any` | Optional | JSON string representing runtime filter.<br>{ col1:region, op1: EQ, val1: northeast } |
| `runtime_sort` | `Any` | Optional | JSON string representing runtime sort.<br>{ sortCol1: region, asc1 :true, sortCol2 : date } |
| `runtime_param_override` | `Any` | Optional | JSON object for setting values of parameters in runtime. |
| `regional_settings` | [`RegionalSettingsInput`](../../doc/models/regional-settings-input.md) | Optional | Options for specific region specific overrides to support date/number/string/currency formatting. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "file_format": "CSV",
  "metadata_identifier": "metadata_identifier6",
  "session_identifier": "session_identifier6",
  "generation_number": 20,
  "runtime_filter": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

