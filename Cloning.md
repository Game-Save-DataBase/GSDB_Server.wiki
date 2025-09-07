# Cloning the project and configuring it

## Cloning the repository
Before cloning the repository, you need to install [Node.js](https://nodejs.org/es).

Clone the repository:

```bash
git clone https://github.com/Game-Save-DataBase/GSDB_Server.git
cd GSDB_Server
```

## Configuring the `.env` File

Search for the file `/.env example`. You must fill the empty variables with the environment variables needed. Rename the file to `.env` after.
> [!WARNING]  
> To run the application correctly, the `.env` file must be filled in with the required secret and user keys. 
> To access them, check the documentation provided in the `.env` file itself for each field.
> We provide the required file in  `/.env example`, which needs to be renamed to `.env` after. 

In order to run the GSDB Server locally, you **must create and configure a `.env` file** in the root directory of the project. This file is responsible for storing all the sensitive environment variables required for the server to operate correctly. Each field must be filled in with valid credentials or configuration values before starting the server.

The most important parameters to configure are:

- **GSDB Private Keys (`SECRET_KEY` and `INTERNAL_MW_KEY`)**: These are internal keys that must be generated specifically for GSDB. They are not obtained from any third-party service. We recommend creating them using the following command:  
  ```bash
  openssl rand -hex 32
  ```
These keys are essential for session handling, encryption, and internal middleware authentication.

- **MongoDB Connection (MONGO_URI)**: This string establishes the connection between GSDB and your MongoDB database. Depending on your setup, it can point to MongoDB Atlas (cloud-hosted), a local database, or a custom VPS server.
Example (MongoDB Atlas): 
 `mongodb+srv://<username>:<password>@cluster0.abcde.mongodb.net/<database>?retryWrites=true&w=majority`.
  To set this up, create a free cluster in [MongoDB Atlas](https://www.mongodb.com/products/platform/atlas-database), select Connect → Connect your application, and copy the connection string provided.

- **IGDB Credentials (TWITCH_CLIENT_ID and TWITCH_CLIENT_SECRET)**: IGDB uses Twitch authentication. To obtain these values, register an application on [Twitch Developers Portal](https://dev.twitch.tv/) and follow the [IGDB Getting Started Guide](https://api-docs.igdb.com/#getting-started)

- **VirusTotal API Key (VT_API_KEY)**: Create a free account on [VirusTotal](https://www.virustotal.com/gui/join-us) and retrieve your personal API key from your profile in https://www.virustotal.com/gui/user/{yourUser}/apikey

- **GSDB Server Parameters (DIR_GSDB, DIR_GSDB_PROD, PORT, DEV_ORIGINS, PROD_ORIGINS)**: These define where your GSDB server will be hosted both locally and in production. For local testing, you will typically set: 
  ```bash
  DIR_GSDB=http://localhost:
  PORT=<port>
  DEV_ORIGINS=http://localhost:<port>,http://localhost:3000 #web connection example
  ```
  where `<port>` corresponds to the one you choose for your development server (e.g., 8082).

Finally, once **all required fields are completed**, rename the file to `.env` and ensure it is placed at the root of your project. The server will not run properly if this file is missing or if any mandatory variables remain empty.


---

## Installing dependencies

Then, in the project root, install the required dependencies:
```bash
npm install archiver axios bcryptjs body-parser cheerio connect-mongo cors dotenv express express-session mongoose mongoose-sequence multer passport passport-local swagger-jsdoc swagger-ui-express zxcvbn
npm install --save-dev nodemon swagger-markdown widdershins
```

## Run the server

Finally, to run the server:
```bash
npm run start
```
If you want to run in development mode with **nodemon** (recommended):
```bash
npm run app
```

## Table of Contents

- [Home](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/Home)
- [API documentation](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/API)
- [Cloning the project](https://github.com/Game-Save-DataBase/GSDB_Server/wiki/Cloning)