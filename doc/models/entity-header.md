
# Entity Header

*This model accepts additional fields of type object.*

## Structure

`EntityHeader`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Description` | `string` | Optional | Description of the data source. |
| `DataSourceName` | `string` | Optional | Display name of the data source. |
| `DataSourceIdentifier` | `string` | Optional | Unique identifier of the data source. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "description": "description2",
  "data_source_name": "data_source_name8",
  "data_source_identifier": "data_source_identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

