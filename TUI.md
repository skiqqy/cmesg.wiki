# Connecting

It is recommended to use ncat for the tui mode, cmesg will not have a 'dedicated' tui client at this stage, but does support a simple chat mode when  using ncat, an example of connecting to a chat server on localhost using port 8199 is shown,

````
$ nc localhost 8199
Enter Username: <username> <enter>
Enter Age: <age> <enter>
Type: <type your message and hit enter>
````
Your message will then be sent to all other connected users, and their messages will be sent back.