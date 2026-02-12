
# Fetch Permissions of Principals Request

*This model accepts additional fields of type Any.*

## Structure

`FetchPermissionsOfPrincipalsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `principals` | [`List[PrincipalsInput]`](../../doc/models/principals-input.md) | Required | GUID or name of the user or group. |
| `metadata` | [`List[PermissionsMetadataTypeInput]`](../../doc/models/permissions-metadata-type-input.md) | Optional | Metadata objects for which you want to fetch permission details.<br>If not specified, the API returns permission details for all<br>metadata objects that the specified users and groups can access. |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included for each metadata type.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of records that should be included for each metadata type.<br><br>**Default**: `-1` |
| `default_metadata_type` | [`DefaultMetadataType`](../../doc/models/default-metadata-type.md) | Optional | When no metadata objects input is passed, metadata objects of this type are fetched. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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
  "record_offset": 0,
  "record_size": -1,
  "metadata": [
    {
      "type": "ANSWER",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "ANSWER",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "ANSWER",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "default_metadata_type": "ALL",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

