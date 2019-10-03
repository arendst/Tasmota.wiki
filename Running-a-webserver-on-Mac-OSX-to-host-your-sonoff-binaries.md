Mac OSX comes with a built in webserver, although it's not running by default. Starting the webserver can be done by running:

```bash
sudo apachectl start
```

You'll be asked for your users' password, to start the server.

Opening [your localhost](http://localhost) will show you 'it works!', which will tell you that much - it works.

You'll find the folder to put your files in under

```bash
/Library/WebServer/Documents
```

Feel free to create a folder here if you want it to.

While flashing use your local IP address ([you can figure that out here](https://www.whatismybrowser.com/detect/what-is-my-local-ip-address)) instead. E.g.:

```bash
http://192.168.1.123/sonoff-basic.bin
```

Stopping the server when done flashing is just as easy;
```bash
sudo apachectl stop
```

_note: MAMP seems to be not delivering the results as expected!_