The Section Menus Shortcode utilizes a unique layout system that makes it easy to customize how menus and individual menu items are displayed on your site.  With a little bit of custom code in your theme's functions.php file (or another plugin), you can change a certain part of how something is displayed, or create a totally custom layout.


## Adding or editing an existing layout

When you can't accomplish the customizations you need using CSS overrides, editing any of the plugin's default layouts or creating a new layout is as easy as overriding one or more standard [WordPress filters](https://codex.wordpress.org/Plugin_API#Hooks:_Actions_and_Filters).  **Adding or editing layout hooks will require a developer who can edit your theme or custom plugin.**

Before creating a new layout filter, you should pick a slug for your new layout.  Layout slugs may contain **letters, numbers, and underscores only**.  In the examples below, we'll use the layout slug `mylayout`.

### Menu layout

To define a custom menu layout, define a new filter and hook it into the `section_menus_display_${layout}` hook, where `${layout}` is the desired name of your layout:

```php
// Define a new layout called "mylayout"

function mysite_section_menus_display_mylayout( $selector, $content='' ) {
    $content     = trim( $content );
	$list_items  = $content ? trim( Section_Menus_Common::get_custom_menu_items( $content ) ) : '';
	$auto_select = $list_items ? 'false' : 'true';

    return '...';
}

add_filter( 'section_menus_display_custom', 'mysite_section_menus_display_mylayout', 10, 2 );
```

See the existing `section_menus_display_default` function in this plugin as an example of how a menu layout should be structured.  We also recommend reviewing `src/js/section-menu.js` to get a feel for elements/classes that are required in any menu layout.

### Menu item layout

Individual menu item markup can be adjusted using the `section_menu_item_display_${layout}` hook, where `${layout}` is the desired name of your layout:

```php
// Define a new layout called "mylayout"

function mysite_section_menu_item_display_mylayout( $atts, $content='' ) {
    return '...';
}

add_filter( 'section_menu_item_display_custom', 'mysite_section_menu_item_display_mylayout', 10, 2 );
```

See the existing `section_menu_item_display_default` function in this plugin as an example of how a menu item layout should be structured.


## Using a custom layout

To use your custom layouts, simply specify what layout to use in your shortcodes, using the `layout` attribute:

```html
[section-menu layout="mylayout"]

[section-menu]
[section-menu-item layout="mylayout"]
[section-menu-item layout="mylayout"]
...
[/section-menu]
```
