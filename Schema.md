# Database Schema
## `users`
| Column Name        | Data Type           | details  |
| :------------- |:-------------:| :-----|
| id     | integer | not null, primary key |
| username     | string    |  not null, indexed, unique |
| email| string     |  not null, indexed, unique |
| password_digest   | string | not null|
| session_token     | string    |  not null, indexed, unique |
| created_at| datetime     |  not null|
| updated_at| datetime     |  not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


## `Playlists`
| Column Name        | Data Type           | details  |
| :------------- |:-------------:| :-----|
| id     | integer | not null, primary key |
| title     | string    |  not null |
| author_id| integer     |  not null, indexed, foreign_key |
| created_at| datetime     |  not null|
| updated_at| datetime     |  not null|

* author_id references users
* index on author_id
* need a property of songlist = [] within object  

## `Songs`
| Column Name        | Data Type           | details  |
| :------------- |:-------------:| :-----|
| id     | integer | not null, primary key |
| title     | string    |  not null |
| artist| string    |  not null |
| created_at| datetime     |  not null|
| updated_at| datetime     |  not null|


## `Follows`
| Column Name        | Data Type           | details  |
| :------------- |:-------------:| :-----|
| id     | integer | not null, primary key |
| playlist_id| integer     |  not null, indexed, foreign_key |
| user_id| integer     |  not null, indexed, foreign_key |
| created_at| datetime     |  not null|
| updated_at| datetime     |  not null|

* user_id references users
* playlist_id references playlist
* index on [:chirp_id, :user_id], uni