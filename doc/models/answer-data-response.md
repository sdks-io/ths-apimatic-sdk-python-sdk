
# Answer Data Response

Response format associated with fetch data api

*This model accepts additional fields of type Any.*

## Structure

`AnswerDataResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_id` | `str` | Required | The unique identifier of the object |
| `metadata_name` | `str` | Required | Name of the metadata object |
| `contents` | [`List[AnswerContent]`](../../doc/models/answer-content.md) | Required | Data content of metadata objects |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_id": "metadata_id6",
  "metadata_name": "metadata_name6",
  "contents": [
    {
      "available_data_row_count": 130,
      "column_names": [
        "column_names3",
        "column_names2",
        "column_names1"
      ],
      "data_rows": [
        {
          "key1": "val1",
          "key2": "val2"
        },
        {
          "key1": "val1",
          "key2": "val2"
        },
        {
          "key1": "val1",
          "key2": "val2"
        }
      ],
      "record_offset": 150,
      "record_size": 158,
      "returned_data_row_count": 178,
      "sampling_ratio": 47.78,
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

