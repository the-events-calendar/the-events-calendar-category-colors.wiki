Just like The Events Calendar itself, TECCC supports template overrides. So, for example, if you wish to customize legend.php you could do so by setting up your own copy within your theme. Any overrides need to live within a `tribe-events/teccc` directory, within your theme. Example:

`twentyfourteen/tribe-events/teccc/legend.php`

If you are using a child theme that's fine, too. It will look in the child theme first, then the parent theme and finally will use the plugin's own default view.