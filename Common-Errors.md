These are common errors that may be returned as responses:

## Improper fields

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

## Id not found

**Code**: `404 not found`

**When**: Provided id does not exist in the database.

**Content**:

```json
{
  "statusCode": 404,
  "message": "Item with id {id} not found"
}
```

---
