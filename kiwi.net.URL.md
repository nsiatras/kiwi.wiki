The URL class represents a Uniform Resource Locator, a pointer to a "resource" on the World Wide Web. A resource can be directory, or it can be a reference to a more complicated object, such as a query to a database or to a search engine.

## URL.getHost()
```freebasic
function URL.getHost() as String
```
Get the host part of this URL.
@return  the authority part of this {@code URL}

## URL.getPath()
```freebasic
function URL.getPath() as String
```
Gets the path part of this URL.
@return the path part of this URL, or an empty string if one does not exist

## URL.getProtocol()
```freebasic
function URL.getProtocol() as String
```
Gets the protocol name of this URL.
@return the protocol of this URL.