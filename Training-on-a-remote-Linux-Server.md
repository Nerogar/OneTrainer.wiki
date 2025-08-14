This assumes you have already installed OneTrainer in your home directory on the server. If not, adjust the
paths accordingly. Do not start the app on the server. If you’ve done everything right it will start up
automatically when you click Start Training in the client app. If you get a connection error, check the port of
your SSH server and make sure it’s the same in the client app.
The server instructions are for a Debian/Ubuntu based distro. Adjust commands to match your server.


Client
1. ssh-keygen (no passphrase)
2. Copy <your home directory>/.ssh/<filename>.pub to a disk


Server
1. Copy the file into /home/<username>/.ssh/
2. Rename the file "authorized_keys" (no extension)
3. chmod 700 /home/<userrname>/.ssh && chmod 600 /home/<username>/.ssh/authorized_keys
4. chown -R <usermame>:<username> /home/<username>/.ssh
5. sudo apt update
6. sudo apt install openssh-server
7. sudo systemctl start ssh
8. sudo systemctl enable ssh


OneTrainer Settings

<img width="808" height="465" alt="OTSettings" src="https://github.com/user-attachments/assets/0400b43d-f6f5-44a8-847b-ac11b301e506" />
