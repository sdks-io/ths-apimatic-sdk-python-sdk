
# Search Config Request

*This model accepts additional fields of type Any.*

## Structure

`SearchConfigRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifiers` | `List[str]` | Optional | Applicable when Orgs is enabled in the cluster<br><br>List of Org ids or name. Provide value -1 for cluster level. Example : ["OrgID1-or-Name1", "OrgID2-or-Name2"]<br><br>Note: If no value is specified, then the configurations will be returned for all orgs the user has access to  <br/>  <span class="since-beta-tag">Version: 9.5.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifiers": [
    "org_identifiers3",
    "org_identifiers4"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

