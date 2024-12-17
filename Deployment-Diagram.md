## Overview
This architecture diagram outlines the key components and technologies used in the mobile application system, including the mobile client, backend data services, and database storage.

## Components
### 1. Mobile Client
* Description: The Mobile Client represents the front-end of the application, where users interact with the system. It is built using React Native within the Expo Environment.
* Subcomponents:
     * JavaScript Engine:
          * Executes the React Native JavaScript code.
          * Processes application logic and UI rendering.
* Native Execution:
     * Runs natively compiled code on the mobile device.
     * Bridges the gap between JavaScript code and native device capabilities via the React Native Bridge.
* Technology Stack:
     * React Native
     * Expo Environment
### 2. Data Service
* Description: The Data Service is the backend API that handles communication between the Mobile Client and the database.
* Key Technology:
     * Express.js:
          * A lightweight and flexible Node.js framework used to create RESTful APIs.
          * Handles HTTP requests and responses, performing CRUD operations on the database.
### 3. Data Storage
* Description: The database where all application data is stored.
* Key Technology:
     * PostgreSQL:
          * A relational database management system (RDBMS) used for structured data storage.
* Database Schema:
     * Database Name: knightbitesdb
     * Contains tables for entities such as Users, Dishes, Ratings, Comments, and Cafeterias.
### System Flow
1. Mobile Client:
     * Users interact with the mobile app running in the Expo Environment.
     * The JavaScript Engine processes user actions and sends requests to the backend via HTTP API calls.
     * Native Execution ensures that the React Native code communicates seamlessly with the native components of the mobile device.
2. Data Service:
     * The Express.js backend receives API requests from the Mobile Client.
     * It performs necessary business logic and interacts with the PostgreSQL database.
3. Data Storage:
     * The PostgreSQL database, knightbitesdb, stores and retrieves application data, such as user details, ratings, and dish information.
     * The backend queries or updates data in response to client requests.
4. React Native Bridge:
     * Facilitates communication between the JavaScript layer and native execution for enhanced performance and device functionality.

### Technology Stack
* Frontend (Mobile Client):
     * React Native
     * Expo Environment
* Backend (Data Service):
     * Node.js with Express.js
* Database (Data Storage):
     * PostgreSQL

## Image
![image](https://github.com/user-attachments/assets/ecc1c194-45b0-4d83-a6f9-4e103b88fdd0)
