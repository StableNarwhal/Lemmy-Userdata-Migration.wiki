1. Clone it by running `git clone https://github.com/StableNarwhal/Lemmy-Userdata-Migration.git` (requires git to be installed) or downloading the source code as a ZIP file.
2. Open `index.html` in Browser and use the web application.
3. (Optionally) temporarily host the web application on a local server, e.g. by running `python -m http.server`.

The third step may be necessary on some instances, due to the two ways most instances validate Cross-Origin requests:

   -  Sending Access-Control-Allow-Origin: * (allow all hosts)
   - Dynamically putting your Origin into the Origin header of the response to your requests by the backend


`file:// `URLs will result in a `null` or `file:// `Origin which can't be authorized via the second option, therefore the need to sometimes host the application via (local) webserver.