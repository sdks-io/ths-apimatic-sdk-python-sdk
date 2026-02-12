
# Fetch Object Privileges Request

*This model accepts additional fields of type Any.*

## Structure

`FetchObjectPrivilegesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[ObjectPrivilegesMetadataInput]`](../../doc/models/object-privileges-metadata-input.md) | Required | Metadata objects for which you want to fetch object privileges. For now only LOGICAL_TABLE is supported. It may be extended to other metadata types in the future. |
| `principals` | [`List[PrincipalsInput]`](../../doc/models/principals-input.md) | Optional | User or group objects for which you want to fetch object privileges.<br>If not specified, the API returns all users and groups that<br>have object privileges on the specified metadata objects. |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included for each metadata type.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of records that should be included for each metadata type.<br><br>**Default**: `20` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "type": "LOGICAL_TABLE",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "record_offset": 0,
  "record_size": 20,
  "principals": [
    {
      "identifier": "identifier6",
      "type": "USER",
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

