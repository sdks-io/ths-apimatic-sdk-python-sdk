
# Recipient Details

Recipient configuration which includes email address, ID or name of the users and groups.

*This model accepts additional fields of type Any.*

## Structure

`RecipientDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emails` | `List[str]` | Optional | Emails of the recipients. Specify email address if the recipient is not a ThoughtSpot user. |
| `principals` | [`List[PrincipalsListItem]`](../../doc/models/principals-list-item.md) | Optional | List of user or groups to subscribe for the scheduled job notifications. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "emails": [
    "emails5",
    "emails6"
  ],
  "principals": [
    {
      "identifier": "identifier6",
      "type": "type4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier6",
      "type": "type4",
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

