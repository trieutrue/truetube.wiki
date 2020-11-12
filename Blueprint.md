`Components` structure:
* `Root`
  * `App`
    * `MainNav`
      * `SearchBarForm`
      * Upload Form Link
      * Login/Channel Dropdown
        * Channel Link
        * Logout Link
      * Side Nav Button
    * `SideNav`
      * Home Link
      * Trending Link
      * Subscriptions Link
      * `SubscriptionsIndex` **(BONUS)**
        * `SubscriptionsIndexItem`
    * `Main Component`

`Main Component` structure:
* `/`
  * `VideoIndex` 
    * `VideoIndexItem`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/channel/:channel_id`
  * `VideoIndex`
    * `VideoIndexItem`

* `/videos/:videoId`
  * `VideoShow`
  * `VideoNav`
    * `LikeForm`?
  * `UpNextComponent`
    * `VideoIndex`
  * `CommentsIndex`
    * `CommentForm`
    * `CommentsIndexItem`

* `/videos/new`
  * `VideoForm`

* `/videos/:video_id/edit`
  * `VideoForm`

* `/results`
  * `SearchIndex`
    * `SearchIndexItem`