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
| user_id | integer | not null, foreign key, indexed |
| song_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `albums`
| column name   | data type     | details|
| ------------- |---------------| -------|
| id | integer | not null, primary key |
| name | string | not null |
| song_id | integer | not null, foreign key, indexed |
| img_url | string | not null |
| published_yr | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `songs`
| column name   | data type     | details|
| ------------- |---------------| -------|
| id | integer | not null, primary key |
| name | string | not null |
| playlist_id | integer | not null, foreign key, indexed |
| album_id | integer | not null, foreign key, indexed |
| artist_id | integer | not null, foreign key, indexed |
| url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `artists`
| column name   | data type     | details|
| ------------- |---------------| -------|
| id | integer | not null, primary key |
| name | string | not null |
| song_id | integer | not null, foreign key, indexed |
| album_id | integer | not null, foreign key, indexed |
| img_url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

Images and song files will be hosted on Cloudinary.