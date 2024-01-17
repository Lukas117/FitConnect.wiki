# API Documentation - Fitconnect

## Introduction

Welcome to the API documentation for FitConnect. This document provides information on how to interact with the API, including authentication, endpoints, request and response formats, and more.

## Base URL

All API requests should be made to the following base URL:

https://api.yourdomain.com/proxy/


## API Gateway

This project makes use of a API gateway and all request should be routed through the gateway


### 1. User Microservice Proxy

- **Description:** Proxy for the User Microservice.
- **Base Route:** `/user`
- **Target Microservice:** User Microservice
- **Middleware:** Cross-Origin Resource Sharing (CORS)
- **Proxy Configuration:** Forwards requests to the User Microservice.

### 2. Event Microservice Proxy

- **Description:** Proxy for the Event Microservice.
- **Base Route:** `/event`
- **Target Microservice:** Event Microservice
- **Middleware:** Cross-Origin Resource Sharing (CORS)
- **Proxy Configuration:** Forwards requests to the Event Microservice.

### 3. Facility Microservice Proxy

- **Description:** Proxy for the Facility Microservice.
- **Base Route:** `/facility`
- **Target Microservice:** Facility Microservice
- **Middleware:** Cross-Origin Resource Sharing (CORS)
- **Proxy Configuration:** Forwards requests to the Facility Microservice.

### 4. Sport Microservice Proxy

- **Description:** Proxy for the Sport Microservice.
- **Base Route:** `/sport`
- **Target Microservice:** Sport Microservice
- **Middleware:** Cross-Origin Resource Sharing (CORS)
- **Proxy Configuration:** Forwards requests to the Sport Microservice.

## User Microservice API

### 1. Check Authentication

- **Description:** Checks the authentication of the user using a JSON Web Token (JWT).
- **Route:** `GET /check-auth`
- **Middleware:** Requires authentication
- **Controller Method:** `userController.getUserIdFromJWT`
- **Response:**
  - **Status 200 OK:** Returns a JSON object with a message indicating authorization and the user ID.
  - **Status 401 Unauthorized:** If the JWT is invalid.

### 2. Get User by ID

- **Description:** Retrieves a user based on their ID.
- **Route:** `GET /:id`
- **Middleware:** Requires authentication
- **Controller Method:** `userController.getUserFromId`
- **Request Parameters:**
  - `id` (string): User ID
- **Response:**
  - **Status 200 OK:** Returns a JSON object with user information.
  - **Status 404 Not Found:** If the user with the specified ID is not found.

### 3. User Login

- **Description:** Handles user login.
- **Route:** `POST /login`
- **Controller Method:** `userController.login`
- **Request Body:**
  - `email` (string): User's email
  - `password` (string): User's password
- **Response:**
  - **Status 200 OK:** Returns a JSON object with user information and a JWT.
  - **Status 400 Bad Request:** If email or password is missing.
  - **Status 404 Not Found:** If the email or password is not valid.
  - **Status 500 Internal Server Error:** If there is an internal server error.

### 4. User Registration

- **Description:** Handles the registration of a new user.
- **Route:** `POST /register`
- **Controller Method:** `userController.register`
- **Request Body:**
  - `name` (string): User's name
  - `user_name` (string): User's username
  - `birth_date` (string): User's birth date
  - `email` (string): User's email
  - `password_hash` (string): User's password hash
- **Response:**
  - **Status 200 OK:** Returns a JSON object with a JWT.
  - **Status 400 Bad Request:** If any required fields are missing.
  - **Status 500 Internal Server Error:** If there is an internal server error.

### 5. Add Sport List to User

- **Description:** Adds a sport list to a user.
- **Route:** `POST /addSports`
- **Middleware:** Requires authentication
- **Controller Method:** `userController.addSportList`
- **Request Body:**
  - `sport_list` (array): List of sports
  - `email` (string): User's email
- **Response:**
  - **Status 201 Created:** Returns a JSON object with the updated sport list.
  - **Status 400 Bad Request:** If sport list or email is missing.
  - **Status 500 Internal Server Error:** If there is an internal server error.


## Event Microservice API

### 1. Get Event List

- **Description:** Retrieves a list of events.
- **Route:** `GET /events`
- **Controller Method:** `eventController.getEventList`
- **Response:**
  - **Status 200 OK**
    - Returns a JSON array containing the list of events.

### 2. Get Event by ID

- **Description:** Retrieves an event based on its ID.
- **Route:** `GET /events/:eventId`
- **Request Parameters:**
  - `eventId` (string): Event ID
- **Controller Method:** `eventController.getEventById`
- **Response:**
  - **Status 200 OK**
    - Returns a JSON object with the details of the specified event.
  - **Status 404 Not Found**
    - If the event with the specified ID is not found.

### 3. Create Event

- **Description:** Creates a new event.
- **Route:** `POST /events`
- **Request Body:**
  - Event details (refer to the controller method for required fields)
- **Controller Method:** `eventController.createEvent`
- **Response:**
  - **Status 201 Created**
    - Returns a JSON object with the details of the created event.
  - **Status 400 Bad Request**
    - If the request body is null.

### 4. Update Event

- **Description:** Updates an existing event.
- **Route:** `PUT /events/:eventId`
- **Request Parameters:**
  - `eventId` (string): Event ID
- **Request Body:**
  - Updated event details (refer to the controller method for required fields)
- **Controller Method:** `eventController.updateEvent`
- **Response:**
  - **Status 201 Created**
    - Returns a JSON object with the details of the updated event.
  - **Status 400 Bad Request**
    - If the request body is null.

### 5. Update Event Player List

- **Description:** Updates the player list for a specific event.
- **Route:** `PATCH /events/:eventId`
- **Request Parameters:**
  - `eventId` (string): Event ID
- **Request Body:**
  - Updated player list (refer to the controller method for required fields)
- **Controller Method:** `eventController.updateEventPlayerList`
- **Response:**
  - **Status 201 Created**
    - Returns a JSON object with the details of the updated event player list.
  - **Status 400 Bad Request**
    - If the request body is null.



## Facility Microservice API

### 1. Get Facility List

- **Description:** Retrieves a list of facilities.
- **Route:** `GET /facilities`
- **Controller Method:** `facilityController.getFacilityList`
- **Response:**
  - **Status 200 OK**
    - Returns a JSON array containing the list of facilities.

### 2. Get Facility by ID

- **Description:** Retrieves a facility based on its ID.
- **Route:** `GET /facilities/:facilityId`
- **Request Parameters:**
  - `facilityId` (string): Facility ID
- **Controller Method:** `facilityController.getFacilityById`
- **Response:**
  - **Status 200 OK**
    - Returns a JSON object with the details of the specified facility.
  - **Status 404 Not Found**
    - If the facility with the specified ID is not found.

### 3. Create Facility

- **Description:** Creates a new facility.
- **Route:** `POST /facilities`
- **Request Body:**
  - Facility details (refer to the controller method for required fields)
- **Controller Method:** `facilityController.createFacility`
- **Response:**
  - **Status 201 Created**
    - Returns a JSON object with the details of the created facility.
  - **Status 400 Bad Request**
    - If the request body is null.

### 4. Update Facility

- **Description:** Updates an existing facility.
- **Route:** `PUT /facilities/:facilityId`
- **Request Parameters:**
  - `facilityId` (string): Facility ID
- **Request Body:**
  - Updated facility details (refer to the controller method for required fields)
- **Controller Method:** `facilityController.updateFacility`
- **Response:**
  - **Status 201 Created**
    - Returns a JSON object with the details of the updated facility.
  - **Status 400 Bad Request**
    - If the request body is null.



## Sport Microservice API

### 1. Get Sport List

- **Description:** Retrieves a list of sports.
- **Route:** `GET /sports`
- **Controller Method:** `sportController.getSportList`
- **Response:**
  - **Status 200 OK**
    - Returns a JSON array containing the list of sports.

### 2. Get Sport by ID

- **Description:** Retrieves a sport based on its ID.
- **Route:** `GET /sports/:sportId`
- **Request Parameters:**
  - `sportId` (string): Sport ID
- **Controller Method:** `sportController.getSportById`
- **Response:**
  - **Status 200 OK**
    - Returns a JSON object with the details of the specified sport.
  - **Status 404 Not Found**
    - If the sport with the specified ID is not found.

### 3. Create Sport

- **Description:** Creates a new sport.
- **Route:** `POST /sports`
- **Request Body:**
  - Sport details (refer to the controller method for required fields)
- **Controller Method:** `sportController.createSport`
- **Response:**
  - **Status 201 Created**
    - Returns a JSON object with the details of the created sport.
  - **Status 400 Bad Request**
    - If the request body is null.

### 4. Update Sport

- **Description:** Updates an existing sport.
- **Route:** `PUT /sports/:sportId`
- **Request Parameters:**
  - `sportId` (string): Sport ID
- **Request Body:**
  - Updated sport details (refer to the controller method for required fields)
- **Controller Method:** `sportController.updateSport`
- **Response:**
  - **Status 201 Created**
    - Returns a JSON object with the details of the updated sport.
  - **Status 400 Bad Request**
    - If the request body is null.