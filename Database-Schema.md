Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `email`           | varchar(200)| not null, unique          |
| `hashedPassword`  | varchar(20) | not null                  |
| `watchlistId`     | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `watchlistId` references `Watchlists` table
- Sequelize `hasOne` `Watchlists` association
- Sequelize `hasMany` `Reviews` association

  
## `Movies`

| column name          | data type    | details                        |
|:---------------------|:------------:|:-------------------------------|
| `id`                 | integer      | not null, primary key          |
| `title`              | varchar(255) | not null                       |
| `genreId`            | integer      | not null, foreign key          |
| `moviePoster`        | string       |                                |
| `createdAt`          | datetime     | not null                       |
| `updatedAt`          | datetime     | not null                       |

- `genreId` references `Genres` table
- Sequelize `belongsTo` `Genres` association
- Sequelize `hasMany` `Reviews` association
- Sequelize `belongsToMany` `Watchlists` through `WatchMovies` as `moviesListed` association
  
## `Reviews`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `stars`           | integer   | not null                       |
| `review`          | string    | not null                       |
| `userId`          | integer   | not null, foreign key          |
| `movieId`         | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- `movieId` references `Movies` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Movies` association

## `Watchlists`

| column name       | data type   | details                        |
|:------------------|:-----------:|:-------------------------------|
| `id`              | integer     | not null, primary key          |
| `watchStatus`     | varchar(20) | not null                       |
| `createdAt`       | datetime    | not null                       |
| `updatedAt`       | datetime    | not null                       |

- Sequelize `belongsToMany` `Movies` through `WatchMovies` as `listedMovie` association

## `Genres`

| column name       | data type   | details                        |
|:------------------|:-----------:|:-------------------------------|
| `id`              | integer     | not null, primary key          |
| `genre`           | varchar(50) | not null, unique               |
| `createdAt`       | datetime    | not null                       |
| `updatedAt`       | datetime    | not null                       |

- Sequelize `hasMany` `Movies` association

## `WatchedMovies`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `watchlistId`     | integer   | not null, foreign key          |
| `movieId`         | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `watchlistId` references `Watchlists` table
- `movieId` references `Movies` table
- Sequelize `belongsTo` `Watchlists` association
- Sequelize `belongsTo` `Movies` association
