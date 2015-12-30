##C# Snippets

My list of code snippets useful when writing (geo)graphical applications in C#. Of course there are many powerful .NET libraries which handle these problems. But sometimes it is easier to just include some lines of code.

I've written the code to run directly in the browser using <a href="http://jsil.org/">JSIL</a>. You can extract the essential lines in your project. It should work for .NET, Mono, Silverlight, WinRT and Windows Phone. I've included the base types needed (Point, Rect) into the snippet. You can replace them with the appropriate type of the framework you are using.

For example: If you use the line simplification for WPF lines, you can take the <a href="http://msdn.microsoft.com/library/system.windows.point.aspx">System.Windows.Point</a>. If you use it for WCF Spatial Library, you can take the <a href="http://msdn.microsoft.com/library/system.spatial.geometrypoint.aspx"> System.Spatial.GeometryPoint</a>.

####Check whether a point is in range of a line string

You can use this snippet for geo-fencing or for UI-hit-testing. For a given polyline you can check if the distance of a point to the line string is not greater than a certain value.

<a href="https://gist.github.com/oliverheilig/7030577">Source Code</a> / <a href="http://jsil.org/try/#7030577">Try it in JSIL</a>

####Check whether a point is contained in a polygon

You can use this snippet for geo-fencing or UI-hit-testing. Works for all polygons, even for OGC-invalid ones, corresponding to the "fill mode" alternate.

<a href="https://gist.github.com/oliverheilig/7031590">Source Code</a> / <a href="http://jsil.org/try/#7031590">Try it in  JSIL</a>

####Douglas Peucker Line Simplification

Simplifies a line string for a given precision. Based on the well known <a href= "http://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm"> Douglas-Peucker algorithm</a>

<a href="https://gist.github.com/oliverheilig/7716793">Source Code</a> / <a href="http://jsil.org/try/#7716793">Try it in JSIL</a>

####Cohen Sutherland Line Clipping

Clips a line string against a given rectangle. Based on the well known <a href="http://en.wikipedia.org/wiki/Cohen%E2%80%93Sutherland_algorithm">Cohen-Sutherland algorithm</a>

<a href="https://gist.github.com/oliverheilig/7717256">Source Code</a> / <a href="http://jsil.org/try/#7717256">Try it in JSIL</a>

####Calculate the distance between points on a Mercator Map

Calcluate the airline distance based on mercator distance. This approximation formula is sufficiently accurate for our needs for distances of up to 600 km and 80° latitude (the error is never more than 5% even for extreme values).

<a href="https://gist.github.com/oliverheilig/7027256">Source Code</a> / <a href="http://jsil.org/try/#7027256">Try it in JSIL</a>

####Convert between "Coordinate Formats"

This snippet contains methods to transform between geographic (WGS84) coordinates and projected (Mercator) coordinates. Also contains methods to transform between the various representations of these formats used by <a href="http://xserver.ptvgroup.com/en-uk/home/">PTV</a> components.

http://rextester.com/WGC52360