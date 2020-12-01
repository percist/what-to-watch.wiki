# Frontend Routes

User-facing routes
## `/login`

Log In Page

### API Routes Used

`POST /api/session`

***

## `/sign-up`

Sign Up page

### API Routes Used

`POST /api/users`

***

## `/home`

Authentication required to access features

Navigation bar, watchlist, review creation form, review edit form, review delete

### API Routes Used

`DELETE /api/session`

`GET /api/movies`

`GET /api/movies/:id`

`GET /api/watchlists`

`PUT /api/watchlists/:id/movies/:id`

`DELETE /api/watchlists/:id`

`GET /api/watchlists/:id/movies`

`DELETE /api/watchlists/:id/movies/:id`

`GET /api/users/:id/reviews`

***

## `/movies/:id`

Authentication required to access

Navigation bar, details for specified movie, movie review edit form, movie review delete button 

### API Routes Used

`POST /api/movies/:id/review`

`DELETE /api/movies/:id/review`

`PUT /api/moives/:id/review`
