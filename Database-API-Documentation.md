To start the database server, run the following terminal commands:

```bash
npm i
npm run start
npm run dev
```

After starting the server, you can make requests to http://localhost:3000/.

**Example Request**

```Javascript
  fetch("http://localhost:3000/users")
    .then(r=>r.json())
    .then(users => console.log(users))
```

## Endpoints

### General

- [Get All Accounts](#getAllAccounts): `GET /users`
- [Get Account by Id](#getOneAccount): `GET /users/{user-id}`

- [Get All Posts](#getAllPosts): `GET /posts`
- [Get Post by Id](#getOnePost): `GET /posts/{post-id}`

- [Get All Comments](#getAllComments): `GET /comments`
- [Get Comment by Id](#getOneComment): `GET /comments/{comment-id}`

### Account Related

#### User

- [Create Account](#createAccount): `POST /users`
- [Delete Account](#deleteAccount): `DELETE /users/{user-id}`
- [Get All Posts by User](#getAllPosts): `GET /users/{user-id}/posts`
- [Get All Comments by User](#getAllComments): `GET /users/{user-id}/comments`

#### Posts

- [Create Post](#createPost): `POST /users/{user-id}/posts`
- [Delete Post](#deletePost): `DELETE /users/{user-id}/posts/{post-id}`

#### Comments

- [Create Comment](#createComment): `POST /posts/{post-id}/users/{user-id}/comments`
- [Delete Comment](#deleteComment): `POST /posts/{post-id}/users/{user-id}/comments/{comment-id}`