## Create Comment

**URL**: `http://localhost:3000/posts/{post-id}/users/{user-id}/comments`

**Method**: `POST`

**Request Content**:

```json
{
  "body": "Comment body ..." //string
}
```

### Success Response

**Code**: `200 ok`

**Content Structure**: `{new comment}`

### Failure

#### Post or user not found

**Code**: `404 not found`

**When**: The post or user id provided does not exist in database.

**Content**:

```json
{
  "statusCode": 404,
  "message": "Item with id {id} not found"
}
```

#### Improper fields

**Code**: `400 Bad request`

**When**: Request is missing `body` in request body, or contains additional fields.

**Content**:

```json
{
  "statusCode": 400,
  "message": "Validation failed. Request contains additional fields, or is missing required fields."
}
```

---

## Delete Comment

**URL**: `http://localhost:3000/users/{user-id}/posts/{post-id}/comments/{comment-id}`

**Method**: `DELETE`

### Success Response

**Code**: `200 ok`

**Content Structure**:

```json
{
  "message": "Deleted comment"
}
```

### Failure

#### Post, user or comment not found

**Code**: `404 not found`

**When**: Provided user, post, and/or comment id does not exist in database

**Content**:

```json
{
  "statusCode": 404,
  "message": "Item with id {id} not found"
}
```
