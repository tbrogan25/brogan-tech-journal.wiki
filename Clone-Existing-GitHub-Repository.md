## Cloning an Existing GitHub Repository
* **Ensure you are logged into the ```git``` user**
* If the ```.ssh``` directory does not exist: ```mkdir /home/timothy/.ssh```
* To generate an SSH key pair: ```ssh-keygen -t rsa```
* Access the ```.ssh``` directory within your user's home directory
* Copy the public SSH key (```id_rsa.pub```) and input it to GitHub SSH key settings
* Change permissions to 700 (rwx------) for the ```.ssh``` directory or 600 (rw-------) for the private SSH key (```id_rsa```)
* Input the following command to clone the existing repository:
  * ```git clone [SSH GitHub link]```

![image](https://user-images.githubusercontent.com/89802481/215356625-bb077a7a-ad02-4990-b3cf-f1e5415f78a6.png)


To synchronize changes from the CLI to the GUI:
* Add the changes to the staging area:
  * ```git add .```
* Commit the changes for pushing:
  * ```git commit -m "description"```
* Push the changes to the active/running configuration:
  * ```git push``` the changes 