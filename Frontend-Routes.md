Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

***

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:

* `/`
  * `Splash`

* `/feed`
  * `TrackIndex`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `users/:userId`
  * `RecentTrackIndex`

* `users/:userId/likes`
  * `LikesIndex`

* `users/:userId/following`
  * `FolloweeIndex`

* `tracks/:trackId`
  * `TrackShow`
    * `Comments`

* `tracks/upload`
  * `TrackForm`


* `tracks/:trackId/edit`
  * `TrackForm`

* `tracks/:trackId/comment`
  * `CommentForm`





