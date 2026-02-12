
# Search Metadata Request

*This model accepts additional fields of type Any.*

## Structure

`SearchMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[MetadataListItemInput]`](../../doc/models/metadata-list-item-input.md) | Optional | Metadata objects such as Liveboards, Answers, and Worksheets. |
| `permissions` | [`List[PermissionInput]`](../../doc/models/permission-input.md) | Optional | Object permission details to search by. |
| `created_by_user_identifiers` | `List[str]` | Optional | GUID or name of user who created the metadata object. |
| `dependent_object_version` | [`DependentObjectVersion`](../../doc/models/dependent-object-version.md) | Optional | Version of the dependent table of the metadata objects like Worksheets.<br><br>**Default**: `"V1"` |
| `exclude_objects` | [`List[ExcludeMetadataListItemInput]`](../../doc/models/exclude-metadata-list-item-input.md) | Optional | List of metadata objects to exclude from search. |
| `favorite_object_options` | [`FavoriteObjectOptionsInput`](../../doc/models/favorite-object-options-input.md) | Optional | Options to sort the API response by objects set as favorites<br>for the logged-in user or the users specified in the API request. |
| `include_auto_created_objects` | `bool` | Optional | Includes system-generated metadata objects.<br><br>**Default**: `False` |
| `include_dependent_objects` | `bool` | Optional | Includes dependents of the metadata object specified in the API request.<br>For example, a worksheet can consist of dependent objects such as Liveboards or Answers.<br><br>**Default**: `False` |
| `dependent_objects_record_size` | `int` | Optional | The maximum number of dependents to include per metadata object.<br><br>**Default**: `50` |
| `include_details` | `bool` | Optional | Includes complete details of the metadata objects.<br><br>**Default**: `False` |
| `include_headers` | `bool` | Optional | Includes headers of the metadata objects.<br><br>**Default**: `True` |
| `include_hidden_objects` | `bool` | Optional | Includes details of the hidden objects, such as a column in a worksheet or a table.<br><br>**Default**: `False` |
| `include_incomplete_objects` | `bool` | Optional | Includes objects with incomplete metadata.<br><br>**Default**: `False` |
| `include_visualization_headers` | `bool` | Optional | Includes visualization headers of the specified Liveboard object.<br><br>**Default**: `False` |
| `include_worksheet_search_assist_data` | `bool` | Optional | If search assistance lessons are configured on a worksheet,<br>the API returns the search assist data for Worksheet objects. |
| `modified_by_user_identifiers` | `List[str]` | Optional | Includes ID or names of the users who modified the metadata object. |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of records that should be included. It is recommended to use a smaller `record_size` when fetching dependent objects or any of the additional metadata detail options.<br><br>**Default**: `10` |
| `sort_options` | [`MetadataSearchSortOptions`](../../doc/models/metadata-search-sort-options.md) | Optional | Sort options to filter metadata details. |
| `tag_identifiers` | `List[str]` | Optional | Tags to filter metadata objects by |
| `include_stats` | `bool` | Optional | Indicates whether to include stats of the metadata objects.<br><br>**Default**: `False` |
| `include_discoverable_objects` | `bool` | Optional | <div><span class="since-beta-tag">Version: 10.7.0.cl or later</span></div><br>Boolean to indicate whether to include discoverable metadata objects.<br>**Default**: `True` |
| `show_resolved_parameters` | `bool` | Optional | <div><span class="since-beta-tag">Version: 10.9.0.cl or later</span></div><br>Indicates whether to show resolved parameterised values.<br>**Default**: `False` |
| `liveboard_response_version` | [`LiveboardResponseVersion`](../../doc/models/liveboard-response-version.md) | Optional | Indicates the model version of Liveboard to be attached in metadata detail.<br><br>**Default**: `"V1"` |
| `include_only_published_objects` | `bool` | Optional | <div><span class="since-beta-tag">Version: 10.11.0.cl or later</span></div><br>If only published objects should be returned<br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "dependent_object_version": "V1",
  "include_auto_created_objects": false,
  "include_dependent_objects": false,
  "dependent_objects_record_size": 50,
  "include_details": false,
  "include_headers": true,
  "include_hidden_objects": false,
  "include_incomplete_objects": false,
  "include_visualization_headers": false,
  "record_offset": 0,
  "record_size": 10,
  "include_stats": false,
  "include_discoverable_objects": true,
  "show_resolved_parameters": false,
  "liveboard_response_version": "V1",
  "include_only_published_objects": false,
  "metadata": [
    {
      "identifier": "identifier4",
      "obj_identifier": "obj_identifier0",
      "name_pattern": "name_pattern0",
      "type": "USER",
      "subtypes": [
        "SQL_VIEW",
        "ONE_TO_ONE_LOGICAL"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "obj_identifier": "obj_identifier0",
      "name_pattern": "name_pattern0",
      "type": "USER",
      "subtypes": [
        "SQL_VIEW",
        "ONE_TO_ONE_LOGICAL"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "obj_identifier": "obj_identifier0",
      "name_pattern": "name_pattern0",
      "type": "USER",
      "subtypes": [
        "SQL_VIEW",
        "ONE_TO_ONE_LOGICAL"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "permissions": [
    {
      "principal": {
        "identifier": "identifier2",
        "type": "USER",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "share_mode": "NO_ACCESS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "principal": {
        "identifier": "identifier2",
        "type": "USER",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "share_mode": "NO_ACCESS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "created_by_user_identifiers": [
    "created_by_user_identifiers9",
    "created_by_user_identifiers0",
    "created_by_user_identifiers1"
  ],
  "exclude_objects": [
    {
      "identifier": "identifier4",
      "type": "LOGICAL_TABLE",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "type": "LOGICAL_TABLE",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "type": "LOGICAL_TABLE",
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

