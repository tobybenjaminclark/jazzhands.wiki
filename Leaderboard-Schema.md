### What is a Leaderboard?
In Jazzhands, a 'leaderboard' is used to store progress on a level, across multiple `savefile` instances. By extension, these are then responsible for the calculated tracking of progress, for a specific user, across the story mode, alongside freeplay mode. Since record instances are stored against the `savefile.id` primary key - you can effectively filter plays for a singular user from an entire leaderboard.

### How are leaderboards encoded?
All leaderboards are encoded using `json` - this allows for easy parsing of the leaderboard, leading to more optimised level & story loading times. More information about `json` is available [here](https://www.json.org/json-en.html). The schema for what each leaderboard object should contain is detailed below, in the **Leaderboard Schema** section. In the future, we aim to provide a visual interface for beatmap development.
