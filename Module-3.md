## HTTP Headers
An HTTP HEAD packet retrieves solely a response code and HTTP headers from a document or resource, not the document itself. This allows a browser to see if a given resource exists.

To send an HTTP HEAD packet to a web server and view the response, one can use:
* ```curl -I [URI]```