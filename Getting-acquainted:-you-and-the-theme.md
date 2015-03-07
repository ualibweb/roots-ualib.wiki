### Editing Style

> Don't modify Bootstrap's source - override and extend.

The theme's style if based off Bootstrap, however, we don't just download the compiled Bootstrap CSS and the edit that - that would be terribly tedious to maintain and update to new Bootstrap versions. Instead, we use Bower to install/update Bootstrap's LESS source, then override and merge out own LESS styles using Grunt. This means the LESS files are in two layers - Bootstraps and ours.

Bootstrap's LESS source will be installed in the `bower_components/bootstrap/less` folder. Our modifications and custom LESS lives in the `assets/css/less` folder. 

Bootstrap style override must adhere to the following rules:

1. Modifications must mirror Bootstrap's file structure
  * To override styles in `bootstrap/less/buttons.less` file, we must create a `assets/css/less/_buttons.less` file and make changes there.
  * Changes to `bootstrap/less/mixins/alerts.less`, would be made in `assets/css/less/mixins/_alerts.less`
2. Files in `assets/css/less` overriding Bootstrap files but be prepended with and underscore (i.e., `_bootstrap-file-name.less`
  * This will allow us to easily distinguish between our home grown styles and bootstrap overrides.
3. Only put what's being overwritten in the `_bootstrap-file-override.less` files - using `@import /path/to/original/bootstrap/file.less` at the top to include any styles that were not overriden in that file.
