# Get All Accounts <a id="getAllAccounts"></a>

**URL**: `http://localhost:3000/users`

**Method**: `GET`

## Success Response

**Code**: `200 ok`

**Content Structure**: `[{user}, ...]`


---


# Get Account By Id

**URL**: `http://localhost:3000/users/{user-id}`

**Method**: `GET`

## Success Response

**Code**: `200 ok`

**Content Structure**: `{user}`

## Failure

**Code**: `404 not found`

**Content**:

```json
{
  "code": 404,
  "message": "Item with id {user-id} not found"
}
```


---


# Get Account By Username

**URL**: `http://localhost:3000/users/username/{username}`

**Method**: `GET`

## Success Response

**Code**: `200 ok`

**Content Structure**: `{user}`

## Failure

**Code**: `404 not found`

**Content**:

```json
{
  "code": 404,
  "message": "User not found"
}
```


---


# Get All Posts <a id="getAllPosts"></a>

**URL**: `http://localhost:3000/posts`

**Method**: `GET`

## Success Response

**Code**: `200 ok`

**Content Structure**: `[{post}, ...]`


---



# Get One Post <a id="getOnePost"></a>

**URL**: `http://localhost:3000/posts/{post-id}`

**Method**: `GET`

## Success Response

**Code**: `200 ok`

**Content Structure**: `{post}`

## Failure

**Code**: `404 not found`

**Content**:

```json
{
  "code": 404,
  "message": "Item with id {post-id} not found"
}
```


---



# Get All Comments <a id="getAllComments"></a>

**URL**: `http://localhost:3000/comments`

**Method**: `GET`

## Success Response

**Code**: `200 ok`

**Content Structure**: `[{comments}, ...]`



---



# Get One Comment <a id="getOneComment"></a>

**URL**: `http://localhost:3000/comments/{comment-id}`

**Method**: `GET`

## Success Response

**Code**: `200 ok`

**Content Structure**: `{post}`

## Failure

**Code**: `404 not found`

**Content**:

```json
{
  "code": 404,
  "message": "Item with id {comment-id} not found"
}
```



---



# Get All Categories

**URL**: `http://localhost:3000/categories`

**Method**: `GET`

## Success Response

**Code**: `200 ok`

**Content Structure**: `["Food", "Music", ...]`


