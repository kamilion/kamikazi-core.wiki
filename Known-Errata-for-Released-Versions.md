0.8.x:
---
Errata: A small bug is noted: an empty /boot/config/interfaces/ will not generate a network config.  
  
Rename the folder to something else like interfaces.off if you want generation of xenbr0 to occur automatically.  
  
Once /etc/network/interfaces.d/xenbr0 is generated, you can copy it to /boot/config/interfaces/xenbr0 on the USB stick.
    
It's mounted as /isodevice/ when kamikazi is running.  

```bash
cp /etc/network/interfaces.d/xenbr0 /isodevice/boot/config/interfaces/xenbr0
```

---

NetworkManager is installed but disabled. Enable it if you need wifi.

---

The browser is pointed at http://10.0.1.253:5000 by default and needs to be changed.

---

Some GPU Passthrough information is available at:
http://vfio.blogspot.com/2015/05/vfio-gpu-how-to-series-part-1-hardware.html