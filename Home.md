<b>Get Locations</b> is a module designed to work in the [Drupal CMS](https://www.drupal.org/).  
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

Support for:
<ul>
<li>For best results use the supplied Getlocations_fields Module.</li>
<li><a href="http://drupal.org/project/geofield">Geofield</a></li>
<li><a href="http://drupal.org/project/addressfield">Addressfield</a></li>
<li><a href="http://drupal.org/project/geolocation">Geolocation</a> (Drupal 7)</li>
<li><a href="https://www.drupal.org/project/location">Location</a>
<li>A solution to the 'duplicate markers' problem, see [#1551882]</li>
<li>'Find current location' button for gps enabled devices</li>
<li>Traffic, Bicycle, Transit, Panoramio and Weather Layers for maps</li>
<li>Viewport bias option for Google Autocomplete</li>
<li>Getlocations Search in a page, block or Colorbox</li>
<li>Configurable Maps background color (D7 and D6)</li>
<li>Support for the <a href="http://drupal.org/project/countries">Countries</a> module, the Getlocations Fields input form can be configured to only show certain Countries or Continents in the Country dropdown.</li>
<li>Option to show a list of links that emulate clicking on a marker</li>
<li>Maximum and Minimum zoom settings for the map</li>
<li>Fullscreen option for the map</li>
<li>Support for Polygons, Rectangles, Circles and Polylines. These can be global, per content type or per View</li>
<li>Support for OpenStreetMap</li>
<li>Support for KML layers</li>
<li>Support for <a href="https://developers.google.com/maps/documentation/javascript/places">Google Places Search</a></li>
<li>Support for <a href="http://drupal.org/project/jquery_colorpicker">jQuery Colorpicker</a></li>
<li>Support for GeoJSON, see http://www.geojson.org/ for information about this format. See README.txt for instructions on installing the library</li>
<li>Support for <a href="https://drupal.org/project/drush">Drush</a>. Drush users can install a basic set of markers with:  
`drush getlocations-markers`  
or the GeoJSON library with:  
`drush getlocations-geojson`  
or the Leaflet library with:  
`drush getlocations-leaflet`  
</li>
<li>Getlocations Fields has options for Phone, Mobile and Fax Entries.</li>
<li>Getlocations Fields stores Latitude and Longitude as type Decimal (10,6) instead of type Float (normal).</li>
<li>Getlocations Search has an option to display the search accuracy as reported by Google Search and Geocode and Reset buttons</li>
<li>The exposed form for Getlocations Views Distance filter has an option for a Google Autocomplete widget</li>
<li>Support for <strong>Google Streetview</strong> in <strong>Getlocations Fields</strong>. Supports an overlay for maps with a single marker as on a node page. There is also a Views Style plugin for Streetview.</li>
<li>Options to manipulate placement of map controls</li>
<li>Support for <a href="http://leafletjs.com/">Leaflet</a> maps version 0.7.x. See the README in getlocations_leaflet submodule for details on how to fetch and enable the library. Getlocations_leaflet now supports maps and overlays from OpenStreetMap, Thunderforest, MapQuestOpen, Stamen, Esri, Acetate, OpenSeaMap, OpenWeatherMap and MapBox. Cloudmade has been moved to its own module as it is no longer free. These come from the leaflet-providers script, about 50 maps.
Getlocations_leaflet supports the following plugins:
<ul>
<li><a href="https://github.com/Leaflet/Leaflet.markercluster">Markercluster</a></li>
<li><a href="https://github.com/turban/Leaflet.Graticule">Graticule</a></li>
<li><a href="http://kartena.github.com/Leaflet.Pancontrol/">Pancontrol</a></li>
<li><a href="http://kartena.github.com/Leaflet.zoomslider/">Zoomslider</a></li>
<li><a href="http://brunob.github.io/leaflet.fullscreen/">Fullscreen</a></li>
<li><a href="https://github.com/lvoogdt/Leaflet.awesome-markers">Awesome Fonts markers</a></li>
<li><a href="https://github.com/Norkart/Leaflet-MiniMap">MiniMap</a></li>
<li><a href="https://github.com/ardhi/Leaflet.MousePosition">MousePosition</a></li>
<li><a href="https://github.com/perliedman/leaflet-control-geocoder">Geocoder control</a> for Leaflet, this supports Nominatim, MapQuest and Bing search engines.</li>
<li><a href="https://github.com/maximeh/leaflet.bouncemarker">BounceMarker</a></li>
<li><a href="https://github.com/bbecquet/Leaflet.MagnifyingGlass">MagnifyingGlass</a></li>
<li><a href="https://github.com/joergdietrich/Leaflet.Terminator">Terminator</a></li>
<li><a href="https://github.com/heyman/leaflet-usermarker">UserMarker</a></li>
</ul>
See a <a href="http://test.arwystli.net/getlocations_leaflet_all" title="Getlocations Leaflet demo" target="_blank" >demo</a></li>
<li>Some longstanding bugs have been fixed: Views exposed forms will  work with ajax and the "Add another item" button works with Getlocations_fields.</li>
<li>The <a href="https://www.drupal.org/project/openlayers">Openlayers Module</a> can be used to display Getlocations_fields data, see a <a href="http://test.arwystli.net/openlayers_all" title="Openlayers demo" target="_blank" >demo</a> </li>
<li>Export feature to enable import of getlocations markers into openlayers maps</li>
<li>Support for node revisions.</li>
<li>Marker and shape to distance filter for Google and Leaflet maps.</li>
<li>Support for the OpenStreetMaps search facility provided by the <a href="https://github.com/geocoder-php/geocoder-js" title="geocoder-js library">geocoder-js library</a></li>
<li>Support for OpenStreetMaps, OpenCycleMaps, Stamen and Esri maps, as well as allowing developers to add their own maps.</li>
<li>The <a href="https://www.drupal.org/project/staticmap">Staticmap</a> module now supports Getlocations_fields</li>
<li>Support for <a href="http://drupal.org/project/field_group">field_group</a> module's multipage, vertical tab, horizontal tab and accordion features, in Google and Leaflet maps.</li>
<li>Added <a href="http://www.mapquest.com/">Mapquest</a> support, requires a <a href="http://developer.mapquest.com/web/info/account/app-keys">mapquest</a> license key</li>
<li>Support for <a href="https://github.com/mlevans/leaflet-hash">leaflet-hash</a></li>
<li>Added Getlocations_smartip module which provides <a href="http://drupal.org/project/smart_ip">Smart IP</a> module support to maps.</li>
<li>Support for the <a href="https://www.drupal.org/project/token">Token</a> module</li>
<li>Support for the <a href="https://map.what3words.com/">What3Words</a> service</li>
<li>Added an option to retain the old Google maps controls, at least until August 2016. It can be found just below the default width and height settings on the config form.</li>
</ul>

<strong>Development for Drupal 7</strong> version:
<ul>
<li>Support for the Devel module's devel_generate feature.</li>
<li>Updated Font-awesome to version 4.5.0</li>
</ul>

Development version 7.x-2.x is now available, this is <strong>not</strong> yet suitable for production. This version attempts to use the D7 Entity type concept which in principle should allow Getlocations to work with any Entity type. Needs testing but has all the features of 7.x-1.x.

<strong>Please note </strong>
If updating to the latest dev or the current stable you will need to run cron or flush cache or Regenerate markers. The marker cache now resides in
<code>files/getlocations/getlocations_markers.js</code>

<strong>Please note </strong>
Getlocations javascript global variables have now been wrapped in the Drupal namespace, so<br />
`getlocations_map` is now accessible as `Drupal.getlocations_map`. The same goes for all the other global variables listed at the start of getlocations.js. The same applies to the getlocations_leaflet global variables. If you have made use of these variables in your own javascript you will need to update your code.

<strong>Please note </strong>
Do <strong>not</strong> install the Location module or the Geofield or Geolocation modules at the same time as Getlocations_fields, this will not work. The Addressfield module can co-exist with Getlocations_fields but will not be used for geolocating addresses.

If you are upgrading from an earlier version make sure you go to admin/config and save the settings as there may be new features added. Flushing the cache is probably also a good idea.
