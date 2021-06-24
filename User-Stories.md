# User Stories

### Sign Up
* As an unregistered and unauthorized user/trainer, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page:
* I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the sign-up form. So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.


### Log in
* As a registered and unauthorized trainer, I want to be able to log in to the website via a log-in form.
* When I'm on the /login page:
* I would like to be able to enter my email and password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the log-in form.
  * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to a page displaying recent PokePages.
  * So that I can easily log out to keep my information secure.

### Unregistered User
* As an unregistered user, I would like to view Pokemon Pages
* I would like to view user profiles
* I would like to read comments on Pokemon Pages
* I'd like to search for Users by name
* I'd like to be able to search Pokemon Pages
  * by type
  * by nickname
  * pokedex id or species


## Logged-in User
...As a logged in user, I would like to...

### PokePages /pokepages
* Click a button to create a PokePage at /pokepages/new
  * Post/catch new Pokemon fusions
  * give those pokemon nicknames and bios/descriptions
* View most recent PokePages at /pokepages
* On /pokepages/:id
    * I can leave comments
    * View that pokemon's picture
    * View that pokemon's bio/description
    * View the fusions it's made of, including types of the fused pokemon
    * up/downvote (bonus)
* As the creator of a PokePage
  * Edit the PokePage by clicking an edit button on /pokepages/:id
  * Delete PokePage by clicking on a delete button

### Comments on PokePages
* I can create, edit, or delete my comments on a PokePage without the whole page refreshing
* See other users' comments

### Trainer Profiles
* I can optionally choose a profile pic from pre-selected list
* Create and edit my own bio
* On my own profile page, have an option to add a new pokemon
* View the the fusion pokemon caught on that trainer's profile at /trainers/:id
  * From my own list of pokemon, be able to click an edit or delete button for my pokepages