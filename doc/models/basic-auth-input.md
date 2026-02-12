
# Basic Auth Input

Basic Auth: Basic authentication involves sending a verified username and password with your request.

*This model accepts additional fields of type Any.*

## Structure

`BasicAuthInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `password` | `str` | Optional | Password for the basic authentication |
| `username` | `str` | Optional | Username for the basic authentication |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "password": "password2",
  "username": "username8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

