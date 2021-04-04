EspRSSo is something I built partly because I needed an RSS generator/parser and I wanted to learn how it worked, and partly because I wanted to learn a little more about PHP classes and namespacing. This is not by any means how a seasoned developer would build this, but maybe it'll get there. For now, this is primarily for me and what I need it to do. Subsequently, this page is mainly notes to myself on how I got this working and what the basic mechanics are.

# Setup

Load the file containing the class:

`require_once('/app/public/esprsso/rss.php');`

Someday, I'll learn more about autoloading, but that's more complex than I want to get into for now.

Next: specify the namespace in which the class exists, sort of like defining which folder a file is contained in.

`use Csilverman\Exprsso;`

And finally, create a new instance of the Feed object:

`$the_rss = new Exprsso\Feed();`


# Turning an RSS feed into markup

