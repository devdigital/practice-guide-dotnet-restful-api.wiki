Each resource representation has a specific format known as a media type.

This is a standard identifier that indicates the type of data that the representation contains. It is composed of a *type*, and a *subtype* and zero or more optional parameters. Some popular media types include:

| Representation | Media Type       |
|----------------|------------------|
| HTML           | text/html        |
| JSON           | application/json |
| XML            | application/xml  |
| PNG            | image/png        |

All standard media types are documented in a [central repository](http://www.iana.org/assignments/media-types/media-types.xhtml) maintained by the Internet Assigned Numbers Authority.

The most popular media type used for web APIs is JSON because of the ubiquity of JavaScript and how easy JSON is to consume in JavaScript. The majority of devices are able to easily consume JSON, compared to XML which can be difficult to consume on mobile devices which don't have a rich XML stack.

#### Vendor-Specific Media Types

It's common to use the prefix *vnd* within a media type to indicate that the media type is vendor specific.