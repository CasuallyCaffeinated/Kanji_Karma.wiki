## Database schema

### Link to the schema: [Kanji Karma Schema](https://dbdiagram.io/d/60b6fbbab29a09603d1792a9)

![Database Schema](https://media.discordapp.net/attachments/834889363074711592/849667024132243496/Screen_Shot_2021-06-02_at_10.13.00_AM.png?width=664&height=468)

## Backend API Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

***

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs a user in

`DELETE /api/auth/`
* Logs a user out 

***

### Decks 
`GET /api/decks/`
* Returns all decks that a logged-in user owns.

`GET /api/decks/:id`
* Returns a specific deck that a logged-in user owns.

`POST /api/decks/`
* Allows a user to create a new deck on their profile.

`POST /api/decks/:id`
* Allows a logged-in user to add a Kanji Character to a specific deck on their profile. Whether that is their "main" general deck or a specifically chosen side deck on their profile.

`PUT /api/decks/:id`
* Allows a logged-in user to edit their deck.

`DELETE /api/decks/:id`
* Allows a logged-in user to delete a deck from their profile.

***

### Search Kanji Characters
`GET /api/search/:queryKanji`
* Returns a modal with the single kanji character that a user searched for that is found in the database.

***

### Kanji Character 
`GET /api/character/:id`
* Get a kanji character info box

`DELETE /api/character/:id`
* Allows a logged-in user to delete a kanji character infobox from their profile or their deck. 
