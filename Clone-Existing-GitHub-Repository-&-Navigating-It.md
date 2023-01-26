* https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-clone

* Make sure the ```.ssh``` directory is in your local home directory with id_rsa and id_rsa.pub in it.
* Copy the contents of id_rsa.pub into GitHub SSH key settings.
* ```chmod 700 .ssh```
* ```chmod 600 .ssh/id_rsa```
* Find your GitHub repo's SSH link and, in your local home dir,:
  * ```git clone git@github.com:tbrogan25/SYS-320.git```

Now there's a copy of your GitHub repo on your local machine.

To add changes you make in the local repo to the remote GitHub repo:
* ```git add .```
* ```git commit -m "[Describe action]"```
* ```git push```