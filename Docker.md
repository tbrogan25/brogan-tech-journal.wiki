# Docker

## Summary

In this lab, I experimented with and configured Docker to host a WordPress site within a container and a mySQL database in another container.

## Configuring Ubuntu
To add a new user:
* ``adduser [username]``

You will be prompted to create the password with this command as well.

To give a user ``sudo`` access:
* ``usermod -aG sudo [username]``

To change an existing user's password:
* ``passwd [username]``

To set the hostname:
* Edit the ``/etc/hostname`` file

To set the domain suffix:
* Edit the ``/etc/resolv.conf`` file and add the ``domain [your.domain]`` line

![image](https://user-images.githubusercontent.com/89802481/217032694-8d5d7b34-430b-4ae7-bcb0-5eca6d8f1df9.png)

Then edit the ``/etc/hosts`` file and add a line with the following syntax:
* ``[IP address] [FQDN] [hostname]``
which will allow the user to ping other machines on the domain without using their entire FQDN.

To disable ``root`` SSH access, set the ``PermitRootLogin`` field in the ``/etc/ssh/sshd_config`` file to ``no``. Then restart the service with:
* ``service ssh restart``

### Configuring Ubuntu Network
Ubuntu 17.10 and later uses ``Netplan``, a network-configuration utility for Linux that creates a YAML description of network interfaces and configurations. It reads configuration from the ``/etc/netplan/*.yaml`` files. In this lab, the default file in the ``/etc/netplan`` directory is ``00-installer-config.yaml`` and I want to configure a static IP.

To determine the name of the Ethernet interface I want to configure:
* ``ip link``

![image](https://user-images.githubusercontent.com/89802481/217028189-e06bec16-b5ec-439f-a924-b6e032355495.png)

Under the device's network type (in this case, ``ethernets``), I can specify the network interfaces I want to configure. And because I am setting a static IP, I want to set ```dhcp: true``` to ``dhcp4: no``. Then, still under our desired interface, I can add an ``addresses`` field, ``gateway4`` field, and a ``nameservers`` field to configure.

![image](https://user-images.githubusercontent.com/89802481/217029971-9452615d-f883-4966-a480-878eb545abcd.png)

Use the ``netplan apply`` command to solidify any changes. I can view the Ethernet adapter configurations with ``netplan get ethernets``.

## Installing Docker

Docker is an application that simplifies the process of managing application processes in containers. Containers can run applications in resource-isolated processes. They’re similar to virtual machines, but containers are more portable, more resource-friendly, and more dependent on the host operating system.

Instead of using the default Ubuntu repository and risk downloading an older version of Docker, I connected to the official Docker repository to get the latest version. To do that, I need to add a new package source, add the GPG key from Docker to ensure a valid download, and then install the package.

Run the following commands to add the Docker repository to our system:
* ``sudo apt update``
* ``sudo apt install apt-transport-https ca-certificates curl software-properties-common``
* ``curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -``
* ``sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"``

To check if I am about to install from the Docker repo:
* ``apt-cache policy docker-ce``

![image](https://user-images.githubusercontent.com/89802481/217040523-2f625e50-0d63-44d6-b75d-53bfb904331b.png)

Notice that docker-ce is *not* installed, however the candidate for installation is from the right place.

Install Docker with:
* ``sudo apt install docker-ce``

![image](https://user-images.githubusercontent.com/89802481/217148004-dd3b62d7-1e6f-4e18-903f-87cd22a7507b.png)

Because no users can access Docker or use the ``docker`` command without being in the ``docker`` group, I need to add my named admin user to this group.
* ``usermod -aG docker [user]``

![image](https://user-images.githubusercontent.com/89802481/217148842-81cefb87-7af4-4122-a484-5806e6ea3c93.png)

### Docker Compose

For applications depending on several services, orchestrating all the containers to start up, communicate, and shut down together can quickly become unwieldy. Docker Compose is a tool that allows you to run multi-container application environments based on definitions set in a YAML file.

Install Docker Compose, set the correct permissions, and verify the installations with the following commands:
* ``sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose``
* ``docker-compose --version``

![image](https://user-images.githubusercontent.com/89802481/217151901-409e8a8d-0f4b-496c-b723-ade916970a81.png)

Use the following command to view currently installed container images:
* ``docker images``

![image](https://user-images.githubusercontent.com/89802481/217153053-79223232-b92d-418f-ac79-3de781deb828.png)

Docker, because it uses containers, shares the main host OS's kernel. On the other hand, virtualization utilizes different kernels. Packet forwarding is configured between Docker containers and the host OS, meaning that traffic sent to a specific port on the host OS will be sent to port 50000/tcp where the container is listening. This initial port needs to be added to the firewall.

The ``docker ps`` command lists open containers.

![image](https://user-images.githubusercontent.com/89802481/217332771-a2c600dd-5546-4b54-8e71-4c624f81dad2.png)

## Wordpress in Docker Container

I can use Docker Compose to easily run WordPress in an isolated environment built with Docker containers. First I need to create an empty directory where a ``.yml`` file will be stored and edited to start the Wordpress blog. 

After creating a new directory, paste the following into the newly-created ``docker-compose.yml`` file:

```
services:
  db:
    # We use a mariadb image which supports both amd64 & arm64 architecture
    image: mariadb:10.6.4-focal
    # If you really want to use MySQL, uncomment the following line
    #image: mysql:8.0.27
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    volumes:
      - wp_data:/var/www/html
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:
  wp_data:
```

Next run ``docker-compose up -d`` to pull the necessary images and start the containers.

![image](https://user-images.githubusercontent.com/89802481/217336673-b59802f4-dd73-45e4-aed1-9afef96fe1d1.png)

Then access the WordPress installation on the browser via port 80. Note that this might take a few minutes to initialize. Quickly configure your account and a web page.

![image](https://user-images.githubusercontent.com/89802481/218283266-b91e29c8-651b-4dbc-8e47-37d3f374bb25.png)











