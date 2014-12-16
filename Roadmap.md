# 4.0.2 (Not Yet Released)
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