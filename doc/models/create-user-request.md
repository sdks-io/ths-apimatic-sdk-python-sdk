
# Create User Request

*This model accepts additional fields of type Any.*

## Structure

`CreateUserRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the user. The username string must be unique. |
| `display_name` | `str` | Required | A unique display name string for the user account, usually their first and last name |
| `password` | `str` | Optional | Password for the user account. For IAMv2 users, you must set this password if you do not want to trigger an activation email. |
| `email` | `str` | Required | Email of the user account |
| `account_type` | [`AccountType2`](../../doc/models/account-type-2.md) | Optional | Type of the account.<br><br>**Default**: `"LOCAL_USER"` |
| `account_status` | [`AccountStatus2`](../../doc/models/account-status-2.md) | Optional | Current status of the user account. The `SUSPENDED` user state indicates a transitional state applicable to IAMv2 users only.<br><br>**Default**: `"ACTIVE"` |
| `org_identifiers` | `List[str]` | Optional | List of Org IDs to which the user belongs. |
| `group_identifiers` | `List[str]` | Optional | GUIDs or names of the groups to which the newly created user belongs. |
| `visibility` | [`Visibility9`](../../doc/models/visibility-9.md) | Optional | Visibility of the users. When set to SHARABLE, the user is visible to other users and groups when they try to share an object.<br><br>**Default**: `"SHARABLE"` |
| `notify_on_share` | `bool` | Optional | User preference for receiving email notifications when another ThoughtSpot<br>user shares a metadata object such as Answer, Liveboard, or Worksheet.<br><br>**Default**: `True` |
| `show_onboarding_experience` | `bool` | Optional | The user preference for revisiting the onboarding experience.<br><br>**Default**: `True` |
| `onboarding_experience_completed` | `bool` | Optional | flag to get the on-boarding experience is completed or not.<br><br>**Default**: `False` |
| `home_liveboard_identifier` | `str` | Optional | GUID of the Liveboard to set a default Liveboard for the user.<br>ThoughtSpot displays this Liveboard on the Home page when the user logs in. |
| `favorite_metadata` | [`List[FavoriteMetadataInput]`](../../doc/models/favorite-metadata-input.md) | Optional | Metadata objects to add to the user's favorites list. |
| `preferred_locale` | [`PreferredLocale1`](../../doc/models/preferred-locale-1.md) | Optional | Locale for the user. When setting this value, do not set use_browser_language<br>to true, otherwise the browser's language setting will take precedence and the<br>preferred_locale value will be ignored. |
| `use_browser_language` | `bool` | Optional | Flag to indicate whether to use the browser locale for the user in the UI.<br>When set to true, the preferred_locale value is unset and the browser's<br>language setting takes precedence. <br/>  <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `extended_properties` | `Any` | Optional | Properties for the user |
| `extended_preferences` | `Any` | Optional | Preferences for the user |
| `trigger_welcome_email` | `bool` | Optional | Flag to indicate whether welcome email should be sent to user. This parameter is applied only on clusters on which IAM is disabled. |
| `trigger_activation_email` | `bool` | Optional | Flag to indicate whether activation email should be sent to the user. Default value for IAMv2 users is set to true. Users must either set this to false, or enter a valid<br>password if they do not want to trigger an activation email. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "display_name": "display_name8",
  "email": "email8",
  "account_type": "LOCAL_USER",
  "account_status": "ACTIVE",
  "visibility": "SHARABLE",
  "notify_on_share": true,
  "show_onboarding_experience": true,
  "onboarding_experience_completed": false,
  "password": "password2",
  "org_identifiers": [
    "org_identifiers3",
    "org_identifiers4",
    "org_identifiers5"
  ],
  "group_identifiers": [
    "group_identifiers8",
    "group_identifiers9",
    "group_identifiers0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

