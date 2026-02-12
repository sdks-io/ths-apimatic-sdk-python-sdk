
# Create Connection Request

*This model accepts additional fields of type Any.*

## Structure

`CreateConnectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Unique name for the connection. |
| `description` | `str` | Optional | Description of the connection. |
| `data_warehouse_type` | [`DataWarehouseType3`](../../doc/models/data-warehouse-type-3.md) | Required | Type of the data warehouse. |
| `data_warehouse_config` | `Any` | Required | Connection configuration attributes in JSON format. To create a connection with tables, include table attributes. See the documentation above for sample JSON. |
| `validate` | `bool` | Optional | Validates the connection metadata if tables are included. If you are creating a connection without tables, specify `false`.<br><br>**Default**: `True` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "data_warehouse_type": "CLICKHOUSE",
  "data_warehouse_config": {
    "key1": "val1",
    "key2": "val2"
  },
  "validate": true,
  "description": "description4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

