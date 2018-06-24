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