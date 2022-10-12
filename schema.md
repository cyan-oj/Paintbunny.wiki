# Postgres Database Schema

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many drawings`
- `has_many comments`
- `has_many favorites`

## `drawings`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `artist_id`  |  integer  | not null, indexed, foreign key |
| `title`      |  string   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `artist_id` references `users`
- index on `artist_id`
- `belongs_to artist`
- `has_many coments`
- `has_many favorites`

## `comments`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `author_id`  |  integer  | not null, indexed, foreign key |
| `drawing_id` |  integer  | not null, indexed, foreign key |
| `body`       | string    |                       |
| `img_url`    | string    |                       |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `author_id` references `users`
- `drawing_id` references `drawing`
- `belongs_to author`
- `belongs_to drawing`
- require either body or img_url to not be null?

## `favorites`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `faver_id`   |  integer  | not null, indexed, foreign key |
| `drawing_id` |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `faver_id` references `users`
- `drawing_id` references `drawings`
- `belongs_to faver`
- `belongs_to drawing`