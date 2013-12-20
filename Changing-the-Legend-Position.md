When the category legend has been enabled it will normally appear _above_ the month (or "grid") view, something like this:

![Normal legend placement](http://files.codingkills.me/teccc/legend-at-top.png)

However it's entirely possible to move this using the teccc_reposition_legend() function. For example we could move the legend below the month grid by adding this single line of code to your theme's functions.php file:

``` php
teccc_reposition_legend('tribe_events_before_footer');
```

The idea is simple - we're specifying the action on which we want the legend to be printed to the screen. If you try out the above example you should see something like this as a result:

![The legend repositioned below the month grid](http://files.codingkills.me/teccc/legend-at-bottom.png)

Within reason you can apply the same method to relocate the legend anywhere that a suitable action happens to fire.

Be sure to refer to [[Customizing Category Colors Plugin]] for the proper implementation of settings.