# Database Schema
## `users`

| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   userName    | String      | not null, unique  |
| email | String      | not null, unique    |
| hashedPassword | String      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* userName `unique:true`
* Email `unique: true`
## 

## `Songs`
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   artistName    | String      | not null  |
| name | String      | not null    |
| albumName | String      | not null    |
| albumUrl | String      | not null    |
| backgroundArtUrl | String      | not null    |
| body | text      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
##

## `annotations`
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   userId    | integer      | not null, foreign key  |
| songId | integer      | not null, foreign key    |
| body | text      | not null    |
| startPos | integer      | not null    |
| endPos | integer      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `userId` references `users` table
* `gameId` references `games` table
##

## `comments`
| column name       | datatype           | details  |
| ------------- |:-------------:| -----|
| id      | integer | not null, primary key |
|   userId    | integer      | not null, foreign key  |
| songId | integer      | not null, foreign key    |
| body | text      | not null    |
|  created_at | timestamp      | not null    |
|  updated_at | timestamp      | not null    |
* `userId` references `users` table
* `gameId` references `games` table
