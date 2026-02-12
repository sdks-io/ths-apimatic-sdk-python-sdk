
# Recipient Details Input

Recipients of the scheduled job notification.

*This model accepts additional fields of type Any.*

## Structure

`RecipientDetailsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emails` | `List[str]` | Optional | Emails of the recipients. |
| `principals` | [`List[PrincipalsListItemInput]`](../../doc/models/principals-list-item-input.md) | Optional | User or groups to be set as recipients of the schedule notifications. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "emails": [
    "emails9",
    "emails0",
    "emails1"
  ],
  "principals": [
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

