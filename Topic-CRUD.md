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