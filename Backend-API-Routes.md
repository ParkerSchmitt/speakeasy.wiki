# Account Controller Endpoints
## POST /signup
Creates a new account with the provided credentials.

### Request Body JSON
```
{
  "email": "john@example.com",
  "password": "secret"
}
```
### Response
* **200 OK** - Successfully signed up
* **400 Bad Request** - Request body is missing or invalid
* **409 Conflict** - Email already exists

### Example Response JSON
```
{
  "code": 200,
  "response": "Signed up"
}
```

## POST /signin
Authenticates a user with the provided credentials.

### Request Body JSON
```
{
  "email": "john@example.com",
  "password": "secret"
}
```
### Response
* **200 OK** - Successfully signed in
* **400 Bad Request** - Request body is missing or invalid
* **401 Unauthorized** - Invalid username or password

### Example Response JSON
```
{
  "code": 200,
  "response": "Signed in"
}
```

## GET /isauthenticated
Checks if the user is authenticated.

### Response
**200 OK** - Returns a boolean indicating if the user is authenticated or not.

### Example Response JSON (when authenticated):
```
{
  "code": 200,
  "response": true
}
```

### Example Response JSON(when not authenticated):

```
{
  "code": 200,
  "response": false
}
```


# Topic Controller Endpoints

## GET /topics
Retrieves a list of all topics.

### Response
* **200 OK** - Successfully retrieved the list of topics.


**Example Response Json:**

```
[  
  {    "id": 1,    "name": "Spanish",    "description": "All about Spanish", imageUrl: 'resources/spanish.png' },
  {    "id": 2,    "name": "French",    "description": "All about French",  imageUrl: 'resources/french.png' },
  {    "id": 3,    "name": "German",    "description": "All about German",  imageUrl: 'resources/german.png'  }
]
```

## POST /reportcard
Creates a report for a card from a user and saves it to the database.

### Request Body JSON
```
{
 "topic": "spanish",
  "cardId": 5,
  "type": "Image",
  "reason": "Incorrect",
  "comment": "Bird picture instead of a wing:
}
```

### Response

* **200 OK** - Successfully saved reported card to the database
* **400 Bad Request** - Request body is missing or invalid
* **500 Unauthorized** - User is not authenticated

### Response Body JSON
```
{
 "code": 200,
 "response": "Saved"
}
```

## POST /savecardEndpoint
Saves a flashcard for a user to the database.

### Request Body JSON
```
{
  "topic": "spanish",
  "cardId": 5,
  "quality": 3
}
```

## Response

* **200 OK** - Successfully saved flashcard to the database
* **400 Bad Request** - Request body is missing or invalid
* **500 Unauthorized** - User is not authenticated


## POST /receivecards

Returns a set of flashcards for a user to practice.

### Request Body JSON

```
{
  "topic": 3,
  "amount": 10
}
```

### Response

* **200 OK** - Successfully retrieved flashcards for practice
* **400 Bad Request** - Request body is missing or invalid
* **500 Unauthorized** - User is not authenticated

## GET /topics/practice/:topic_name
Returns a list of words for a user to practice.

### Parameters
topic_name (required): The name of the topic.


### Response
* **200 OK** - Successfully retrieved list of words for practice
* **400 Bad Request** - Error or couldn't find words needed to practice the most
* **500 Unauthorized** - User is not authenticated


## GET /topics/percentage/:topic_name
Description:
Returns the percentage of completed topics for a user.

### Parameters
topic_name (required): The name of the topic.

### Response

* **200 OK** - Successfully retrieved list of words for practice
* **400 Bad Request** - Error or couldn't find words needed to practice the most
* **500 Unauthorized** - User is not authenticated