# Backend Routes 

## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/users - returns the user information of displayed 
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### restaurant 
* GET /api/ returns relevant restaurant
* POST /api/ create a restaurant
* PATCH /api//:id - edit a restaurant
* DELETE /api/s/:id - remove a restaurant
### reviews
* GET /api/ returns relevant review
* POST /api/ create a review
* DELETE /api/s/:id - remove a review