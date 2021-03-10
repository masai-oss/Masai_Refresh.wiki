# Start Attempt
POST `/api/attempt`

PARAMS (Start Quiz)
* Header: `Bearer Token`
* PARAMS: `1`
* Body: 
```
{
    "topic_id": "6047278673ec24bb3b12ebfd",
    "size": 10    // default is 5. If only 5 is required, size is not required
}
```

RESPONSE 

Success : (Status Code: 200)
```
{
    "error": false,
    "data": {
        "questions": [
            "6047cbdb791203d645acb097",
            "6047cbdb791203d645acb094",
            "6047cbdb791203d645acb070",
            "6047cbdb791203d645acb05f",
            "6047cbdb791203d645acb07c",
            "6047cbdb791203d645acb073",
            "6047cbdb791203d645acb061",
            "6047cbdb791203d645acb093",
            "6047cbdb791203d645acb099",
            "6047cbdb791203d645acb08b"
        ],
        "attempt_id": "6048b70214799d9df0442bc3",
        "submission_id": "60471ea5e8017b0654fef615"
    }
}
```

Failure : (Status code: 400)
`If wrong Topic ID is sent in body`

```
{
    "error": true,
    "message": {}
}
```



# Answer

POST `/api/quiz/answer/:questionNo`

PARAMS 
* Header: `Bearer Token`
* PARAMS: `Question No`
* Body: 
```
   {
      "topic": "javascript",
      "quizId": "s0jdf-sld2f-w6ri-kmx8",
      "questionId: "boiwe-56sd-sdf562-sf",
      "type" : "SHORT || TF || MCQ",
      "answer": "(MCQ : option no, TF : True || False, SHORT : Response) if skipped send -1"
   }
```

RESPONSE 

Success : (Status Code: 200)
```
    { 
       error: false, 
       message: "Answer Recorded successfully"
    }
```

Failure : (Status code: 400)
```
    {
      error: true,
      message: "Something Went Wrong",
      reason: err,
    }
```

# Result
GET `/api/quiz/result/:quizId`

PARAMS 
* Header: `Bearer Token`
* PARAMS: `quizId`

RESPONSE 

Success : (Status Code: 200)
```
    { 
       error: false, 
       result:[
                  {
                     "statement" :  one of (MCQ || TF || SHORT) Question,
                     "outcome" : (SKIPPED/CORRECT/WRONG), "for MCQ || TF || SHORT"
                     "correct" : "answer", "for MCQ || TF || SHORT"
                     "response" : "User Response for SHORT || TF || MCQ if skipped will get Skipped",
                  }
              ]
    }
```

Failure : (Status code: 400)
```
    {
      error: true,
      message: "Something Went Wrong",
      reason: err,
    }
```

