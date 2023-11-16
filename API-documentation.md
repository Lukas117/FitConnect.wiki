# API Documentation - DOS SANTOS FAN CLUB

## Introduction

Welcome to the API documentation for FitConnect. This document provides information on how to interact with the API, including authentication, endpoints, request and response formats, and more.

## Base URL

All API requests should be made to the following base URL:

https://api.yourdomain.com/v1 


## User Microservice
### Get User

* Endpoint:

     -  GET /users/:userId

* Parameters:

   *   userId (string): ID of the user.

* Response:

```
json
{
  "userId": "123",
  "firstName": "John",
  "lastName": "Doe",
  "username": "john_doe",
  "email": "john@example.com",
  "birthDate": "1990-01-01",
  "passwordHash": "hashed_password_here",
  "passwordSalt": "password_salt_here",
  "createdAt": "2023-01-01T12:00:00Z",
  "profilePic": "path/to/profile_picture.jpg",
  "friendList": ["friend1", "friend2", "friend3"],
  "friendRequests": ["request1", "request2"],
  "sportList": ["sport1", "sport2", "sport3"]
}
```

### Create User

* Endpoint:

    * POST /users

* Request:
```
json
{
  "firstName": "John",
  "lastName": "Doe",
  "username": "john_doe",
  "email": "john@example.com",
  "birthDate": "1990-01-01",
  "passwordHash": "hashed_password_here",
  "passwordSalt": "password_salt_here",
  "profilePic": "path/to/profile_picture.jpg",
  "friendList": ["friend1", "friend2", "friend3"],
  "friendRequests": ["request1", "request2"],
  "sportList": ["sport1", "sport2", "sport3"]
}
```
* Response:
```
json
{
  "userId": "456",  // Newly assigned user ID
  "firstName": "John",
  "lastName": "Doe",
  "username": "john_doe",
  "email": "john@example.com",
  "birthDate": "1990-01-01",
  "createdAt": "2023-11-16T15:30:00Z",  // Timestamp of creation
  "profilePic": "path/to/profile_picture.jpg",
  "friendList": ["friend1", "friend2", "friend3"],
  "friendRequests": ["request1", "request2"],
  "sportList": ["sport1", "sport2", "sport3"]
}

```
## Event Microservice
### Get Event

* Endpoint:

   * GET /events/:eventId

* Parameters:

   * eventId (string): ID of the event.

* Response:
```
json
{
  "eventId": "789",
  "eventName": "Basketball",
  "location": "City Convention Center",
  "date": "Ongoing",
  "hostedName": "Sports Association",
  "startDate": "2023-11-20T09:00:00Z",
  "endDate": "2023-11-22T18:00:00Z",
  "eventState": "Active",
  "maximumPlayers": 50,
  "hostId": "1234",
  "playerList": ["player1", "player2", "player3"],
  "facilityId": "5678"
}

```
### Create Event

* Endpoint:

   * POST /events

* Request:
```
json
{
  "eventName": "Basketball",
  "location": "City Convention Center",
  "date": "Ongoing",
  "hostedName": "Sports Association",
  "startDate": "2023-11-20T09:00:00Z",
  "endDate": "2023-11-22T18:00:00Z",
  "eventState": "Active",
  "maximumPlayers": 50,
  "hostId": "1234",
  "playerList": ["player1", "player2", "player3"],
  "facilityId": "5678"
}

```
* Response:
```
json
{
  "eventId": "789",
  "eventName": "Basketball",
  "location": "City Convention Center",
  "date": "Ongoing",
  "hostedName": "Sports Association",
  "startDate": "2023-11-20T09:00:00Z",
  "endDate": "2023-11-22T18:00:00Z",
  "eventState": "Active",
  "maximumPlayers": 50,
  "hostId": "1234",
  "playerList": ["player1", "player2", "player3"],
  "facilityId": "5678"
}
```
## Device Microservice
### Get Device

* Endpoint:

   * GET /devices/:deviceId

* Parameters:

   * deviceId (string): ID of the device.

* Response:
```
json

    {
      "deviceId": "321",
      "deviceName": "Sensor",
      "manufacturer": "TechCo",
      "serialNumber": "ABC123"
    }
```
### Create Device

* Endpoint:

   * POST /devices

* Request:
```
json

{
  "deviceName": "Smartwatch",
  "manufacturer": "GadgetCorp",
  "serialNumber": "XYZ789"
}
``` 
* Response:
```
json

    {
      "deviceId": "654",
      "deviceName": "Smartwatch",
      "manufacturer": "GadgetCorp",
      "serialNumber": "XYZ789"
    }
```
## Map Microservice
### Get Map

* Endpoint:

   * GET /maps/:facilityId

* Parameters:

   * facilityID (string): ID of the facility.

* Response:
```
json
{
  "facilityId": "456",
  "facilityName": "Basketball court",
  "latitude": 34.0522,
  "longitude": -118.2437
}

```
## Score Microservice
### Get Score

* Endpoint:

   * GET /scores/:gameId

* Parameters:

   * gameId( string): ID of the ga,e.

* Response:
```
json

    {
      "gameId": "123",
      "score": 20
    }
```
### Update Score

* Endpoint:

   * PUT /scores/:gameId

* Parameters:

   * gameID (string): ID of the game.

* Request:
```
json

{
  "score": 15
}
```
* Response:
```
json

    {
      "gameId": "123",
      "score": 15,
    }
```