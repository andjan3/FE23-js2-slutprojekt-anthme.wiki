## Create Account

**URL**: `http://localhost:3000/users`

**Method**: `POST`

**Request Content**:

```json
{
  "username": "unique-username", // string
  "password": "password", //string
  "userImage": "pizza" // string: pizza | hamburger | doughnut
}
```

### Success Response

**Code**: `200 ok`

**Content Structure**: `{new user}`

### Failure

#### Missing required field

**When**: Request is missing `username`, `password`, and/or `userImage` in request body.

**Code**: `400 Bad request`

**Content**:

```json
{
  "statusCode": 400,
  "message": "Validation failed. Missing required field."
}
```

#### Username not unique

**When**: The username provided already exists in the database.

**Code**: `409 Conflict`

**Content**:

```json
{
  "statusCode": 409,
  "message": "Username already taken"
}
```

---

## Delete Account

**URL**: `http://localhost:3000/users/{user-id}`

**Method**: `DELETE`

### Success Response

**Code**: `200 ok`

**Content Structure**:

```json
{
  "message": "User deleted"
}
```

### Failure

#### User not found

**When**: Provided id does not exist in database

**Code**: `404 not found`

**Content**:

```json
{
  "code": 404,
  "message": "User not found"
}
```

---

## Get All Posts by User

**URL**: `http://localhost:3000/users/{user-id}/posts`

**Method**: `GET`

### Success Response

**Code**: `200 ok`

**Content Structure**: `[{post}, ...]`

### Failure

#### User not found

**When**: Provided user id does not exist in database

**Code**: `404 not found`

**Content**:

```json
{
  "code": 404,
  "message": "Item with id {user-id} not found"
}
```

---

## Get All Comments by User

**URL**: `http://localhost:3000/users/{user-id}/comments`

**Method**: `GET`

### Success Response

**Code**: `200 ok`

**Content Structure**: `[{comments}, ...]`

### Failure

#### User not found

**When**: Provided user id does not exist in database

**Code**: `404 not found`

**Content**:

```json
{
  "code": 404,
  "message": "Item with id {user-id} not found"
}
```

---
