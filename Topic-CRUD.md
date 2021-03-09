# Get All Topics
GET `/api/topic/`

* Header: 
  * `Authorization: Bearer <Token>`

RESPONSE 

Success : (Status Code: 200)
```
{
    "error": false,
    "data": [
        {
            "questions": [],
            "_id": "603d296ad6e83884ebcb0149",
            "name": "CSS",
            "icon": "./path"
        },
        {
            "questions": [
                {
                    "stats": {
                        "alloted": 0,
                        "skipped": 0,
                        "correct": 0,
                        "wrong": 0
                    },
                    "id": "2d05c90b-faed-4ca1-abb5-85510339cd89",
                    "type": "MCQ",
                    "statement": "What will be the output of the following JavaScript code? \n```javascript \n[1, 2, 3].map(num => {  \nif (typeof num === 'number') return;  \nreturn num * 2;});\n```",
                    "explanation": "The above code snippet returns undefined.",
                    "options": [
                        {
                            "text": "Prints the contents of each property of o",
                            "correct": false
                        },
                        {
                            "text": "Returns undefined",
                            "correct": true
                        }
                    ]
                }
            ],
            "_id": "603d51f8c9e277c4ad97be82",
            "name": "HTML",
            "icon": "./path"
        },
        {
            "questions": [
                {
                    "stats": {
                        "alloted": 1,
                        "skipped": 2,
                        "correct": 0,
                        "wrong": 0
                    },
                    "id": "3dc5e8c0-b1a8-45d7-b9fd-aa95de9f3cb3",
                    "type": "SHORT",
                    "statement": "What is the difference between `canvas` and `svg`?",
                    "answer": "* SVG has better scalability. So it can be printed with high quality at any resolution.\n* Canvas has poor scalability. Hence it is not suitable for printing on higher resolution",
                    "explanation": "Block Test More shape Text",
                    "options": []
                }
            ],
            "_id": "603dadd4f9f62e1ffacc407f",
            "name": "JAVASCRIPT",
            "icon": "./path"
        }
    ]
}
```


# Get Topics Summary (USER)
GET `/api/topic/summary`

* Header: 
  * `Authorization: Bearer <Token>`

RESPONSE 

Success : (Status Code: 200)
```
{
    "error": false,
    "data": [
        {
            "_id": "603fab1ce066580e7f71b0f2",
            "name": "HTML",
            "total_questions": 2
        },
        {
            "_id": "603fab2de066580e7f71b0f3",
            "name": "DS_ALGO",
            "total_questions": 0
        },
        {
            "_id": "603fab3ae066580e7f71b0f4",
            "name": "CSS",
            "total_questions": 1
        },
        {
            "_id": "603fabc06ce2880fd2936475",
            "name": "REACT",
            "total_questions": 0
        },
        {
            "_id": "603fb0b31eceff17197a18cf",
            "name": "EXPRESS",
            "total_questions": 1
        }
    ]
}
```


# Get Topic By ID
GET `/api/topic/id/:id`

* Params: 
  * `id : <topic id>`

* Header: 
  * `Authorization: Bearer <Token>`

RESPONSE 

Success : (Status Code: 200)
```
{
    "error": false,
    "data": {
        "questions": [
            {
                "stats": {
                    "alloted": 0,
                    "skipped": 0,
                    "correct": 0,
                    "wrong": 0
                },
                "id": "2d05c90b-faed-4ca1-abb5-85510339cd89",
                "type": "MCQ",
                "statement": "What will be the output of the following JavaScript code? \n```javascript \n[1, 2, 3].map(num => {  \nif (typeof num === 'number') return;  \nreturn num * 2;});\n```",
                "explanation": "The above code snippet returns undefined.",
                "options": [
                    {
                        "text": "Prints the contents of each property of o",
                        "correct": false
                    },
                    {
                        "text": "Returns undefined",
                        "correct": true
                    }
                ]
            }
        ],
        "_id": "603d51f8c9e277c4ad97be82",
        "name": "HTML",
        "icon": "./path"
    }
}
```

Failure : (Status code: 400) - When given wrong ID
```
{
    "error": true,
    "message": {
        "stringValue": "\"603d51f8c9e277c4ad97be8\"",
        "kind": "ObjectId",
        "value": "603d51f8c9e277c4ad97be8",
        "path": "_id",
        "reason": {}
    }
}
```


# Get Topic By Topic name
GET `/api/topic/name/:name`

* Params: 
  * `name : <topic name>`

* Header: 
  * `Authorization: Bearer <Token>`

RESPONSE 

Success : (Status Code: 200)
```
{
    "error": false,
    "data": {
        "questions": [],
        "_id": "603f97b5177f3ff20c119f05",
        "name": "HTML",
        "icon": "./path"
    }
}
```

Failure : (Status code: 404) - When given wrong name
```
{
    "error": true,
    "message": "Given topic name does not exist"
}
```

# Add a Topic
POST `/api/topic/create`

* Header: 
  * `Authorization: Bearer <Token>`
* Body
```
{
    "name": "REACT",
    "icon": "./path2"
}
```

RESPONSE 
Success : (Status Code: 200)
```
{
    "error": false,
    "message": "The topic has been created."
}
```
FAILURE : (Status Code: 409) - If the topic name already exists
```
{
    "error": true,
    "message": "The topic cannot be created as it already exists."
}
```

# Delete a Topic
DELETE `/api/topic/:id`

* Header: 
  * `Authorization: Bearer <Token>`
* Param
  * `id: <topic_id>`


RESPONSE 
Success : (Status Code: 200)
```
{
    "error": false,
    "message": "The topic has been deleted"
}
```
FAILURE : (Status Code: 404) - If the topic id does not exist
```
{
    "error": true,
    "message": "The Topic could not be deleted as the information provided could not match any record"
}
```
FAILURE : (Status Code: 400) - When Topic name does not match the available Enums
```
{
    "error": true,
    "message": {
        "errors": {
            "name": {
                "name": "ValidatorError",
                "message": "`NEW` is not a valid enum value for path `name`.",
                "properties": {
                    "message": "`NEW` is not a valid enum value for path `name`.",
                    "type": "enum",
                    "enumValues": [
                        "JAVASCRIPT",
                        "CSS",
                        "HTML",
                        "DS_ALGO",
                        "REACT",
                        "EXPRESS",
                        "MONGO_DB",
                        "NODE_JS"
                    ],
                    "path": "name",
                    "value": "NEW"
                },
                "kind": "enum",
                "path": "name",
                "value": "NEW"
            }
        },
        "_message": "topics validation failed",
        "name": "ValidationError",
        "message": "topics validation failed: name: `NEW` is not a valid enum value for path `name`."
    }
}
```

# Edit a Topic
PATCH `/api/topic/:id`

* Header: 
  * `Authorization: Bearer <Token>`
* Param
  * `id: <topic_id>`
* Body
```
{
    "icon" : "/path667"
}
```


RESPONSE 
Success : (Status Code: 200)
```
{
    "error": false,
    "message": "The topic has been updated"
}
```
FAILURE : (Status Code: 400) - If the topic id does not exist
```
{
    "error": true,
    "message": {
        "stringValue": "\"603fab3ae066580e7f71b0f\"",
        "kind": "ObjectId",
        "value": "603fab3ae066580e7f71b0f",
        "path": "_id",
        "reason": {}
    }
}
```

# Replace a Topic
PUT `/api/topic/:id`

* Header: 
  * `Authorization: Bearer <Token>`
* Param
  * `id: <topic_id>`
* Body
```
{
    "name" : "DS_ALGO",
    "icon" : "/path667"
}
```


RESPONSE 
Success : (Status Code: 200)
```
{
    "error": false,
    "message": "The topic has been replaced"
}
```
FAILURE : (Status Code: 400) - If the topic id does not exist
```
{
    "error": true,
    "message": {
        "stringValue": "\"603fab2de066580e7f71b0f\"",
        "kind": "ObjectId",
        "value": "603fab2de066580e7f71b0f",
        "path": "_id",
        "reason": {}
    }
}
```
FAILURE : (Status Code: 400) - Duplicate Topic Name
```
{
    "error": true,
    "message": {
        "driver": true,
        "name": "MongoError",
        "index": 0,
        "code": 11000,
        "keyPattern": {
            "name": 1
        },
        "keyValue": {
            "name": "REACT"
        }
    }
}
```