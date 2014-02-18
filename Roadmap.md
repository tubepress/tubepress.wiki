### Version 3.2.0 (Not Yet Released)
* New Features
  * Major performance boost. Most installations should see a 10x reduction in the time it takes TubePress to initialize itself (server-side).
* Bug Fixes
  * Fixed bug that prevented disable of [`autoNext`](http://docs.tubepress.com/page/reference/options/core.html#autonext)
  * Fixed broken activation hook in WordPress which prevented [TubePress Content Directory](http://docs.tubepress.com/page/manual/wordpress/addons-and-themes.html#tubepress-content-directory) from being created.
* Changed
  * Updated to point to new documentation site (http://docs.tubepress.com/)
  * Sensitive information is now redacted from debug output
  * Removed deprecated classes with the `org_tubepress` prefix.
  * Boot cache `.json` file has been replaced with a `settings.php` file.
  * Boot cache is now enabled by default.
  * Removed add-on boot capability as it killed performance.