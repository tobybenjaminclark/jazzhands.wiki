
### What is a beatmap?
In Jazzhands, a 'beatmap' is used to dynamically schedule predefined events within a level. Furthermore, they are responsible for providing the level metadata and any assets/music used. To allow for community-content: Jazzhands supports external beatmaps, allowing for users to define custom levels, which are portable to any Jazzhands installation.

### How are beatmaps encoded?
All user-made and inbuilt levels are encoded using `json` - this allows for easy parsing of the beatmap, leading to more optimised level generation times. More information about `json` is available [here](https://www.json.org/json-en.html). The schema for what each level should contain is detailed below, in the **Beatmap Schema** section. In the future, we aim to provide a visual interface for beatmap development.

---

### Beatmap Schema
This section contains the beatmap schema - i.e. rules and specifications for the beatmap `json` encoding. This schema is a standardized blueprint, enabling developers to create, interpret, and validate the expected structure of the associated JSON data from a formal set of specifications. (🤓)

#### `level` Object
The 'level' object is the highest level object of a beatmap file, and stores the level metadata, resources and the list of events to be scheduled within the level.

| Field     | Type   | Description                                       |
|-----------|--------|---------------------------------------------------|
| `level_data`| Object | Metadata and information about the game level.    |
| `events`   | Array  | List of events defining interactive elements.     |

#### `level_data` Object
The 'level_data' object is stored within the 'level' object and stores metadata about the level, such as the level name, description, background, and song reference.

| Field        | Type   | Description                                       |
|--------------|--------|---------------------------------------------------|
| `level_name`  | String | Name of the game level.                           |
| `description`| String | Description providing context or details.         |
| `background` | String | Path to the image file for the level's background.|
| `song`       | String | Path to the audio file for the level's soundtrack. |
| `speed`      | Integer | (Optional) Beat speed (lower is faster, default is 6) |

#### `event` Object
The 'event' object is stored as part of a list within the 'level' object, and stores an events type, and the 'event_data' - which can be seen as specific information related to the event instance, or arguments passed to the event type's constructor.


| Field        | Type   | Description                                       |
|--------------|--------|---------------------------------------------------|
| `event_type` | String | Type of event, determining its behavior and purpose.|
| `event_data` | Object | Data specific to the event type.                   |

#### `event_data` for `beat`
The beat event data is related to the 'beat' event, which is when the symbol appears on the screen and the user has to match it. It stores the specific attributes needed for the 'beat' event instance.

| Field    | Type   | Description                                   |
|----------|--------|-----------------------------------------------|
| `time`   | Int    | Time in ms when the beat event occurs.        |
| `symbol` | String in **Symbols** | Symbol associated with the beat event.        |
| `side`   | String in **Sides** | Side associated with the beat event.          |
| `speed`   | Int | (Optional) Specific Beat speed (lower is faster, default is 6) |

#### `event_data` for `bouldered_beat`
The beat event data is related to the 'bouldered_beat' event, which is when a boulder falls, and only once hit with an amplification module can be destroyed, revealing the internal symbol which must be matched to get the point.

| Field    | Type   | Description                                   |
|----------|--------|-----------------------------------------------|
| `time`   | Int    | Time in ms when the beat event occurs.        |
| `symbol` | String in **Symbols** | Symbol internal of the boulder.        |
| `side`   | String in **Sides** | Side associated with the beat event.          |
| `speed`   | Int | (Optional) Specific Beat speed (lower is faster, default is 6) |

#### `event_data` for `space_junk_beat`
The beat event data is related to the 'space_junk_beat` event, which is when a space junk falls, and only once hit with an amplification module can be destroyed, revealing the internal symbol which must be matched to get the point.

| Field    | Type   | Description                                   |
|----------|--------|-----------------------------------------------|
| `time`   | Int    | Time in ms when the beat event occurs.        |
| `symbol` | String in **Symbols** | Symbol internal of the boulder.        |
| `side`   | String in **Sides** | Side associated with the beat event.          |
| `speed`   | Int | (Optional) Specific Beat speed (lower is faster, default is 6) |

#### `event_data` for `randombeat`
The beat event data is related to the 'beat' event, which is when the symbol switches randomly as it appears on the screen and the user has to match it's final state (provided by the `symbol` parameter. It stores the specific attributes needed for the 'beat' event instance.

| Field    | Type   | Description                                   |
|----------|--------|-----------------------------------------------|
| `time`   | Int    | Time in ms when the beat event occurs.        |
| `symbol` | String in **Symbols** | Final associated with the beat event.        |
| `side`   | String in **Sides** | Side associated with the beat event.          |
| `speed`   | Int | (Optional) Specific Beat speed (lower is faster, default is 6) |

#### `event_data` for `bad_beat`
The beat event data is related to the 'bad_beat' event, which is when the symbol appears on the screen and the user has to ignore it; if the user hit's this, they lose points. It stores the specific attributes needed for the 'bad_beat' event instance.

| Field    | Type   | Description                                   |
|----------|--------|-----------------------------------------------|
| `time`   | Int    | Time in ms when the bad beat event occurs.        |
| `symbol` | String in **Symbols** | Symbol associated with the bad beat event.        |
| `side`   | String in **Sides** | Side associated with the bad beat event.          |
| `speed`   | Int | (Optional) Specific Beat speed (lower is faster, default is 6) |

#### `event_data` for `hold`
This beat event data is related to the 'hold' event, which is when the symbol appears on the screen, and the user has to hold the symbol for a specific amount of time to match it. It stores the specific attributes needed for the 'hold' event instance.

| Field       | Type   | Description                                    |
|-------------|--------|------------------------------------------------|
| `start_time`| Float  | Time in seconds when the hold event starts.     |
| `end_time`  | Float  | Time in seconds when the hold event ends.       |
| `symbol`    | String in **Symbols** | Symbol associated with the hold event.          |
| `side`      | String in **Sides** | Side associated with the hold event.            |
| `speed`   | Int | (Optional) Specific Beat speed (lower is faster, default is 6) |

---

### Symbols
Symbols is the list of supported gestures in Jazzhands. This represents the hand gesture the user has to hold, to satisfy the event. Symbols are **case-sensitive** and must be one of the following: `OPEN_PALM`, `CLOSED_FIST`, `POINTING_UP`, `THUMBS_UP`, `THUMBS_DOWN`, `VICTORY`

| Symbol           | Description            | Value                          |
|------------------|------------------------|--------------------------------|
| ✋ Open Hand     | Hand up, Open Palm     | `OPEN_HAND`                    |
| ✊ Closed Fist   | Hand up, Closed Fist   | `CLOSED_FIST`                  |
| ☝️ Pointing Up    | Hand up, Pointing up   | `POINTING_UP`                  |
| 👍 Thumbs Up     | Thumbs Up (Side on)    | `THUMBS_UP`                    |
| 👎 Thumbs Down   | Thumbs Down (Side on)  | `THUMBS_DOWN`                  |
| ✌️ Victory/Peace  | Hand up, Peace/Victory | `VICTORY`                      |

### Sides
Sides/Side represents what hand the user has to use to satisfy the event. This is simpler, and can be one of `LEFT` or `RIGHT`. It is possible for the user to have to hold both hands up, but this must be done through the use of 2 event instances; with one being bound to the `LEFT` side, and the other to the `RIGHT` side.
