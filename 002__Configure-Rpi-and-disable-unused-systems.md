```
/boot/config.txt 

gpu_freq=250
force_turbo=1
gpu_mem=16

Disable kernel modules:

echo "blacklist snd_bcm2835" >> /etc/modprobe.d/rpitx.conf
echo "blacklist snd_pcm" >> /etc/modprobe.d/rpitx.conf
echo "blacklist snd_timer" >> /etc/modprobe.d/rpitx.conf
echo "blacklist bcm2835_codec" >> /etc/modprobe.d/rpitx.conf
echo "blacklist bcm2835_v4l2" >> /etc/modprobe.d/rpitx.conf
echo "blacklist v4l2_mem2mem" >> /etc/modprobe.d/rpitx.conf
echo "blacklist videobuf2_vmalloc" >> /etc/modprobe.d/rpitx.conf
echo "blacklist bcm2835_isp" >> /etc/modprobe.d/rpitx.conf
echo "blacklist videobuf2_v4l2" >> /etc/modprobe.d/rpitx.conf
echo "blacklist videobuf2_common" >> /etc/modprobe.d/rpitx.conf
echo "blacklist videobuf2_dma_contig" >> /etc/modprobe.d/rpitx.conf
echo "blacklist videobuf2_memops" >> /etc/modprobe.d/rpitx.conf
echo "blacklist videodev" >> /etc/modprobe.d/rpitx.conf
echo "blacklist mc" >> /etc/modprobe.d/rpitx.conf
echo "blacklist cfg80211" >> /etc/modprobe.d/rpitx.conf
echo "blacklist 8021q" >> /etc/modprobe.d/rpitx.conf
echo "blacklist snd" >> /etc/modprobe.d/rpitx.conf
echo "blacklist garp" >> /etc/modprobe.d/rpitx.conf
echo "blacklist stp" >> /etc/modprobe.d/rpitx.conf
echo "blacklist llc" >> /etc/modprobe.d/rpitx.conf
echo "blacklist ip_tables" >> /etc/modprobe.d/rpitx.conf
echo "blacklist fixed" >> /etc/modprobe.d/rpitx.conf
echo "blacklist libsha256 " >> /etc/modprobe.d/rpitx.conf
echo "blacklist raspberrypi_hwmon" >> /etc/modprobe.d/rpitx.conf
echo "blacklist x_tables" >> /etc/modprobe.d/rpitx.conf

Disable Wifi and BT:

echo "dtoverlay=disable-wifi" >> /boot/cmdline.txt
echo "dtoverlay=disable-bt" >> /boot/cmdline.txt
```