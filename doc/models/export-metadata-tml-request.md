
# Export Metadata Tml Request

*This model accepts additional fields of type Any.*

## Structure

`ExportMetadataTmlRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[ExportMetadataTypeInput]`](../../doc/models/export-metadata-type-input.md) | Required | Metadata objects. |
| `export_associated` | `bool` | Optional | Indicates whether to export associated metadata objects of specified metadata objects.<br><br>**Default**: `False` |
| `export_fqn` | `bool` | Optional | Adds FQNs of the referenced objects. For example, if you are exporting a Liveboard and its associated objects,<br>the API returns the Liveboard TML data with the FQNs of the referenced worksheet.<br>If the exported TML data includes FQNs, you don't need to manually add FQNs of the referenced objects during TML import.<br><br>**Default**: `False` |
| `edoc_format` | [`EdocFormat`](../../doc/models/edoc-format.md) | Optional | TML EDOC content format.<br><br>**Note: exporting in YAML format currently requires manual formatting of the output. For more details on the workaround, please click [here](https://developers.thoughtspot.com/docs/known-issues#_version_9_12_0_cl)**<br><br>**Default**: `"JSON"` |
| `export_schema_version` | [`ExportSchemaVersion`](../../doc/models/export-schema-version.md) | Optional | Indicates whether to export worksheet TML in DEFAULT or V1 or V2 version.<br><br>**Default**: `"DEFAULT"` |
| `export_dependent` | `bool` | Optional | Indicates whether to export table while exporting connection.<br><br>**Default**: `False` |
| `export_connection_as_dependent` | `bool` | Optional | Indicates whether to export connection as dependent while exporting table/worksheet/answer/liveboard.<br>This will only be active when export_associated is true.<br><br>**Default**: `False` |
| `all_orgs_override` | `bool` | Optional | Indicates whether to export is happening from all orgs context.<br><br>**Default**: `False` |
| `export_options` | [`ExportOptions`](../../doc/models/export-options.md) | Optional | Flags to specify additional options for export. <br/>  <span class="since-beta-tag">Version: 10.6.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "type": "CONNECTION",
      "identifier": "identifier4",
      "session_identifier": "session_identifier0",
      "generation_number": 244,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "export_associated": false,
  "export_fqn": false,
  "edoc_format": "JSON",
  "export_schema_version": "DEFAULT",
  "export_dependent": false,
  "export_connection_as_dependent": false,
  "all_orgs_override": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

