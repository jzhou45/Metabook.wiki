## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
  * `GET /api/users` get all users
  * `GET /api/users/:id` get a user
  * `POST /api/users` create a user
  * `PATCH /api/users/:id` edit a user
  * `DELETE /api/users/:id` delete a user

### `sessions`
  * `POST /api/session` log in
  * `DELETE /api/session` log out

### `posts`
  * `GET /api/posts/` get all posts
  * `GET /api/posts/:id` get a post
  * `POST /api/posts` create a post
  * `PATCH /api/posts/:id` edit a post
  * `DELETE /api/posts/:id` delete a post

### `comments`
  * `POST /api/comments` create a comment
  * `PATCH /api/comments/:id` edit a comment
  * `DELETE /api/comments/:id` delete a comment

### `friends`
  * `POST /api/friends` add a friend
  * `DELETE /api/friends/:id` unfriend a friend

### `likes`
  * `POST /api/likes` add a like
  * `DELETE /api/likes/:id` delete a like
