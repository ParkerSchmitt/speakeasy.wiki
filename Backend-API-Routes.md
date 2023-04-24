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