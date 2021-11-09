* In this lab, I used multiple Windows commands to determine the geolocation of Champlain College's webserver.
* To do this, I used the following three commands in this order:
  * nslookup
  * ping
  * tracert
* The 'nslookup' command is used to provide the IP address (or addresses) of a site's webserver. In this lab, we found the IP address of 'champlain.edu' by inputting 'nslookup champlain.edu' into the command-line.
* When the command-line returns with an IP address from the previous command, we use the 'ping' command to ensure that we can connect to that IP. In this lab, we typed 'ping x.x.x.x' (replacing x.x.x.x with the given IP) to ensure connectivity.
* Lastly, with 'tracert', we can see a visual representation of where data moves when traveling from our personal IP to the site's IP. We typed 'tracert x.x.x.x' to see each stop along the way, providing us with details of the location of each stop. Such hints included "den", followed by "slc", then finally, "sea." We can take this to mean that data traveled from routers in Denver, Colorado, to Salt Lake City, Utah, then finally arriving in Seattle, Washington. 
