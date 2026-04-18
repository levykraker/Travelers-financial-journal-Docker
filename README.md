# Travelers Financial Journal 

## Overview

This repository contains full application (frontend + backend) **Travelers Financial Journal**. It's an application to save your travels expanses. It enables users to securely track, manage, and organize their travel-related financial records.

It is designed primarily for self-hosting. This repo allows you to run it on docker by using docker-compose. 

The API provides authentication and full CRUD (Create, Read, Update, Delete) functionality for managing financial journal entries.

It's designed to work with MongoDB.

---

- [Features](#features)
- [Authentication](#authentication)
- [How to build the app Travelers Financial Journal](#how-to-build-app-travelers-financial-journal)
  - [Docker](#Docker)
  - [Workflow](#workflow)
  - [API Endpoints](#api-endpoints)
- [A few words from the author](#a-few-words-from-the-author)

## Features

- 🔐 JWT-based authentication
- 🧾 Create, read, update, and delete financial journal entries
- 🌍 Designed specifically for travel expense tracking
- ⚡ Lightweight and easy to integrate with frontend applications

---

## Authentication

The API uses **JSON Web Tokens (JWT)** for secure authentication.

---

## How to build the app Travelers Financial Journal

This repository contains two submodules:
- [Travelers-financial-journal-Frontend](https://github.com/levykraker/Travelers-financial-journal-Frontend)
- [Travelers-financial-journal-Backend](https://github.com/levykraker/Travelers-financial-journal-Backend)

Below instruction step by step how to use this repository and run **Travelers Financial Journal** on your docker environment:

1. Clone this repo by using `git clone https://github.com/levykraker/Travelers-financial-journal-Docker`
2. Go to directory with cloned repository and get submodules by using `git submodule update --init --recursive` 
3. Create `.env` file in main directory. Should contains variables:
```
WEB_DIR='../Travelers-financial-journal-Frontend' <--- Path to Frontend submodule
WEB_PORT=80 <--- Under this port application will be available 
BACKEND_DIR='../Travelers-financial-journal-Backend' <--- Path to Backend submodule 
API_PORT=3000 <--- On this port API will be available
MONGO_ROOT=adm <--- Root user for DB
MONGO_PASS=P@SSW0rd <--- Root password for DB 
MONGO_DB= APIDB <--- Name of DB 
```
4. Go to `Travelers-financial-journal-Frontend` directory and run `npm install`
5. In `Travelers-financial-journal-Frontend` create `.env` file. Should contains variables:
``REACT_APP_API_URL="http://192.168.22.22:3000/api"  <--- IP of API with :PORT/api`` 
5. Go to `Travelers-financial-journal-Backend` directory and run `npm install`
6. In `Travelers-financial-journal-Backend` create `.env` file. Should contains variables:
```
DB_STRING = mongodb://adm:P%40SSW0rd@Travel-financial-journal-mongoDB:27017/ <--- connection string based on your variables from main .env
DB_NAME = <--- DB name based on your variables from main .env
API_PORT = <--- API port based your variables from main .env
JWT_SECRET = <--- Generated JWT secret
```
After all this steps your application should be available under your API and port what you specify for frontend. 

If will be needed instructions for MongoDB you will find [here](https://www.mongodb.com/docs/)

### Docker 

Docker based on images:
- [anawalinski/reactjs-sandbox](https://hub.docker.com/r/anawalinski/reactjs-sandbox) - for Frontend and Backend
- [mongodb/mongodb-community-server](https://hub.docker.com/r/mongodb/mongodb-community-server) -for MongoDB

MongoDB will create `./data` directory in repository main directory. All data will be stored there.

### Workflow:

1. User logs in with credentials
2. The API returns a JWT token.
3. Token must be included in the `Authorization` header for protected endpoints

### API Endpoints:

**User auth**

- /auth/register - For create new user
- /auth/login - For user login

**Trips operations**

- /trip/create - For adding new records to DB
- /trip/read - For reading all trips objects from DB
- /trip/read/:id - For read, specify object from DB
- /trip/delete/:id - For delete, specify object from DB
- /trip/update/:id - For updating an object in the DB.

---

### A few words from the author

This application (frontend + backend) was created for personal, home use. It is designed primarily for self-hosting and intended to be used by a single user.

All data stored within the application is fully accessible to the user. In particular, every user has complete access to all trip details stored in the database.

### License

MIT
Author: Adrian Nawaliński
This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).
