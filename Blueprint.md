`Components` structure:
* `Root`
  * `App`
    * `MainNav`
      * Side Nav Button
      * Logo
      * `SearchBarForm`
      * Upload Form Link
      * Login/Channel Dropdown
        * Channel Link
        * Logout Link
      * Category Filter Bar (if logged in)
    * `SideNav`
      * Home Link
      * Trending Link
      * Subscriptions Link
      * Library Link
      * History Link
      * Liked videos Link
      * `SubscriptionsIndex` **(BONUS)**
        * `SubscriptionsIndexItem`
    * `Main Component`

`Main Component` structure:
* `/`
  * `VideoIndex` 
    * `VideoIndexItem`
      * Channel Name
      * ViewCount
      * Date (i.e. 2 days, 4 weeks, 6 months, 1 year)

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/channel/:channel_id`
  * `VideoIndex`
    * `VideoIndexItem`
      * ViewCount
      * Date (i.e. 2 days, 4 weeks, 6 months, 1 year)
  * `FeaturedChannelIndex` (on other peoples channel)
    * `ChannelIndexItem`

* `/videos/:videoId`
  * `VideoShow`
  * `VideoNav`
    * `ViewCount`
    * `UploadDate` (i.e. Dec 18, 2020)
    * `LikeCount`
      * `LikeForm || LikeButton`?
    * `DislikeCount`
      * `DislikeForm || DislikeButton`?
    * Share Button
      * `modal: true`
  * `UpNextComponent`
    * `VideoIndex`
  * `CommentsIndex`
    * `CommentForm`
    * `CommentsIndexItem`

* `/videos/new`
  * `CreateVideoForm`

* `/videos/:video_id/edit`
  * `UpdateVideoForm`

* `/results`
  * `SearchIndex`
    * `SearchIndexItem`