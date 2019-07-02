# List of arguments accepted
* hostname: A **string** denoting the hostname the server will run under (default: "localhost") 
* port: An **integer** denoting the port the server will run at (default: 80) 
* docs: A **string** denoting the path that has the website files (default: "\htdocs" in the same directory as script) 
* index: A **string** denoting the name of the index file (default: "index.html")
* connections: An *integer* denoting the maximum simultaneous connections (default: 5)
* logs: A **string** denoting the log file (default: "\logs\log.txt" in same directory as script)
* customExtensions: A **string** containing custom file extensions to display in browser, False otherwise (default: False) ( [list of extensions already defined](https://github.com/flametron/python-web-server/wiki/Predefined-file-extensions) )
* error404: A **string** containing the 404 Error page (default: "\htdocs\error404.html" in same directory as script)