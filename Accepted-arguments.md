# List of arguments accepted
* _**hostname**_: A **string** denoting the hostname the server will run under (default: _"localhost"_) 
* _**port**_: An **integer** denoting the port the server will run at (default: _80_) 
* _**docs**_: A **string** denoting the path that has the website files (default: _"\htdocs"_ in the same directory as script) 
* _**index**_: A **string** denoting the name of the index file (default: _"index.html"_)
* _**connections**_: An *integer* denoting the maximum simultaneous connections (default: _5_)
* _**logs**_: A **string** denoting the log file (default: _"\logs\logs.txt"_ in same directory as script)
* _**customExtensions**_: A **string** containing custom file extensions to display in browser, False otherwise (default: _False_) ( [list of extensions already defined](https://github.com/flametron/python-web-server/wiki/Predefined-file-extensions) )
* _**error404**_: A **string** containing the 404 Error page (default: _"\htdocs\error404.html"_ in same directory as script)


### Notes:
By default, the server will be accessible by the localhost only. In order to open it to outside traffic, use your system IP.
Using 0.0.0.0 hostname will also grant access by both localhost and system IP. 