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

