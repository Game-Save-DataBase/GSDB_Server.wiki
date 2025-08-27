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
