# Trippian API Specificationss

## Users

### GET /api/users
Params - name 
http://localhost/api/users/?facebookID=123456

### POST /api/users/
- Saves Facebook info in to DBs

### GET /api/users/popular
- Returns top 10 user by ratings

### Post /api/

## Locations

### GET /api/locations 
Params
location
http://localhost/api/users/?locationName=San+Francisco
-Returns all trips at location, trippian as photo


## Trips

### GET /api/trips/?tripId=1
-return all trips information with associated user Info

### POST /api/trips/?userId=1
- Creates trip into DB and relationship between user and trip

### PUT /api/trips/?tripid=1
Parameter - TripId
- Updates trip information base

### PUT 
Parameter - UserId, voteType
- Create voteType relationship between user and tripId 

-changetest