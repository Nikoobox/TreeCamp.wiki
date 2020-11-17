### HTML
`* GET /` `StaticPagesController#root`
  
### API Endpoints
**users**  
* `GET /api/users` -returns all users' information  
* `POST /api/users` -enables users to sign up  
* `PATCH /api/users/:id` -enables users to edit their profile.  

**session**  
* `POST /api/session` -allows user to sign in  
* `DELETE /api/session` -allows user to sign out    

**spots**  
* `GET /api/spots` -returns all spots from database  
* `GET /api/spots/:spotId` -returns specific spot profile 

**bookings**  
* `GET /api/users/:userId/bookings` -returns current user reservation 
* `POST /api/bookings` -makes new reservation
* `DELETE /api/bookings/:bookingId` -cancels user's reservation
  
**reviews**  
* `GET /api/treehouses/:treehouseId/reviews` -returns specific treehouse all reviews 
* `POST /api/reviews` -allows user to create a review  
* `PATCH /api/reviews/:reviewId` -allows user to edit his/her review 
* `DELETE/api/reviews/:reviewId` -allows user to removes his/her review 
 