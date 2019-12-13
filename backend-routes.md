# Backend Routes

## HTML
GET / StaticPagesController#root

## API Endpoints

### users
GET /api/users - returns the user information of displayed chirps and for the User Search feature
POST /api/users - sign up
GET /api/users/:id - sign up

### session
POST /api/session - log in
DELETE /api/session - log out

### Pins
GET /api/pins - returns relevant pin (filtered by data/params)
GET /api/pins/:id - returns pin
POST /api/pins - creates a pin
PATCH /api/pins/:id - edit a pin
DELETE /api/pins/:id - remove a pin

### Boards
GET /api/boards - returns relevant board (filtered by data/params)
GET /api/boards/:id - returns board
POST /api/boards - creates a board
PATCH /api/boards/:id - edit a board
DELETE /api/boards/:id - remove a board

### user follows
POST /api/users/:user_id/follow - follow a user
DELETE /api/users/:user_id/follow - unfollow a user

