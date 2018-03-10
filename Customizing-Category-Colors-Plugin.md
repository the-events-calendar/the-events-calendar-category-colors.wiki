We have created several _filters_, _hooks_, and _settings functions_ to assist in customizing The Events Calendar Category Colors plugin. These customizations will need to be placed in your _functions.php_ file.

You should enclose all _settings functions_ in the following code block to prevent any errors.

	if ( class_exists( '\\Fragen\\Category_Colors\\Main' ) ) {

	    ...

    }

As an example,

    if ( class_exists( '\\Fragen\\Category_Colors\\Main' ) ) {

	    teccc_reposition_legend( 'tribe_events_before_footer' );
	    teccc_add_text_color( 'Red', '#f00' );
	    teccc_add_legend_view( 'upcoming' );
    }

This will prevent any unnecessary errors if the plugin is ever deactivated.

As an example plugin to hold all these settings take a look at [Category Colors Options](https://github.com/afragen/category-colors-options). Fork it to create your own.