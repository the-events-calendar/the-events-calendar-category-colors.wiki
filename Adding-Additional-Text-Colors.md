By default, _The Events Calendar Category Colors_ provides a choice of three text colors - black, white and grey. This is sufficient for the vast majority of cases but there may be times when you wish to work to a very particular color scheme and need something different.

![Default dropdown (black, white, grey)](http://files.codingkills.me/teccc/text-color-dropdown-normal.png)

Adding additional text colors can be done by inserting a single line of code into your theme's _functions.php_ file (or some other suitable place) - something like this:

``` php
teccc_add_text_color('Imperial Crimson', '#fe5420');
```

You can add as many additional colors as you like. They should then be available from within the Category Colors settings tab:

![Extended dropdown (black, white, grey, imperial crimson)](http://files.codingkills.me/teccc/text-color-dropdown-extra.png)

Please note that you must pass a valid color value that will be understood in the context of a cascading stylesheet. For example, _#fa0_ (hash symbol and three digits) or _#5690bb_ (hash symbol and six digits) - invalid color values are unlikely to achieve the results you are looking for!

Be sure to refer to [[Customizing Category Colors Plugin]] for the proper implementation of settings.