
# Collection Delete Response

Response object for delete collection operation.

*This model accepts additional fields of type Any.*

## Structure

`CollectionDeleteResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_deleted` | [`List[CollectionDeleteTypeIdentifiers]`](../../doc/models/collection-delete-type-identifiers.md) | Optional | List of metadata objects that were successfully deleted. |
| `metadata_skipped` | [`List[CollectionDeleteTypeIdentifiers]`](../../doc/models/collection-delete-type-identifiers.md) | Optional | List of metadata objects that were skipped during deletion.<br>Objects may be skipped due to lack of permissions, dependencies, or other constraints. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_deleted": [
    {
      "type": "type8",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
          "name": "name4",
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
    },
    {
      "type": "type8",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
          "name": "name4",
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
    },
    {
      "type": "type8",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
          "name": "name4",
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
  ],
  "metadata_skipped": [
    {
      "type": "type2",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
          "name": "name4",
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
    },
    {
      "type": "type2",
      "identifiers": [
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id4",
          "name": "name4",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

