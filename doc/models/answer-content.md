
# Answer Content

*This model accepts additional fields of type Any.*

## Structure

`AnswerContent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `available_data_row_count` | `int` | Required | Total available data row count. |
| `column_names` | `List[str]` | Required | Name of the columns. |
| `data_rows` | `List[Any]` | Required | Rows of data set. |
| `record_offset` | `int` | Required | The starting record number from where the records should be included. |
| `record_size` | `int` | Required | The number of records that should be included. |
| `returned_data_row_count` | `int` | Required | Total returned data row count. |
| `sampling_ratio` | `float` | Required | Sampling ratio (0 to 1). If the query was sampled, it is the ratio of keys returned in the data set to the total number of keys expected in the query. If the value is 1.0, this means that the complete result is returned. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "available_data_row_count": 136,
  "column_names": [
    "column_names5"
  ],
  "data_rows": [
    {
      "key1": "val1",
      "key2": "val2"
    },
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "record_offset": 144,
  "record_size": 152,
  "returned_data_row_count": 172,
  "sampling_ratio": 121.96,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

