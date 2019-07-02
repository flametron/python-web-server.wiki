# List of arguments accepted
<br/>
* hostname: A **string** denoting the hostname the server will run under (default: "localhost") <br/>
* port: An **integer** denoting the port the server will run at (default: 80) <br/>
* docs: A **string** denoting the path that has the website files (default: "\htdocs" in the same directory as script) <br/>
* index: A **string** denoting the name of the index file (default: "index.html")<br />
* connections: An *integer** denoting the maximum simultaneous connections (default: 5)<br/>
* logs: A **string** denoting the log file (default: "\logs\log.txt" in same directory as script)<br />
* customExtensions: A **string** containing custom file extensions to display in browser, False otherwise (default: False) <br />
* error404: A **string** containing the 404 Error page (default: "\htdocs\error404.html" in same directory as script)