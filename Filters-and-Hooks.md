## Filters

### teccc_legend_html

Not quite sure how to explain this one ;-)

## Hooks

### teccc_add_legend_css

If you want to make additions to the default legend CSS you can use the action hook _'teccc_add_legend_css'_. Call it from your theme's functions.php in the following syntax.

    add_action( 'teccc_add_legend_css', 'my_extra_legend_css' );
    function my_extra_legend_css () {
        echo '/* my extra CSS goes here */';
    }

