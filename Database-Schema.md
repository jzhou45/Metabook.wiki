# PostgreSQL Database Schema

## `users`

| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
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
  * `has_many friends`
  * `has_many posts`
  * `has_many likes`

## `posts`

| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `content` | text| not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `user_id` is a foreign key
  * indexed at `user_id`
  * `belongs_to user`
  * `has_many likes`

## `friends`

| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `friend_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `user_id` is a foreign key
  * `friend_id` is a foreign key
  * indexed at `user_id`
  * indexed at `friend_id`
  * indexed on `[user_id, friend_id], unique: true`
  * `belongs_to user`

## `likes`

| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer| not null, unique, indexed|
| `post_id` | integer | not null, indexed|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `user_id` is a foreign key
  * `post_id` is a foreign key
  * indexed at `user_id`
  * indexed at `post_id`
  * `belongs_to user`
  * `belongs_to post`

## `comments`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer| not null, unique, indexed|
| `post_id` | integer | not null, indexed|
| `comment` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `user_id` is a foreign key
  * `post_id` is a foreign key
  * indexed at `user_id`
  * indexed at `post_id`
  * `belongs_to user`
  * `belongs_to post`