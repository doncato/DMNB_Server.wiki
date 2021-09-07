# Info
The Server can respond to a Request in different ways, this is a complete list of Responses of the Server:

# Responses
* 200 - OK: Indicates the Request was accepted by the server, and appropriate actions have been taken.
* 304 - Not Modified: Indicates the Request was accepted, but no actions are necessary as nothing new has been reported (e.g. when Signal 2 is sent although unavailability is already assumed)
* 400 - Bad Request: The Request could not be understood by the server.
* 401 - Unauthorized: Either the auth-id was not provided, not eligible or could not be read
* 404 - Not Found: The Request pointed to a resource that is not existent (this is also sent when an invalid Notification Type is sent)
* 409 - Conflict: Indicates the sent request is conflicting with the server state
* 500 - Internal Server Error: Something bad happened on the Server Side, the Request is possibly unhandled
* 503 - Service Unavailable: The Server is not available at the moment.