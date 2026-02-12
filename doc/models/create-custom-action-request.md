
# Create Custom Action Request

*This model accepts additional fields of type Any.*

## Structure

`CreateCustomActionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the custom action. The custom action name must be unique. |
| `action_details` | [`ActionDetailsInputCreate`](../../doc/models/action-details-input-create.md) | Required | Action details includes `Type` and Configuration data for Custom Actions, either Callback or URL is required. |
| `associate_metadata` | [`List[AssociateMetadataInputCreate]`](../../doc/models/associate-metadata-input-create.md) | Optional | Metadata objects to which the custom action needs to be associated. |
| `default_action_config` | [`DefaultActionConfigInputCreate`](../../doc/models/default-action-config-input-create.md) | Optional | Default Custom action configuration. This includes if the custom action is available on all visualizations. By default, a custom action is added to all visualizations and Answers. |
| `group_identifiers` | `List[str]` | Optional | Unique ID or name of the groups that can view and access the custom action. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "action_details": {
    "CALLBACK": {
      "reference": "reference8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "URL": {
      "authentication": {
        "API_Key": {
          "key": "key8",
          "value": "value0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "Basic_Auth": {
          "password": "password2",
          "username": "username2",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "Bearer_Token": "Bearer_Token6",
        "No_Auth": "No_Auth8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "parameters": [
        {
          "key": "key4",
          "value": "value6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "url": "url8",
      "reference": "reference0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "associate_metadata": [
    {
      "action_config": {
        "position": "PRIMARY",
        "visibility": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "identifier": "identifier4",
      "type": "VISUALIZATION",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "action_config": {
        "position": "PRIMARY",
        "visibility": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "identifier": "identifier4",
      "type": "VISUALIZATION",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "default_action_config": {
    "visibility": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "group_identifiers": [
    "group_identifiers0",
    "group_identifiers1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

