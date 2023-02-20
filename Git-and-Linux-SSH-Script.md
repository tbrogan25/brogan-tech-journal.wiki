# Git and Linux SSH Script

## Summary

In this lab, I cloned my GitHub repository to both web01 and docker01, committing various pushes on both and pulling the results to the respective machine. I then accessed docker01 from web01 using SSH keys.

## Getting Acquainted with Git

Install Git on docker01 (Ubuntu) with:

* ``sudo apt install git -y``

Clone my GitHub Wiki repository, then move existing local directories into the new local GitHub repo:

* ``git clone https://github.com/tbrogan25/brogan-tech-journal``

![image](https://user-images.githubusercontent.com/89802481/218503625-e46efdc2-3ae7-41ba-a24b-6d91e999f2da.png)

Crucial Git commands to add local data to remote repository:
```
git add [filename(s)]
git push [filename(s)]
git status
git push
```

Recover deleted files in local Git repository:

* ``git checkout [filename]``

![image](https://user-images.githubusercontent.com/89802481/218513616-113647a8-507c-4c31-8aa6-45c24e39e316.png)



## Hardening SSH

I created an RSA keypair on web01 and added the public key (id_rsa.pub) to my GitHub repository, meaning that docker01 could also access this public key when pulling the GitHub repo.

![image](https://user-images.githubusercontent.com/89802481/218521068-2081b097-0d53-4693-80ec-9ec277b33459.png)

I then created a Bash script on docker01 that creates a specified passwordless user which could only be logged in to via a corresponding RSA private key. Once such a user was created using this script, I could access the user account on docker01 from web01 without entering a password. This is because web01 had access to both the public and corresponding private SSH keys while docker01 could only access the public key, creating an authenticated encryption tunnel. Web01 could log into the docker01 user account as it had the private key that was needed for authentication. 

Because web01 created the key pair, any host that has access to the public key could encrypt data with it but could only decrypt with the corresponding private key. This provides authentication for communication; if data encrypted with a public key is decrypted, then the recipient will surely have the private key. 














