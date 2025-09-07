# GSDB Database Documentation

This document provides detailed information about the models and fields used in the GSDB system.

---

## Table of Contents
- [Savedatas Model](#savedatas-model)
  - [Fields](#fields)
  - [Metadata Fields](#metadata-fields)
  - [Example Endpoints](#example-endpoints)
- [Games model](#games-model)
  - [Fields](#fields-1)
  - [Example Endpoints](#example-endpoints-1)
- [Platforms Model](#platforms-model)
  - [Fields](#fields-2)
  - [Example Endpoints](#example-endpoints-2)
- [Tags Model](#tags-model)
  - [Fields](#fields-3)
  - [Example Endpoints](#example-endpoints-3)
- [Users Model](#users-model)
  - [Fields](#fields-4)
  - [Example Endpoints](#example-endpoints-4)

---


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

---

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

---

# Platforms Model

Platforms represent the different gaming platforms in the system.

## Fields

| Field       | Type     | Description                                                                                 |
|-------------|----------|---------------------------------------------------------------------------------------------|
| platformID  | Number   | Auto-incremental ID of the platform                                                         |
| abbreviation| String   | Unique abbreviation. Only platforms with this value are valid; others should be ignored.   |
| generation  | Number   | Generation of the console                                                                    |
| name        | String   | Display name of the platform                                                                |
| slug        | String   | URL-safe, unique, lower-case version of the platform name                                   |
| logo        | String   | URL of the platform logo extracted from IGDB                                                 |
| family      | String   | Family name extracted from IGDB                                                              |
| url         | String   | URL to the IGDB page of the platform                                                        |
| IGDB_ID     | Number   | IGDB ID of the platform                                                                     |

## Example Endpoints

- `GET /api/platforms?id=123` - Retrieve a platform by ID
- `GET /api/platforms/search?q=playstation&limit=10&offset=0` - Search platforms by name or abbreviation

See the full Platforms endpoints in the [GSDB API Docs](https://gsdb-server.onrender.com/docs)

---

# Tags Model

Tags are used to categorize or label saves for easier search and filtering.

## Fields

| Field        | Type     | Description                                      |
|--------------|----------|--------------------------------------------------|
| tagID        | Number   | Auto-incremental ID of the tag                  |
| name         | String   | Name of the tag that will be displayed          |
| description  | String   | Description of the tag                          |

## Example Endpoints

- `GET /api/tags?id=123` - Retrieve a tag by ID  
- `GET /api/tags/search?q=action&limit=10&offset=0` - Search tags by name or description

See the full Tags endpoints in the [GSDB API Docs](https://gsdb-server.onrender.com/docs)

---

# Users Model

Users represent the registered users in the system.

## Fields

| Field             | Type                     | Description                                                                                 
|------------------|--------------------------|---------------------------------------------------------------------------------------------
| userID           | Number                   | ID of the user                                                              
| userName         | String                   | Username of the user                                                                         
| alias            | String                   | Public alias of the user                                                                     
| admin            | Boolean                  | Indicates if the user has admin privileges                                                  
| verified         | Boolean                  | Indicates if the user is verified                                                           
| trusted          | Boolean                  | Indicates if the user is trusted (good rating)                                             
| favGames         | [Number]                 | List of favorite game IDs                                                                  
| favSaves         | [Number]                 | List of favorite save IDs                                                                   
| following        | [Number]                 | List of user IDs this user follows                                                          
| followers        | [Number]                 | List of user IDs following this user                                                       
| uploads          | [Number]                 | List of uploaded save IDs                                                                  
| bio              | String                   | Biography or description                                                                   
| nLikes           | Number                   | Total accumulated likes received on user's saves                                           
| nDislikes        | Number                   | Total accumulated dislikes received on user's saves                                        
| rating           | Number                   | Weighted user rating                                                                       

## Example Endpoints

- `GET /api/users?id=123` - Retrieve a user by ID
- `GET /api/users/search?q=john&limit=10&offset=0` - Search users by username, alias, or bio

See the full Users endpoints in the [GSDB API Docs](https://gsdb-server.onrender.com/docs)


---

## Table of Contents

- [Home](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/Home)
- [API documentation](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/API)
- [Cloning the project](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/Cloning)
