### Version 3.1.6 (Not Yet Released)
* Bug Fixes
  * Fixed bug that prevented fullscreen playback in Chrome
  * Fixed bug that prevented disable of [`autoNext`](http://docs.tubepress.com/page/reference/options/core.html#autonext)
  * Fixed broken activation hook in WordPress which prevented [TubePress Content Directory](http://docs.tubepress.com/page/manual/wordpress/addons-and-themes.html#tubepress-content-directory) from being created.
  * Fixed broken translation functionality for some languages
* Changed
  * Updated French translation by [Aurélien Denis](http://wpchannel.com/author/aurelien-denis/)
  * Updated Spanish translation by [Andrew Kurtis](http://www.webhostinghub.com/)

### Version 4.0.0 (Not Yet Released)
* New Features
  * Major performance boost. Most installations will see **10x - 20x faster** execution times.
  * Improved theming capabilities
    * Can now include custom CSS and/or JS.
    * Ability to specify theme parent. Trivializes customizing an existing theme.
    * Pagination can now be customized via themes (fixes [#147](../issues/147)).
    * Options GUI displays screenshots, author information, licensing, and more.
  * Will now work in multi-domain environments (e.g. [WPML](http://wpml.org/)) (fixes [#439](../issues/439)).
* Changed
  * Updated to point to [new documentation site](http://docs.tubepress.com/).
  * Sensitive information is now redacted from debug output
  * Removed deprecated classes with the `org_tubepress` prefix.
  * Boot cache `.json` file has been replaced with a `settings.php` file.
  * Boot cache is now enabled by default.
  * API cache is now enabled by default.
  * Removed support for jQuery 1.6
  * Removed add-on boot capability as it killed performance.
  * Debug mode now highlights (in red) warnings and errors.
  * Capping `mode="tag"` to 500 results, in accordance with YouTube's restriction.
  * Version bump [Bootstrap](http://getbootstrap.com/) from 3.0.2 to 3.1.1
  * Version bump [bootstrap-multiselect](https://github.com/davidstutz/bootstrap-multiselect) from 0.9.1 to 0.9.2
  * Version bump [Spectrum](http://bgrins.github.io/spectrum/) from 1.1.2 to 1.3.1
  * Version bump [Respond.js](https://github.com/scottjehl/Respond) from 1.3.0 to 1.4.2
  * Version bump [`filesystem`](https://github.com/ehough/filesystem`) from 2.4.1 to 2.4.3
  * Version bump [`iconic`](https://github.com/ehough/iconic`) from 2.4.1 to 2.4.3
  * Version bump [`pulsar`](https://github.com/ehough/pulsar`) from 2.4.1 to 2.4.3
  * Version bump [`tickertape`](https://github.com/ehough/tickertape`) from 2.4.1 to 2.4.3
  * Switched internal HTTP client from [`shortstop`](https://github.com/ehough/shortstop) to [`puzzle`](https://github.com/puzzlehttp/puzzle)