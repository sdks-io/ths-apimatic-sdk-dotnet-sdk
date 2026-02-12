
# Search Connection Response

*This model accepts additional fields of type object.*

## Structure

`SearchConnectionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | Unique ID of the connection. |
| `Name` | `string` | Required | Name of the connection. |
| `Description` | `string` | Optional | Description of the connection. |
| `DataWarehouseType` | [`DataWarehouseType`](../../doc/models/data-warehouse-type.md) | Required | Type of data warehouse. |
| `DataWarehouseObjects` | [`DataWarehouseObjects`](../../doc/models/data-warehouse-objects.md) | Optional | - |
| `Details` | `object` | Optional | Details of the connection. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "description": "description8",
  "data_warehouse_type": "POSTGRES",
  "data_warehouse_objects": {
    "databases": [
      {
        "name": "name6",
        "schemas": [
          {
            "name": "name4",
            "tables": [
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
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
            "name": "name4",
            "tables": [
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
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
            "name": "name4",
            "tables": [
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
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
        "auto_created": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "name": "name6",
        "schemas": [
          {
            "name": "name4",
            "tables": [
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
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
            "name": "name4",
            "tables": [
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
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
            "name": "name4",
            "tables": [
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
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
        "auto_created": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "name": "name6",
        "schemas": [
          {
            "name": "name4",
            "tables": [
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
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
            "name": "name4",
            "tables": [
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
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
            "name": "name4",
            "tables": [
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
                "exampleAdditionalProperty": {
                  "key1": "val1",
                  "key2": "val2"
                }
              },
              {
                "name": "name8",
                "columns": [
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  },
                  {
                    "name": "name0",
                    "data_type": "data_type8",
                    "is_aggregate": "is_aggregate8",
                    "can_import": false,
                    "selected": false,
                    "is_linked_active": false,
                    "exampleAdditionalProperty": {
                      "key1": "val1",
                      "key2": "val2"
                    }
                  }
                ],
                "type": "type2",
                "description": "description8",
                "selected": false,
                "linked": false,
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
        "auto_created": false,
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
  "details": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

