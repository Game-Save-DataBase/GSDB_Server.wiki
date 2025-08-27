# GSDB API Wiki

Welcome to the GSDB API documentation.

## Table of Contents

- [Savedatas](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/Saves)
- [Games](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/Games)
- [Platforms](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/Platforms)
- [Tags](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/Tags)
- [Users](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/Users)


# Introduction

GSDB API is a RESTful service to manage users, games, and saved data.  

---

## How to download media from GSDB

GSDB offers download via the "Assets" API Endpoint. For more information, check the complete [GSDB API Docs](https://gsdb-server.onrender.com/docs) made with Swagger UI.


## Authentication
All endpoints require an API key as a Bearer token:

Authorization: Bearer <API_KEY>
Get your API key in your user profile edit page: [User Area](https://gsdb-web.onrender.com/user-area)  

---

## Query Parameters for GET /search

All basic GET endpoints and `/search` allow query parameters in the form:

?field[operator]=value
or for array operators:

?field[operator]=value1,value2,value3
### Supported Operators

| Operator | MongoDB Equivalent | Description                     |
|----------|-----------------|---------------------------------|
| gt       | $gt             | Greater than                     |
| gte      | $gte            | Greater than or equal            |
| lt       | $lt             | Less than                        |
| lte      | $lte            | Less than or equal               |
| eq       | $eq             | Equals                           |
| ne       | $ne             | Not equals                       |
| like     | $regex          | Contains                         |
| start    | $regex          | Starts with                      |
| end      | $regex          | Ends with                        |
| in       | $in             | In array                         |
| nin      | $nin            | Not in array                     |

---

## Relational Queries

You can perform queries across related models by specifying `model.field[operator]`, for each model that has the ID field of another database.
For example, Savedatas model includes a value for "gameID", so you can use a relational filter to specify info about the related game.
Query parameter functions like any other parameter, but you have to specify the model with its key:

?model.field[operator]=value
**Examples:**

- `GET /api/savedatas?user.userName[like]=john`  
  Returns any savedata whose uploader's username contains "john".

- `GET /api/savedatas?game.title[start]=Zelda`  
  Returns any savedata whose game title starts with "Zelda".

- `GET /api/savedatas?tag.name=main-story`  
  Filters savedata by tags, in this case using the main-story tag.

---

### Model Keys for Relational Queries

| Model   | key for relational query                    | Example |
|---------|-----------------------------------------------|------|
| Users   | user | ?user.userName=john |
| Games   | game | ?game.title[like]=borderlands |
| Platforms   | platform | ?platform.abbreviation=3DS |
| Savedatas   | savedata | ?user.userName=john |
| Tags   | tag | ?tag.name=main-story |

---

## Base URL
All endpoints are under:

/api