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
| private     | boolean    |  default: true |
| description     | string    |   |
| author_id| integer     |  not null, indexed, foreign_key |
| created_at| datetime     |  not null|
| updated_at| datetime     |  not null|

* author_id references users
* removed the songlist property it will only be part of the .songs association to songs through the join table 
* index on author_id
## `Songs`
| Column Name        | Data Type           | details  |
| :------------- |:-------------:| :-----|
| id     | integer | not null, primary key |
| title     | string    |  not null |
| artist| string    |  not null |
| created_at| datetime     |  not null|
| updated_at| datetime     |  not null|

## `PlaylistSongs`
| Column Name        | Data Type           | details  |
| :------------- |:-------------:| :-----|
| id     | integer | not null, primary key |
| song_id     | integer | not null, foreign key |
| playlist_id     | integer | not null, foreign key |
| created_at| datetime     |  not null|
| updated_at| datetime     |  not null|

* index on song_id
* index on playlist_id

## `Follows`
| Column Name        | Data Type           | details  |
| :------------- |:-------------:| :-----|
| id     | integer | not null, primary key |
| followable_id | integer     |  not null, indexed, foreign_key| 
| followable_type | string     |  not null, indexed, foreign_key |
| user_id| integer     |  not null, indexed, foreign_key |
| created_at| datetime     |  not null|
| updated_at| datetime     |  not null|

* user_id references current user
* index on [:followable_id, :user_id, :followable_type], unique: true