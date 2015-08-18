**Something to note: multiplayer is a new feature, and still contains a good deal of bugs. You're very likely to encounter them. If that happens, please report it if it hasn't been reported already, and please say if the bug only occurs on multiplayer games.**

OpenRCT2 now has initial support for co-op multiplayer. You can use or test it by clicking the "Multiplayer" button in the Main Title. ~~Using it requires use of the command line. You should open a command line window and navigate to the directory where OpenRCT2.exe is located. Alternatively, you could modify your shortcut (provided it's not a shortcut to the OpenRCT.net launcher).~~

## Starting the server
To start the built-in server, click "Multiplayer" from the Main Title of OpenRCT2, and then select "Start Server". Specify the save that you want to host in the "Load Save" window to finish the start.

You can also specify a port on which OpenRCT2 should listen for clients, This could be any port, provided it's not in use. Usually higher port numbers cause fewer problems. Also, make sure your firewall accepts connections on that port. If you're behind a router and want to allow clients to your server, set up port forwarding in your router.

To start to server with port 22050, you have to launch OpenRCT2 in a command prompt window as follow (replace with another value if you wish):

```openrct2.exe --port 22050```

## Starting the client
To connect a server, click "Multiplayer" from the Main Title of OpenRCT2, and then select the server. If the server isn't on the list, click "New Server", and enter the IP/hostname of the server. After that, click on the entry to connect the server.

To connect a server with the IP address 192.168.1.102 and listening on port 22050 in command prompt, type the following command (replace with the actual values of the server you want to connect to):

```openrct2.exe --server 192.168.1.102 --port 22050```