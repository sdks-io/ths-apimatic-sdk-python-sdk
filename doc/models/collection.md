
# Collection

Response object for a collection.

*This model accepts additional fields of type Any.*

## Structure

`Collection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier of the collection. |
| `name` | `str` | Required | Name of the collection. |
| `description` | `str` | Optional | Description of the collection. |
| `metadata` | [`List[CollectionMetadataItem]`](../../doc/models/collection-metadata-item.md) | Optional | Metadata objects in the collection. |
| `created_at` | `str` | Optional | Creation timestamp in milliseconds. |
| `updated_at` | `str` | Optional | Last updated timestamp in milliseconds. |
| `author_name` | `str` | Optional | Name of the author who created the collection. |
| `author_id` | `str` | Optional | Unique identifier of the author. |
| `org` | [`CollectionEntityIdentifier`](../../doc/models/collection-entity-identifier.md) | Optional | Entity identifier with name. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id0",
  "name": "name0",
  "description": "description0",
  "metadata": [
    {
      "type": "type6",
      "identifiers": [
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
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
      "type": "type6",
      "identifiers": [
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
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
      "type": "type6",
      "identifiers": [
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "identifier": "identifier8",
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
  "created_at": "created_at8",
  "updated_at": "updated_at6",
  "author_name": "author_name4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

