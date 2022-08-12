## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
  * `POST /api/users` create a user
  * `GET /api/users` get all users

### `sessions`
  * `POST /api/session` log in
  * `DELETE /api/session` log out

### `profiles`
  * `GET /api/profiles/:id` get a profile
  * `PATCH /api/profiles/:id` edit a profile

### `posts`
  * `GET /api/posts/` get all posts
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
