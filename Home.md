Welcome to the Frontier-Map wiki!

# FAQ:

**How do i start a server group?**

Edit your GameSetup.csv to name your network, select your grid ID, passkey and update speed. If you run updatemap without this file it will create a sample.

Example:   darkzone,550,reallysecretcodeword,5

Once this is done run updatemap with /register as the command line option.

Example: updatemap.exe /register

or

perl updatemap.pl /register


***

**How goes grid ID work?**

Imagine a 10x10x10 cube.    The upper top left corner is 1,  the upper top right corner is 10,  the bottom nearest right corner is 1000 etc.  550 is near the middle somewhere.   If in doubt set this to 0 and it will attempt to automatically work out the next available gridID.


***

**How do i install this?**

updatemap goes into the storage folder of your game map; you run this (as administrator level as it needs to access port 80 outbound and have access to the storage folder)

you need to be running the "phoenixx game state" mod on your game server or any mod including the map export to csv on save facility (which may eventually include the gateway lobby and / or frontier economy mod)

If you are running a custom server instead of adding to my central server you may also need the files from the webserver folder on your own server and configure the optional cgi link in your gamesetup.csv
