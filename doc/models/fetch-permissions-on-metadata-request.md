
# Fetch Permissions on Metadata Request

*This model accepts additional fields of type Any.*

## Structure

`FetchPermissionsOnMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[PermissionsMetadataTypeInput]`](../../doc/models/permissions-metadata-type-input.md) | Required | GUID or name of the metadata object. |
| `principals` | [`List[PrincipalsInput]`](../../doc/models/principals-input.md) | Optional | User or group objects for which you want to fetch permissions.<br>If not specified, the API returns all users and groups that<br>can access the specified metadata objects. |
| `include_dependent_objects` | `bool` | Optional | Indicates whether to fetch permissions of dependent metadata objects.<br><br>**Default**: `False` |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included for each metadata type.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of records that should be included for each metadata type.<br><br>**Default**: `-1` |
| `permission_type` | `str` | Optional | <div><span class="since-beta-tag">Version: 10.3.0.cl or later</span></div><br>Specifies the type of permission. Valid values are:<br>EFFECTIVE - If the user permission to the metadata objects is granted by the privileges assigned to the groups to which they belong.<br>DEFINED - If a user or user group received access to metadata objects via object sharing by another user.<br> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "type": "ANSWER",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "include_dependent_objects": false,
  "record_offset": 0,
  "record_size": -1,
  "principals": [
    {
      "identifier": "identifier6",
      "type": "USER",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier6",
      "type": "USER",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "permission_type": "permission_type6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

