## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### **`users`**
* `GET /api/users` - returns users
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`tracks`**
* `GET /api/tracks` - returns tracks
* `GET /api/tracks/:id` - returns a specified track
* `POST /api/tracks` - creates a track
* `PATCH /api/tracks/:id` - edit a specified track
* `DELETE /api/tracks/:id` - removes a specified track

### **`comments`**
* `GET /api/comments` - returns comments
* `GET /api/comments/:id` - returns a specified comment
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a specified comment
* `DELETE /api/comments/:id` - removes a specified comment


### **`likes`**
* `POST /api/tracks/:track_id/likes` - likes a specified track
* `DELETE /api/tracks/:track_id/likes` - unlikes a specified track