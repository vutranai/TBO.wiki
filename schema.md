# Database Schema
---
## `users`
---
| column          |  data type | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | not null, primary key     |
| first_name      | string     | not null                  |
| last_name       | string     | not null                  |
| email           | string     | not null, indexed, unique |
| password_digest | string     | not null                  |
| session_token   | string     | not null, indexed, unique |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   | not null                  |
* index on `email`, unique: true
* index on `session_token`, unique: true
---
## `movies`
---
| column     |  data type | details                   |
|------------|------------|---------------------------|
| id         | integer    | not null, primary key     |
| title      | string     | not null, indexed, unique |
| genre      | string     | not null, indexed         |
| audio      | float      | not null                  |
| video      | string     | not null                  |
| year       | integer    | not null, indexed         |
| length     | integer    | not null                  |
| description| text       | not null                  |
| video_uri  | string     | not null                  |
| photo_uri  | string     | not null                  |
| created_at | datetime   | not null                  |
| updated_at | datetime   | not null                  |
* index on `title`, unique: true
* index on `genre`
* index on `year`
## `series`
---
| column      |  data type | details                   |
|-------------|------------|---------------------------|
| id          | integer    | not null, primary key     |
| title       | string     | not null, indexed, unique |
| season      | integer    | not null, indexed         |
| episode     | integer    | not null, indexed         |
| airdate     | date       | not null                  |
| length      | integer    | not null                  |
| description | text       | not null                  |
| rating      | string     | not null                  |
| audio       | float      | not null                  |
| video       | string     | not null                  |
| video_uri   | string     | not null                  |
| photo_uri   | string     | not null                  |
| created_at  | datetime   | not null                  |
| updated_at  | datetime   | not null                  |
* index on `title`, unique: true
* index on `season`
* index on `episode`
---
## `episodes`
---
| column      | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed              |
| season_id   | integer   | not null, indexed, foreign key |
| title       | string    | not null, indexed              |
| description | text      | not null                       |
| air_date    | date      | not null                       |
---
## `lists`
---
| column     | data type | details                        |
|------------|-----------|--------------------------------|
| user_id    | integer   | not null, indexed, foreign key |
| content_id | integer   | not null, indexed, foreign key |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |
* `user_id` references users
* `content_id` references`movies`
* `content_id` references `series`
* index on `[:user_id, :content_id]`, unique: true
* index on `user_id`, unique: true
