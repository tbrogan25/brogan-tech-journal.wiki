# OSQuery

## What is it?

OSQuery is an endpoint agent used for universal system analysis and security monitoring by writing SQL queries across all operating systems. SQL tables are used to represent fields such as running processes, network connections, browser plugins, and hardware events. Utilizing SQL to manage network infrastructure makes OSQuery more accessible than other solutions, as SQL is a commonly-used language for database use. It is also cross-platform meaning it can be used on popular operating systems like Windows, macOS, Ubuntu, CentOS, and more.

The ```osqueryd``` daemon/service allows system queries to be scheduled across the entire infrastructure and then organizes those queries with their corresponding logs. On the other hand, the ```osqueryi``` interactive console provides a SQL interface to manually experiment with queries.

Ultimately, OSQuery is an efficient and friendly endpoint agent that will aid in effective security monitoring for diverse infrastructures.

## OSQuery CentOS 7 Installation on web01

Install OSQuery with ``curl`` and ``yum``:

```
curl -L https://pkg.osquery.io/rpm/GPG | tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
yum install yum-utils
yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
yum-config-manager --enable osquery-s3-rpm-repo
yum install osquery
```

Provide a test configuration file in ``/etc/osquery/osquery.conf`` to make system queries:

``cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery/osquery.conf``

Enable and start the ``osqueryd`` service:

``
systemctl enable osqueryd
systemctl start osqueryd
``

## Demonstrate OSQuery Features

### osqueryi

The aforementioned ```osqueryi``` interactive shell allows the user to directly query system processes and configurations with SQL queries. This system information is stored in pre-configured SQL tables and can be queried to retrieve the information within.

Launch ``osqueryi`` with:
* ``osqueryi``

List the existing OSQuery SQL tables with ``.tables``

![image](https://user-images.githubusercontent.com/89802481/223298925-8821d5a9-78c9-443c-8800-ae428a629109.png)

List all of the contents of a specific table with:

* ``.all [TABLE]``

Example: ``.all users``

![image](https://user-images.githubusercontent.com/89802481/223299017-21e0159f-53bd-4824-8f67-0cfe0882b8c5.png)

To send queries to a specific table, use the following syntax:

* ``select [FIELD,FIELD,FIELD] from [TABLE];``

![image](https://user-images.githubusercontent.com/89802481/223299247-4fcaf60e-d996-487c-8cb2-47448cc9f685.png)

### osqueryd 

Now, moving on to the bulk of what makes OSQuery, ``osqueryd`` is the system-monitoring service that will be actually issuing scheduled queries and organizing responses and logs. This daemon can execute a query schedule by reading its JSON configuration file located at ``/etc/osquery/osquery.conf``. All desired scheduled queries will be added to this file. 

The below screenshot is of my configuration file that is set to query for changes in basic system configuration every hour (3600 seconds), including hostname, CPU type, and amount of physical memory.

![image](https://user-images.githubusercontent.com/89802481/223302479-e3b66da4-d016-48c3-99e4-563b99adbef8.png)

Log results are stored in ``/var/log/osquery``

## OSQuery and Wazuh

Firstly, ensure that OSQuery is toggled on in the Wazuh Modules settings.

![image](https://user-images.githubusercontent.com/89802481/223303118-7e5f6f8f-9975-4dc2-82be-7604efe6863c.png)

Next, OSQuery needs to be configured for the specific Wazuh agents that we want to connect. We do this by configuring Wazuh groups, so I made a specific Wazuh agent group called "osquery" and added ``web0`` to it. 

![image](https://user-images.githubusercontent.com/89802481/223303960-1d41b7c7-edba-41be-bb37-7304184d3c2d.png)

Then I edit the ``agent.conf`` file and add code provided by [Wazuh](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/wodle-osquery.html).This code points is useful as it points to the path of the OSQuery configuration file and log directory on the agents. Note the ``log_path`` and ``config_path`` fields.

![image](https://user-images.githubusercontent.com/89802481/223305832-f23633fd-e0f8-43c2-9973-f74a68d30a18.png)

Despite this seemingly correct configuration according to Wazuh and OSQuery documentation, I could not get any events or query logs from web01 to appear in the Wazuh manager. Multiple retries provided nothing but the same error message. It can be seen in OSQuery Modules. Extensive online searching for the error message provided no solutions, however, it is clear that at least the agent and the Wazuh server can communicate with one another.

![image](https://user-images.githubusercontent.com/89802481/223306606-a9fe8da6-409a-41ea-8ec8-05f529578ae1.png)

## Pros & Cons

### Pros

* Excellent concise documentation provided by both OSQuery and Wazuh
  * OSQuery's purposes are a bit unclear without having someone to explain it as they would to a five year old, which is what the introductory documentation does
* Fairly easy to install and configure; plug-and-play
  * Install OSQuery and immediately be able to query your own system information and add simple ready-made configurations to your OSQuery configuration file
  * The syntax is easy to pick up despite any lack of experience with programming or OSQuery in the past
* Accessibility for all different types of systems; I enjoy how OSQuery can make databases for any type of system such as Linux, Windows, or macOS

### Cons

* Hard to navigate the online GUI, as I oftentimes found myself getting lost within the menus. There are very many
* Could not find online documentation about my error message! Despite me seemingly following all provided installation instructions and documentation command for command and click for click, I was unable to allow any agent logs or messages appear on the agent

Ultimately I believe that OSQuery is a great, well-rounded software that should be utilized more in network infrastructure. I would most definitely incorporate myself into my own environments if I could get it working and I intend to in the future.

----------------------------------------
