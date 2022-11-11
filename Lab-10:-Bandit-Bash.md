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
 


