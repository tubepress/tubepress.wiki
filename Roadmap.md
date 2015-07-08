# 4.1.11 (Not yet released)
* New Features
  * Ability to utilize multiple video sources from the options GUI
  * Ability to configure template caching from options GUI
  * New player location: [Fancybox2](http://fancyapps.com/fancybox/)
  * Fields for `vimeoAlbumValue`, `vimeoChannelValue`, `vimeoGroupValue`, `userValue`, `favoritesValue`, `youtubeRelatedValue`, `youtubeListValue` now all accept and parse URLs copied directly from the video provider.
* Bug Fixes
  * Fixed possible warning with legacy themes when `open_basedir` restrictions are in place
  * Fixed cache miss of a gallery's first page when navigated to via Ajax pagination
  * Fixed ability for `detached` player location to utilize embedded scroll options
  * Prepending a video that is not already within the current page now maintains the requested `resultsPerPage` value.
  * Fixed issue that caused incorrect template selection when multiple themes used on a single page.
  * Fixed broken link in WordPress options GUI for custom theme creation.
  * Fixed rel="nofollow" for pagination links for pages > 1
* Changed
  * Field for `youtubeListValue` in options GUI is now a text area.
  * All text inputs on options page now span the full width of the page.
  * Added link to support.tubepress.com on WordPress plugins page.

# 4.2.0 (Not yet released)
* New Features
  * Works with Vimeo API v3