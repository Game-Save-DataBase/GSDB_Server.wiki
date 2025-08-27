# Savedatas Model

Savedatas represent individual game save files uploaded by users.

## Fields

| Field         | Type            | Description                                                                                 |
|---------------|-----------------|---------------------------------------------------------------------------------------------|
| saveID        | Number          | Auto-incremental ID of the save                                                              |
| userID        | Number          | ID of the registered user who uploaded the save                                             |
| gameID        | Number          | ID of the game in the database                                                              |
| platformID    | Number          | ID of the platform in the database                                                          |
| fileSize      | Number          | Size of the file in bytes                                                                   |
| title         | String          | Display name of the save file                                                               |
| description   | String          | Description of the save file                                                                |
| postedDate    | Date            | Date when the save was uploaded                                                             |
| nDownloads    | Number          | Number of times the save has been downloaded                                               |
| rating        | Number          | Weighted rating calculated from likes and dislikes                                         |
| tagID         | [Number]        | Array of associated tag IDs                                                                 |
| metadata      | [Object]        | Additional metadata (key-value map)                                                        |
| metadataDesc  | [Object]        | Description of metadata fields (key-value map)                                             |

### Metadata Fields
- `metadata.<key>` - Value of the metadata field  
- `metadataDesc.<key>` - Description of the metadata field

## Example Endpoints

- `GET /api/savedata?id=123` - Retrieve a save by ID  
- `GET /api/savedata/search?gameID=456&platformID=1&limit=10&offset=0` - Search saves by game, platform, etc.

See the full Saves endpoints in the [GSDB API Docs](https://gsdb-server.onrender.com/docs)
