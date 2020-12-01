This will be our API Documentation

Users--see examples
Log In -A
Sign Up -C
log out - Delete/api/session

Retrieve Single User -A

### Log Out
Logs out the current user, requires authentication with a cookie

**DELETE /api/session**

**Returns**
A success message and removes the HTTP-only auth cookie if successful, otherwise it returns an error. 


Watchlists
Add a Movie to a Watchlist -C
Remove a Movie from a Watchlist delete/api/watchlists/:id/movies/:id
Edit Watchlist Status -A
Delete Movie from a Watchlist -C
Retrieve all Movies on a Watchlist get/api/Watchlists/:id/movies

### Remove a movie from a Watchlist

Removes the specified movie from the users Watchlist 

**DELETE /api/watchlist/:id/movies/:id**
**Path Parameters**
| **Parameter**  | **Type**  | **Description**          | **Notes**  |  
|---             |       --- |               ---        |         ---|
|       id       |    ID     | ID of the move to delete |  required  |   

### Retrieve all Movies on a Watchlist
**get/api/Watchlists/:id/movies**
**Returns**


# Movies
Retrieve All Movies -A
Retrieve a Single Movie -C

Reviews
Create a Review -S
Edit a Review -A
Delete a Review -C
Retrieve all Reviews for Single Movie -S
Retrieve all Reviews for Single User -A

Objects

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
