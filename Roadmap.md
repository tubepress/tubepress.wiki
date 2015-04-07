# 4.0.10 (Not Yet Released)

* New Features
 * Works with YouTube API v3
   * Added `showCountLikes`, `showCountDislikes`, `showCountFavorites`, `showCountComments` options to show the number of likes, dislikes, times favorited, and comments for videos.
* Bugs Fixed
* Changed
 * Removed `duration`, `position`, `reversedPosition`, and `commentCount` sort orders since they are no longer available from YouTube.
 * Removed `rating` and `ratings` options since they are no longer available from YouTube.
 * Deprecated `most_popular` gallery source.
 * `developerKey` option is replaced by `googleApiKey` option.
 * Upgrade [Bootstrap](http://getbootstrap.com) to v3.3.4
 * Upgrade [`bootstrap-multiselect`](https://github.com/davidstutz/bootstrap-multiselect) to v0.9.12
 * Upgrade [Spectrum](https://bgrins.github.io/spectrum/) to v1.6.0
 * Upgrade [blueimp Gallery](https://blueimp.github.io/Gallery/) to v2.15.2