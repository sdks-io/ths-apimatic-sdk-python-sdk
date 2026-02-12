
# Search Connection Response

*This model accepts additional fields of type Any.*

## Structure

`SearchConnectionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique ID of the connection. |
| `name` | `str` | Required | Name of the connection. |
| `description` | `str` | Optional | Description of the connection. |
| `data_warehouse_type` | [`DataWarehouseType`](../../doc/models/data-warehouse-type.md) | Required | Type of data warehouse. |
| `data_warehouse_objects` | [`DataWarehouseObjects`](../../doc/models/data-warehouse-objects.md) | Optional | - |
| `details` | `Any` | Optional | Details of the connection. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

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

