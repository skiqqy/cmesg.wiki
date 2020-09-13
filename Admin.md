# What is the Admin

For cmesg, the Admin is a __single__ user, who interacts directly with the server, on a seperate port, allowing privileged instructions, that often interact directly with the server. In ways such as, adjusting memory usage, force freeing memory, expanding server size etc, as well as kicking users etc. This is only a small selection of what the Admin can do, please note this Admin is different from the "Group Admin" that will be introduced in later versions.

# Configuring

The Admin is configured through a simple config file, a template of this config file is created when the project is compiled with `$ make`.

Among the most basic fields (and by proxy, the most important) are, namely,

1. user
2. passw
3. port

Starting with the first field, the user, this is the username set that is required when logging in as an Admin. The second field, passw, is the password set for that username, this is required upon login. The final field, port, is the port the Admin will run on. It is important to note that the admin runs on its own thread, and has a dedicated port.

# Logging in

An example of logging in on a server running on `localhost`, on port `8200`, with user = admin, password = admin,

````
$ nc localhost 8200
Login: admin <enter>
Password: admin <enter>
Enter Command: help
````
The above example shows how to login, as well as the command help, which will list all available commands.