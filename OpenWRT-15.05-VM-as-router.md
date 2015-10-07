# HOWTO: OPENWRT Routing
Here's a quick and dirty on getting OpenWRT routing for your kamikazi cluster.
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

We'll assume you've gotten started with a USB image booting kamikazi 15.10.  
I also assume you're either using the local desktop interface or connecting via x2go.  
All of this is going to be done from a root terminal, which can be opened from the desktop.  
If you're SSHing in, a keystore containing an ```authorized_keys``` file will need to be setup on the USB device, because password authentication over SSH is always disallowed from any external access.  


First step is having a datastore, [I like to use btrfs, so we'll use some functionality of it in this demo.](https://btrfs.wiki.kernel.org/index.php/Main_Page)  
If you're not using btrfs, just use ```mkdir``` instead of ```btrfs subvolume create```.
  
Create a new btrfs -- I won't prescribe how, short of mentioning you have  
your choice of ```gparted```, ```gnome-disks```, or the terminal with ```parted``` or ```cfdisk``` and ```mkfs.btrfs```.  

I made my btrfs on ```/dev/sdz10```.

Once you've created your btrfs, use the 'btrfs' tool to label it something descriptive.
```bash
btrfs filesystem label vmstore /dev/sdz10
```

The next time kamikazi is rebooted, the btrfs partition will be mounted under /mnt/btrfs by label.  
If you followed this example, you should get ```/mnt/btrfs/vmstore/```  
otherwise you'll have to alter these instructions to suit your mount point.

Once it's back up and running and the kamikazi-boot script has mounted your partition,  
it's time to create some subvolumes.

```bash
cd /mnt/btrfs/vmstore
btrfs subvolume create vms
btrfs subvolume create templates
cd vms
btrfs subvolume create openwrt
```

Download the OpenWRT 15.05 xen kernel and rootfs from  
http://downloads.openwrt.org/chaos_calmer/15.05/x86/xen_domu/  

Here are the direct links we'll be using.  
```bash
wget http://downloads.openwrt.org/chaos_calmer/15.05/x86/xen_domu/openwrt-15.05-x86-xen_domu-vmlinuz  
wget http://downloads.openwrt.org/chaos_calmer/15.05/x86/xen_domu/openwrt-15.05-x86-xen_domu-rootfs-ext4.img.gz  
```  

Now, we'll extract the root filesystem image.
```bash
gunzip openwrt-15.05-x86-xen_domu-rootfs-ext4.img.gz
```
This should result in a ~50MB disk image.

Create a configuration file in the same directory with the contents:
```python
#!/usr/sbin/xl create
name = "openwrt"
vcpus = 4
memory = 1024
maxmem = 1024
vif = [ 'mac=02:00:02:00:00:62','mac=02:00:02:00:00:42,bridge=br0' ]
disk = [ '/mnt/btrfs/vmstore/vms/openwrt/openwrt-15.05-x86-xen_domu-combined-ext4.img,,xvda' ]
kernel = "/mnt/btrfs/vmstore/vms/openwrt/openwrt-15.05-x86-xen_domu-vmlinuz"
extra = "root=PARTUUID=82d11cbf-02 rootfstype=ext4 rootwait xencons=hvc console=tty0 console=hvc0,115200n8 noinitrd"
on_reboot = 'restart'
on_crash = 'restart'
```

Make sure you get your disk and kernel image paths right.  
You may need to remove the second ethernet adapter like this the first time you start it:
```python
vif = [ 'mac=02:00:02:00:00:62' ]
```

Here's a link to the xen documentation. We already default to openvswitch.  
http://wiki.xenproject.org/wiki/Xen_Networking#Open_vSwitch  
Also, [some valid random MAC addresses in the Xen OUI space probably wouldn't hurt](http://justynshull.com/macgen/macgen.php)  

Starting the vm is as easy as executing the config file.
Or, you can start it manually...
```bash
xl create openwrt-15.05.conf
```

Some example configuration files have been collected here:  
https://github.com/kamilion/kamikazi-core/tree/master/resources/wily/config/xenguests

Running VMs can be queried with: ```xl list```
and killed by name: ```xl shutdown openwrt``` or ```xl destroy openwrt```  
Get to the console with ```xl console openwrt``` after the VM has finished booting.

Press enter, and you should be greeted with the OpenWRT shell prompt.  
First thing you'll need to do is disable the default bridge by replacing it with eth0  
and setting the default static IP of the LAN interface to an IP of your choice, other than 192.168.1.1.  
```bash
uci show network
uci set network.lan.ifname='eth0'
uci set network.lan.ipaddr='10.0.1.254'
uci commit
reboot
```

Now, it's time to define an external bridge on kamikazi.  
Navigate to the USB configuration store:  
```bash
cd /isodevice/boot/config/
```
Create a directory/folder named interfaces if one doesn't already exist,  
and copy the current configuration inside.  

```bash
mkdir -p /isodevice/boot/config/interfaces/
cp /etc/network/interfaces.d/xenbr0 interfaces/xenbr0
cp /etc/network/interfaces.d/xenbr0 interfaces/br0
```

Here, we've copied the same configuration twice -- now we need to edit  
them both and **choose an network adapter to remove** _from xenbr0_ and  
add it to the br0 bridge. Do a search and replace inside the ```br0``` file and  
replace all occurrences of xenbr0 with br0, then remove all the ports  
except the one you've chosen ([I like em2, usually](https://github.com/kamilion/kamikazi-core/blob/master/resources/wily/mods/etc/network/interfaces.examples/br0))

```bash
cd interfaces
gedit xenbr0 br0
```

This part is really up to you, depending on the number and type of ethernet, vlan, and bond devices you need to use for your uplink.  

Check out our network interface examples directory for some more concrete configurations.  
https://github.com/kamilion/kamikazi-core/tree/master/resources/wily/mods/etc/network/interfaces.examples  

These are standard debian/ubuntu network interface definitions.  
You'll find more specific information in ```/usr/share/doc/openvswitch-switch/README.Debian.gz``` about the configuration stanzas.

It's normally a good idea to reboot (triggering the kamikazi init scripts) after messing around with physical disk configurations or physical network port-to-bridge assignments, but if you know how it works under the hood; feel free to skip the reboot.  