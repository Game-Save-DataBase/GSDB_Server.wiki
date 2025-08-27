# Games Model

Games represent the games in the system.

## Fields

| Field           | Type                     | Description                                                                                 |
|-----------------|--------------------------|---------------------------------------------------------------------------------------------|
| gameID          | Number                   | ID of the game (same as IGDB)                                                              |
| title           | String                   | Title of the game                                                                           |
| release_date    | Date                     | Release date of the game                                                                    |
| slug            | String                   | Unique slug for the game                                                                    |
| platformID      | [Number]                 | IDs of all platforms that have saves for this game                                          |
| saveID          | [Number]                 | List of all save IDs uploaded for this game                                                |
| cover           | String                   | Path to the cover image                                                                    |
| screenshot      | String                   | Path to the banner/screenshot image                                                       |
| IGDB_url        | String                   | URL to the IGDB page                                                                        |
| PCGW_url        | String                   | URL to the PCGW page                                                                        |
| saveLocations   | [Object]                 | Array of save locations per platform                                                       |
| saveLocations.platformID   | Number       | ID of the platform for this save location                                                  |
| saveLocations.platformName | String       | Name of the platform                                                                       |
| saveLocations.locations    | [String]     | List of paths for this platform's saves                                                   |
| nUploads        | Number                   | Total number of saves uploaded for this game                                               |
| lastUpdate      | Date                     | Last update timestamp of the game                                                          |

## Example Endpoints

- `GET /api/games?id=123` - Retrieve a game by ID
- `GET /api/games/search?q=zelda&limit=10&offset=0` - Search games by title or other fields

See the full Games endpoints in the [GSDB API Docs](https://gsdb-server.onrender.com/docs)
