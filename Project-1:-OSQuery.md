# OSQuery

## What is it?

OSQuery is an endpoint agent used for universal system analysis and security monitoring by writing SQL queries across all operating systems. SQL tables are used to represent fields such as running processes, network connections, browser plugins, and hardware events. Utilizing SQL to manage network infrastructure makes OSQuery more accessible than other solutions, as SQL is a commonly-used language for database use. It is also cross-platform meaning it can be used on popular operating systems like Windows, macOS, Ubuntu, CentOS, and more.

The ```osqueryd``` daemon/service allows system queries to be scheduled across the entire infrastructure and then organizes those queries with their corresponding logs. On the other hand, the ```osqueryi``` interactive console provides a SQL interface to manually experiment with queries.

Ultimately, OSQuery is an efficient and friendly endpoint agent that will aid in effective security monitoring for diverse infrastructures.

## OSQuery Windows Installation

Navigate to the following page containing the OSQuery download links for various operating systems: 
* https://osquery.io/downloads/official/5.7.0

Then select the ```Download for Windows``` option which will download the ``osquery-5.7.0.msi`` file. 

![image](https://user-images.githubusercontent.com/89802481/220970703-9c36db95-4781-48c9-8360-bf517a842d39.png)

The downloaded file will appear in the bottom-left of the screen; select it to run the installer. Once the installer opens, accept the license agreement and "follow the yellow-brick road" for default options ("Next", "Install", "Finish", etc.)

![image](https://user-images.githubusercontent.com/89802481/220976860-e056bd3b-7f85-4344-9c22-24fc46bd565a.png)

![image](https://user-images.githubusercontent.com/89802481/220976944-36141011-12b6-4068-a943-75af9ce51972.png)

## Features

*Investigate and demonstrate some of the features of the OSQuery client application*

### osqueryi

The aforementioned ```osqueryi``` interactive shell allows the user to directly query system processes and configurations with SQL queries. This system information is stored in pre-configured SQL tables and can be queried to retrieve the information within.

Launch ``osqueryi`` with:
* ``& 'C:\Program Files\osquery\osqueryi.exe'``

List the existing OSQuery SQL tables with ``.tables``

![image](https://user-images.githubusercontent.com/89802481/220978623-0478d71f-1af0-4a04-8562-8802ee58509a.png).hel

List all of the contents of a specific table with:

* ``.all [TABLE]``

Example: ``.all users``

![image](https://user-images.githubusercontent.com/89802481/220979725-3abcbbe1-6de2-4e76-8c52-c3a32b8c1e04.png)

To send queries to a specific table, use the following syntax:

* ``select [FIELD,FIELD,FIELD] from [TABLE];``

![image](https://user-images.githubusercontent.com/89802481/220980090-cec3c651-681e-4c60-ac80-3e8dadff1148.png)

### osqueryd 

``osqueryd`` is the system-monitoring service that will be actually issuing scheduled queries and organizing responses and logs. This daemon can execute a query schedule by reading its JSON configuration file located at ``C:\Program Files\osquery\osquery.conf``. All desired scheduled queries will be added to this file. 

The below screenshot is of my configuration file that is set to query the aforementioned ``users`` table once every hour (3600 seconds).

![image](https://user-images.githubusercontent.com/89802481/220990051-00c2632d-024e-465f-af7f-668c6ecac062.png)

Log results are stored in ````







Change directory to C:\Program Files\osquery

``Start-Service osqueryd``





















## Integration with Wazuh: Documentation

*Figure out how to integrate OSQuery with Wazuh*

## Integration with Wazuh: In Action

*Develop an end to end demonstration that shows the triggering of an event that is picked up by OSQuery and how that event eventually makes it to Wazuh.*

## Pros & Cons

*Lastly, conclude by discussing any pros and cons of this tool and integration.*
