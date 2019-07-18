## Navigation
- [Installation requirements](#installation-requirements)
- [Installation instructions](#installation-instructions)

-----

## Installation requirements

This plugin is developed and tested against WordPress 4.9.7+ and PHP 5.4.x+.

While this plugin should work against any server running the [minimum requirements for WordPress installations](https://wordpress.org/about/requirements/), we cannot guarantee compatibility with, or provide support for, installations on non-LAMP stacks (e.g. Windows installations).

-----

## Installation instructions

Before getting started: make sure you've satisfied all the [installation requirements](#installation-requirements).

1. Install the plugin:**

    - **via Github Updater**

      This plugin supports installation and updates via the [Github Updater plugin](https://github.com/afragen/github-updater).  See their documentation for more information on setup and usage.  (Requires PHP 5.6.0+)

    - **via standard (manual) installation**

      Download the plugin .zip file here: [https://github.com/UCF/Section-Menus-Shortcode/archive/master.zip](https://github.com/UCF/Section-Menus-Shortcode/archive/master.zip)

      Unzip and upload the plugin files to your WordPress instance's `wp-content/plugins/` directory.

      Alternatively, upload the .zip file using the WordPress plugins interface directly:
        - **On single sites:** navigate to Plugins > Add New.
        - **On multisite instances:** navigate to Network Admin > Plugins > Add New.

    - **via [WP-CLI](http://wp-cli.org/)**

      `$ wp plugin install https://github.com/UCF/Section-Menus-Shortcode/archive/master.zip`

      See the [WP-CLI docs](https://developer.wordpress.org/cli/commands/plugin/install/) for more information.

2. Activate the plugin: from your site's admin, click "Plugins" in the admin menu, find "Automatic Section Menu Shortcode" in the list of plugins, and click "Activate".

That's it! Now you're ready to start using this plugin.

** Note that this plugin is not deployed to the WordPress plugin directory, and therefore will not notify you of plugin updates, unless you are using Github Updater.  You are responsible for keeping your copy of this plugin up-to-date with bugfixes and other new releases.

