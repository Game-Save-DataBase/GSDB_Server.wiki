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
