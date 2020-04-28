# Exemplos de estrutura do Banco

O banco contém collection para cada aplicação. Cada documento é uma distribuição, e cada distribuição contem um array com os ambientes. Cada ambiente contem um json que representa o WebConfig.

     // Collection Configs
    {
      "_id": "id001",
      "application": "Application 01",
      "distribution": "Brazil",
      "enviroment": "preProd",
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