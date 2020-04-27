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

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `users/:userId`
  * `RecentSongIndex`

* `users/:userId`
  * `RecentTrackIndex`

* `users/:userId/likes`
  * `LikesIndex`

* `users/:userId/following`
  * `FolloweeIndex`

* `tracks/:trackId`
  * `TrackShow`

* `tracks/upload`
  * `TrackForm`

* `tracks/:trackId/edit`
  * `TrackForm`





