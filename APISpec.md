# Trippian API Specificationss

## Users
### GET /api/user/:userId
- returns trippian/trippee profile information

### GET /api/trippian?popular=true
- returns top 10 popular trippians

### DELETE /api/user/:userId
- deletes the user

### PUT /api/user/:userId
- URL encoded: send object with all parameters to update
- Updates and return user
- Used to update trippee to trippian

## Destinations

### GET /api/destination?popular=true
- Returns top 10 destinations

### GET /api/destination/:destinationId
- get destination information

### POST /api/destination 
- URL encoded POST request
- send parameters: destinationName, destinationDescription, whyVist, destinationImage
- returns created destination with id and empty popularTrips property

### PUT /api/destination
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

### PUT /api/trips/:tripId
- URL encoded PUT request
- send object with all trip information that needs to be updated
- Updates trip information base

### PUT /api/trips/:tripId <?voteType=true or false>
- Create voteType relationship between user and tripId 

## Inquiries
### GET /api/inquiry/:userId
- send user Id and gets back all inquiries

### POST /api/inquiry/:trippeeId/:trippianId
- URL encoded POST request
- send object with all inquiry information

### PUT /api/inquiry/:inquiryId <?accept=true>
- URL encoded PUT request
- send object with all update parameters
- if accept=true is passed it, user can accept the inquiry

### DELETE /api/inquiry/:inquiryId
- delete inquiry
- either when trippian declines or when trippee cancels the inquiry

