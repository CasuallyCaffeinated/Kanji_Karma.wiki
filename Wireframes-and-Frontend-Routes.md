## Wireframes

### Splashpage
![Splashpage](https://media.discordapp.net/attachments/834889363074711592/849709031731757138/Screen_Shot_2021-06-02_at_12.56.54_PM.png?width=1000&height=600)

### Profile Page
![Profile page](https://media.discordapp.net/attachments/834889363074711592/849709061657198672/Screen_Shot_2021-06-02_at_12.57.05_PM.png?width=1000&height=600)

### Kanji Characters Profile Page
![Kanji Character Page](https://media.discordapp.net/attachments/834889363074711592/849709125444304956/Screen_Shot_2021-06-02_at_12.57.18_PM.png?width=1000&height=600)

### Deck Page
![Deck Page](https://media.discordapp.net/attachments/834889363074711592/849709176070733832/Screen_Shot_2021-06-02_at_12.57.37_PM.png?width=1000&height=600)

### Example Kanji Character Card Modal
![Kanji Character Modal](https://media.discordapp.net/attachments/834889363074711592/849709243766145034/Screen_Shot_2021-06-02_at_12.58.03_PM.png?width=1000&height=600)

### Discover Japanese Page
![Discover Japanese](https://media.discordapp.net/attachments/834889363074711592/849709214908940348/Screen_Shot_2021-06-02_at_12.57.52_PM.png?width=1000&height=600)

## Front End Routes
### Splash/Home Page
* GET /

### Profile Page
GET /users/id

### Kanji Characters Page
GET /users/:id/kanji

### Decks Page
GET /users/:id/decks

### Individual Kanji Character Modal
GET /search/:searchedCharacter

### Discover Japanese
GET /discovery

### Learn Hiragana
GET /discovery/hiragana

### Learn Katakana
GET /discovery/katakana

### Learn Vocabulary
GET /discovery/vocabulary
