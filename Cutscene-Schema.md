
### Cutscene Schema

#### `cutscene` Object

| Field                  | Type           | Description                             |
|------------------------|----------------|-----------------------------------------|
| name                   | string         | Name of the cutscene                    |
| sound_loop             | string         | Optional path to background loop song   |
| frames                 | List[Frame]    | Frames in the cutscene                  |


#### `frame` Object

| Field                  | Type           | Description                                            |
|------------------------|----------------|--------------------------------------------------------|
| background             | string         | Path to background image (3072x2048)                   |
| foreground             | string         | Path to foreground image/sprite (depends on `type`)    |
| type                   | string         | Cutscene type (see below)                              |
| heading                | string         | Heading text                                           |
| body                   | string         | Body Text                                              |
| sound_effect           | ? string       | Optional path to a `.ogg` sound effect to play on frame|
| sound_loop.            | ? string       | Optional path to a `.ogg` sound loop to play from point|

# Cutscene Types
Jazzhands' cutscene engine offers 2 basic 'types' of cutscene, to differentiate dialogue between characters and receiving an item. These can be switched by changing the `type` field of a given frame, to one of the following.
* `dialogue` (recommended image size 1178x1899, yes - this is a weird resolution)
* `showcase` (recommended image size 1024x1024)

