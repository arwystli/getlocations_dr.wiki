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
As tarballs:  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers.tar.gz">getlocations-markers.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-extra.tar.gz">getlocations-markers-extra.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-various.tar.gz">getlocations-markers-various.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-various-small.tar.gz">getlocations-markers-various-small.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-restaurants-bars.tar.gz">getlocations-markers-restaurants-bars.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-hairlines.tar.gz">getlocations-markers-hairlines.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-circular.tar.gz">getlocations-markers-circular.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-micons.tar.gz">getlocations-markers-micons.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-paddle.tar.gz">getlocations-markers-paddle.tar.gz</a>  
These have the shadow integrated into the image, for use with the new google "Fresh" maptiles.  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-colors-with-shadows.tar.gz">getlocations-markers-colors-with-shadows.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-small-with-shadows.tar.gz">getlocations-markers-small-with-shadows.tar.gz</a>  
These are from <a href="http://www.webiconset.com/map-icons/">webiconset.com</a>:  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-pins-24.tar.gz">getlocations-markers-webiconset-pins-24.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-pins-32.tar.gz">getlocations-markers-webiconset-pins-32.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-pins-48.tar.gz">getlocations-markers-webiconset-pins-48.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-pins-64.tar.gz">getlocations-markers-webiconset-pins-64.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-symbols-24.tar.gz">getlocations-markers-webiconset-symbols-24.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-symbols-48.tar.gz">getlocations-markers-webiconset-symbols-48.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-symbols-72.tar.gz">getlocations-markers-webiconset-symbols-72.tar.gz</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-maki.tar.gz">getlocations-markers-maki.tar.gz</a>  

As zipfiles:  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers.zip">getlocations-markers.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-extra.zip">getlocations-markers-extra.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-various.zip">getlocations-markers-various.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-various-small.zip">getlocations-markers-various-small.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-restaurants-bars.zip">getlocations-markers-restaurants-bars.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-hairlines.zip">getlocations-markers-hairlines.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-circular.zip">getlocations-markers-circular.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-micons.zip">getlocations-markers-micons.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-paddle.zip">getlocations-markers-paddle.zip</a>  
These have the shadow integrated into the image, for use with the new google "Fresh" maptiles.  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-colors-with-shadows.zip">getlocations-markers-colors-with-shadows.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-small-with-shadows.zip">getlocations-markers-small-with-shadows.zip</a>  
These are from <a href="http://www.webiconset.com/map-icons/">webiconset.com</a>:  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-pins-24.zip">getlocations-markers-webiconset-pins-24.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-pins-32.zip">getlocations-markers-webiconset-pins-32.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-pins-48.zip">getlocations-markers-webiconset-pins-48.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-pins-64.zip">getlocations-markers-webiconset-pins-64.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-symbols-24.zip">getlocations-markers-webiconset-symbols-24.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-symbols-48.zip">getlocations-markers-webiconset-symbols-48.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-webiconset-symbols-72.zip">getlocations-markers-webiconset-symbols-72.zip</a>  
<a href="https://dl.dropboxusercontent.com/u/41489105/Drupal/getlocations/getlocations-markers-maki.zip">getlocations-markers-maki.zip</a>  

There are lots of icons at <a href="http://mapicons.nicolasmollet.com/">mapicons.nicolasmollet.com</a>

You can use the tools at <a href="http://www.powerhut.co.uk/googlemaps/custom_markers.php">powerhut.co.uk</a> to provide you with information to make your own ini files and icon sets.

The 6.x-2.x series supports Views 3 but is the same in all other respects.

Getlocations has the option to use the <a href="http://google-maps-utility-library-v3.googlecode.com/svn/trunk/infobubble/">Infobubble</a> and <a href="http://google-maps-utility-library-v3.googlecode.com/svn/trunk/markermanager/">Markermanager</a> or <a href="http://google-maps-utility-library-v3.googlecode.com/svn/tags/markerclustererplus/2.0.7/src/markerclusterer.js">MarkerClustererPlus</a> Javascript Libraries for Version 3 of Google maps. There are also options for how multiple markers are displayed and switches for <a href="https://developers.google.com/maps/documentation/javascript/reference#TrafficLayer">TrafficLayer</a>, <a href="https://developers.google.com/maps/documentation/javascript/reference#BicyclingLayer">BicyclingLayer</a>, <a href="https://developers.google.com/maps/documentation/javascript/reference#TransitLayer">TransitLayer</a>, and Transit Points and Points of Interest  styles. Administrators can add their own styles as well.
Code from <a href="https://snazzymaps.com/">Snazzymaps</a> can be pasted in to the Styles area on the map settings form.

Other features include:  
<ul>
<li>Configurable Infobubble styling</li>
<li>Configurable Javascript paths for Infobubble, Markermanager and Markerclusterer</li>
<li>Support for <a href="https://developers.google.com/maps/documentation/javascript/tutorial#api_key" title="Google maps API Version 3 key">Google maps API Version 3 key</a></li>
<li>Support for multiple maps on a page</li>
<li>Markers can be defined globally, per content type, per content instance or per item</li>
<li>Marker action can be either click or mouseover, configurable globally or per map</li>
<li>Automatic HTTPS support</li>
<li>Maps can be displayed in a <a href="http://drupal.org/project/colorbox">Colorbox</a></li>
<li>All output is fully themeable</li>
<li><a href="http://drupal.org/project/views">Views</a> support for Getlocations Fields (see below) includes per item maps, All locations maps, Nearby location maps as well as lists with similar functions. Some views support exposed forms. Views developers will be able to create many other possibilities.
</ul>

The <strong>7.x series</strong> includes a submodule <strong>Getlocations Fields</strong> which can be used instead of location and location_node or location_cck.
<strong>Getlocations Fields</strong> can add an address and map to these content types:
<ul>
  <li>node</li>
  <li>user with or without <a href="http://drupal.org/project/profile2">profile2</a></li>
  <li>term</li>
  <li>comment</li>
</ul>
There can be more than one input map.

If you need to attach a getlocations_fields instance to any other entity type you can try Getlocations-7.x-2.x which should support that.

All geocoding is done clientside, before the page is submitted. There are two methods available, either with <a href="http://code.google.com/intl/en/apis/maps/documentation/javascript/places.html">Google Places Autocomplete</a> or without.

The actual Geocoding can be either by Google (the default) or by OpenStreetMaps.

Support for <a href="http://drupal.org/project/smart_ip">Smart IP</a> module. Do <strong>not</strong> enable the Smart IP submodule "Device Geolocation" as Getlocations already has this capability, just enable 'Provide Browser based geocoding option' in getlocations_fields/getlocations_search.

If you need to do geocoding serverside there is a helper module <a href="https://www.drupal.org/project/getlocations_geocoder">Get Locations Geocoder</a> which will work with getlocations_fields, it provides a pre-save hook.

The <a href="http://drupal.org/project/getdirections">Getdirections</a> module can use <strong>Getlocations Fields</strong> locations

There are other submodules:
<ul>
  <li><strong>Getlocations Search</strong> which uses Google Geocoding on entered search terms and shows nearby locations. The search form is fully configurable with options for setting the <strong>Search distance</strong>, <strong>Distance units</strong>, <strong>Number of locations to show </strong> and <strong>Restrict the search to a content type</strong>.</li>
 <li><strong>Getlocations Blocks</strong> that works in conjunction with Views. It provides dropdowns or autocompletes for Country, Province/State, Town or Postcode. How well it works depends on how large your dataset is.</li>
 <li><strong>Getlocations Location Taxonomize</strong> which supports <a href="http://drupal.org/project/location_taxonomize">Location Taxonomize</a>. </li>
<li><strong>Getlocations Feeds</strong> which provides integration with the <a href="http://drupal.org/project/feeds">Feeds</a> module.</li>
<li><strong>Getlocations Map</strong> which provides a map that can be added to a content type in conjunction with Getlocations_fields, GeoField, Geolocation or Location modules. Useful for when no map is supplied or the map needs to be in a different place within the content type display.</li>
<li><strong>Getlocations Leaflet</strong> provides support for <a href="http://leafletjs.com/">Leaflet</a> maps</li>
<li><strong>Getlocations Tools</strong>, a module to provide configuration export/import utilities</li>
<li><strong>Getlocations GPS</strong>, a module to provide browser supplied geolocation for mobile devices.</li>
<li>There are modules to provide support for <a href="http://www.mapquest.com/">Mapquest</a>, <a href="http://cloudmade.com/solutions/portals">Cloudmade</a> and  <a href="https://www.mapbox.com/">Mapbox</a> maps.</li>
</ul>
