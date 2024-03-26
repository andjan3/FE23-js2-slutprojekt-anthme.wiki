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

- [Get All Accounts](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/General-Endpoint-Details#get-all-accounts-): `GET /users`
- [Get Account by Id](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/General-Endpoint-Details#get-account-by-id): `GET /users/{user-id}`
- [Get Account by Username](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/General-Endpoint-Details#get-account-by-username): `GET /users/username/{username}`

- [Get All Posts](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/General-Endpoint-Details#get-all-accounts): `GET /posts`
- [Get Post by Id](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/General-Endpoint-Details#get-all-accounts): `GET /posts/{post-id}`

- [Get All Comments](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/General-Endpoint-Details#get-all-accounts): `GET /comments`
- [Get Comment by Id](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/General-Endpoint-Details#get-one-comment-): `GET /comments/{comment-id}`

- [Get All Categories](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/General-Endpoint-Details#get-all-categories): `GET /categories`

### Account Related

#### User

- [Create Account](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/User-Endpoints#create-account): `POST /users`
- [Delete Account](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/User-Endpoints#delete-account): `DELETE /users/{user-id}`
- [Get All Posts by User](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/User-Endpoints#get-all-posts-by-user): `GET /users/{user-id}/posts`
- [Get All Comments by User](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/User-Endpoints#get-all-comments-by-user): `GET /users/{user-id}/comments`

#### Posts

- [Create Post](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/Posts-Endpoints#create-post): `POST /users/{user-id}/posts`
- [Delete Post](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/Posts-Endpoints#delete-post): `DELETE /users/{user-id}/posts/{post-id}`

#### Comments

- [Create Comment](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/Comments-Endpoints#create-comment): `POST /posts/{post-id}/users/{user-id}/comments`
- [Delete Comment](https://github.com/andjan3/FE23-js2-slutprojekt-anthme/wiki/Comments-Endpoints#delete-comment): `POST /posts/{post-id}/users/{user-id}/comments/{comment-id}`