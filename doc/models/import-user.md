
# Import User

*This model accepts additional fields of type Any.*

## Structure

`ImportUser`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_identifier` | `str` | Required | Unique ID or name of the user. |
| `display_name` | `str` | Required | Display name of the user. |
| `password` | `str` | Optional | Password of the user. |
| `account_type` | [`AccountType`](../../doc/models/account-type.md) | Optional | Type of the user account.<br><br>**Default**: `"LOCAL_USER"` |
| `account_status` | [`AccountStatus`](../../doc/models/account-status.md) | Optional | Status of the user account.<br><br>**Default**: `"ACTIVE"` |
| `email` | `str` | Optional | Email address of the user. |
| `org_identifiers` | `List[str]` | Optional | ID or name of the Orgs to which the user belongs. |
| `group_identifiers` | `List[str]` | Optional | ID or name of the groups to which the user belongs. |
| `visibility` | [`Visibility3`](../../doc/models/visibility-3.md) | Optional | Visibility of the users. The SHARABLE property makes a user visible to other users and group, who can share objects with the user. |
| `notify_on_share` | `bool` | Optional | Notify user when other users or groups share metadata objects<br><br>**Default**: `True` |
| `show_onboarding_experience` | `bool` | Optional | Show or hide the new user onboarding walkthroughs |
| `onboarding_experience_completed` | `bool` | Optional | Revisit the new user onboarding walkthroughs |
| `home_liveboard_identifier` | `str` | Optional | Unique ID or name of the default Liveboard assigned to the user. |
| `favorite_metadata` | [`List[FavoriteMetadataInput]`](../../doc/models/favorite-metadata-input.md) | Optional | Metadata objects to add to the user's favorites list. |
| `preferred_locale` | [`PreferredLocale`](../../doc/models/preferred-locale.md) | Optional | Locale for the user. When setting this value, do not set use_browser_language to true, otherwise the browser's language setting will take precedence and the preferred_locale value will be ignored. |
| `use_browser_language` | `bool` | Optional | Flag to indicate whether to use the browser locale for the user in the UI.<br>When set to true, the preferred_locale value is unset and the browser's<br>language setting takes precedence. <br/>  <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "user_identifier": "user_identifier0",
  "display_name": "display_name4",
  "account_type": "LOCAL_USER",
  "account_status": "ACTIVE",
  "notify_on_share": true,
  "password": "password8",
  "email": "email2",
  "org_identifiers": [
    "org_identifiers9",
    "org_identifiers0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

