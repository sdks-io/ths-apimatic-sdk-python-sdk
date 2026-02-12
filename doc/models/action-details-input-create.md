
# Action Details Input Create

Action details includes Type and Configuration for Custom Actions, either Callback or URL is required.
When both callback and url are provided, callback would be considered

*This model accepts additional fields of type Any.*

## Structure

`ActionDetailsInputCreate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `callback` | [`CallbackInputMandatory`](../../doc/models/callback-input-mandatory.md) | Optional | CALLBACK Custom Action Type |
| `url` | [`UrlInputMandatory`](../../doc/models/url-input-mandatory.md) | Optional | URL Custom Action Type |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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
}
```

