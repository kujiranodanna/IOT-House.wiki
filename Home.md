### INSTALL

1. Please prepare a flash memory of the following size

```
fdisk /dev/sdb
Welcome to fdisk (util-linux 2.31.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.


Command (m for help): p
Disk /dev/sdb: 7.5 GiB, 8068792320 bytes, 15759360 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x00000000

Device     Boot Start      End  Sectors  Size Id Type
/dev/sdb1        8192 15759359 15751168  7.5G  b W95 FAT32

Command (m for help): q
```
2. Get Binary image is available here [IOT-House_zero_w](https://osdn.net/projects/pepolinux/releases/p15935)

3. Extract the downloaded IOT-House_zero_w_xx.7z and write IOT-House_zero_w_xx.img to the flash memory

- dd if=IOT-House_zero_w_0.XX.img of=/dev/sdb bs=100M

4. Set the flash memory with IOT-House_zero_w_xx.img written in it to Raspberry Pi.

- Turn on the Raspberry Pi, wait at least 3 minutes for the ACT LED to subside and then turn it off.

- Take out the flash memory and edit the following /boot/iothouse_config.txt by following the example with a text editor.

- In the Wifi environment where MAC Address is filtering, register the following displayed addresses and enable filtering.

- Wireless address of this machine-> b8: 27: eb: XX: XX: XX

- If you use a device that can be recognized by USB connection eth0, comment out the SSID and KEY.

#### /boot/iothouse_config.txt
```
# Please describe the setting for IOTHouse below
# Wireless address of this machine -->  b8:27:eb:XX:XX:XX
# The following is an example of a static ip address
#HOST_NAME=iot000
#SSID=iothouse999
#KEY=999iothouse
#IP_ADDRESS=192.168.1.200/24
#GATE_WAY=192.168.1.1
#NAME_SERVER=8.8.8.8
# end of an example

# The following is an example of dynamic ip address
# Access is iot000.local
#HOST_NAME=iot000
#SSID=iothouse999
#KEY=999iothouse
#IP_ADDRESS=dhcp
# end of an example

HOST_NAME=
SSID=
KEY=
IP_ADDRESS=
GATE_WAY=
NAME_SERVER=
```