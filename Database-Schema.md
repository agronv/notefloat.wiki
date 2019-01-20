# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |  
| `image_url`       | string    |                           |  
| `description`     | text      |                           |     
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `likes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, index, foreign key   |
| `track_id`           | integer   | not null, index, foreign key   |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `track_id` references `tracks`
+ index on `user_id`, `track_id`

## `tracks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, index, foreign key   |
| `title`              | string    | not null,                      |
| `image_url`          | integer   |                                |
| `length`             | integer   |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`

## `comments`
| column name          | data type | details                            |
|:---------------------|:---------:|:-----------------------------------|
| `id`                 | integer   | not null, primary key              |
| `user_id`            | integer   | not null, index, foreign key       |
| `body`               | text      | not null                           |
| `track_id`           | integer   | not null, index, foreign key       |
| `parent_comment_id`  | integer   | default: null, index, foreign key  |
| `created_at`         | datetime  | not null                           |
| `updated_at`         | datetime  | not null                           |

+ `user_id` references `users`
+ `track_id` references `tracks`
+ `parent_comment_id` references `comments`
+ index on `user_id`, `parent_comment_id`, `track_id`
  
## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `follower_id`     | integer   | not null, indexed, foreign key |
| `followee_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `follower_id` references `users`  
+ `followee_id` references `users`
+ index on `follower_id`, `followee_id`
