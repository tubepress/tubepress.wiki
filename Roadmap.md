# 4.0.5 (Not Yet Released)
* New Features
  * Video embeds are now fully responsive and adapt their size to the viewer's screen. TubePress Pro only.
* Bug Fixes
  * Fixed fatal error in WordPress when user supplies a TubePress shortcode without any attributes

# 4.0.4 (Released January 6, 2015)
* Bug Fixes
  * Fixed possible fatal error during auto-upgrade in WordPress installations

# 4.0.3 (Released January 5, 2015)
* Bug Fixes
  * Now complies with WordPress shortcode API. Fixes [#600](https://github.com/tubepress/tubepress/issues/600).
  * Fixed bug that could cause option validation to reject valid `true` or `false` values
  * Fixed broken shortcode parsing when used in non-English installations of WordPress 4.0.1+

# 4.0.2 (Released December 16, 2014)
* New Features
  * Standalone PHP can now utilize `tubepress-content/config/database.json` to define "persisted" options. Crucial when using custom themes in standalone PHP environments.
  * Duplicate videos are now filtered from galleries
* Bug Fixes
  * Video dates are now displayed in the correct locale
  * Fixed several issues with Ajax interactive search
  * Fixed minor issues when using legacy themes
  * Fixed issue where shortcode would not parse correctly in some situations
  * Fixed broken `normal` player location when using legacy themes
  * Fixed an issue when `TUBEPRESS_ROOT` was defined with relative path segments
* Changed
  * Versions of default themes is now synced with the TubePress release
  * Starter theme is now distributed as a zip file at `web/themes/starter-theme.zip`