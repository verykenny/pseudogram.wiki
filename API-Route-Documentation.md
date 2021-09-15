# API Routes
## User Session Routes
* `GET /api/session`
Restore the user session

* `POST /api/session`
User log in

* `DELETE /api/session`
User log out

* `POST /api/users`
User sign up

* `PUT /api/users/:userId`
Update user and return updated user

* `GET /api/users`
Return list of users



## Images
* `GET /api/image_feed`
Return list of images created by session user and their followers

* `GET /api/users/:userId/images`
Return list of a users images with their comments and username/photo/id

* `POST /api/image_feed/create`
Add new image to database and return new image

* `PUT /api/image_feed/:imgId`
Edit image and return updated image

* `DELETE /api/image_feed/:imgId`
Delete image from the database and return image id


## Followings
* `GET /api/users/:userId/followings`
Return list of users that userId follows

* `POST /api/users/:userId/followings/create`
Add a user for the session user to follow and return user

* `DELETE /api/users/:userId/followings/delete`
Remove a user from the session users follows list and return unfollowed user

* `GET /api/users/:userId/followers`
Return list of users that follow userId


## Comments
* `GET /api/comments`
Return list of comments on images created by session user and their followers

* `POST /api/image_feed/:imageId/comments/create`
Add a comment to an image and return comment

* `PUT /api/comments/:commentId`
Edit comment and return updated comment

* `DELETE /api/comments/:commentId`
Remove a comment from the database and return comment


## Likes
* `GET /api/likes`
Return list of likes for images created by session user and the users they follow

* `POST /api/image_feed/:imageId/likes/create`
Add a like to an image and return like

* `DELETE /api/image_feed/:imageId/likes/delete`
Remove a like from the database and return removed like