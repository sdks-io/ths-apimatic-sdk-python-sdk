
# Create Connection Response

*This model accepts additional fields of type Any.*

## Structure

`CreateConnectionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | ID of the connection created. |
| `name` | `str` | Required | Name of the connection. |
| `data_warehouse_type` | [`DataWarehouseType`](../../doc/models/data-warehouse-type.md) | Required | Type of data warehouse. |
| `details` | `Any` | Optional | Details of the connection. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id8",
  "name": "name8",
  "data_warehouse_type": "GOOGLE_SHEETS",
  "details": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

