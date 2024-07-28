
> ⚠️ These aren't really used much in the codebase - this schema hasn't really been implemented, but can be if we ever transition to some online scoreboard system (would be cool).

### What is a Leaderboard?
In Jazzhands, a 'leaderboard' is used to store progress on a level, across multiple `savefile` instances. By extension, these are then responsible for the calculated tracking of progress, for a specific user, across the story mode, alongside freeplay mode. Since record instances are stored against the `savefile.id` primary key - you can effectively filter plays for a singular user from an entire leaderboard.

### How are leaderboards encoded?
All leaderboards are encoded using `json` - this allows for easy parsing of the leaderboard, leading to more optimised level & story loading times. More information about `json` is available [here](https://www.json.org/json-en.html). The schema for what each leaderboard object should contain is detailed below, in the **Leaderboard Schema** section. In the future, we aim to provide a visual interface for beatmap development.

---

### Leaderboard Schema
This section contains the leaderboard schema - i.e. rules and specifications for the leaderboard `json` encoding. This schema is a standardized blueprint, outlining a formal definition of what a leaderboard should consist of, and should be followed to the dot to avoid runtime errors relating to the parsing and validation of a leaderboard instance.

#### `leaderboard` Object
The `leaderboard` object stores an array of `record` objects - representing each users best-play/personal-best of the level, identifiable to their `savefile.id` key, see `record` and `savefile` for more information.

| Field       | Type   | Description                                                           |
|-------------|--------|-----------------------------------------------------------------------|
| `records`   | Array  | Array of `record` objects - storing user plays of the specified level |

#### `record` Object
The `record` object stores the highest rated play of one user, for one level. If the user scores better, this record is overwritten and if not, then this record instance remains as the highest record, for that specific user.

| Field          | Type    | Description                                                       |
|----------------|---------|-------------------------------------------------------------------|
| `user_id`      | Integer | The `savefile.id` of the user (foreign key to `savefile` schema). |
| `score`        | Integer | Total calculated score of the user                                |
| `beats_missed` | Integer | Number of beats the user has missed on the level                  |
| `beats_hit`    | Integer | Number of beats the user has hit on the level                     |