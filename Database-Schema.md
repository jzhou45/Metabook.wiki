# PostgreSQL Database Schema

Comments and likes use polymorphic associations: a comment can belong to a post or to another comment (a reply), and a like can belong to a post or a comment. Photos are stored with Active Storage, which keeps its own tables.

## `users`

| **column name** | **data type** | **details** |
|---|---|---|
| `id` | bigint | not null, primary key |
| `email` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `birthday` | date | not null |
| `gender` | string | not null |
| `about_me` | text |   |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * index on `email, unique: true`
  * index on `session_token, unique: true`
  * `has_many posts`
  * `has_many comments`
  * `has_many likes`
  * `has_one_attached profile_photo`
  * `has_one_attached cover_photo`

## `posts`

| **column name** | **data type** | **details** |
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | integer | not null, indexed |
| `content` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `user_id` references `users`
  * indexed on `user_id`
  * `belongs_to poster` (a `User`)
  * `has_many comments, as: :commentable`
  * `has_many likes, as: :likeable`
  * `has_one_attached photo`

## `comments`

| **column name** | **data type** | **details** |
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | integer | not null, indexed |
| `commentable_id` | integer | not null, indexed |
| `commentable_type` | string | not null, indexed |
| `comment` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `user_id` references `users`
  * `commentable_type` is `Post` for a comment on a post, or `Comment` for a reply
  * indexed on `user_id`
  * indexed on `[commentable_type, commentable_id]`
  * `belongs_to user`
  * `belongs_to commentable, polymorphic: true`
  * `has_many comments, as: :commentable` (replies)
  * `has_many likes, as: :likeable`

## `likes`

| **column name** | **data type** | **details** |
|---|---|---|
| `id` | bigint | not null, primary key |
| `user_id` | integer | not null, indexed |
| `likeable_id` | integer | not null, indexed |
| `likeable_type` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `user_id` references `users`
  * `likeable_type` is `Post` or `Comment`
  * indexed on `user_id`
  * indexed on `[likeable_type, likeable_id]`
  * indexed on `[user_id, likeable_id, likeable_type], unique: true`, so a user can like something only once
  * `belongs_to user`
  * `belongs_to likeable, polymorphic: true`

## Active Storage

`active_storage_blobs` and `active_storage_attachments` are the standard Active Storage tables. They store the post photos and the users' profile and cover photos. The files themselves are stored in S3.
