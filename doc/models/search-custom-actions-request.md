
# Search Custom Actions Request

*This model accepts additional fields of type Any.*

## Structure

`SearchCustomActionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `custom_action_identifier` | `str` | Optional | Name or ID of the custom action. |
| `name_pattern` | `str` | Optional | A pattern to match case-insensitive name of the custom-action object. |
| `default_action_config` | [`DefaultActionConfigSearchInput`](../../doc/models/default-action-config-search-input.md) | Optional | Default Custom action configuration. This includes if the custom action is available on all visualizations. By default, a custom action is added to all visualizations and Answers. |
| `include_group_associations` | `bool` | Optional | When set to true, returns the associated groups for a custom action.<br><br>**Default**: `False` |
| `include_metadata_associations` | `bool` | Optional | When set to true, returns the associated metadata for a custom action.<br><br>**Default**: `False` |
| `metadata` | [`List[CustomActionMetadataTypeInput]`](../../doc/models/custom-action-metadata-type-input.md) | Optional | Search with a given metadata identifier. |
| `mtype` | [`Type28`](../../doc/models/type-28.md) | Optional | Filter the action objects based on type |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "include_group_associations": false,
  "include_metadata_associations": false,
  "custom_action_identifier": "custom_action_identifier4",
  "name_pattern": "name_pattern6",
  "default_action_config": {
    "visibility": false,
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

