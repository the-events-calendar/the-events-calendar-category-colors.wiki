If you have a large number of categories there may be some which you neither wish to color-code nor to include in the category colors legend. Telling _The Events Calendar Category Colors_ to ignore categories is fairly simple and can be done by adding a single line of code to your theme's _functions.php_ file (or some other suitable place).

First of all you need to obtain the _slugs_ for each category that you wish to ignore. The slug is similar to the category name but is usually lowercase and hyphenated. For example, if you have a category called _Barn Dances,_ then the corresponding slug would probably be _barn-dances._

There are a few different ways that you might obtain the slug, but one of the easiest is to visit the Category Colors settings tab - the slugs for each category are listed in the lefthand-most column of the settings table:

![The slugs are listed within the Category Colors settings tab](http://files.codingkills.me/teccc/slugs-list-settings-tab.png)

Once you have decided which categories you wish _The Events Calendar Category Colors_ to ignore (and have collated the slugs) you can add a snippet like this to _functions.php:_

``` php
teccc_ignore_slug('barn-dances');
```

If you wish to ignore more than one then you can either do this:

``` php
teccc_ignore_slug('barn-dances');
teccc_ignore_slug('embassy-soirees');
```

Or, more simply, this:

``` php
teccc_ignore_slug('barn-dances', 'embassy-soirees');
```

Be sure to refer to [[Customizing Category Colors Plugin]] for the proper implementation of settings.