# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `videos`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null, indexed         |
| `description`     | string    |                           |
| `creator_id`     | integer   | not null, indexed         |
| `view_count`      | integer   | not null
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `title`
+ index on `creator_id`
+ `creator_id` references `users`

## `comments`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `body`            | string    | not null                      |
| `author_id`       | integer   | not null, indexed, foreign key|
| `video_id`        | integer   | not null, indexed, foreign key|
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `author_id`
+ index on `video_id`
+ `author_id` references `users`
+ `video_id` references `videos`

## `likes`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `is_like`         | boolean   | not null                      |
| `liker_id`        | integer   | not null, indexed, foreign key|
| `video_id`        | integer   | not null, indexed, foreign key|
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ `is_like` true when liked, and false when disliked
+ index on `liker_id`
+ index on `video_id`
+ `liker_id` references `users`
+ `video_id` references `videos`