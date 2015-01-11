A uniform resource identifier (URI) identifies a resource through a string of characters. A URI can either be a uniform resource name (URN) which identifies a resource by name in a particular namespace, or a uniform resource locator (URL) which both identifies a resource as well as specifying a means of obtaining a representation of the resource. HTTP URIs are examples of URLs.

#### URI Format

The syntax for a URL is:

```
scheme://domain:port/path?query_string#fragment_id
```

Where:
* *scheme* - defines how a resource will be obtained. Examples include http, https, ftp, and file. Although schemes are case-insensitive, the canonical form is lowercase.
* *domain* - can be a domain name or a literal numeric IP address. An IPv6 address should be enclosed in *[]*. Case-insensitive as DNS ignores case.
* *port* - decimal port number. If omitted, the default for the scheme is used. This is port 80 for http, and port 443 for https.
* *path* - used to specify or find the resource requested. Case-sensitive although many servers may treat it as case-insensitive.
* *query string* - contains data to be passed to the server. These can be name/value pairs separated by ampersands, e.g. *?first_name=John&last_name=Smith*.
* *fragment identifier* - if present, specifies a position within the overall resource or document. The browser will scroll to the display the element with the specified identifier (id attribute).