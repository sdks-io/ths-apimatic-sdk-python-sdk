
# Delete Config Request

*This model accepts additional fields of type Any.*

## Structure

`DeleteConfigRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cluster_level` | `bool` | Optional | Applicable when Orgs is enabled in the cluster<br><br>Indicator to consider cluster level or org level config. Set it to false to delete configuration from current org. If set to true, then the configuration at cluster level and orgs that inherited the configuration from cluster level will be deleted.  <br/>  <span class="since-beta-tag">Version: 9.5.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cluster_level": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

