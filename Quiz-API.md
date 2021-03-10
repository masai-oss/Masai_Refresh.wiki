# Start Attempt
POST `/api/quiz/attempt/:questionNo`

PARAMS (Start Quiz)
* Header: `Bearer Token`
* PARAMS: `1`
* Body: 
```
   {
      "topic": "javascript",
      "topicId" : 603fab3aet66580e7f71t0f4
      "status" : "begin"
   }
```

PARAMS (Next Questions) `Before Requesting next question call Answer API`
* Header: `Bearer Token`
* PARAMS: `Next Question No`
* Body: 
```
   {
      quizId: "s0jdf-sld2f-w6ri-kmx8",
      status: "continue"
   }
```

RESPONSE 

Success : (Status Code: 200)
```
    { 
       error: false, 
       quizId: "s0jdf-sld2f-w6ri-kmx8"
       total: 5,
       current: "Question No",
       question: one of (MCQ || TF || SHORT) Question
    }
```

Failure : (Status code: 400)
`If Answer API was not called before next question`

```
    {
      error: true,
      message: "Record Answer before Moving to next question",
    }
```

```
    {
      error: true,
      message: "Something Went Wrong",
      reason: err,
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

