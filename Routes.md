## `GET /`

* Renders index.pug template containing landing page, login button, register button

## `GET users/`

* Renders index.pug template containing landing page, login button, register button

## `GET users/login`

* Renders login.pug template containing login form
* form action: `/login`
* form method: `POST`

## `POST users/login`
* logs in user
* redirects to `/users`

## `GET users/register`
* Renders register.pug template containing registration form
* form action: `/users`
* form method: `POST`

## `POST users/register`
* creates a new user
* logs user in
* redirects to `/users`

## `POST users/logout`
* logs user out
* redirects to `/`

***

posts (array of movies from watchlist)

## `GET /reviews/new`
* Renders new-review.pug template containing form to create a new review
* form action: `/reviews`
* form method: 'POST'

## `POST /reviews`
* creates a new review
* redirects to `movies/:id` (:id = movieId, the foreign key associated with id of newly created review)

## `GET /movies/:id`
* render movies.pug
* template variables needed: movie (include reviews)

## `GET /review/:id/edit`
* renders edit-review.pug
* template variables needed: review
* form action: `/review/:id/edit`
* form method: `POST`

## `POST /review/:id/edit`
* updates specific review
* redirects to `/movies/movieId`

### _maybe reviews should be listed under api routes? click on create review like in amusement park ride and the form appears on the page and the review goes up via AJAX?_

***

# Did not edit below here

## `POST /api/posts/:id/likes`
* creates a new like with `postId === req.params.id && userId === currentUser.id` (res.locals.user.id?)
* route will be hit when a user clicks the like button underneath a specific post, triggering a fetch request

## `POST /api/posts/:id/comments`
* creates a new comment with `postId === req.params.id`
* route will be hit when a user submits the comment form for post

## `POST /api/users/:id/follows`
* creates a new follow, ex: `followedId: req.params.id, followerId: res.locals.user.id`
* route will be hit when a user clicks the "follow" button next to a username