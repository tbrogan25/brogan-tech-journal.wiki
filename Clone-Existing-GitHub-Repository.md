.ssh in home dir on linux
copy id_rsa.pub and put into Github ssh key settings
change perms to 700 .ssh or 600 id_rsa
git clone [ssh github link]

git add .
git commit -m "description"
git push