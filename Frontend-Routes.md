# User-facing routes

## `/login`
This page displays a log in form 
* `GET /`
* `POST /`

## `/signup`
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## `/`
This page displays the 10 most recent PokePages and their most recent comments, as well as a navigation bar with a search bar, login/signup or logout buttons. Each PokePage has an update and delete button _if it belongs to the currently logged in user_. Logged in trainers can PokeLikes the PokePage on this page (bonus).
* `GET /`
* `POST /pokepages`
* `DELETE /pokepages`

## `/pokepages`
This page displays a form with which a logged in trainer can craft a new PokePage and have the ability to create a fused Pokémon, give it a name, and a bio, as well as a navigation bar with a search bar, login/signup or logout buttons.
* `POST /pokepages`

## `/pokepages/:id`
This page displays individual PokePages with associated Comments and PokeLikes(bonus), as well as a navigation bar with a search bar, login/signup or logout buttons. If the logged in Trainer owns the PokePage, this page also displays an update and delete button. Logged in trainers can post comments on the PokePage. The logged in trainers of those comments can update or delete them.
* `GET /pokepages/:id`
* `POST /pokepages/:id/comments`
* `Delete /pokepages/:id/comments`

(example) https://github.com/appacademy-starters/express-project-planning-example/wiki/Frontend-Routes