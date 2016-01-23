# Trippian API Specificationss

## Users
### GET /api/user/:userId
- returns trippian/trippee profile information

### GET /api/trippian?popular=true
- returns top 10 popular trippians

### DELETE /api/user/:userId
- deletes the user and all their relationships

### PUT /api/user/:userId
- URL encoded: send object with all parameters to update
- Updates and return user
- Used to update trippee to trippian
- If you want to update a trippee to a trippian send a post request with {trippian:true}

## Destinations

### GET /api/destination?popular=true or ?q=<location name>
- Returns top 10 destinations when popular=true
- When you send q=locationName, sends back the destination with some popular trips

### GET /api/destination/:destinationId
- get destination information

### POST /api/destination 
- URL encoded POST request
- send parameters: destinationName, destinationDescription, whyVist, destinationImage
- returns created destination with id and empty popularTrips property

### PUT /api/destination/:destinationId
- URL encoded PUT request
- send parameters to update
- returns updated destination

### DELETE /api/destination/:destinationId
- deletes destination

## Trips

### GET /api/trip/:tripId
- returns all trip information with associated user Info

### POST /api/trip/:userId
- URL encoded POST request
- send object with all trip information key value pairs
- Creates trip in DB and relationship between user and trip

### PUT /api/trip/:tripId
- URL encoded PUT request
- send object with all trip information that needs to be updated
- Updates trip information base

### PUT /api/trip/:tripId <?voteType=UPVOTE or DOWNVOTE>
- send userId
- Create voteType relationship between user and tripId 

### DELETE /api/trip/:tripId
- deletes trip

## Inquiries
### GET /api/inquiry/:userId
- send user Id and gets back all users' inquiries

### POST /api/inquiry/:trippianId
- URL encoded POST request
- object MUST have the userId for the trippee making an inquiry
- send object with all inquiry information

### PUT /api/inquiry/:inquiryId <?accept=true> <?accept=false>
- URL encoded PUT request
- send object with all update parameters
- if accept=true is passed it, user can accept the inquiry

### DELETE /api/inquiry/:inquiryId
- delete inquiry
- called when trippee cancels the inquiry

