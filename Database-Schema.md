# PostgreSQL Database Schema

## `users`

| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `name` | string | not null |
| `birthday` | date | not null |
| `gender` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * index on `username, unique: true`
  * index on `session_token, unique: true`

## `profiles`

| **column name** | **data type** | **details** |
|---|---|---|
| `user_id` | integer | not null, unique|
| `about_me`| text |   |
  * `has_many posts`