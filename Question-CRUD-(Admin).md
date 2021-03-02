# Question Structure

### All the API can only be accessed by Admin

* Short Question
```
   {
      "type":"SHORT",
      "statement":"What is the difference between `canvas` and `svg`?",
      "answer":"* SVG has better scalability. So it can be printed with high quality at any resolution.\n* Canvas has poor scalability. 
               Hence it is not suitable for printing on the higher resolution",
      "explanation": ""
    }
```
* TF Question
```
   {
      "type": "TF",
      "statement": "`JSON.parse();` Parses JSON to a JavaScript value",
      "explanation": "Parses JSON to a JavaScript value",
      "correct": true
    }
```
* MCQ Question
```
   {
      "type": "MCQ",
      "statement": "What will be the output of the following JavaScript code? \n```javascript \n[1, 2, 3].map(num => {  \nif (typeof num === 
                    'number') return;  \nreturn num * 2;});\n```",
      "explanation": "The above code snippet returns undefined.",
      "options": [
        {
          "text": "Prints the contents of each property of o",
          "correct": false
        },
        {
          "text": "Returns undefined",
          "correct": true
        },
        {
          "text": "Prints only one property",
          "correct": false
        },
        {
          "text": "Prints the address of elements",
          "correct": false
        }
      ]
    }

```



# Add Question
POST `/api/question/addQuestion/:topic`

PARAMS 
* Header: `Bearer Token`
* Params: `Topic`
* Body: `Any One of Question Structure (MCQ || TF || SHORT)`

RESPONSE 

Success : (Status Code: 200)
```
    { 
       error: false, 
       message: "Question added Successfully" 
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


# Get Question By Topic and Id

GET `/api/question/getQuestionById/:topic/:id`

PARAMS 
* Header: `Bearer Token`
* Params: `Topic, Id`

RESPONSE 

Success : (Status Code: 200)
```
    { 
       error: false, 
       message: "Question found successfully",
       question: question(SHORT || TF || MCQ) 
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

# Get Questions By Topic
GET `/api/question/getAllQuestionByTopic/:topic`

* Get all Question in the Topic

PARAMS 
* Header: `Bearer Token`
* Params: `Topic`

RESPONSE 

Success : (Status Code: 200)
```
    { 
       error: false, 
       message: "Question found successfully",
       question: question(SHORT && TF && MCQ) 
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

# Update Question

PATCH `/api/question/updateQuestion/:topic/:id`

PARAMS
* Header: `Bearer Token`
* Params: `Topic`
* Body: `Any One of Question Structure (MCQ || TF || SHORT)`


Success : (Status Code: 200)
```
    { 
       error: false, 
       message: " `Topic` Question updated Successfully"
       question: question(SHORT || TF || MCQ)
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


# Delete Question
DELETE `api/question/deleteQuestion/:topic/:id`

* Header: `Bearer Token`
* Params: `Topic, Id`

RESPONSE 

Success : (Status Code: 200)
```
    { 
       error: false, 
       message: " `Topic` Question deleted successfully",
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

# Get All Questions
GET `/api/question/getAllQuestions`

* Header: `Bearer Token`

RESPONSE 

Success : (Status Code: 200)
```
    { 
      error: false,
      message: "Successfully got Questions",
      questions: [{name: Topic, questions: question(SHORT && TF && MCQ)}],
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