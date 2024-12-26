## Install ZFS, Create pool, etc

https://www.high-availability.com/docs/ZFS-Tuning-Guide/#
https://jrs-s.net/2018/08/17/zfs-tuning-cheat-sheet/
https://de.wikibooks.org/wiki/ZFS_auf_Linux/_Dataset
https://wiki.debian.org/ZFS
https://arstechnica.com/information-technology/2020/05/zfs-101-understanding-zfs-storage-and-performance/


sudo apt install linux-headers-amd64
sudo apt install -t stable-backports zfsutils-linux
ls -l /dev/disk/by-id/

sudo zpool create -f -o ashift=12 tank raidz ata-WDC_WD2000FYYZ-01UL1B1_WD-WCC1P1269446 ata-WDC_WD2000FYYZ-01UL1B1_WD-WCC1P1285642 ata-WDC_WD2000FYYZ-01UL1B2_WD-WMC1P0E4VYK2 ata-WDC_WD2000FYYZ-01UL1B2_WD-WMC1P0E034TL
sudo zfs set compression=on tank
sudo mkdir -p /data
sudo zfs create -o mountpoint=/data tank/data
sudo zfs set atime=off tank
sudo zfs set xattr=sa tank
