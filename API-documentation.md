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

json

    {
      "userId": "123",
      "username": "john_doe",
      "email": "john@example.com",
      "createdAt": "2023-01-01T12:00:00Z"
    }

### Create User

* Endpoint:

    * POST /users

* Request:
```
json

{
  "username": "new_user",
  "email": "new_user@example.com"
}
```
* Response:
```
json

    {
      "userId": "456",
      "username": "new_user",
      "email": "new_user@example.com",
      "createdAt": "2023-01-02T10:30:00Z"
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
      "date": "Ongoing"
    }
```
### Create Event

* Endpoint:

   * POST /events

* Request:
```
json

{
  "eventName": "Free throws",
  "location": "Gym basic",
  "date": "Ongoing"
}
```
* Response:
```
json

    {
      "eventId": "987",
      "eventName": "Free throws",
      "location": "Gym basic",
      "date": "Ongoing"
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

   * GET /maps/:mapId

* Parameters:

   * mapId (string): ID of the map.

* Response:
```
json

    {
      "mapId": "456",
      "mapName": "City Map",
      "scale": "1:10000"
    }
```
## Score Microservice
### Get Score

* Endpoint:

   * GET /scores/:userId

* Parameters:

   * userId (string): ID of the user.

* Response:
```
json

    {
      "userId": "123",
      "score": 20
    }
```
### Update Score

* Endpoint:

   * PUT /scores/:userId

* Parameters:

   * userId (string): ID of the user.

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
      "userId": "123",
      "score": 15,
    }
```