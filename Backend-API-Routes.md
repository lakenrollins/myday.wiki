Auth
* POST /api/auth/signup
* POST /api/auth/login
* DELETE /api/auth/logout

Pins
* GET /api/pins - Get all pins
* POST /api/pins - Create a new pin
* GET /api/pins/:id - Get a single pin
* PUT /api/pins/:id - Edit a pin
* DELETE /api/pins/:id - Delete a pin

Boards 
* GET /api/users/:userId/boards - Get user's boards
* POST /api/boards - Create board
* PUT /api/boards/:id - Edit board
* DELETE /api/boards/:id - Delete board

Board Pins
* POST /api/boards/:boardId/pins - Add pin to board
* DELETE /api/boards/:boardId/pins/:pinId - Remove pin from board

Comments 
* GET /api/pins/:pinId/comments - Get all comments on a pin
* POST /api/pins/:pinId/comments - Create a comment
* PUT /api/comments/:id - Edit a comment
* DELETE /api/comments/:id - Delete a comment

Favorites
* GET /api/users/:userId/favorites — Get user’s favorited pins
* POST /api/pins/:pinId/favorite — Favorite a pin
* DELETE /api/pins/:pinId/favorite — Unfavorite a pin