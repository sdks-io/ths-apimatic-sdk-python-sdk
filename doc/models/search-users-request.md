
# Search Users Request

*This model accepts additional fields of type Any.*

## Structure

`SearchUsersRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_identifier` | `str` | Optional | GUID / name of the user to search |
| `display_name` | `str` | Optional | A unique display name string for the user account, usually their first and last name |
| `name_pattern` | `str` | Optional | A pattern to match case-insensitive name of the User object. |
| `visibility` | [`Visibility10`](../../doc/models/visibility-10.md) | Optional | Visibility of the user |
| `email` | `str` | Optional | Email of the user account |
| `group_identifiers` | `List[str]` | Optional | GUID or name of the group to which the user belongs |
| `privileges` | [`List[Privilege4]`](../../doc/models/privilege-4.md) | Optional | Privileges assigned to the user |
| `account_type` | [`AccountType3`](../../doc/models/account-type-3.md) | Optional | Type of the account |
| `account_status` | [`AccountStatus3`](../../doc/models/account-status-3.md) | Optional | Current status of the user account. |
| `notify_on_share` | `bool` | Optional | User preference for receiving email notifications when another ThoughtSpot user<br>shares a metadata object such as Answer, Liveboard, or Worksheet. |
| `show_onboarding_experience` | `bool` | Optional | The user preference for revisiting the onboarding experience |
| `onboarding_experience_completed` | `bool` | Optional | Indicates if the user has completed the onboarding walkthrough |
| `org_identifiers` | `List[str]` | Optional | IDs or names of the Orgs to which the user belongs |
| `home_liveboard_identifier` | `str` | Optional | Unique ID or name of the user's home Liveboard. |
| `favorite_metadata` | [`List[FavoriteMetadataInput]`](../../doc/models/favorite-metadata-input.md) | Optional | Metadata objects which are assigned as favorites of the user. |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of records that should be included.<br><br>**Default**: `10` |
| `sort_options` | [`SortOptions`](../../doc/models/sort-options.md) | Optional | Sort options. |
| `role_identifiers` | `List[str]` | Optional | Filters by the role assigned to the user. |
| `include_favorite_metadata` | `bool` | Optional | Indicates if the user's favorite objects should be displayed.<br><br>**Default**: `False` |
| `include_variable_values` | `bool` | Optional | Indicates if the user's formula variable values should be included in the response.<br><br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 10,
  "include_favorite_metadata": false,
  "include_variable_values": false,
  "user_identifier": "user_identifier8",
  "display_name": "display_name2",
  "name_pattern": "name_pattern6",
  "visibility": "SHARABLE",
  "email": "email4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

