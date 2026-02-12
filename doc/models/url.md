
# Url

URL Custom Action Type

*This model accepts additional fields of type Any.*

## Structure

`Url`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authentication` | [`Authentication`](../../doc/models/authentication.md) | Optional | Authorization type for the custom action. |
| `parameters` | [`List[ParametersListItem]`](../../doc/models/parameters-list-item.md) | Optional | Query parameters for url. |
| `url` | `str` | Required | Request Url for the Custom action. |
| `reference` | `str` | Optional | Reference name of the SDK. By default, the value will be set to action name. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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
}
```

