# Docker Project 


[Video Link](https://drive.google.com/file/d/1wT9HmirbDr4U8tYrFsp1EW4eM_lQKHmM/view?usp=share_link)

### Note:
My roommate was gaming (yelling) at the time of recording so I am muted. I explain everything through text

## Summary

In this project, I:
* Ceated a Docker container for an NGINX web server
* Used a bind mount to mount local HTML files to the NGINX container
* Created a custom NGINX image to contain my desired files within it so I could move the image along with the files
* Hosted an existing frontend React.js app in the NGINX container, then I configured it to be a reverse proxy so that the traffic destined for the NGINX web server will be forwarded to a backend service on another port.

## Creating the NGINX Container
An official Docker NGINX image exists and can be pulled from the remote Docker Hub. To start an NGINX server on port 8080 with the image, run:
* ``docker run -it --rm -d -p 8080:80 --name web nginx``

Now the NGINX test page should appear in the browser on port 8080. 

## Adding Custom HTML to NGINX
I will be creating a bind mount to mount a local directory containing my desired HTML files to the NGINX container. I first need to stop Docker container with:
* ``docker stop web``

Because NGINX refers to the ``/usr/share/nginx/html`` directory for files to be hosted, I need to mount existing local directories to this directory. In my home directory, I created another directory called ``site-content`` and added a custom ``index.html`` file within it.

![image](https://user-images.githubusercontent.com/89802481/218335622-04b71f20-8457-48a5-9db7-23ce5850fb6c.png)

Mount the ``site-content`` directory with:
* ``$ docker run -it --rm -d -p 8080:80 --name web -v ~/site-content:/usr/share/nginx/html nginx``

Now the custom index.html should appear on port 8080.

![image](https://user-images.githubusercontent.com/89802481/218335689-38841387-2473-451b-a166-d5ebcb8cbd59.png)

## Custom NGINX Image
As a more efficient alternative to the above bind mount, I can create a custom NGINX image where my custom HTML files will be hosted. This allows me to move the image along with my custom files to other locations really easily.

To customize a custom image, let's create a custom Docker file and add the following two lines:

```
FROM nginx:latest
COPY ./index.html /usr/share/nginx/html/index.html
```

![image](https://user-images.githubusercontent.com/89802481/218335919-3f62beb9-fdc1-4278-8b0d-d6ce092e82b9.png)

These commands pull the latest NGINX image and copies my existing index.html file to the NGINX directory. Then to officially build it, run:

* ``docker build -t webserver .``

![image](https://user-images.githubusercontent.com/89802481/218335950-37353cee-2a58-4eb2-a519-edf337ae4772.png)

With this new customized image, it can be run in a container using a similar command to the one used to run the first NGINX container:

* ``docker run -it --rm -d -p 8080:80 --name web webserver``

## Reverse Proxy

A reverse proxy server is used as a "middle-man" between clients on the Internet and a web server. In this example, a simple React.js app will act as a reverse proxy in front of the NGINX server and a backend Node.js API will interpret the data on port 8080.

First I cloned the GitHub repo to my local device to get the frontend and backend code along with the Docker Compose file. Once finished, a new directory called ``docker-nginx`` will appear, which contains the frontend and backend files along with the ``docker-compose.yml`` file. 

![image](https://user-images.githubusercontent.com/89802481/218336347-2b2b591e-86cb-44bc-a239-f766a31f9488.png)

![image](https://user-images.githubusercontent.com/89802481/218336530-11ca74bc-7d65-47e3-aaa2-66deae0a07bd.png)

Ensure you're in the ~/site-content/docker-nginx`` directory to start the new build:
* ``docker-compose up``

![image](https://user-images.githubusercontent.com/89802481/218336635-bb7dde67-43c6-4f70-a9a8-2c16a78e5bf5.png)

To test the frontend React.js app (remember, it's running on port 80), navigate to ``http://docker01-timothy`` in a web browser. I see the following:

![image](https://user-images.githubusercontent.com/89802481/218336707-36b96e3b-2c5d-4e1a-a1e0-0b8475ef76ac.png)

I can also see the backend service listening on port 8080 in the commandline:

![image](https://user-images.githubusercontent.com/89802481/218336860-3272f96d-e48d-45d5-8207-5119df7f14a8.png)

To test if it's working and can receive input, I will enter a test phrase into the frontend app:

![image](https://user-images.githubusercontent.com/89802481/218336912-472e3698-ea21-49ea-8b1e-ec2564db9201.png)

It does.

![image](https://user-images.githubusercontent.com/89802481/218336939-2688e577-76f9-4a3b-8e5f-cf5130b3f095.png)




