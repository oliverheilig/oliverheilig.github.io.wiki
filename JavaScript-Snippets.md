Some code snippets in JavaScript, running directly in JSFiddle/JSBin. The snippets show some practices for PTV xServers in combination with 3rd-party JS-libs (jQuery, OL, Leaflet)

####Calculate scales for zoom Levels

http://jsfiddle.net/oliverheilig/jzv3r21r/

####Accessing PTV xServer internet with the JSON API

Minimal access code to launch a request for PTV xServer internet.

<a href="http://jsfiddle.net/oliverheilig/8Zby2/">Launch</a>

####OpenLayers with xServer

Shows the setup of OpenLayers for use with PTV xServer internet.

<a href="http://jsfiddle.net/oliverheilig/z65JB/">Launch</a>

####OpenLayers/xServer boilerplate with 900913

Shows the setup of OpenLayers for use with PTV xServer internet. This version uses "Google Mercator" rather than PTV_MERCATOR. So it should be easier to combine with 3rd-Party WMS.</p>

<a href="http://jsfiddle.net/oliverheilig/9qVPv/">Launch</a>

####Leaflet with xServer styles and layers

Some boilerplate code for building JavaScript fiddles with PTV xServer

<a href="http://jsfiddle.net/oliverheilig/ZB6YJ/">Launch</a>

####Leaflet @xServer internet

Some boilerplate code for building JavaScript fiddles with PTV xServer Internet

<a href="http://jsfiddle.net/oliverheilig/gL2HT/">Launch</a>

####Leaflet PTV-Transform

Leaflet projections for PTV Spherical Mercator and PTV Smart Units

<a href="http://jsfiddle.net/oliverheilig/g2TjX/">Launch</a>

####xMap swipe

Shows how to compare different map providers using a "swipe" layer. On the left-hand side the map contains PTV map data, on the right-hand side it contains NOKIA map data. You can swipe between the two providers using the first slider. With the second slider you can fade-in Esri aerial imagery. The sample also shows how to "mesh-up" PTV maps with additional content.	
			
<a href="http://jsbin.com/EcAQavaZ/latest">Launch</a>

##Samples which show the combination of xServer with data and services			
* <a href="http://80.146.239.139/VectorTest/ClientSideVector.html">Hoverable Regions</a>
* <a href="http://80.146.239.139/VectorTest/LeafletSpatial.html">Clickable thematic regions from SQL Spatial</a>
* <a href="http://80.146.239.139/CoverageDemo">Thematic regions with coverage</a>
* <a href="http://80.146.239.139/ShapeTiles/Default.html">Shape Files on PTV ajax maps</a>
* <a href="http://80.146.239.139/vectortest/osmbuildings.html">3D-Buildings</a>
* <a href="http://80.146.239.139/vectortest/clientsidevector3d.html">3D-Charts</a>
* <a href="http://jsbin.com/gicoq/latest">xMapServer with hill shading overlay</a>
* <a href="http://80.146.239.139/vectortest/dynamichillshade.html">Dynamic Hill Shading</a>, using data from <a href="https://www.mapbox.com/blog/dynamic-hill-shading/"> this MapBox Demo</a>, needs Chrome/FF/Safari