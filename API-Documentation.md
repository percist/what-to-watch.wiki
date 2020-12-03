The What to Watch API is organized around REST. Our API has predictable resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:

TODO

***

## Users

### Log In -A

Logs in an existing user

#### `POST /api/session`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `credential` | `string` | `username` or `email` of the user logging in | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.


***

### Sign Up
Creates a new user

**`POST /api/users`**

**Body Parameters**
| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|       `username`  |    string     | Desired `username`of the new user |  required  |  
|       `email`     |    string     | Desired `email` of the new user |  required  |  
|       `password`  |    string     | Desired `password` of the new user |  required  |  
|       `confirmPassword`  |    string     | Repeated `password` of the new user |  required, same as `password`  |  

**Returns**
Returns a current user object if successful and sets an HTTP-only auth cookie, and returns an error otherwise.

***

### Log Out 

Logs out the current user, requires authentication with a cookie

**`DELETE /api/session`**

**Returns**
A success message and removes the HTTP-only auth cookie if successful, otherwise it returns an error. 

***

### Retrieve Single User -A
Retrieves a single user

**GET api/users/:id**

***

## Watchlists

### Add a Movie to a Watchlist - C

Associates a movie with a watchlist of the current user

**`PUT /api/watchlists/:id`**

**Path Parameters**
| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|      `id` |    `ID`     | `id` of movie to add |  required  |  
|  `watchlist` |    `string`| `watchlist` to add |  required  |  

**Returns**

Returns an array of movies on the specified watchlist if successful, and returns an error otherwise.

***

### Remove a Movie from a Watchlist 

Removes a movie from the users Watchlist

**`delete/api/watchlists/:id/movies/:id`**

**Path Parameters**
| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|      `id` |    `ID`     | `id` of movie to delete |  required  |  
|  `watchlist` |    `ID`| `Id` of Watchlist to delete from |  required  |  

**Returns**
Returns a message confirmation of which movie was deleted from the Watchlist

***

### Edit Watchlist Status -A
Edits the status of the watchlist of a single user.

**PATCH api/users/:id/watchlists/:id/edit**

**PATCH api/users/:id/watchlist/edit**

***

### Retrieve all Movies on a Watchlist
**get/api/Watchlists/:id/movies**
**Path Parameters**
| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|      `id` |    `ID`     | `id` of Watchlist to view |  required  | 

**Returns**
A alphabetically ordered list of all the movie on the current users Watchlist

***

## Movies

### Retrieve a Single Movie -C

**`GET /api/movies/:id`**

**Path Parameters**

| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|      `id` |    `ID`     | `id` of movie to delete |  required  | 

**Returns**

Returns a movie object if successful, and returns an error otherwise

***

### Retrieve All Movies -A
Retrieves all movies in the database.

**GET api/movies**

***

## Reviews

### Create a Review 

**`POST /api/movies/:id/reviews`**

| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|      `id` |    `ID`     | `id` of movie to review |  required  | 

Returns a success message if the review posted successfully, otherwise returns an error. 

***

### Edit a Review -A
Allows a user to edit a review.

**PATCH api/users/:id/reviews/:id/edit**

***

### Delete a Review -C

**`DELETE /api/movies/:id/review`**

**Path Parameters**

| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|      `id` |    `ID`     | `id` of movie to delete |  required  | 

**Body Parameters**

**Returns**

Returns a success message if successful, and returns an error otherwise.

***

### Retrieve all Reviews for Single Movie 

**`GET /api/movies/:id/reviews`**

| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|      `id` |    `ID`     | `id` of movie to look at the review for |  required  | 

**Returns**

an object of reviews, ordered by date descending. 

***

### Retrieve all Reviews for Single User -A
Retrieves all reviews from a single user.

**GET api/users/:id/reviews**

**DELETE POST /api/movies/:id/reviews
**Path Parameters**
| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|       body      |    non-empty string    | message body of the chirp being created|  required  |   



**Returns**
Created review object if successful otherwise returns an error

**DELETE GET /api/movies/:id/reviews
**Path Parameters**
| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|       movie     |    string    |Movie to find review of|  required  |   



**Returns**
Created review object if successful otherwise return an error


Objects
```
Current User Object
{
  "id": 1,
  "username": "zagreus",
  "email": "zagreus@bluebird.com"
}
User Object
{
  "id": 1,
  "username": "zagreus"
}
Success Message
{
  "message": "success"
}
Chirp Object
{
  "id": 41,
  "body": "Hello World!",
  "authorId": 1,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
  "Author": {
    "id": 1,
    "username": "zagreus"
  },
  "numLikes": 24,
  "liked": false
}

Movie Object
{
  "title": 'The Cuckoo',
  "poster_path": '/jz5u5anVn3PTAjHC1nQehZGQ41C.jpg',
  "id": 554,
  "genres": [
    { "id": 18, "name": 'Drama' },
    { "id": 36, "name": 'History' },
    { "id": 10749, "name": 'Romance' },
    { "id": 35, "name": 'Comedy' }
  ],
  "overview": "September of 1944, a few days before Finland went out of the Second World War. A chained to a rock Finnish sniper-kamikadze Veikko managed to set himself free. Ivan, a captain of the Soviet Army, arrested by the Front Secret Police 'Smersh', has a narrow escape. They are soldiers of the two enemy armies. A Lapp woman Anni gives a shelter to both of them at her farm. For Anni they are not enemies, but just men.",
  "release_date": '2002-01-01',
  "runtime": 100
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
}
```