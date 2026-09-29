All API routes are under `/api` and return JSON, rendered with Jbuilder.

## HTML
* `GET /` `StaticPagesController#root`: serves the page that loads the React app

## API Endpoints
### `users`
  * `GET /api/users`: get all users (used by search)
  * `GET /api/users/:id`: get a user
  * `POST /api/users`: create a user (sign up), with a default profile and cover photo attached
  * `PATCH /api/users/:id`: edit a user, including the about me section and profile and cover photos

`config/routes.rb` also declares `DELETE /api/users/:id`, but `UsersController` has no `destroy` action, so the route doesn't work.

### `session`
  * `GET /api/session`: get the logged-in user
  * `POST /api/session`: log in
  * `DELETE /api/session`: log out

### `posts`
  * `GET /api/posts`: get all posts
  * `GET /api/posts/:id`: get a post
  * `POST /api/posts`: create a post, with an optional photo
  * `PATCH /api/posts/:id`: edit a post
  * `DELETE /api/posts/:id`: delete a post

### `comments`
Comments and replies share these routes. `commentable_type` is `Post` for a comment on a post, or `Comment` for a reply.
  * `GET /api/comments/:id`: get a comment with its replies and likes
  * `POST /api/comments`: create a comment or reply
  * `PATCH /api/comments/:id`: edit a comment or reply
  * `DELETE /api/comments/:id`: delete a comment or reply, along with its replies and likes

### `likes`
Likes work on both posts and comments. `likeable_type` is `Post` or `Comment`.
  * `POST /api/likes`: like a post or comment
  * `DELETE /api/likes/:id`: remove a like
