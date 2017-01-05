A cool URI is a URI that is clean, easy to remember, and *does not change*.

When developing a level three service, the URIs of associated resources are defined in the response from the server - i.e. the representation of the resource accessed by the client. This means that the number of URIs exposed to the client is minimal compared to a level two service. 

However, it's still important no matter what level of service you are developing to use URIs that are 'cool'. 

It's particularly important if you are developing a level two service, as the client must reference your URIs directly, and therefore it's vital that your URIs do not change, as this would break existing clients. Therefore, *the URI should be the driver for your API design*.