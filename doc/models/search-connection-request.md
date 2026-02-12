
# Search Connection Request

*This model accepts additional fields of type Any.*

## Structure

`SearchConnectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connections` | [`List[ConnectionInput]`](../../doc/models/connection-input.md) | Optional | List of connections and name pattern |
| `data_warehouse_types` | [`List[DataWarehouseType1]`](../../doc/models/data-warehouse-type-1.md) | Optional | Array of types of data warehouse defined for the connection. |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of records that should be included.<br><br>**Default**: `10` |
| `tag_identifiers` | `List[str]` | Optional | Unique ID or name of tags. |
| `data_warehouse_object_type` | [`DataWarehouseObjectType`](../../doc/models/data-warehouse-object-type.md) | Optional | Data warehouse object type. |
| `sort_options` | [`SortOptionInput`](../../doc/models/sort-option-input.md) | Optional | Sort options. |
| `include_details` | `bool` | Optional | Indicates whether to include complete details of the connection objects. |
| `configuration` | `Any` | Optional | Configuration values. If empty we are fetching configuration from datasource based on given connection id. If required you can provide config details to fetch specific details. Example input: {}, {"warehouse":"SMALL_WH","database":"DEVELOPMENT"}. This is only applicable when data_warehouse_object_type is selected. |
| `authentication_type` | [`AuthenticationType2`](../../doc/models/authentication-type-2.md) | Optional | List of authentication types to fetch data_ware_house_objects from external Data warehouse. This is only applicable when data_warehouse_object_type is selected.<br><br>**Default**: `"SERVICE_ACCOUNT"` |
| `show_resolved_parameters` | `bool` | Optional | <div><span class="since-beta-tag">Version: 10.9.0.cl or later</span></div><br>Indicates whether to show resolved parameterised values.<br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 10,
  "authentication_type": "SERVICE_ACCOUNT",
  "show_resolved_parameters": false,
  "connections": [
    {
      "identifier": "identifier6",
      "name_pattern": "name_pattern0",
      "data_warehouse_objects": [
        {
          "database": "database6",
          "schema": "schema6",
          "table": "table8",
          "column": "column0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "database": "database6",
          "schema": "schema6",
          "table": "table8",
          "column": "column0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "database": "database6",
          "schema": "schema6",
          "table": "table8",
          "column": "column0",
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
      "identifier": "identifier6",
      "name_pattern": "name_pattern0",
      "data_warehouse_objects": [
        {
          "database": "database6",
          "schema": "schema6",
          "table": "table8",
          "column": "column0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "database": "database6",
          "schema": "schema6",
          "table": "table8",
          "column": "column0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "database": "database6",
          "schema": "schema6",
          "table": "table8",
          "column": "column0",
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
  "data_warehouse_types": [
    "DREMIO",
    "TRINO"
  ],
  "tag_identifiers": [
    "tag_identifiers0",
    "tag_identifiers9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

