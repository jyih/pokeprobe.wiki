# API Routes
This web app uses the following API routes to dynamically update the page.

## Root
* Loads the web app
  * `GET /`

## Users/Trainers
* `GET /api/trainers`
* `GET /api/trainers/:id`
* `POST /api/trainers/`
* `PUT /api/trainers/:id`
* `DELETE /api/trainers/:id`

## Session
(we need to use session based auth for our project)

## PokéPages
* `GET /api/pokepages`
* `GET /api/pokepages/:id`
* `POST /api/pokepages`
* `PUT /api/pokepages/:id`
* `DELETE /api/pokepages/:id`

## Comments
* A logged in user can post and delete a comment with visible confirmation without causing a refresh/redirect.
  * `POST /api/comments/`
  * `PUT api/comments/:id`
  * `DELETE /api/comments/:id`