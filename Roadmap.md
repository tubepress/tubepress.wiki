# 4.1.4 (Not Yet Released)

* Bugs Fixed
  * Fixed handling of private or deleted YouTube videos
  * Fixed possible redeclaration of [Twig](http://twig.sensiolabs.org/) classes
* Changed
  * Changed text of Google API key option. Removed text warning users not to change the default value.
  * Force use of API cache. The cache will only be skipped if 1) `debugging_enabled` is set to `true`, 2) `cacheEnabled` is set to `false` and 3) user views a page with debugging turned on (i.e. `?tubepress_debug=true`)
  * Minor logging improvements.