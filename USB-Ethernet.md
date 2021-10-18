The whole system is very dependent on times and interrupts. 
This can interfere with communications (UART, WIFI, etc), using Ethernet over USB is very stable.
To configure it you must use the scripts found in the directory usb-ethernet: 
- Add dtoverlay=dwc2 to the /boot/config.txt
- Add modules-load=dwc2 to the end of /boot/cmdline.txt
- Install dnsmasq: apt-get install dnsmasq
- Copy files:
- - cp usb /etc/dnsmasq.d/
- - cp usb0 /etc/network/interfaces.d/
- - cp usb-ether.sh /root
- Make script executable: chmod 777 /root/usb-ether.sh
- Add /root/usb-ether.sh to /etc/rc.local before exit 0
- REBOOT