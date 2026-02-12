
# Search Variables Request

*This model accepts additional fields of type Any.*

## Structure

`SearchVariablesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `variable_details` | [`List[VariableDetailInput]`](../../doc/models/variable-detail-input.md) | Optional | Variable details |
| `value_scope` | [`List[ValueScopeInput]`](../../doc/models/value-scope-input.md) | Optional | Array of scope filters |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of records that should be included<br><br>**Default**: `10` |
| `response_content` | [`ResponseContent`](../../doc/models/response-content.md) | Optional | Format in which we want the output<br><br>**Default**: `"METADATA"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 10,
  "response_content": "METADATA",
  "variable_details": [
    {
      "identifier": "identifier4",
      "type": "CONNECTION_PROPERTY_PER_PRINCIPAL",
      "name_pattern": "name_pattern2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "type": "CONNECTION_PROPERTY_PER_PRINCIPAL",
      "name_pattern": "name_pattern2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "value_scope": [
    {
      "org_identifier": "org_identifier2",
      "principal_type": "USER",
      "principal_identifier": "principal_identifier6",
      "model_identifier": "model_identifier2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "org_identifier": "org_identifier2",
      "principal_type": "USER",
      "principal_identifier": "principal_identifier6",
      "model_identifier": "model_identifier2",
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

