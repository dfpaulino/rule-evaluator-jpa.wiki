# REST API for rules
Notes that its not possible to update the Rule, only create/delete
If you require to update a predicate then you can update the predicate refer to the Predicate API
If you require to add/remove a group, then refer to the Group API

[Create](#Create)

[Delete Rule](#Delete)

[Get Rule by Id](#GetRuleByID)

[Get All Rules](#GetAllRules)

[Add Action to Rule](#AddActionToRule)

[Delete actions](#DeleteActionFromRule)





## Create 
**URI:**/rules/
**Method:**POST
**Headers:* application/json
**Request Body:**

```
          {
            "name":"Rule_2",
            "priority":1,
            "filter":"some filter name",
            "actions":[
                {
                    "type":"SMS",
                    "data":"send SMS",
                    "priority":1
                },
                {
                    "type":"EMAIL",
                    "data":"send EMAIL",
                    "priority":2
                }
            ],
            "groupComposite":{
              "logicalOperation":"OR",
              "groupComposites":[
               {
                 "logicalOperation":"AND",
                 "predicateLeaves":[
                   {
                      "type":"string",
                      "operation":"EQ",
                      "tag":"liquid",
                      "value":"water"
                   },
                   {
                      "type":"long",
                      "operation":"GTE",
                      "tag":"amount",
                      "value":"1000000"
                  }
                ]
             },
             {
              "logicalOperation":"AND",
              "predicateLeaves":[
                 {
                    "type":"string",
                    "operation":"EQ",
                    "tag":"season",
                    "value":"spring"
                 },
                 {
                    "type":"integer",
                    "operation":"GTE",
                    "tag":"age",
                    "value":"18"
                 }
               ]
            }
       ]
     }
   }
```


## Delete

**URI:**/rules/{id}
**Method:**DELETE





## GetRuleByID

**URI:**/rules/{id}
**Method:**GET
**Headers:* Accept:application/json

**Response Body**
```
{
  "id": 1,
  "name": "Rule_1",
  "priority": 1,
  "filter" : "some filter name",
    "actions": {
        "_embedded": {
            "actionList": [
                {
                    "id": 1,
                    "createTime": "2021-09-07T20:25:59.000+00:00",
                    "updateTime": null,
                    "type": "SMS",
                    "data": "message SMS",
                    "priority": 1,
                    "_links": {
                        "delete": {
                            "href": "http://localhost:8080/rules/1/action/1"
                        }
                    }
                },
                {
                    "id": 2,
                    "createTime": "2021-09-07T20:25:59.000+00:00",
                    "updateTime": null,
                    "type": "EMAIL",
                    "data": "message EMAIL",
                    "priority": 2,
                    "_links": {
                        "delete": {
                            "href": "http://localhost:8080/rules/1/action/2"
                        }
                    }
                }
            ]
        }
    },
  "group": {
    "logicalOperation": "OR",
    "groups": {
      "_embedded": {
        "groupCompositeRepresentationModelList": [
          {
            "logicalOperation": "AND",
            "groups": {},
            "predicates": {
              "_embedded": {
                "predicateLeafList": [
                  {
                    "id": 1,
                    "createTime": "2021-04-10T17:07:44.764+00:00",
                    "updateTime": null,
                    "type": "string",
                    "operation": "CONTAINS",
                    "tag": "tagStr",
                    "value": "spring",
                    "_links": {
                      "self": {
                        "href": "http://localhost:8080/predicates/1"
                      },
                      "deletePredicate": {
                        "href": "http://localhost:8080/groups/2/predicate/1"
                      }
                    }
                  },
                  {
                    "id": 2,
                    "createTime": "2021-04-10T17:07:44.768+00:00",
                    "updateTime": null,
                    "type": "integer",
                    "operation": "EQ",
                    "tag": "tag",
                    "value": "123",
                    "_links": {
                      "self": {
                        "href": "http://localhost:8080/predicates/2"
                      },
                      "deletePredicate": {
                        "href": "http://localhost:8080/groups/2/predicate/2"
                      }
                    }
                  }
                ]
              }
            },
            "_links": {
              "self": {
                "href": "http://localhost:8080/groups/2"
              },
              "deleteChildGroup": {
                "href": "http://localhost:8080/groups/1/group/2"
              }
            }
          },
          {
            "logicalOperation": "AND",
            "groups": {},
            "predicates": {
              "_embedded": {
                "predicateLeafList": [
                  {
                    "id": 3,
                    "createTime": "2021-04-10T17:07:44.777+00:00",
                    "updateTime": null,
                    "type": "string",
                    "operation": "EQ",
                    "tag": "tagStr2",
                    "value": "water",
                    "_links": {
                      "self": {
                        "href": "http://localhost:8080/predicates/3"
                      },
                      "deletePredicate": {
                        "href": "http://localhost:8080/groups/3/predicate/3"
                      }
                    }
                  },
                  {
                    "id": 4,
                    "createTime": "2021-04-10T17:07:44.779+00:00",
                    "updateTime": null,
                    "type": "long",
                    "operation": "GTE",
                    "tag": "tag2",
                    "value": "999999999999999",
                    "_links": {
                      "self": {
                        "href": "http://localhost:8080/predicates/4"
                      },
                      "deletePredicate": {
                        "href": "http://localhost:8080/groups/3/predicate/4"
                      }
                    }
                  }
                ]
              }
            },
            "_links": {
              "self": {
                "href": "http://localhost:8080/groups/3"
              },
              "deleteChildGroup": {
                "href": "http://localhost:8080/groups/1/group/3"
              }
            }
          }
        ]
      }
    },
    "predicates": {},
    "_links": {
      "self": {
        "href": "http://localhost:8080/groups/1"
      }
    }
  }
}
```



## GetAllRules

**URI:**/rules
**Method:**GET
**Headers:* Accept:application/json

```
{
  "_embedded": {
    "simpleRuleDtoList": [
      {
        "id": 1,
        "name": "Rule_1",
        "priority": 1,
        "actions": null,
        "_links": {
          "self": {
            "href": "http://localhost:8080/rules/1"
          }
        }
      }
    ]
  }
}

```

## AddActionToRule

**URI:**/rules/{id}/action

**Method:**PUT

**Headers:* Content-Type:application/json

**Request Body:**

```
   {
    "type":"LIGHT",
    "data":"blink",
    "priority":1
   }
```

## DeleteActionFromRule

**URI:**/rules/{id}/action/{actionId}

**Method:**delete

**Headers:* application/json

