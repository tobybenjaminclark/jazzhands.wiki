## Beatmaps
### What is a beatmap?
In Jazzhands, a 'beatmap' is used to dynamically schedule predefined events within a level. Furthermore, they are responsible for providing the level metadata and any assets/music used. To allow for community-content: Jazzhands supports external beatmaps, allowing for users to define custom levels, which are portable to any Jazzhands installation.

### How are beatmaps encoded?
All user-made and inbuilt levels are encoded using `json` - this allows for easy parsing of the beatmap, leading to more optimised level generation times. More information about `json` is available [here](https://www.json.org/json-en.html). The schema for what each level should contain is detailed below:

### Beatmap Schema

##### `level` Object

| Field     | Type   | Description                                       |
|-----------|--------|---------------------------------------------------|
| `leveldata`| Object | Metadata and information about the game level.    |
| `events`   | Array  | List of events defining interactive elements.     |

#### `leveldata` Object

| Field        | Type   | Description                                       |
|--------------|--------|---------------------------------------------------|
| `levelname`  | String | Name of the game level.                           |
| `description`| String | Description providing context or details.         |
| `background` | String | Path to the image file for the level's background.|
| `song`       | String | Path to the audio file for the level's soundtrack. |

#### `event` Object

| Field        | Type   | Description                                       |
|--------------|--------|---------------------------------------------------|
| `event_type` | String | Type of event, determining its behavior and purpose.|
| `event_data` | Object | Data specific to the event type.                   |

#### `event_data` for `beat`

| Field    | Type   | Description                                   |
|----------|--------|-----------------------------------------------|
| `time`   | Float  | Time in seconds when the beat event occurs.   |
| `symbol` | String | Symbol associated with the beat event.        |
| `side`   | String | Side associated with the beat event.          |

#### `event_data` for `hold`

| Field       | Type   | Description                                    |
|-------------|--------|------------------------------------------------|
| `start_time`| Float  | Time in seconds when the hold event starts.     |
| `end_time`  | Float  | Time in seconds when the hold event ends.       |
| `symbol`    | String | Symbol associated with the hold event.          |
| `side`      | String | Side associated with the hold event.            |

