## HTTP Headers
An HTTP HEAD packet retrieves solely a response code and HTTP headers from a document or resource, not the document itself. This allows a browser to see if a given resource exists.

To send an HTTP HEAD packet to a web server and view the response, one can use:
* ```curl -I [URI]```

## Telnet, NC, CURL, and HTTP
### Telnet
```telnet``` is used to communicate with another host using the TELNET protocol. The syntax is as follows:

* ```telnet [host] [port]```

Then the user can type commands line-by-line, pressing ```Enter``` once to reach the next line and pressing ```Enter``` twice to send the command. Then the output is displayed.

![image](https://user-images.githubusercontent.com/89802481/215366257-775cfcc9-50c8-4e87-a658-d895ca13e891.png)

Without the "Host" request field, this request will not work.

### NC
```nc```, or netcat, can be used to listen on a specific port of a given resource, send user input to the resource, and output the results. 

To listen on port 80 of my web server, I can use:
* ```nc 127.0.0.1 80```

Now ```nc``` prompts me to enter more lines of code. Pressing the ```Enter``` key will cause the command to be sent to the resource and its response will be outputted. If you wish to send a multi-line command without using quotes and new-line commands (```\n```), simply use the ```-C``` option when writing the ```nc``` command. This will allow you to use the ```Enter``` key to write the next line and not actually send the command. To send the command, you will have to hit the ```Enter``` key twice.

For example:

```nc -C 127.0.0.1 80``` 

allows the following input:

```
GET /index.html HTTP/1.1
Host: 127.0.0.1
```

![image](https://user-images.githubusercontent.com/89802481/215365501-06819afe-7eab-4691-8d27-a8ee07e9315c.png)

### CURL

```curl``` can be used to retrieve and send data to and from a server. To see the HTTP GET header that is sent to the server upon retrieving a resource, use ```-v``` for verbose mode. Unlike ```nc```, ```curl``` cannot send user-written strings and commands to the server.

```curl -v 127.0.0.1:80```

![image](https://user-images.githubusercontent.com/89802481/215365660-661cbef0-7989-42d8-9c89-d17ae6d63585.png)

