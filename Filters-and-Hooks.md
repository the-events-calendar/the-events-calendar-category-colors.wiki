## Filters

### teccc_legend_html

This filter can be used to add content before or after the legend - advanced users could even use it to modify the legend itself (but be aware of the potential to break other features if you do so!).

A straightforward example would be adding a note of explanation as to what happens if you click on a category within the legend. Try adding the following snippet to your theme's _functions.php_ file, or some other suitable place:

```php
add_filter( 'teccc_legend_html', function( $html ) {
	echo '<div class="legend-explanation"> To focus on events from only one of these categories, just click on the relevant label. </div>' . $html;
} );
```

You should then see a line of text above the legend, something like this:

![An example of a label added before the legend](http://files.codingkills.me/teccc/label-before-legend.png)

### teccc_mobile_css

This filter will modify or remove the default mobile CSS. If you like the mobile calendar to display the dots then use this.

```php
add_filter( 'teccc_mobile_css', __return_empty_string() );
```

To add additional CSS to the `mobile.css.php` page use the code example below, where `$additional_css` is the whatever additional CSS you wish to add.

```php
add_filter( 'teccc_mobile_css', function( $css ) {
	$additonal_css = '#tribe-events-footer:after, #tribe-events-footer:before, #tribe-events-header:after, #tribe-events-header:before { height: 50px; }' . "\n";

	return substr_replace( $css, $additonal_css, - 2, 0 );
} );
```

### teccc_fix_category_link_color

Use this filter is your theme seems to be overriding your link color. You will have to do some investigating on your own to find the CSS selector that is causing the override. Once you have that you can use this filter and version 4.5.0 of the plugin to fix it.

As an example, your theme inserts a `<div id="homeContent">` just after the body tag. Your theme's CSS has the following `#homeContent a { color: #f00; }` that makes all the links red. Adding the following will make the calendar links style according to the plugin.

`$empty` is what the filter returns. The default value is `null`. `$cat_selector` is the `.tribe-events-category-{$slug}` value for use in your return value.

```php
add_filter( 'teccc_fix_category_link_color', function( $empty, $cat_selector ) {
	return '#homeContent ' . $cat_selector . ' a, ';
}, 10, 2 );
```

### teccc_fix_category_background_color

Use this filter is your theme seems to be overriding your background color. You will have to do some investigating on your own to find the CSS selector that is causing the override. Once you have that you can use this filter and version 4.6.0 of the plugin to fix it.

As an example, your theme inserts some CSS that seems to override the CSS selectors in Category Colors. Find that selector and add it to your filter to add that selector in the Category Colors background CSS.

`$empty` is what the filter returns. The default value is `null`. `$cat_selector` is the `.tribe-events-category-{$slug}` value for use in your return value.

```php
add_filter( 'teccc_fix_category_background_color', function( $empty, $cat_selector ) {
    return '.events-archive.events-gridview #tribe-events-content table .type-tribe_events ' . $cat_selector . ', ';
}, 10, 2 );
```

### teccc_add_terms

WPML integration is now here. Add all your translated category terms in the following manner. Once added, the event categories will be available in the Category Colors Settings.

```php
add_filter( 'teccc_add_terms', function(){
	$translated_terms = array(
		'atelier-cuisine-en-anglais',
		'atelier-cuisine-en-espagnol',
		'atelier-cuisine-en-francais',
		'cooking-classes-in-english',
		'cooking-classes-in-french',
		'cooking-classes-in-spanish',
	);

	return $translated_terms;
});
```

### teccc_delete_terms

You can either delete these added terms from the _Events Categories_ page or using the following manner.

```php
add_filter( 'teccc_delete_terms', function(){
	$translated_terms = array(
		'atelier-cuisine-en-anglais',
		'atelier-cuisine-en-espagnol',
		'atelier-cuisine-en-francais',
		'cooking-classes-in-english',
		'cooking-classes-in-french',
		'cooking-classes-in-spanish',
	);

	//return $translated_terms;
});
```

## Hooks

### teccc_add_legend_css

If you want to make additions to the default legend CSS you can use the action hook _'teccc_add_legend_css'_. Call it from your theme's _functions.php_ in the following syntax.

```php
add_action( 'teccc_add_legend_css', function() {
	echo '#tribe-events #legend li { display: block; margin: 5px 40em; padding: 0; }';
} );
```