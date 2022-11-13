## Level 0
* Basic Linux Commands: https://man7.org/linux/man-pages/man1/intro.1.html
* GOAL: LOG-IN VIA SSH. README FILE
* Log-in via ssh: ```ssh [username]@[hostname] -p [port #]```

## Level 1
* Working with '-' Files: https://www.webservertalk.com/dashed-filename#:~:text=In%20some%20cases%2C%20you%20may,starts%20with%20a%20dash%20(%2D).
* GOAL: READ FILE IN HOME DIRECTORY
* View file that's named or begins with '-': 
  * ```cat < -```

## Level 2
* GOAL: READ FILE IN HOME DIRECTORY
* View file with spaces in name:
  * ```cat '[filename]'```

## Level 3
* GOAL: READ HIDDEN FILE IN INHERE DIRECTORY
* View hidden files:
  * ```ls -a```
  * ```cat .[filename]```

## Level 4
* GOAL: READ ONLY HUMAN READABLE FILE FOR PASS
* Trial and error can be done. But we can analyze the file types of each file and find the only ASCII file 
  * Finds file type of directory contents: ```file ./*```
  * https://medium.com/secttp/overthewire-bandit-level-4-f805c9dd6f4b

## Level 5
* GOAL: READ FILE THAT 
human-readable
1033 bytes in size
not executable
* Find file of a specific size: 
  * ```find -size [size in bytes]c```
  * https://man7.org/linux/man-pages/man1/find.1.html

## Level 6
* Password: P4L4vucdmLnm8I7Vl7jG1ApGSfjYKqJU
* The password for the next level is stored somewhere on the server and has all of the following properties:

  * owned by user bandit7
  * owned by group bandit6
  * 33 bytes in size
* Find file owned by specific user and group:
  * ```cd /```
  * ```find user -[username] group -[groupname]```

## Level 7
z7WtoNQU2XfjmMtWA8u5rN4vzqu4v99S
* The password for the next level is stored in the file data.txt next to the word millionth
* Find keyword in a line: 
  * ```grep [keyword] [file]```

## Level 8
TESKZC0XvTetK0S9xNwm25STk5iWrBvP
* The password for the next level is stored in the file data.txt and is the only line of text that occurs only once
* To sort in order: ```sort [filename]```
* To print only unique lines/remove duplicates. MUST be in order, hence before command: ```uniq -u [filename]```
* To find the only line of text in a file that occurs once:
  * ```cat [filename] | sort | uniq -u```
  * https://man7.org/linux/man-pages/man1/uniq.1.html

## Level 9
EN632PlfYiZbn3PhVK3XOGSlNInNE00t
* The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.
* To print only the printable sequences of characters in a file: 
  * ```strings [filename] | grep ==```

## Level 10
G7w8LIi6J3kTb8A7j9LgrywtEUlyyp6s
* The password for the next level is stored in the file data.txt, which contains base64 encoded data
* ["Base64 is an encoding algorithm that allows you to transform any characters into an alphabet which consists of Latin letters, digits, plus, and slash. Thanks to it, you can convert Chinese characters, emoji, and even images into a “readable” string, which can be saved or transferred anywhere."](https://base64.guru/learn/what-is-base64)
* To decode base64 text:
  * ```base64 -d```exi

## Level 11
6zPeziLdR2RKNdNYFNb6nVCKzphlXHBM
* The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions
* To translate or substitute specific characters or ranges of characters to other types of characters/ranges:
  * ```tr '[chars to be translated]' '[chars to be translated to]' < [filename]```
* Substitutes the upper- and lowercase letters of the alphabet to the specified ranges:
  * ```tr 'A-Za-z' 'N-ZA-Mn-za-m' < [filename]'```

## Level 12
JVNBBFSmZwKKOP0XbFXOoW8chDz5yVRv
* The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work using mkdir. For example: mkdir /tmp/myname123. Then copy the datafile using cp, and rename it using mv
* Hexdump needs to be undone, then that file needs to be decompressed.
* Hexdump reverse: ```xxd -r [filename] [file to be dumped to]```
* Then to see what type of compression system was used, use the ```file``` command. 
  * According to that specific compression system, use the corresponding commands to decompress it. Then redo the cycle, decompressing until you see ASCII text
* gzip: decompress .gz file w/ ```gzip -d [filename].gz``` 
* bzip2: decompress .bz2 file w/ ```bzip2 -d [filename].bz2```
* tar: decompress .tar file w/ ```tar -xf [filename].tar```

## Level 13
* The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14. For this level, you don’t get the next password, but you get a private SSH key that can be used to log into the next level.
* Connecting to SSH client from SSH host with a private key
  * ```ssh -i [file w/ private key] [hostname]```

## Level 14
* The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.
* Feed input to a server to see what it responds with:
  * ```echo ["text/commands you wish to see a response to"] | nc [server name] [port]```

## Level 15
* The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL encryption.
* Use SSL encryption to connect to a remote host:
  * ```openssl s_client -connect [hostname]:[port #]```
  * ```openssl s_client -connect localhost:30001```
  * Then input password of the remote host for an encrypted connection

## Level 16
* The credentials for the next level can be retrieved by submitting the password of the current level to a port on localhost in the range 31000 to 32000. First find out which of these ports have a server listening on them. Then find out which of those speak SSL and which don’t. There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.
* ```nmap -p 31000-32000 localhost```
* ```nmap -sV --version-intensity 1 -p 31046,31518,31691,31790,31960 localhost```
  * -sV for version detection, that probes ports for common services at lowest intensity. Broadest range and common, higher == more specific
* ```openssl s_client -connect localhost:31790``` 
* Use tmp directory to create a new dir + file of key. Cannot in home directory or from Windows machine
* File permissions need to be protected. Not accessible by others. 400
* ssh -i /tmp/key/bandit16_key [user]@[hostname] -p [port]

## Level 17
* There are 2 files in the homedirectory: passwords.old and passwords.new. The password for the next level is in passwords.new and is the only line that has been changed between passwords.old and passwords.new
* Find difference between two files:
  * ```diff --normal [file] [file]```
  * Find output related to passwords.new; output line corresponds to order files were specified

## Level 18
* The password for the next level is stored in a file readme in the homedirectory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.
* Execute command on remote host during ssh connection:
  * ```ssh [host] [port] [command]```

## Level 19
* To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.
* Execute command as another user with their respective file permissions:
  * ```./bandit20-do cat /etc/bandit_pass/bandit20```

## Level 20
* There is a setuid binary in the homedirectory that does the following: it makes a connection to localhost on the port you specify as a commandline argument. It then reads a line of text from the connection and compares it to the password in the previous level (bandit20). If the password is correct, it will transmit the password for the next level (bandit21).
* Have ```nc``` listen on a port:
  * ```nc -lv 9999```
  * Listen instead on a port instead of initiate connection. V for verbose
* On other CLI, use ```./suconnect 9999``` to connect to a port and read password
* On nc CLI, input password
* Then sends password to other CLI for 21

