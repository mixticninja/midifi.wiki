# # Welcome to the midifi wiki!

## ## Install  : 
 You need java in system path. Unzip midifi.zip in a separate folder, you should have a midifi.jar extracted.
 Set permissions on the .jar file to executable if necessary.

## ## Setup :
 Win10 : Execute the provided setup.bat ( or from command line : `java -jar ./midifi.jar setup` )  : it will allow the choice for a default (Loopmidi is one choice) virtual midi cable .exe  to launch before starting the server : you should setup the path to .exe file needed.

NB : whatever virtual midi cable app you use,even if you don't setup to run automatically, be sure to start it before running the midifi.jar server.

Server Port : the graphic setup also allow to change the server listening TCP port ( default is 4444), this change can be useful to accommodate with your firewall configuration.

## ## Run :
 Find the midifi.jar and double-clic it to run the app, use the provided run scripts or run cmd : `java -jar midifi.jar`.

System tray icon is gray when waiting for the first connection.
 Choose "info" from the tray menu to see the listened IP address for client connection.
 If the tray info is not available, run from shell window or the provided run scripts will display IP in the console window.
 Have fun  : when client connected tray icon is orange.
 Choose "close" to kill the server.

## ## Play :
You can try my 2 android apps to play and control with it
http://www.sevenpad-music-app.top
https://sites.google.com/view/wimidi
Have fun, music is our best friend !


 