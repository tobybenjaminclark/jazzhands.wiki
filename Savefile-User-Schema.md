## What is a user?
Whilst seemingly straightforward, a user in Jazzhands can be seen as a **profile & progress** i.e. attributes of the user, and attributes of the users achievements and progress (in all free play, story mode, and general tracking of game data & play statistics). At it's core, a user can be seen as the following:
* **Player Attributes** (Username, Disc Colour etc...)
* **Play Attributes** (Total Score, Total Number of Beats etc...)
* **Progress** (For each level, highest score, number of attempts etc...)

## How are users encoded?
All users/saves are encoded using `json` - this allows for easy parsing of user statistics, leading to more optimised level generation times. More information about json is available [here](https://www.json.org/json-en.html). The schema for what each user instance should contain is detailed below, in the Savefile Schema section.

---

## Savefile Schema
