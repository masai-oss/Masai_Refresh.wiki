# Get Topics and proficiency
GET `/api/topic/summary`

PARAMS
* Header: `Authorization: Bearer <Token>`

RESPONSE 

Success : (Status Code: 200)
```
{
    "error": false,
    "data": [
        {
            "_id": "603fab1ce066580e7f71b0f2",
            "name": "HTML",
            "total_questions": 2,
            "proficiency":{
                "correct" : 5,
                "wrong" : 5,
                "skipped" : 5,
             }
        },
        {
            "_id": "603fab2de066580e7f71b0f3",
            "name": "DS_ALGO",
            "total_questions": 0,
            "proficiency":{
                "correct" : 5,
                "wrong" : 5,
                "skipped" : 5,
             }
        },
        {
            "_id": "603fab3ae066580e7f71b0f4",
            "name": "CSS",
            "total_questions": 1,
            "proficiency":{
                "correct" : 5,
                "wrong" : 5,
                "skipped" : 5,
             }
        },
        {
            "_id": "603fabc06ce2880fd2936475",
            "name": "REACT",
            "total_questions": 0,
            "proficiency":{
                "correct" : 5,
                "wrong" : 5,
                "skipped" : 5,
             }
        },
        {
            "_id": "603fb0b31eceff17197a18cf",
            "name": "EXPRESS",
            "total_questions": 1,
            "proficiency":{
                "correct" : 5,
                "wrong" : 5,
                "skipped" : 5,
             }
        }
    ]
}
```

Failure : (Status Code: 400)

```
    {
      error: true,
      message: "Something Went Wrong",
      reason: err,
    }
```
