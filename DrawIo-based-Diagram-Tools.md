[drawio based editor link](https://github.com/jgraph/drawio/wiki/Building)
Building
jdittrich edited this page on Oct 21, 2016 · 5 revisions
 Pages 6
Home
Building
Embed Diagrams
Embed Diagrams!
Extensions
Translations
Clone this wiki locally

	 Clone in Desktop
Building draw.io

draw.io consists of two parts, currently. The main part is the client-side JavaScript code. You can create the minified JavaScript using the default "all" task of the Ant build.xml file which you can execute by running ant in the etc/build folder of the repo.

Note, if you use just the client-side code, you'll be missing the Gliffy and .vsdx importers, the embed support, icon search and publishing to Imgur.

If you want to build the full war with the Java server-side code and the client-side JavaScript, invoke the "war" task in the Ant build.xml file. Deploy the resulting .war file to a servlet engine.

Deploy the build

After building draw.io, point a web server at the /war directory and you'll get the client functionality served at /index.html.

One easy way to deploy is to map the Github pages site to your master branch, as we have done on the master project.

Running locally in the browser

If you want to run draw.io locally, e.g. for development, you can use a local server (e.g. pythons python -m SimpleHTTPServer 8000) in the /war directory. Since draw.io enforces https by default, use a certificate or open draw.io’s index.html with the parameter https=0, (e.g. http://localhost:8000/index.html?offline=1&https=0).

Running locally in electron

You can also run draw.io in electron for development purposes. Clone the mxgraph repo into a folder called "mxgraph2". The mxgraph2 folder needs to be a sibling folder of the draw.io repo. folder. Go the the war folder of your checkout of draw.io’s repo. Run npm install (which will download electron) and npm run, which will start draw.io in electron.