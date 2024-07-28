### What is a `Savefile`
Whilst seemingly straightforward, a savefile in Jazzhands can be seen as a **profile & progress** i.e. attributes of the user, and attributes of the users achievements and progress (in all free play, story mode, and general tracking of game data & play statistics). At it's core, a user can be seen as the following:
* **Player Attributes** (Username, Disc Colour etc...)
* **Play Attributes** (Total Score, Total Number of Beats etc...)
* **Progress** (For each level, highest score, number of attempts etc...)

### How are Savefiles encoded?
All users/saves are encoded using `json` - this allows for easy parsing of user statistics, leading to more optimised level generation times. More information about json is available [here](https://www.json.org/json-en.html). The schema for what each user instance should contain is detailed below, in the Savefile Schema section.

---

### Savefile Schema
This section contains the user/savefile schema - i.e. rules and specifications for the user/savefile `json` encoding. This schema is a standardized blueprint, formally representing the validated savefile schema. This means, if you follow this, the savefile will parse, and be valid.

#### `savefile` Object
The `savefile` object is the highest level object in the hierarchy. One, singular instance of `savefile` represents one singular savefile, therefore storing the attributes and progress of one, singular user. This contains:

| Field        | Type         | Description                          |
|--------------|--------------|--------------------------------------|
| `username`   | String       | Name of the savefile                 |
| `hex_code`   | String (hex) | Designated disc colour of the user.  |
| `id`         | Integer      | Primary identifier of the save file. |
| `statistics` | Object       | Savefile statistics & data           |

#### `statistics` Object
The `statistics` object stores all of a users primary data regarding their play experience. Primary data implies data that is directly collected, rather than calculated i.e. accuracy can be calculated as `hit beats / (hit beats + missed beats)` thus meaning the attribute `accuracy` is not stored as part of the schema instead being calculated at runtime.

| Field          | Type    | Description                             |
|----------------|---------|-----------------------------------------|
| `beats_hit`    | Integer | Total Number of beats the user has hit. |
| `beats_missed` | Integer | Total Number of beats missed.           |
| `songs_played` | Integer | Total Number of songs played.           |
| `player_level` | Integer | Level of the player                     |

### How is level progress stored?
Information on level completion is stored as part of the `leaderboard` rather than the direct `savefile` instance. This is to avoid hefty loading times on game entry, and allows this to be broken down & optimised into a per-level event. Why load 400 plays of a rock level, if the user is going to play techno? See the [Leaderboard Schema](https://github.com/tobybenjaminclark/jazzhands/wiki/Leaderboard-Schema) section for more information.