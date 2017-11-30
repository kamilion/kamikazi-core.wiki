```
                Inside Kamikazi               |  
|-----------|  |----------------------------| | |------------|  
|  OpenWRT  |==|  External OpenVSwitch br0  |=|=|  internet  |  
|-----------|  |----------------------------| | |------------|  
      ==                                      |  Outside World
|-------------------------------|             |--------------- 
|  Internal OpenVSwitch xenbr0  |  
|-------------------------------|==========================...  
      ==              ==              ==              ==  
|------------|  |------------|  |------------|  |------------|  
|  Domain 0  |  |  Domain 1  |  |  Domain 2  |  |  Domain n  |  
|------------|  |------------|  |------------|  |------------|  
```

We'll assume you've gotten started with a USB image booting kamikazi 16.04.  
I also assume you're either using the local desktop interface or connecting via x2go.  
All of this is going to be done from a root terminal, which can be opened from the desktop.  
If you're SSHing in, a keystore containing an ```authorized_keys``` file will need to be setup on the USB device, because password authentication over SSH is always disallowed from any external access.  
The easiest way to get a root filemanager on the desktop, is by clicking the Disks icon on the desktop,  
selecting any mounted disk in the left pane, and clicking on the mounted filesystem path in the right pane.  
The first icon in the toolbar will be a ! inside of a tab icon, indicating the filemanager is in superuser mode.  

First step is having a datastore, and knowing where it's mounted.
If you look at the OpenWRT guide, we used a btrfs volume named 'big-storage' mounted at `/mnt/btrfs/big-storage/'

Starting the vm is as easy as executing the config file by doubleclicking it from a superuser filemanager.
Or, you can start it manually from a terminal or ssh...
```bash
xl create openwrt-15.05.conf
```
You may have to navigate to the directory beforehand, or provide the full path to the configuration file.

Some example configuration files have been collected here:  
https://github.com/kamilion/kamikazi-core/tree/master/resources/xenial/config/xenguests

Once you have the VM running, we'll have to get to it's console to configure it.

Running VMs can be queried with: ```xl list```
and killed by name: ```xl shutdown openwrt``` or ```xl destroy openwrt```  if the VM is named "openwrt".

Get to the console with ```xl console openwrt``` after the VM has finished booting.
