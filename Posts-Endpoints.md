## Create Post

**URL**: `http://localhost:3000/users/{user-id}/posts`

**Method**: `POST`

**Request Content**:

```json
{
  "title": "Post Title", // string
  "body": "Post body ...", //string
  "category": "Category name" // string
}
```

### Success Response

**Code**: `200 ok`

**Content Structure**: `{new post}`

### Failure

#### User not found

**Code**: `404 not found`

**When**: The user id provided does not exist in database.

**Content**:

```json
{
  "statusCode": 404,
  "message": "Item with id {user-id} not found"
}
```

#### Improper fields

**Code**: `400 Bad request`

**When**: Request is missing `title`, `body`, and/or `category` in request body, or contains additional fields.

**Content**:

```json
{
  "statusCode": 400,
  "message": "Validation failed. Request contains additional fields, or is missing required fields."
}
```

---

## Delete Post

**URL**: `http://localhost:3000/users/{user-id}/posts/{post-id}`

**Method**: `DELETE`

### Success Response

**Code**: `200 ok`

**Content Structure**:

```json
{
  "message": "Deleted post"
}
```

### Failure

#### User not found

**Code**: `404 not found`

**When**: Provided user id and/or post id does not exist in database

**Content**:

```json
{
  "statusCode": 404,
  "message": "Item with id {user-id} not found"
}
```
