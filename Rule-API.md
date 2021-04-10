# REST API for rules
Notes that its not possible to update the Rule, only create/delete
If you require to update a predicate then you can update the predicate refer to the Predicate API
If you require to add/remove a group, then refor to the Group API

## Create 
**URI:**/rules/
**Method:**POST
**Headers:* application/json

          {
            "name":"Rule_2",
            "priority":1,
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



## Delete

## Get Rule by ID

## Get All Rules