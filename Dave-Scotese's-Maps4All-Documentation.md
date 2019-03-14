# Welcome to Dave Scotese's maps4all wiki!
[Foster For Life](http://fosterforlife.com/) and I are tailoring Maps4All for use by local charities which choose to support the existence of a map on the internet for donors and clients to use to find charities that serve aged-out foster kids.  In this process, I have discovered the following information which may be useful to others.  The work in this documentation is free to redistribute as long as it contains this introductory paragraph and it's title.

## Customization
### How to insert Javascript
I was able to change the title of our website by adding a file to the application at maps4all/app/assets/scripts.  Our file uses jQuery to alter document.title:

``` custom.js
/* 
    This file exemplifies the possibility of adding custom Javascript code into your maps4all installation.
*/
// When everything is loaded, change the title of the page to
//   "Foster For Life National Resource Map"
$(function(){
    document.title="Foster For Life National Resource Map";
});
```

## M4A for FosterForLife
I (Dave Scotese) maintain this fork.  The following features have been added:

## Locales
A Locale is another map and a set of pins in that map.  These pins are maintained by a charity that is supporting Foster For Life's work.  Each locale has a URL under resourcemap.org/X where X is the name of the locale.  For example, "temecula-valley" is the name for the locale in which Foster For Life itself has a map pin.  The map showing all locales uses the name "national" so its URL is resourcemap.org/national.  As an admin of the site, you can create or remove locales using the following instructions:

#### Create a new locale

1. Log in as administrator.
1. Choose the name of the locale.  This needs to be something that can go in a URL between two /'s.  Say you picked temecula-valley...
1. Visit http://www.resourcemap.org/national/admin/create/[locale name] or, in our example, http://www.resourcemap.org/national/admin/create/temecula-valley
1. You will be redirected to the new site (http://www.resourcemap.org/temecula-valley/

#### Remove an existing locale

1. Log in as administrator.
1. Find the name of the locale. 
1. Visit http://www.resourcemap.org/national/admin/delete/[locale_name].
1. You will be redirected to the national map where a message will confirm that the locale you specified has been deleted.
