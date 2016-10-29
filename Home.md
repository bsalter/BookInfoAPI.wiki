https://bemyapp.herokuapp.com

GET /book

Parameters:
* title (required)
* chapter (optional)


Returns all responses for a book, filtered by chapter if chapter is provided. Note that the timestamp is absolute for the book, not relative to the chapter.

Sample Response:
```
{
  "title": "testing",
  "author": "tester",
  "_id": "5814c9eb3b4ae01160067ca6",
  "reactions": [
    {
      "user": "john",
      "reaction": "sad",
      "timestamp": "4:01",
      "chapter": 5
    },
    {
      "user": "lilly",
      "reaction": "happy",
      "timestamp": "4:02",
      "chapter": 5
    }
  ]
}
```

POST /reaction

Add a reaction to a book. Also adds a record for the book if one did not previously exist.

Sample Request:
```
{ "book": 
  { "title": "testing", 
    "author": "tester",
    "reaction": "happy", 
    "timestamp": "4:02", 
    "user": "lilly", 
    "chapter": 5 
   } 
}
```

Sample Response:
```
{
  "title": "testing",
  "author": "tester",
  "reaction": "happy",
  "timestamp": "4:02",
  "user": "lilly",
  "chapter": 5
}
```