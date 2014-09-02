This page will guide you through the process of setting up your development environment for TubePress add-ons.

#### Step 1: Vagrant Up

Follow [these instructions](https://github.com/tubepress/dev-environment) to set up your local TubePress development environment.

Afterwards, you should be able to access a WordPress installation at http://wp.tubepress.dev/.

#### Step 2: Disable TubePress's System Cache

Out of the box, TubePress performs internal caching to dramatically reduce overhead. During development, this can cause all sorts of weirdness, so we suggest that you disable this caching.

1. Edit the JSON file at `tubepress-dev-environment/www/wordpress/wp-content/tubepress-content/config/settings.php`
1. Uncomment the key at `system / cache / enabled` and set the value to `false`
1. Run the contents of the file through [JSONLint](http://jsonlint.com/) to ensure you haven't made a typo.