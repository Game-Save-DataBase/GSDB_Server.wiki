# Users Endpoints Examples

Here are some example endpoints for Users:

## Get Users
GET /api/users?id=123
Retrieve a user by ID.  

## Search Users
GET /api/users/search?q=john&limit=10&offset=0
Search users by username, alias, or bio.  

## Notes
All endpoints require authentication:
Authorization: Bearer <API_KEY>

For the full list of Users endpoints, visit the [Swagger UI](https://gsdb-server.onrender.com/docs)
