0.8.x:

Errata: A small bug is noted: an empty /boot/config/interfaces/ will not generate a network config.
Rename the folder to something else if you want generation of xenbr0 to occur automatically.
The 0.8.0 USB image had an empty /boot/config/interfaces/ and I'll copy this errata there too.


NetworkManager is installed but disabled. Enable it if you need wifi.

The browser is pointed at http://10.0.1.253:5000 by default and needs to be changed.