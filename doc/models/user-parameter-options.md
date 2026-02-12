
# User Parameter Options

Define attributes such as Runtime filters and Runtime parameters to send security entitlements to a user session. For more information, see [Documentation](https://developers.thoughtspot.com/docs/abac-user-parameters).

*This model accepts additional fields of type Any.*

## Structure

`UserParameterOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `objects` | [`List[UserObject]`](../../doc/models/user-object.md) | Optional | - |
| `runtime_filters` | [`List[RuntimeFilters]`](../../doc/models/runtime-filters.md) | Optional | Objects to apply the User_Runtime_Filters.<br><br>Examples to set the `runtime_filters` :<br><br>```json<br>{ "column_name": "Color", "operator": "EQ", "values": ["red"], "persist": false }<br>``` |
| `runtime_sorts` | [`List[RuntimeSorts]`](../../doc/models/runtime-sorts.md) | Optional | Objects to apply the User_Runtime_Sorts.<br><br>Examples to set the `runtime_sorts` :<br><br>```json<br>{ "column_name": "Color", "order": "ASC", "persist": false }<br>``` |
| `parameters` | [`List[RuntimeParameters]`](../../doc/models/runtime-parameters.md) | Optional | Objects to apply the Runtime_Parameters.<br><br>Examples to set the `parameters` :<br><br>```json<br>{ "name": "Color", "values": ["Blue"], "persist": false }<br>``` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "objects": [
    {
      "type": "LOGICAL_TABLE",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "runtime_filters": [
    {
      "column_name": "column_name0",
      "values": [
        "values4"
      ],
      "operator": "IN",
      "persist": false,
      "objects": [
        {
          "type": "LOGICAL_TABLE",
          "identifier": "identifier4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "type": "LOGICAL_TABLE",
          "identifier": "identifier4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "type": "LOGICAL_TABLE",
          "identifier": "identifier4",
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
  ],
  "runtime_sorts": [
    {
      "column_name": "column_name6",
      "order": "ASC",
      "persist": false,
      "objects": [
        {
          "type": "LOGICAL_TABLE",
          "identifier": "identifier4",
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
  ],
  "parameters": [
    {
      "name": "name4",
      "values": [
        "values6",
        "values5"
      ],
      "persist": false,
      "objects": [
        {
          "type": "LOGICAL_TABLE",
          "identifier": "identifier4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "type": "LOGICAL_TABLE",
          "identifier": "identifier4",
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
    },
    {
      "name": "name4",
      "values": [
        "values6",
        "values5"
      ],
      "persist": false,
      "objects": [
        {
          "type": "LOGICAL_TABLE",
          "identifier": "identifier4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "type": "LOGICAL_TABLE",
          "identifier": "identifier4",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

