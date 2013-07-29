### Version 3.1.0 (Not Yet Released)
* New Features
  * Major speed boost (up to 4x faster) via optional boot cache
  * New Norwegian translation thanks to [Andreas Lorentsen](http://www.battles.no/)
* Bug Fixes
  * Fixed Fancybox, TinyBox, and detached player locations (regression bug)
  * Fixed JW and EmbedPlus players (regression bug)
  * Fixed path to jQuery in standalone PHP environments
  * Fixed possible incorrect detection of base URL in WordPress environments
* Changed
  * Minimum required version of PHP is now 5.2
  * Major overhaul of underlying library dependencies
  * Add-ons are now loaded via a JSON, instead of INI, manifest file.
  * Upgrade to jQuery 1.9.1
  * Deprecating use of `$tubepress_base_url` global
  * Updated French translation