
# Revoke Refresh Tokens Request

*This model accepts additional fields of type Any.*

## Structure

`RevokeRefreshTokensRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `configuration_identifiers` | `List[str]` | Optional | Unique ID or name of the configuration. When provided, the refresh tokens of the users associated with the connection configuration will be revoked. |
| `user_identifiers` | `List[str]` | Optional | Unique ID or name of the users. When provided, the refresh tokens of the specified users will be revoked. If the request includes the user ID or name of the connection author, their token will also be revoked. |
| `org_identifiers` | `List[str]` | Optional | Unique ID or name of the Org. When provided, the refresh tokens of all users associated with the published connection in the Org will be revoked. This parameter is valid only for published connections. Using it with unpublished connections will result in an error. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "configuration_identifiers": [
    "configuration_identifiers6",
    "configuration_identifiers5"
  ],
  "user_identifiers": [
    "user_identifiers4"
  ],
  "org_identifiers": [
    "org_identifiers9",
    "org_identifiers0",
    "org_identifiers1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

