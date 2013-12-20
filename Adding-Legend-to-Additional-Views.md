By default, _The Events Calendar Category Colors_ only adds the legend to the `month` view.

Adding the legend to additional views can be done by inserting a single line of code into your theme's _functions.php_ file (or some other suitable place) - something like this:

``` php
teccc_add_legend_view( 'upcoming' );
```

If you wish to add the legend to more than one additional view simply duplicate the command referencing another view - something like this:


``` php
teccc_add_legend_view( 'upcoming' );
teccc_add_legend_view( 'photo' );
```

The additional views available are `upcoming, day, photo, week`.

Please note, some of these views are only available with _The Events Calendar PRO_.

Be sure to refer to [[Customizing Category Colors Plugin]] for the proper implementation of settings.