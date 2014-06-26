This site contains a selection of projects and code snippets i maintain on public repositiories. This is not intended to be some kind of "official"  site but rather a starting hub for myself. The projects listed havd no common topic, but they're all somehow related to mapping/GIS or line-of-business applications.

#Repositories
* [CodePlex](http://www.codeplex.com/site/users/view/HoytPollard) - my projects on CodePlex, Microsoft-centric.
* [GitHub](https://github.com/oliverheilig) - my projects on GitHub, the cool stuff :)
* [Blog](http://devblog.ptvgroup.com/author/oliverheilig/) - my code samples on the developer blog of my company.

#Projects
* [SCSF for Visual Studio 2012 and 2013](http://scsf2012.codeplex.com/) - a port of Microsoft's abandoned "Smart Client Software Factory" to the current VS releases.
* [xServer .NET bin](https://github.com/oliverheilig/xservernet-bin) - A collection of samples for PTV xServer .NET that are (currently) not included in the SDK.
* [Leaflet.NonTiledLayer](https://github.com/oliverheilig/Leaflet.NonTiledLayer) - a Leaflet layer for non-tiled overlays. You can test it [here](http://oliverheilig.github.io/Leaflet.NonTiledLayer/NonTiledDemo.html).
* [LeafletPano](https://github.com/oliverheilig/LeafletPan) -a simple tile generator to slice large images into small tiles that can be rendered on mobile devices. You can watch some demo images [here](http://www.linda-carolina-heilig-photography.de/panoramas/).
* [LindasWorldQuiz](https://github.com/oliverheilig/LindasWorldQuiz) - some geographic mini-games i coded for fun (and to check the rendering-limits for mobile browsers). You can play it [here](http://oliverheilig.github.io/LindasWorldQuiz/).

           <h3>C# Snippets</h3>

            <p>My list of code snippets useful when writing (geo)graphical
            applications in C#. Of course there are many powerful .NET
            libraries which handle these problems. But sometimes it is easier
            to just include some lines of code.</p>

            <p>I've written the code to run directly in the browser using
            <a href="http://jsil.org/">JSIL</a>. You can extract the essential
            lines in your project. It should work for .NET, Mono, Silverlight,
            WinRT and Windows Phone. I've included the base types needed
            (Point, Rect) into the snippet. You can replace them with the
            appropriate type of the framework you are using.</p>

            <p>For example: If you use the line simplification for WPF lines,
            you can take the <a href=
            "http://msdn.microsoft.com/library/system.windows.point.aspx">System.Windows.Point</a>.
            If you use it for WCF Spatial Library, you can take the <a href=
            "http://msdn.microsoft.com/library/system.spatial.geometrypoint.aspx">
            System.Spatial.GeometryPoint</a>.</p>

            <h4>Check whether a point is in range of a line string</h4>

            <p>You can use this snippet for geo-fencing or for UI-hit-testing.
            For a given polyline you can check if the distance of a point to
            the line string is not greater than a certain value.</p>

            <p><a href="https://gist.github.com/oliverheilig/7030577">Source
            Code</a> / <a href="http://jsil.org/try/#7030577">Try it in
            JSIL</a></p>

            <h4>Check whether a point is contained in a polygon</h4>

            <p>You can use this snippet for geo-fencing or UI-hit-testing.
            Works for all polygons, even for OGC-invalid ones, corresponding to
            the "fill mode" alternate.</p>

            <p><a href="https://gist.github.com/oliverheilig/7031590">Source
            Code</a> / <a href="http://jsil.org/try/#7031590">Try it in
            JSIL</a></p>

            <h4>Douglas Peucker Line Simplification</h4>

            <p>Simplifies a line string for a given precision. Based on the
            well known <a href=
            "http://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm">
            Douglas-Peucker algorithm</a></p>

            <p><a href="https://gist.github.com/oliverheilig/7716793">Source
            Code</a> / <a href="http://jsil.org/try/#7716793">Try it in
            JSIL</a></p>

            <h4>Cohen Sutherland Line Clipping</h4>

            <p>Clips a line string against a given rectangle. Based on the well
            known <a href=
            "http://en.wikipedia.org/wiki/Cohen%E2%80%93Sutherland_algorithm">Cohen-Sutherland
            algorithm</a></p>

            <p><a href="https://gist.github.com/oliverheilig/7717256">Source
            Code</a> / <a href="http://jsil.org/try/#7717256">Try it in
            JSIL</a></p>

            <h4>Calculate the distance between points on a Mercator Map</h4>

            <p>Calcluate the airline distance based on mercator distance. This
            approximation formula is sufficiently accurate for our needs for
            distances of up to 600 km and 80° latitude (the error is never more
            than 5% even for extreme values).</p>

            <p><a href="https://gist.github.com/oliverheilig/7027256">Source
            Code</a> / <a href="http://jsil.org/try/#7027256">Try it in
            JSIL</a></p>

            <h4>Convert between "Coordinate Formats"</h4>

            <p>This snippet contains methods to transform between geographic
            (WGS84) coordinates and projected (Mercator) coordinates. Also
            contains methods to transform between the various representations
            of these formats used by <a href=
            "http://xserver.ptvgroup.com/en-uk/home/">PTV</a> components.</p>

            <p><a href="https://gist.github.com/oliverheilig/7029947">Source
            Code</a> / <a href="http://jsil.org/try/#7029947">Try it in
            JSIL</a></p>

