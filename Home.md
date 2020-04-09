# Exemplos de estrutura do Banco

O banco contém collection para cada aplicação. Cada documento é uma distribuição, e cada distribuição contem um array com os ambientes. Cada ambiente contem um json que representa o WebConfig.

    // Collection App

    {
      "App": [
        {
          "Distribution1": {
            "enviroments": [
              {
                "name": "preProd",
                "webConfig": {
                  "children": [
                  {
                    "configSections": {
                      "name": {
                        "value": "entityFramework",
                        "tagDescription": "texto de explicação"
                      },
                      "type": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                      "children" : [
                        {
                          "section": {
                            "name": 
                            {
                            "value": "entityFramework", 
                            "tagDescription": "texto de explicação"
                            },
                            "type": {
                              "value": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                              "tagDescription": "texto de explicação"
                            },
                            "requirePermission": {
                              "value": "false",
                              "tagDescription": "texto de explicação"
                            }
                          }
                        }
                      ]
                    }
                  }
                ]}
              },
              {
                "name": "prod",
                "webConfig": {
                  "children": [
                  {
                    "configSections": {
                      "name": {
                        "value": "entityFramework",
                        "tagDescription": "texto de explicação"
                      },
                      "type": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                      "children" : [
                        {
                          "section": {
                            "name": 
                            {
                            "value": "entityFramework", 
                            "tagDescription": "texto de explicação"
                            },
                            "type": {
                              "value": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                              "tagDescription": "texto de explicação"
                            },
                            "requirePermission": {
                              "value": "false",
                              "tagDescription": "texto de explicação"
                            }
                          }
                        }
                      ]
                    }
                  }
                ]}
              }
            ]
          }
        },
        {
          "Distribution2": {
            "enviroments": [
              {
                "name": "preProd",
                "webConfig": {
                  "children": [
                  {
                    "configSections": {
                      "name": {
                        "value": "entityFramework",
                        "tagDescription": "texto de explicação"
                      },
                      "type": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                      "children" : [
                        {
                          "section": {
                            "name": 
                            {
                            "value": "entityFramework", 
                            "tagDescription": "texto de explicação"
                            },
                            "type": {
                              "value": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                              "tagDescription": "texto de explicação"
                            },
                            "requirePermission": {
                              "value": "false",
                              "tagDescription": "texto de explicação"
                            }
                          }
                        }
                      ]
                    }
                  }
                ]}
              },
              {
                "name": "prod",
                "webConfig": {
                  "children": [
                  {
                    "configSections": {
                      "name": {
                        "value": "entityFramework",
                        "tagDescription": "texto de explicação"
                      },
                      "type": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                      "children" : [
                        {
                          "section": {
                            "name": 
                            {
                            "value": "entityFramework", 
                            "tagDescription": "texto de explicação"
                            },
                            "type": {
                              "value": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                              "tagDescription": "texto de explicação"
                            },
                            "requirePermission": {
                              "value": "false",
                              "tagDescription": "texto de explicação"
                            }
                          }
                        }
                      ]
                    }
                  }
                ]}
              }
            ]
          }
        }
      ]
    }

    // Colection WebAPI
    {
      "WebAPI": [
        {
          "Distribution1": {
            "enviroments": [
              {
                "name": "preProd",
                "webConfig": {
                  "children": [
                  {
                    "configSections": {
                      "name": {
                        "value": "entityFramework",
                        "tagDescription": "texto de explicação"
                      },
                      "type": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                      "children" : [
                        {
                          "section": {
                            "name": 
                            {
                            "value": "entityFramework", 
                            "tagDescription": "texto de explicação"
                            },
                            "type": {
                              "value": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                              "tagDescription": "texto de explicação"
                            },
                            "requirePermission": {
                              "value": "false",
                              "tagDescription": "texto de explicação"
                            }
                          }
                        }
                      ]
                    }
                  }
                ]}
              },
              {
                "name": "prod",
                "webConfig": {
                  "children": [
                  {
                    "configSections": {
                      "name": {
                        "value": "entityFramework",
                        "tagDescription": "texto de explicação"
                      },
                      "type": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                      "children" : [
                        {
                          "section": {
                            "name": 
                            {
                            "value": "entityFramework", 
                            "tagDescription": "texto de explicação"
                            },
                            "type": {
                              "value": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                              "tagDescription": "texto de explicação"
                            },
                            "requirePermission": {
                              "value": "false",
                              "tagDescription": "texto de explicação"
                            }
                          }
                        }
                      ]
                    }
                  }
                ]}
              }
            ]
          }
        },
        {
          "Distribution2": {
            "enviroments": [
              {
                "name": "preProd",
                "webConfig": {
                  "children": [
                  {
                    "configSections": {
                      "name": {
                        "value": "entityFramework",
                        "tagDescription": "texto de explicação"
                      },
                      "type": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                      "children" : [
                        {
                          "section": {
                            "name": 
                            {
                            "value": "entityFramework", 
                            "tagDescription": "texto de explicação"
                            },
                            "type": {
                              "value": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                              "tagDescription": "texto de explicação"
                            },
                            "requirePermission": {
                              "value": "false",
                              "tagDescription": "texto de explicação"
                            }
                          }
                        }
                      ]
                    }
                  }
                ]}
              },
              {
                "name": "prod",
                "webConfig": {
                  "children": [
                  {
                    "configSections": {
                      "name": {
                        "value": "entityFramework",
                        "tagDescription": "texto de explicação"
                      },
                      "type": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                      "children" : [
                        {
                          "section": {
                            "name": 
                            {
                            "value": "entityFramework", 
                            "tagDescription": "texto de explicação"
                            },
                            "type": {
                              "value": "System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089",
                              "tagDescription": "texto de explicação"
                            },
                            "requirePermission": {
                              "value": "false",
                              "tagDescription": "texto de explicação"
                            }
                          }
                        }
                      ]
                    }
                  }
                ]}
              }
            ]
          }
        }
      ]
    }
