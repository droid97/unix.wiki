# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Post
* A logged in member user may get and add a Post.
  * `GET /api/post`
  * `GET /api/post/<int:id>`
  * `POST /api/post`

* A logged in admin user may get, add, edit, and delete a post.
  * `GET /api/post`
  * `GET /api/post/<int:id>`
  * `POST /api/post`
  * `PATCH /api/post/<int:id>`
  * `DELETE /api/post/<int:id>`

## Comment
* A logged in member user may get, add, edit, and delete comments.

  * `GET /api/posts/<int:id>/comments`
  * `POST /api/posts/<int:id>/comments`
  * `PATCH /api/posts/<int:id>/comments/<int:id>`
  * `DELETE /api/posts/<int:id>/comments/<int:id>`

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

## Comment on comment
  * `GET /api/comments/<int:id>/comment`
  * `POST /api/comments/<int:id>/comment`
  * `PATCH /api/comments/<int:id>/comment/<int:id>`
  * `DELETE /api/comments/<int:id>/comment/<int:id>`