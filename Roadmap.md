# 4.1.0 (Not Yet Released)

* New Features
 * Works with YouTube API v3
   * Added `likes`, `showCountDislikes`, `showCountFavorites`, `showCountComments` options to show the number of likes, dislikes, times favorited, and comments for videos.
    * New gallery source: a comma-separated list of YouTube video IDs
    * Video descriptions now display line breaks correction
* Bugs Fixed
 * Fixed issue that could cause thumbnails to incorrectly be loaded over HTTP instead of HTTPS
* Changed
 * Changes due to YouTube API v3
   * Removed `duration`, `position`, `reversedPosition`, and `commentCount` sort orders since they are no longer available from YouTube.
    * Removed `rating` and `ratings` options since they are no longer available from YouTube.
     * Deprecated `most_popular` gallery source.
      * `developerKey` option is replaced by `googleApiKey` option.
      * Due to YouTube limitations, feed sorting now only applies to search-based galleries (i.e. YouTube search and related videos).
 * Version bumps
   * Upgrade [Bootstrap](http://getbootstrap.com) to v3.3.4
    * Upgrade [`bootstrap-multiselect`](https://github.com/davidstutz/bootstrap-multiselect) to v0.9.12
    * Upgrade [Spectrum](https://bgrins.github.io/spectrum/) to v1.6.0
    * Upgrade [blueimp Gallery](https://blueimp.github.io/Gallery/) to v2.15.2