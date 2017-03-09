# Welcome to the projectadvices_backend wiki!

API to create advices for a question:

1. API to get all questions:
>METHOD : POST
>Endpoint : /api/createQuestion
>Headers : Authorization Token <access_token>
>Request: {
	"question": "hey what's up broww oye?",
	"is_anonymously_asked": false
         }

>Response: {
  "message": "Success",
  "result": {
    "question_id": 192,
    "created": "2017-03-09T16:36:25.153676Z",
    "question": "hey what's up broww oye?",
    "asked_by": 12,
    "upvote_by": [],
    "is_anonymously_asked": false
  },
  "error": 0
}

2. API to get all questions:
>METHOD : GET
>Endpoint : /api/getQuestionList
>Response : {
  "message": "",
  "result": [
    {
      "question_id": 132,
      "created": "2017-03-02T20:17:35.024982Z",
      "question": "Rajat teri gand",
      "asked_by": null,
      "upvote_by": [],
      "is_anonymously_asked": false
    },
    {
      "question_id": 134,
      "created": "2017-03-02T20:18:03.489275Z",
      "question": "question ye h k answer kya h",
      "asked_by": null,
      "upvote_by": [],
      "is_anonymously_asked": false
    }
],
"error" : 0
}

3. Delete a question:
>METHOD : DELETE
>Endpoint : api/deleteQuestion/<question_id>
>Response : {
  "message": "Successfully deleted",
  "result": "",
  "error": 0
}

 



