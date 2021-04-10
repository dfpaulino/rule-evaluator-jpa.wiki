# Group API

[Add Group to Parent Group](#AddGroupToParentGroup)

[Delete Child Group](#DeleteChildGroup)

[Delete Predicate From Group](#DeletePredicateFromGroup)

[Add Predicate To Group](#AddPredicateToGroup)

[Get Group by Id](#GetGroupById)


## AddGroupToParentGroup
add a group to the groupList of an already existent group (parent)

**URI**  /groups/{id}
**Method** POST

**Request Body**


```
{
	"logicalOperation":"AND",
	"predicateLeaves":[
		{
		"type":"integer",
		"operation":"EQ",
		"tag":"age",
		"value":"40"
		}
		
		]
}
```

**Response body**
The response body will contail the full structure of the parent group (after the update)
```
{
  "logicalOperation": "AND",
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
                  "id": 5,
                  "createTime": "2021-04-10T17:55:22.708+00:00",
                  "updateTime": null,
                  "type": "integer",
                  "operation": "EQ",
                  "tag": "age",
                  "value": "40",
                  "_links": {
                    "self": {
                      "href": "http://localhost:8080/predicates/0"
                    },
                    "deletePredicate": {
                      "href": "http://localhost:8080/groups/0/predicate/0"
                    }
                  }
                }
              ]
            }
          },
          "_links": {
            "self": {
              "href": "http://localhost:8080/groups/0"
            },
            "deleteChildGroup": {
              "href": "http://localhost:8080/groups/3/group/0"
            }
          }
        }
      ]
    }
  },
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
    }
  }
}

```

## DeleteChildGroup
delete a group from the groupList of an already existent group (parent)

**URI:**  /groups/{parentId}/group/{childId}
**Method:** DELETE

The response will be the representation of the group parent after the update
**Response Body**
```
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
    }
  }
}

```


## DeletePredicateFromGroup
**URI**  /groups/{id}/predicate/{predicateId}
**Method** DELETE

**Response Body**

```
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
    }
  }
}
```


## AddPredicateToGroup

**URI** /groups/{id}/predicate
**METHOD** POST

**Request Body**

```
{
  "type": "string",
  "operation": "EQ",
  "tag": "string",
  "value": "string"
}

```

**Response Body**

```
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
        },
        {
          "id": 6,
          "createTime": "2021-04-10T18:48:24.456+00:00",
          "updateTime": null,
          "type": "string",
          "operation": "EQ",
          "tag": "string",
          "value": "string",
          "_links": {
            "self": {
              "href": "http://localhost:8080/predicates/0"
            },
            "deletePredicate": {
              "href": "http://localhost:8080/groups/3/predicate/0"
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
      "href": "http://localhost:8080/groups/0/group/3"
    }
  }
}

```

## GetGroupById
get the complete definition for a group id

**URI:** /groups/{id}

**Response Body **
```
{
  "logicalOperation": "AND",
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
                  "id": 5,
                  "createTime": "2021-04-10T17:55:22.708+00:00",
                  "updateTime": null,
                  "type": "integer",
                  "operation": "EQ",
                  "tag": "age",
                  "value": "40",
                  "_links": {
                    "self": {
                      "href": "http://localhost:8080/predicates/5"
                    },
                    "deletePredicate": {
                      "href": "http://localhost:8080/groups/4/predicate/5"
                    }
                  }
                }
              ]
            }
          },
          "_links": {
            "self": {
              "href": "http://localhost:8080/groups/4"
            },
            "deleteChildGroup": {
              "href": "http://localhost:8080/groups/3/group/4"
            }
          }
        }
      ]
    }
  },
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
    }
  }
}

```