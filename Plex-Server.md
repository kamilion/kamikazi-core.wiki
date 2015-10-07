Here's a sample of what you can use kamikazi for!

To create a VM to be used a PLEX media server, we'll start with an ubuntu-server 14.04.3 base image.

Head to [http://www.osboxes.org/ubuntu/](http://www.osboxes.org/ubuntu/) and grab the [64bit Ubuntu 14.04.3 Trusty Tahr virtualbox image](http://superb-dca2.dl.sourceforge.net/project/osboxes/vms/vbox/Ubuntu/14.04/14.04.3/Ubuntu_14.04.3-64bit.7z).

Unpack the downloaded image with 
```bash
7z e Ubuntu_14.04.3-64bit.7z
```

Convert the image from Virtualbox VDI format to a raw disk image.
```bash
qemu-img convert -f vdi -O raw "Ubuntu 14.04.3 (64bit).vdi" ubuntu-14.04.3-64bit.img
```

Resize the image to a suitable size.
```bash
qemu-img resize ubuntu-14.04.3-64bit.img 10G
```

Mount the image.
```bash
udisksctl loop-setup --file ubuntu-14.04.3-64bit.img
mount /dev/loop1p1 /mnt
nano /mnt/boot/grub/grub.cfg
```
Hold ctrl and press \ to enter replace mode.
Search for: "hd0," replace with "xen/xvda," and say A for all, and 18 occurrences should be replaced.
Save the file and exit with Ctrl-X.

Unmount the image.
```bash
umount /mnt
udisksctl loop-delete -b /dev/loop1
```

Create a new xen configuration file in the same directory as the disk image.
Make sure you get the full path to the disk image right!

```
name = "plex"
vcpus = 4
memory = 4096
maxmem = 4096
on_reboot = 'restart'
on_crash = 'restart'
kernel = "/usr/lib/xen-4.5/boot/grub-x86_64-xen.bin"
vif = [ 'mac=02:00:02:00:00:20' ]
disk = [ '/srv/vms/active/test/ubuntu-14.04.3-64bit.img,,xvda' ]
```

This configuration's a little excessive, dedicating 4 CPUs and 4GB of memory to the plex VM.

