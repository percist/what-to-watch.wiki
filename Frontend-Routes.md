# Routes

User-facing routes
## GET `/user/login`
- Renders `user-login.pug` template containing login form
- form action: '/user/login'
- form method: 'POST'

## POST `/user/login`
- logs user in
- redirects to '/'

## GET `/user/register`
- Renders `user-register.pug` template containing registration form
- form action: '/user/register'
- form method: 'POST'

## POST `/user/register`
- creates a new user
- logs user in
- redirects to '/'

## GET `/`
- Renders `index.pug`
- template variables needed: 

## GET `/movies`
- Renders `all-movies.pug`
- Browsable list of all movies in What-to-Watch database

## GET `/movies/:id`
- Renders `movie.pug`
- Single movie's page containing its information, as well as the reviews for that movie

## GET `/watchlist`
- Renders `watchlist.pug`
- User's watchlist page listing the movies marked as 'want-to-watch' and 'have-watched'

## GET `/movies/:id/review`
- Renders `review-form.pug` template containing form to create a new review
- form action: 
- form method: 'POST'

## POST `/movies/:id/review`
- creates a new review
- redirects to `/movies/:id`

## DELETE `/movies/:id/review`
- deletes a user's review
- redirects to `/movies/:id`

## POST `/api/movies/:id/wanttowatch`
- adds the movie to 'Want-to-Watch' watchlist
- route will be hit when a user clicks the 'Want-to-Watch' button next to a movie

## POST `/api/movies/:id/havewatched`
- adds the movie to 'Have-Watched' watchlist
- route will be hit when a user clicks the 'Have-Watched' button next to a movie

## POST `/api/watchlist`
- changes watch status of the movie from 'Want-to-Watch' to 'Have Watched'
- route will be hit when a user clicks the 'Want-to-Watch' button and selects 'Have-Watched'


#### (end of changes)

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
