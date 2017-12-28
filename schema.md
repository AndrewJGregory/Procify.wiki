## `users`
| column name   | data type     | details|
| ------------- |---------------| -------|
| id     | integer | not null, primary key |
| username      | string      |   not null, indexed |
| password_digest | string      |    not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `playlists`
| column name   | data type     | details|
| ------------- |---------------| -------|
| id | integer | not null, primary key |
| name | string | not null |
| user_id | integer | not null, foreign key |
| song_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `albums`
| column name   | data type     | details|
| ------------- |---------------| -------|
| id | integer | not null, primary key |
| name | string | not null |
| song_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `songs`
| column name   | data type     | details|
| ------------- |---------------| -------|
| id | integer | not null, primary key |
| name | string | not null |
| playlist_id | integer | not null, foreign key |
| album_id | integer | not null, foreign key |
| artist_id | integer | not null, foreign key |
| url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `artists`
| column name   | data type     | details|
| ------------- |---------------| -------|
| id | integer | not null, primary key |
| name | string | not null |
| song_id | integer | not null, foreign key |
| album_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |