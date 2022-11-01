The URL class represents a Uniform Resource Locator, a pointer to a "resource" on the World Wide Web. A resource can be directory, or it can be a reference to a more complicated object, such as a query to a database or to a search engine.

## URL.getHost()
```freebasic
function URL.getHost() as String
```
Get the host part of this URL.<br>
@return  the authority part of this URL

**Example Code:**
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\net.bi" 

Dim address as URL = URL("https://freebasic.net/wiki/DocToc")
print "Host:" & address.getHost()
```

**Output:**
```
freebasic.net
```

## URL.getPath()
```freebasic
function URL.getPath() as String
```
Gets the path part of this URL.<br>
@return the path part of this URL, or an empty string if one does not exist

**Example Code:**
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\net.bi" 

Dim address as URL = URL("https://freebasic.net/wiki/DocToc")
print "Path:" & address.getPath()
```

**Output:**
```
/wiki/DocToc
```

## URL.getProtocol()
```freebasic
function URL.getProtocol() as String
```
Gets the protocol name of this URL.<br>
@return the protocol of this URL.

**Example Code:**
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\net.bi" 

Dim address as URL = URL("https://freebasic.net/wiki/DocToc")
print "Protocol:" & address.getProtocol()
```

**Output:**
```
https
```
