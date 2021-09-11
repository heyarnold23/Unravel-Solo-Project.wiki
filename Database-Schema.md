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
* hashedPassword `unique: true`