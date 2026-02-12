
# Search Data Request

*This model accepts additional fields of type Any.*

## Structure

`SearchDataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query_string` | `str` | Required | Query string with search tokens. For example, <code>[Sales][Region]</code>. See [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_search_data_api) |
| `logical_table_identifier` | `str` | Required | GUID of the data source object, such as a Worksheet, View, or Table. You can find the GUID of a data object from the UI or via API. See [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_search_query) for more details. |
| `data_format` | [`DataFormat`](../../doc/models/data-format.md) | Optional | JSON output in compact or full format. The FULL option is available in 9.12.5.cl or later.<br><br>**Default**: `"COMPACT"` |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of records to include in a batch.<br><br>**Default**: `10` |
| `runtime_filter` | `Any` | Optional | JSON object with representing filter condition to apply filters at runtime. For example, <code> {"col1": "item type", "op1": "EQ", "val1": "Bags"} </code>. You can add multiple keys by incrementing the number at the end, for example, col2, op2, val2, and col3, op3, val3. For more information, see [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_filters). |
| `runtime_sort` | `Any` | Optional | JSON object representing columns to sort data at runtime. For example, <code> {"sortCol1": "sales", "asc1": true} </code>. You can add multiple keys by incrementing the number at the end, for example, sortCol1, asc2. For more information, see [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_sort). |
| `runtime_param_override` | `Any` | Optional | JSON object for setting values of parameters at runtime. For example, <code> {"param1": "Double List Param", "paramVal1": 0.5}</code>. You can add multiple keys by incrementing the number at the end, for example, param2, paramVal2. For more information, see [API Documentation](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_parameters). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "query_string": "query_string4",
  "logical_table_identifier": "logical_table_identifier4",
  "data_format": "COMPACT",
  "record_offset": 0,
  "record_size": 10,
  "runtime_filter": {
    "key1": "val1",
    "key2": "val2"
  },
  "runtime_sort": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

