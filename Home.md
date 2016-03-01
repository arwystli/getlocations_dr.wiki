<b>Get Locations</b> will provide <a href="https://developers.google.com/maps/documentation/javascript/tutorial" title="Google maps API version 3">Google maps API version 3</a> enabled maps on which to display markers of locations found in location-enabled content-types.  
These can be displayed per node, eg "/getlocations/node/xxx" will display all the locations associated with that node. They can also be displayed per content-type, so if your content-type has a machine name 'venue' you can show them all with "/getlocations/type/venue" and it also supports paths like "/getlocations/user/xxx" and "/getlocations/users" for location-enabled users. These links have their own access permissions so control can be exercised on a per role basis.  

See the README.txt for more information on what Getlocations can do.

<b>Requirements:</b>  
The <a href="http://drupal.org/project/libraries">Libraries</a> module  
The <a href="http://drupal.org/project/location">Location</a> module (6.x only)  

<b>Recommended:</b>  
The <a href="http://drupal.org/project/views">Views</a> module. Getlocations 6.x-1.x uses Views 2, 6.x-2.x and 7.x-1.x and 7.x-2.x use Views 3.  
For Drupal 7: The <a href="http://drupal.org/project/entity">Entity API</a> module,especially when using <a href="http://drupal.org/project/geofield">Geofield</a> or <a href="http://drupal.org/project/geolocation">Geolocation</a>. Getlocations for Drupal 7 has its own locative module Getlocations_fields, see below for more information.  

<b>Important:</b>  
Please read and follow the instructions in the README.txt. You need to do this to get markers working. You will need at least the first one in the lists below.  

You can download markers from <a href="http://www.dropbox.com">Dropbox</a>:  

