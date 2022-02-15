![Data base schema](https://github.com/droid97/fp-wa/blob/main/Screen%20Shot%202022-02-15%20at%2013.51.44.png)

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | integer   | not null    |
| username        | string    | not null, unique          |
| email           | string    | not null, unique |
| hashed_password | string    | not null, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `posts`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| imgURL      | string    | not null              |
| caption     | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users` table


## `comments`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| post_id      | integer   | not null              |
| comment_text | varchar   | not null              |
| created_at   | datetime  | not null              |
| updated-at   | datetime  | not null              |

* `user_id` references `users` table
* `post_id` references `posts` table

## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| post_id       | integer   | indexed, foreign key           |
| user_id       | integer   | not null, indexed, foreign key |
| comment_id    | integer   | indexed, foreign key           |

* `user_id` references `users` table
* `post_id` references `posts` table
* `comment_id` references `comments` table

## `comments on comments`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| comment_text  | varchar   | indexed, foreign key           |
| comment_id    | integer   | indexed, foreign key           |

* `comment_id` references `comments` table


