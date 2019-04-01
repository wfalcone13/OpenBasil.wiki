# Backend Routes 

## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/users - returns the user information 
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### restaurant 
* GET /api/restaurant returns relevant restaurant
* POST /api/restaurant create a restaurant
* PATCH /api/restaurant:id - edit a restaurant
* DELETE /api/restaurant:id - remove a restaurant
### reviews
* GET /api/reviews returns relevant review
* POST /api/reviews create a review
* DELETE /api/reviews:id - remove a review