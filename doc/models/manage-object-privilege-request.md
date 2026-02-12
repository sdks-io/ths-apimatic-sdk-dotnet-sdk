
# Manage Object Privilege Request

*This model accepts additional fields of type object.*

## Structure

`ManageObjectPrivilegeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Operation` | [`Operation7`](../../doc/models/operation-7.md) | Required | Operation to perform to manage object privileges. Available operations are: `ADD`, `REMOVE`. |
| `MetadataType` | `string` | Required, Constant | Type of metadata objects on which you want to perform the operation. For now only LOGICAL_TABLE is supported. It may be extended to other metadata types in the future.<br><br>**Value**: `"LOGICAL_TABLE"` |
| `ObjectPrivilegeTypes` | [`List<ObjectPrivilegeType>`](../../doc/models/object-privilege-type.md) | Required | List of object privilege types on which you want to perform the operation. |
| `MetadataIdentifiers` | `List<string>` | Required | List of metadata identifiers (GUID or name) on which you want to perform the operation. |
| `Principals` | [`List<PrincipalsInput>`](../../doc/models/principals-input.md) | Required | User or group objects (GUID or name) to which you want to apply the given operation and given object privileges. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "ADD",
  "metadata_type": "LOGICAL_TABLE",
  "object_privilege_types": [
    "SPOTTER_COACHING_PRIVILEGE",
    "SPOTTER_COACHING_PRIVILEGE",
    "SPOTTER_COACHING_PRIVILEGE"
  ],
  "metadata_identifiers": [
    "metadata_identifiers5",
    "metadata_identifiers4"
  ],
  "principals": [
    {
      "identifier": "identifier6",
      "type": "USER",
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

