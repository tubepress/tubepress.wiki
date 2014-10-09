### Version 4.0.0 (RC1 Released on Sept 9, 2014)
* New Features
  * Major performance boost. Most installations will see at least **10x - 20x faster** execution times.
  * Improved theming capabilities
    * Full [Twig](http://twig.sensiolabs.org/) capability for simpler, more powerful templates.
    * Can now include custom CSS stylesheets or JavaScript scripts.
    * Ability to specify theme parent. Trivializes customizing an existing theme.
    * Pagination can now be customized via themes (fixes [#147](../issues/147)).
    * Options GUI displays screenshots, author information, licensing, and more.
    * Player locations can now be fully themed (e.g. can add video description to modal players)
    * Themes now support inline CSS.
    * Admin GUI can now be themed
* Bug Fixes
  * Will now work in multi-domain environments (e.g. [WPML](http://wpml.org/)) (fixes [#439](../issues/439)).
  * Modal players now expand correctly to accommodate EmbedPlus (fixes [#545](../issues/5454)).
  * Fixed broken loop capability for YouTube embeds
  * Fixed auto-next behavior in Vimeo galleries
* Changed
  * Updated to point to [new documentation site](http://docs.tubepress.com/).
  * Sensitive information is now redacted from debug output
  * Removed deprecated classes with the `org_tubepress` prefix.
  * Vimeo iframes are now always loaded via HTTPS
  * Boot cache `.json` file has been replaced with a `settings.php` file.
  * Boot cache is now enabled by default.
  * API cache is now enabled by default.
  * Removed support for jQuery 1.6
  * Removed add-on boot capability as it killed performance.
  * Debug mode now highlights (in red) warnings and errors.
  * Capping `mode="tag"` to 500 results, in accordance with YouTube's restriction.
  * Version bump [Bootstrap](http://getbootstrap.com/) from 3.0.2 to 3.1.1
  * Version bump [bootstrap-multiselect](https://github.com/davidstutz/bootstrap-multiselect) from 0.9.1 to 0.9.4
  * Version bump [Spectrum](http://bgrins.github.io/spectrum/) from 1.1.2 to 1.3.4
  * Version bump [Respond.js](https://github.com/scottjehl/Respond) from 1.3.0 to 1.4.2
  * Version bump [`filesystem`](https://github.com/ehough/filesystem`) from 2.4.1 to 2.5.4
  * Version bump [`iconic`](https://github.com/ehough/iconic`) from 2.4.1 to 2.5.4
  * Version bump [`pulsar`](https://github.com/ehough/pulsar`) from 2.4.1 to 2.5.0
  * Version bump [`tickertape`](https://github.com/ehough/tickertape`) from 2.4.1 to 2.5.0
  * Version bump [jqModal](http://jquery.iceburg.net/jqModal) from r15 to 1.0.2
  * Switched internal HTTP client from [`shortstop`](https://github.com/ehough/shortstop) to [`puzzle`](https://github.com/puzzlehttp/puzzle)