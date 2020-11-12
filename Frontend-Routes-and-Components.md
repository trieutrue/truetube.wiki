`Components` structure:
* `Root`
  * `App`
    * `MainNav`
      * `SearchBarForm`
    * `SideNav`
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