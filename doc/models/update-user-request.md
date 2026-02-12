
# Update User Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateUserRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | Name of the user. The username string must be unique. |
| `display_name` | `str` | Optional | A unique display name string for the user account, usually their first and last name |
| `visibility` | [`Visibility9`](../../doc/models/visibility-9.md) | Optional | Visibility of the users. When set to SHARABLE, the user is visible to other users and groups when they try to share an object. |
| `email` | `str` | Optional | Email of the user account |
| `account_status` | [`AccountStatus2`](../../doc/models/account-status-2.md) | Optional | Current status of the user account. The `SUSPENDED` user state indicates a transitional state applicable to IAMv2 users only. |
| `notify_on_share` | `bool` | Optional | User preference for receiving email notifications when another ThoughtSpot user<br>shares a metadata object such as Answer, Liveboard, or Worksheet. |
| `show_onboarding_experience` | `bool` | Optional | The user preference for revisiting the onboarding experience. |
| `onboarding_experience_completed` | `bool` | Optional | Indicates if the user has completed the onboarding and allows turning off the onboarding walkthrough. |
| `account_type` | [`AccountType2`](../../doc/models/account-type-2.md) | Optional | Type of the account. |
| `group_identifiers` | `List[str]` | Optional | GUIDs or names of the groups. |
| `home_liveboard_identifier` | `str` | Optional | GUID of the Liveboard to set a default Liveboard for the user. ThoughtSpot displays<br>this Liveboard on the Home page when the user logs in. |
| `favorite_metadata` | [`List[FavoriteMetadataInput]`](../../doc/models/favorite-metadata-input.md) | Optional | Metadata objects to add to the user's favorites list. |
| `org_identifiers` | `List[str]` | Optional | IDs of the Orgs. |
| `operation` | [`Operation5`](../../doc/models/operation-5.md) | Optional | Type of update operation. Default operation type is REPLACE<br><br>**Default**: `"REPLACE"` |
| `preferred_locale` | [`PreferredLocale1`](../../doc/models/preferred-locale-1.md) | Optional | Locale for the user. When setting this value, do not set use_browser_language<br>to true, otherwise the browser's language setting will take precedence and the<br>preferred_locale value will be ignored. |
| `use_browser_language` | `bool` | Optional | Flag to indicate whether to use the browser locale for the user in the UI.<br>When set to true, the preferred_locale value is unset and the browser's<br>language setting takes precedence. <br/>  <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `extended_properties` | `Any` | Optional | Properties for the user |
| `extended_preferences` | `Any` | Optional | Preferences for the user |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "REPLACE",
  "name": "name4",
  "display_name": "display_name4",
  "visibility": "SHARABLE",
  "email": "email2",
  "account_status": "EXPIRED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

