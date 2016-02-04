# Trippian API Specifications

## File Upload
### GET /signS3?filePath=<>&name=<>&type=<>

## Users
### GET /api/user/:userId
- returns trippian/trippee profile information

`curl -X GET http://localhost:4000/api/user/8`

### GET /api/trippian?cat=popular
- returns top 10 popular trippians

`curl -X GET http://localhost:4000/api/trippian?cat=popular`

### DELETE /api/user/:userId
- deletes the user and all their relationships

`curl -X DELETE http://localhost:4000/api/8`

** DO NOT TEST: it works!

### PUT /api/user/:userId
- URL encoded: send object with all parameters to update
- Updates and return user
- Used to update trippee to trippian
- If you want to update a trippee to a trippian send a post request with ?cat=trippian

become a trippian: `curl -X PUT http://localhost:4000/api/user/8?cat=trippian`

edit a user: `curl -X PUT -d "location=San Francisco, CA&slogan=I love makersquare&website=www.ycube.com&shortBio=I like to eat" http://localhost:4000/api/user/8`
## Destinations

### GET /api/destination?cat=popular or ?q=<location name>
- Returns top 10 destinations when popular=true
- When you send q=locationName, sends back the destination with some popular trips

for popular destinations: `curl -X GET http://localhost:4000/api/destination?cat=popular`

to query a location by location name: `curl -X GET http://localhost:4000/api/destination?q=Beijing`

### GET /api/destination/:destinationId
- get destination information

`curl -X GET http://localhost:4000/api/destination/20`

### POST /api/destination 
- URL encoded POST request
- send parameters: destinationName, destinationDescription, whyVisit, destinationImage
- returns created destination with id and empty popularTrips property

`curl -X POST -d "destinationName=San Francisco, CA&destinationDescription=a cool city&whyVisit=there is a lot of historical sites&destinationImage=http://lorempixel.com/400/200/" http://localhost:4000/api/destination`

### PUT /api/destination/:destinationId
- URL encoded PUT request
- send parameters to update
- returns updated destination

`curl -X PUT -d "whyVisit=it is a great place" http://localhost:4000/api/destination/20`

### DELETE /api/destination/:destinationId
- deletes destination

`curl -X DELETE http://localhost:4000/api/destination/20`
** DO NOT TEST: it works!

## Trips

### GET /api/trip/:tripId <?includeUserInfo=true>
- returns all trip information with associated user Info
- if ?includeUserInfo=true, we nest the user object in the trip api

`curl -X GET http://localhost:4000/api/trip/40`

### POST /api/trip/:userId
- URL encoded POST request
- send object with all trip information key value pairs: MUST have destination
- Creates trip in DB and relationship between user and trip

`curl -X POST -d "title=Go to the ferry building&summary=meet at 5 pm and go to the ferry building&details=go to the ferry building&destination=San Francisco, CA" http://localhost:4000/api/trip/32`

### PUT /api/trip/:tripId
- URL encoded PUT request
- send object with all trip information that needs to be updated
- Updates trip information base

`curl -X PUT -d "title=hang out with me" http://localhost:4000/api/trip/51`

### PUT /api/trip/:tripId <?voteType=UPVOTE or DOWNVOTE>
- send userId
- Create voteType relationship between user and tripId 

`curl -X PUT -d "userId=8" http://localhost:4000/api/trip/51/?voteType=UPVOTE`

### DELETE /api/trip/:tripId
- deletes trip

`curl -X DELETE http://localhost:4000/api/trip/25`
** IT WORKS

## Inquiries
### GET /api/inquiry/:userId
- send user Id and gets back all users' inquiries

`curl -X GET http://localhost:4000/api/inquiry/8`

### POST /api/inquiry/:trippianId
- URL encoded POST request
- object MUST have the senderId for the user making the inquiry
- send object with all inquiry information

`curl -X POST -d "senderId=32&subject=hi" http://localhost:4000/api/inquiry/8`

### PUT /api/inquiry/:inquiryId <?cat=accept>
- URL encoded PUT request
- send object with all update parameters
- if cat=accept is passed it, we will delete the inquiry and create a toured relationship

just for updating an existing inquiry: `curl -X PUT -d "numberOfPeople=4&startTime=123456" http://localhost:4000/inquiry/40`

for a user to accept an inquiry: `curl -X PUT http://localhost:4000/inquiry/40?cat=accept`

### DELETE /api/inquiry/:inquiryId
- delete inquiry when trippian declines an inquiry
- also called when trippee cancels the inquiry

`curl -X DELETE http://localhost:4000/inquiry/40`

## User Ratings

### GET /api/rating/:userId
- gets back all ratings for the user you pass in

`curl -X GET /api/rating/8`

### POST /api/rating/:userId?rater=<rater-id>
- URL encoded post request where userId is the user that is going to be rated and the rater is the user who is trying to write a rating

`curl -X POST -d "rating=5&review=He was a very cool guy&raterName=Elliot Sunu Chi" http://localhost:4000/api/rating/8?rater=32`

** This only works when users have gone on a trip together

## Saved Trips

### POST /api/saveTrip/:userId?tripId=<tripId>
- This route is for when a user wants to save or "favorite" a trip
- There is no get route for savedTrips because we will add it as a property in the /api/dashboard/:userId route

### DELETE /api/saveTrip?userId=<>&tripId=<>
- This route is for deleting saved trips. 
- must pass in the id of the user and the trip

## DASHBOARD

### GET /api/dashboard/:userId
- This route will get back all information needed in a user dashboard

## ADMIN ROUTES

### GET /api/destination
- Gets all destinations

### GET /api/trippian
- Gets all users that have a property trippian that equates to true

### GET /api/user
- Gets every user in our database

### GET /api/trip
- Gets all user created trips 

### GET /api/inquiry
- Gets all inquiries between users

### POST /api/user 
- creates user with all properties in req.body
- ** FOR TESTING

### DELETE /api/rating/:ratingId
- deletes rating given it's id
- ** Only an admin route: this is not available to users