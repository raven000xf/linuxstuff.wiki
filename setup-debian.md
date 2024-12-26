`sudo deb http://deb.debian.org/debian/ bookworm main contrib non-free non-free-firmware`  
`sudo apt update`
`sudo apt install nvidia-driver firmware-misc-nonfree`
`sudo reboot`
`sudo cat /sys/module/nvidia_drm/parameters/modeset`
`sudo echo "options nvidia-drm modeset=1" >> /etc/modprobe.d/nvidia-options.conf`
`sudo echo "options nvidia NVreg_PreserveVideoMemoryAllocations=1" >> /etc/modprobe.d/nvidia-options.conf`

`echo 'GRUB_CMDLINE_LINUX="$GRUB_CMDLINE_LINUX nvidia-drm.modeset=1"' > /etc/default/grub.d/nvidia-modeset.cfg
sudo echo 'GRUB_CMDLINE_LINUX="$GRUB_CMDLINE_LINUX nvidia-drm.modeset=1"' > /etc/default/grub.d/nvidia-modeset.cfg
sudo apt install nvidia-suspend-common
systemctl enable nvidia-suspend.service
systemctl enable nvidia-hibernate.service
systemctl enable nvidia-resume.service
`