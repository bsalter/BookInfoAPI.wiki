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

GET /books

Return data for all books in the system.

Sample Response:
```
[
  {
    "_id": "5814d4583b4ae01160067ca7",
    "title": "Harry Pothead",
    "reactions": [
      {
        "user": "Ron Weakling",
        "reaction": "happy",
        "timestamp": "4:20",
        "chapter": "11"
      }
    ],
    "author": "J. K. Growling"
  },
  {
    "_id": "5814d5bf3b4ae01160067ca9",
    "author": "tester",
    "title": "testing",
    "reactions": [
      {
        "user": "lilly",
        "reaction": "happy",
        "timestamp": "4:02",
        "chapter": 5
      }
    ]
  },
  {
    "_id": "5814d7943b4ae01160067caa",
    "author": "Eddy Gann",
    "title": "Harambe",
    "reactions": [
      {
        "user": "Akhil",
        "reaction": "sad",
        "timestamp": "5:28",
        "chapter": "16"
      }
    ]
  },
  {
    "_id": "5814f6773b4ae01160067caf",
    "author": "J.K. Rowling",
    "title": "Harry Potter and the Half-Blood Prince",
    "reactions": [
      {
        "user": "Kathy",
        "reaction": "sad",
        "timestamp": "16:38",
        "chapter": "27"
      }
    ]
  }
]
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