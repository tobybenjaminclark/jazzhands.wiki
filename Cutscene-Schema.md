
### Cutscene Schema

#### `cutscene` Object

| Field                  | Type           | Description                             |
|------------------------|----------------|-----------------------------------------|
| name                   | string         | Name of the cutscene                    |
| frames                 | List[Frame]    | Frames in the cutscene                  |


#### `frame` Object

| Field                  | Type           | Description                                          |
|------------------------|----------------|------------------------------------------------------|
| background             | string         | Path to background image (3072x2048)                 |
| foreground             | string         | Path to foreground image/sprite   (1178x1899)        |
| type                   | string         | Cutscene schematic. Either "dialogue" or "showcase". |
| heading                | string         | Heading text                                         |
| body                   | string         | Body Text                                            |


