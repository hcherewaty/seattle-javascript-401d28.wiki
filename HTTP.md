# HTTP: Hypertrext Transfer Protocol

HTTP is an application layer protocol for communicating between distributed systems and that is also stateless.  The communication usually takes place over TCP/IP and is occurs through a request/response action pair.

## Request verbs
* GET:     The necessary information needed to **get** (locate and return) a given resource is contained within the URL.
* POST:    Usually carry a payload that specifies the data for the new resource.
* PUT:     Updates an existing resource, which may contain the updated payload for the resource.
* DELETE:  Deletes existing resource.

* `Put` and `Delete` are considered specialized verbs as they require are packaged via a `post` request, carrying the payload for their specific action:  create, update, or delete.

Some lesser known verbs:
* Head:    Similar to get, but without a message body.
* Trace:   Retrieves the hops that a request takes to and from the server.
* Options: For retrieving server capabilities.

## Types of responses
* 1xx:  Informational.
* 2xx:  Successful.
* 3xx:  Redirection.
* 4xx:  Client error.
* 5xx:  Server error.

**Request / Response Format  **

Request:   URL + verb
Response:  Status code + message body



