
### Cutscene Schema

#### `cutscene` Object

|------------------------|----------------|-----------------------------------------|
| Field                  | Type           | Description                             |
|------------------------|----------------|-----------------------------------------|
| name                   | string         | Name of the cutscene                    |
| frames                 | List[Frame]    | Frames in the cutscene                  |


#### 'frame' Object

|------------------------|----------------|-----------------------------------------|
| Field                  | Type           | Description                             |
|------------------------|----------------|-----------------------------------------|
| background             | string         | Path to background image                |
| foreground             | string         | Path to foreground image/sprite         |
| heading                | string         | Heading text                            |
| body                   | string         | Body Text                               |


