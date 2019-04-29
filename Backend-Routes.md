# Backend Routes
---
## HTML
* `GET /` `StaticPagesController#root`
## API
#### `users`

* `POST /api/users` - sign up

#### `session`

* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

#### `movies`
* `GET /api/movies` - fetch all movies from DB
* `GET /api/movies/:movieId` - fetch movie by id

#### `series`
* `GET /api/series` - fetch all series from DB
* `GET /api/series/:seriesId` - fetch series by id
* `GET /api/series/:seriesId/:seasonId/` - fetch all the episodes in the series season
* `GET /api/series/:seriesId/:seasonId/:episodeId` - fetch the episode in series by id

#### `list`
* `GET /api/list` - fetch all the content saved in the user's list
* `POST /api/list` - add selected content to user's list
* `DELETE /api/list/:contentId` - removes the selected content from user's list