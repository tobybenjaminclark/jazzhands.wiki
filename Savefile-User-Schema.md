### What is a user?
Whilst seemingly straightforward, a user in Jazzhands can be seen as a **profile & progress** i.e. attributes of the user, and attributes of the users achievements and progress (in all free play, story mode, and general tracking of game data & play statistics). At it's core, a user can be seen as the following:
* **Player Attributes** (Username, Disc Colour etc...)
* **Play Attributes** (Total Score, Total Number of Beats etc...)
* **Progress** (For each level, highest score, number of attempts etc...)

### How are users encoded?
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

