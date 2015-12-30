This page contains a selection of projects and code snippets i maintain on public repositiories. This is not intended to be some kind of official site but rather a starting hub for myself. The projects listed have no common topic, but they're all somehow related to mapping, transport logistics and line-of-business applications.

##Repositories
* [CodePlex](http://www.codeplex.com/site/users/view/HoytPollard) - my projects on CodePlex, Microsoft-centric.
* [GitHub](https://github.com/oliverheilig) - my projects on GitHub, the cool stuff 
* [Blocks](http://bl.ocks.org/oliverheilig) - my blocks on Gist, more cool stuff
* [Blog](http://devblog.ptvgroup.com/author/oliverheilig/) - my code samples on the developer blog of my company.
* Or ask your questions at the [xServer Forum](http://xserver.ptvgroup.com/forum/)

##Projects
* [SCSF for Visual Studio 2012, 2013 and 2015](http://scsf2012.codeplex.com/) - a port of Microsoft's abandoned "Smart Client Software Factory" to the current VS releases.
* [xServer .NET bin](https://github.com/oliverheilig/xservernet-bin) - A collection of samples for [PTV xServer .NET](http://xserverinternet.azurewebsites.net/xserver.net/) that are (currently) not included in the SDK.
* [Leaflet.NonTiledLayer](https://github.com/oliverheilig/Leaflet.NonTiledLayer) - a Leaflet layer for non-tiled overlays. You can test it [here](http://oliverheilig.github.io/Leaflet.NonTiledLayer/NonTiledDemo.html).
* [LeafletPano](https://github.com/oliverheilig/LeafletPano) - a simple tile generator to slice large images into small tiles that can be rendered on mobile devices. You can watch some demo images [here](http://www.linda-carolina-heilig-photography.de/panoramas/).
* [WorldQuiz](https://github.com/oliverheilig/LindasWorldQuiz) - some geographic mini-games i coded for fun (and to evaluate the rendering-limits for mobile browsers). You can play it [here](http://oliverheilig.github.io/LindasWorldQuiz/).
* [SilverMap](https://github.com/oliverheilig/SilverMap) - An interactive map control for Microsoft Silverlight. Play with it [here](http://80.146.239.139/SilverMap/SilverMapTestPage.aspx).

##Tutorials
* [PoiLocator](https://github.com/oliverheilig/PoiLocator) - A tutorial that shows how to visualize and search points of interest with JavaScript and PTV xServer internet
* [SpatialTutorial](https://github.com/oliverheilig/SpatialTutorial/wiki) - A tutorial that shows some practices to visualize, analyze and manipulate spatial data with PTV xServer and Leaflet

##Java Snippets

####Convert between "Coordinate Formats"

http://rextester.com/QEY56375

##JS Snippets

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