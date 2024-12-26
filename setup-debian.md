sudo deb http://deb.debian.org/debian/ bookworm main contrib non-free non-free-firmware
sudo apt update
sudo apt install nvidia-driver firmware-misc-nonfree
sudo reboot
sudo cat /sys/module/nvidia_drm/parameters/modeset
sudo echo "options nvidia-drm modeset=1" >> /etc/modprobe.d/nvidia-options.conf
sudo echo "options nvidia NVreg_PreserveVideoMemoryAllocations=1" >> /etc/modprobe.d/nvidia-options.conf
