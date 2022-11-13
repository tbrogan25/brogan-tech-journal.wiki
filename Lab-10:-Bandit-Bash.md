## Level 0
* Basic Linux Commands: https://man7.org/linux/man-pages/man1/intro.1.html
* Log-in via ssh: ```ssh [username]@[hostname] -p [port #]```

## Level 1
* Working with '-' Files: https://www.webservertalk.com/dashed-filename#:~:text=In%20some%20cases%2C%20you%20may,starts%20with%20a%20dash%20(%2D).
* View file that's named or begins with '-': 
  * ```cat < -```

## Level 2
* View file with spaces in name:
  * ```cat '[filename]'```

## Level 3
* View hidden files:
  * ```ls -a```
  * ```cat .[filename]```

## Level 4
* Trial and error can be done. But we can analyze the file types of each file and find the only ASCII file 
  * Finds file type of directory contents: ```file *```
  * https://medium.com/secttp/overthewire-bandit-level-4-f805c9dd6f4b

## Level 5
* Find file of a specific size: 
  * ```find -size [size in bytes]c```
  * https://man7.org/linux/man-pages/man1/find.1.html

## Level 6
* Find file owned by specific user and group:
  * ```find user -[username] group -[groupname]```

## Level 7
* Find keyword in a line: 
  * ```grep [keyword] [file]```

## Level 8
* To sort in order: ```sort [filename]```
* To remove all repeating lines: ```uniq -u [filename]```
* To find the only line of text in a file that occurs once:
  * ```cat [filename] | sort | uniq -u```
  * https://man7.org/linux/man-pages/man1/uniq.1.html

## Level 9
* To print only the printable sequences of characters in a file: 
  * ```strings [filename]```

## Level 10
* ["Base64 is an encoding algorithm that allows you to transform any characters into an alphabet which consists of Latin letters, digits, plus, and slash. Thanks to it, you can convert Chinese characters, emoji, and even images into a “readable” string, which can be saved or transferred anywhere."](https://base64.guru/learn/what-is-base64)
* To decode base64 text:
  * ```base64 -d```

## Level 11
* To translate or substitute specific characters or ranges of characters to other types of characters/ranges:
  * ```tr '[chars to be translated]' '[chars to be translated to]' < [filename]```
* Substitutes the upper- and lowercase letters of the alphabet to the specified ranges:
  * ```tr 'A-Za-z' 'N-ZA-Mn-za-m' < [filename]'```

## Level 12
* Hexdump needs to be undone, then that file needs to be decompressed.
* Hexdump reverse: ```xxd -r [filename]```
* Then to see what type of compression system was used, use the ```file``` command. 
  * According to that specific compression system, use the corresponding commands to decompress it. Then redo the cycle, decompressing until you see ASCII text
* gzip: decompress .gz file w/ ```gzip -d [filename].gz``` 
* bzip2: decompress .bz2 file w/ ```bzip2 -d [filename].bz2```
* tar: decompress .tar file w/ ```tar -xf [filename].tar```

## Level 13
* Connecting to SSH client from SSH host with a private key
  * ```ssh -i [file w/ private key] [hostname]```

## Level 14
* Feed input to a server to see what it responds with:
  * ```echo ["text/commands you wish to see a response to"] | nc [server name] [port]```

## Level 15
* Use SSL encryption to connect to a remote host:
  * ```openssl s_client -connect [hostname]:[port #]```
  * ```openssl s_client -connect localhost:30001```
  * Then input password of the remote host for an encrypted connection

## Level 16
* ```nmap -p 31000-32000 localhost```
* ```nmap -sV --version-intensity 1 -p 31046,31518,31691,31790,31960 localhost```
* ```openssl s_client -connect localhost:31790``` 
* Use tmp directory to create a new dir + file of key. Cannot in home directory or from Windows machine
* File permissions need to be protected. Not accessible by others. 400
* ssh -i /tmp/key/bandit16_key [user]@[hostname] -p [port]

## Level 17
* Find difference between two files:
  * ```diff --normal [file] [file]```
  * Find output related to passwords.new; output line corresponds to order files were specified

## Level 18
* Execute command on remote host during ssh connection:
  * ```ssh [host] [port] [command]```

## Level 19
* Execute command as another user with their respective file permissions:
  * ```./bandit20-do cat /etc/bandit_pass/bandit20```

## Level 20
* Have ```nc``` listen on a port:
  * ```nc -lv 9999```
* On other CLI, use ```./suconnect 9999``` to connect to a port and read password
* On nc CLI, input password
* Then sends password to other CLI for 21

