
# User

*This model accepts additional fields of type Any.*

## Structure

`User`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier of the user. |
| `name` | `str` | Required | Name of the user. |
| `display_name` | `str` | Required | Display name of the user. |
| `visibility` | [`Visibility`](../../doc/models/visibility.md) | Required | Visibility of the users. The `SHARABLE` property makes a user visible to other users and group, who can share objects with the user. |
| `author_id` | `str` | Optional | Unique identifier of author of the user. |
| `can_change_password` | `bool` | Optional | Defines whether the user can change their password. |
| `complete_detail` | `bool` | Optional | Defines whether the response has complete detail of the user. |
| `creation_time_in_millis` | `float` | Optional | Creation time of the user in milliseconds. |
| `current_org` | [`Org`](../../doc/models/org.md) | Optional | The current Org context of the user. |
| `deleted` | `bool` | Optional | Indicates whether the user is deleted. |
| `deprecated` | `bool` | Optional | Indicates whether the user is deprecated. |
| `account_type` | [`AccountType`](../../doc/models/account-type.md) | Optional | Type of the user account. |
| `account_status` | [`AccountStatus`](../../doc/models/account-status.md) | Optional | Status of the user account. |
| `email` | `str` | Optional | Email of the user. |
| `expiration_time_in_millis` | `float` | Optional | Expiration time of the user in milliseconds. |
| `external` | `bool` | Optional | Indicates whether the user is external. |
| `favorite_metadata` | [`List[FavoriteMetadataItem]`](../../doc/models/favorite-metadata-item.md) | Optional | Metadata objects to add to the users' favorites list. |
| `first_login_time_in_millis` | `float` | Optional | Timestamp of the first login session of the user in milliseconds. |
| `group_mask` | `int` | Optional | Group mask of the user. |
| `hidden` | `bool` | Optional | Indicates whether the user is hidden. |
| `home_liveboard` | [`ObjectIdAndName`](../../doc/models/object-id-and-name.md) | Optional | The object representation with ID and Name. |
| `incomplete_details` | `Any` | Optional | Incomplete details of user if any present. |
| `is_first_login` | `bool` | Optional | Indicates whether it is first login of the user. |
| `modification_time_in_millis` | `float` | Optional | Last modified time of the user in milliseconds. |
| `modifier_id` | `str` | Optional | Unique identifier of modifier of the user. |
| `notify_on_share` | `bool` | Optional | User preference for receiving email notifications on shared Answers or Liveboard. |
| `onboarding_experience_completed` | `bool` | Optional | The user preference for turning off the onboarding experience. |
| `orgs` | [`List[Org]`](../../doc/models/org.md) | Optional | Orgs to which the user belongs. |
| `owner_id` | `str` | Optional | Unique identifier of owner of the user. |
| `parent_type` | [`ParentType`](../../doc/models/parent-type.md) | Optional | Parent type of the user. |
| `privileges` | `List[str]` | Optional | Privileges which are assigned to the user. |
| `show_onboarding_experience` | `bool` | Optional | User's preference to revisit the new user onboarding experience. |
| `super_user` | `bool` | Optional | Indicates whether the user is a super user. |
| `system_user` | `bool` | Optional | Indicates whether the user is a system user. |
| `tags` | [`List[ObjectIdAndName]`](../../doc/models/object-id-and-name.md) | Optional | Tags associated with the user. |
| `tenant_id` | `str` | Optional | Unique identifier of tenant of the user. |
| `user_groups` | [`List[ObjectIdAndName]`](../../doc/models/object-id-and-name.md) | Optional | Groups to which the user is assigned. |
| `user_inherited_groups` | [`List[ObjectIdAndName]`](../../doc/models/object-id-and-name.md) | Optional | Inherited User Groups which the user is part of. |
| `welcome_email_sent` | `bool` | Optional | Indicates whether welcome email is sent for the user. |
| `org_privileges` | `Any` | Optional | Privileges which are assigned to the user with org. |
| `preferred_locale` | `str` | Optional | Locale for the user. |
| `use_browser_language` | `bool` | Optional | Flag to indicate whether to use the browser locale for the user in the UI.<br>When set to true, the preferred_locale value is unset and the browser's<br>language setting takes precedence. <br/>  <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `extended_properties` | `Any` | Optional | Properties for the user |
| `extended_preferences` | `Any` | Optional | Preferences for the user |
| `user_parameters` | `Any` | Optional | User Parameters which are specified for the user via JWToken |
| `access_control_properties` | `Any` | Optional | Access Control Properties which are specified for the user via JWToken |
| `variable_values` | `Any` | Optional | Formula Variables which are specified for the user via JWToken |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id6",
  "name": "name6",
  "display_name": "display_name6",
  "visibility": "SHARABLE",
  "author_id": "author_id6",
  "can_change_password": false,
  "complete_detail": false,
  "creation_time_in_millis": 74.38,
  "current_org": {
    "id": 80,
    "name": "name2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

