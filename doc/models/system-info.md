
# System Info

*This model accepts additional fields of type Any.*

## Structure

`SystemInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | The unique identifier of the object |
| `name` | `str` | Optional | Name of the cluster. |
| `release_version` | `str` | Optional | The release version of the cluster. |
| `time_zone` | `str` | Optional | The timezone of the cluster. |
| `locale` | `str` | Optional | The default locale of the cluster. |
| `date_format` | `str` | Optional | The default date format representation of the cluster. |
| `api_version` | `str` | Optional | The API version of the cluster. |
| `mtype` | `str` | Optional | The deployment type of the cluster. |
| `environment` | `str` | Optional | The deployed environment of the cluster. |
| `license` | `str` | Optional | The license applied to the cluster. |
| `date_time_format` | `str` | Optional | The default date time format representation of the cluster. |
| `time_format` | `str` | Optional | The default time format representation of the cluster. |
| `system_user_id` | `str` | Optional | The unique identifier of system user. |
| `super_user_id` | `str` | Optional | The unique identifier of super user. |
| `hidden_object_id` | `str` | Optional | The unique identifier of hidden object. |
| `system_group_id` | `str` | Optional | The unique identifier of system group. |
| `tsadmin_user_id` | `str` | Optional | The unique identifier of tsadmin user. |
| `admin_group_id` | `str` | Optional | The unique identifier of admin group. |
| `all_tables_connection_id` | `str` | Optional | The unique identifier of all tables connection. |
| `all_user_group_id` | `str` | Optional | The unique identifier of ALL group. |
| `accept_language` | `str` | Optional | The supported accept language by the cluster. |
| `all_user_group_member_user_count` | `int` | Optional | The count of users of ALL group. |
| `logical_model_version` | `int` | Optional | The version number of logical model of the cluster. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "release_version": "release_version2",
  "time_zone": "time_zone4",
  "locale": "locale0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

