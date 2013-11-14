### Version 3.1.2 (Not Yet Released)
* New Features
  * Added Chinese, Greek, Hindi, Japanese, Korean, and Persian translations
  * Added `default` option to `orderBy`. Applies most logical sort order based on the video source.
* Bug Fixes
  * Now allowing hyphens in YouTube user/channel values
  * Fixed missing classes that could cause a fatal error when using boot cache
  * Fixed broken galleries in IE 8 and below
  * Fixed incorrect handling of API cache failures
* Changed
  * Removed deprecated YouTube "standard feeds" (see [YouTube API changelog](https://developers.google.com/youtube/2.0/reference#Revision_History))
  * Options GUI now saves all valid options, even if invalid options were submitted alongside
  * Vimeo API OAuth requests now use the `Authentication` HTTP header instead of `GET` parameters
  * Updated Arabic, Finnish, French, German, Hebrew, Italian, Polish, Portuguese, Russian, Spanish, and Swedish translations
  * tubepress.org is now tubepress.com