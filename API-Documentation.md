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


## Like
* A logged in member user may get, add and delete likes.

  * `GET /api/posts/<int:id>/likes`
  * `POST /api/posts/<int:id>/likes`
  * `DELETE /api/posts/<int:id>/likes/<int:id>`

## Comment on comment
  * `GET /api/comments/<int:id>/comment`
  * `POST /api/comments/<int:id>/comment`
  * `PATCH /api/comments/<int:id>/comment/<int:id>`
  * `DELETE /api/comments/<int:id>/comment/<int:id>`