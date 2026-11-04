# 1. IDO-EVB6208-Buildroot System

## 1.1 Debug

### 1.1.1 Serial Debug

The mainboard debug serial port is located at J10. It is recommended to use the bundled USB-to-serial tool, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId6.png" width="600" title="" crop="0,0,1,1" id="u58c69329" class="ne-image">

1. Open MobaXterm. The download link is as follows:

Dropbox:EVB6208/4.Software information/Tools/Serial Debug Tool

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId8.png" width="500" title="" crop="0,0,1,1" id="jAOW6" class="ne-image">

1. Select sessionSerial, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId9.png" width="500" title="" crop="0,0,1,1" id="LoMPH" class="ne-image">

2. Change Serial port to the COM port found in Device Manager.
3. Set Speed(bps) to 1500000.
4. Click the [OK] button, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId10.png" width="500" title="" crop="0,0,1,1" id="l9qYT" class="ne-image">

The result is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId11.png" width="833.8166666666666" title="" crop="0,0,1,1" id="O12DI" class="ne-image">

### 1.1.2 ADB Debug

The mainboard ADB interface is located at J3, the same interface as the flashing interface, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId12.png" width="600" title="" crop="0,0,1,1" id="ubdddd503" class="ne-image">

ADB logs in with the root account by default, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId13.png" width="716.2166666666667" title="" crop="0,0,1,1" id="gOZ9b" class="ne-image">

### 1.1.3 SSH Debug

The mainboard supports SSH debug. The default login credentials are:

1. Account: `root`
2. Password: `123456`
3. Port: `22`

SSH debug is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId14.png" width="745.6166666666667" title="" crop="0,0,1,1" id="kNf5G" class="ne-image">

## 1.2 USB

The mainboard has three USB interfaces, labeled USB1-3, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId15.png" width="600" title="" crop="0,0,1,1" id="u63321863" class="ne-image">

| No. | Interface Location | Type |
| :---: | :---: | :---: |
| USB1 | J3 | OTG |
| USB2 | J4 lower | USB2.0 HOST |
| USB3 | J4 upper | USB2.0 HOST |

When USB1 is connected to a PC and powered on, it defaults to device mode (ADB debug available); when connected to a USB flash drive or other storage device and powered on, it defaults to host mode (USB drive readable).

When a USB host is connected to a USB flash drive or other storage device, it is mounted to `/mnt/udisk` by default. The command is as follows:

```shell
root@rk3562:~# mount
/dev/mmcblk0p8 on / type ext4 (rw,relatime)
...
/dev/sda1 on /mnt/udisk type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=936,iocharset=utf8,shortname=mixed,errors=remount-ro)
```

USB power control is shown in the table below:

| **<font style="color:black;">USB Port</font>** | **<font style="color:black;">Default State</font>** | Action | **<font style="color:black;">Command</font>** |
| :---: | :---: | :---: | :---: |
| <font style="color:black;">USB2</font> | <font style="color:black;">On</font> | Power off | echo 0 > /sys/class/leds/usb_vbus1_en/brightness |
| | | Power on | echo 1 > /sys/class/leds/usb_vbus1_en/brightness |
| USB3 | On | Power off | echo 0 > /sys/class/leds/usb_vbus2_en/brightness |
| | | Power on | echo 1 > /sys/class/leds/usb_vbus2_en/brightness |

Power control description: write "0" to the device node to power off, and write "1" to power on.

## 1.3 Micro SD

The mainboard has one Micro SD interface. After an SD card is inserted, it is mounted to `/mnt/sdcard` by default, as shown below:

```shell
root@rk3562:~# fdisk -l 
Disk /dev/ram0: 4 MiB, 4194304 bytes, 8192 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
...
Device         Boot Start      End  Sectors  Size Id Type
/dev/mmcblk1p1       8192 30449663 30441472 14.5G  c W95 FAT32 (LBA)

root@rk3562:~# mount
/dev/mmcblk0p8 on / type ext4 (rw,relatime)
...
/dev/mmcblk1p1 on /mnt/sdcard type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=936,iocharset=utf8,shortname=mixed,errors=remount-ro)
```

## 1.4 Ethernet

The mainboard has two Gigabit Ethernet interfaces, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId16.png" width="600" title="" crop="0,0,1,1" id="u6b16708a" class="ne-image">

| No. | Interface Location | Rate | Network Node |
| :---: | :---: | :---: | :---: |
| 1 | J17 | Gigabit | eth0 |
| 2 | J8 | Gigabit | eth1 |

DHCP is enabled by default to obtain an IP dynamically. You can use the `ifconfig` command to set a temporary static IP. The command is as follows:

```shell
root@rk3562:~# ifconfig eth0 192.168.3.123
```

To set a permanent static IP, add `/etc/network/interfaces`. The command is as follows:

```shell
root@rk3562:~# cat /etc/network/interfaces 
# interface file auto-generated by buildroot

auto lo
iface lo inet loopback

auto eth0
        iface eth0 inet static
        address 192.168.3.123
        netmask 255.255.255.0
        gateway 192.168.3.1
        nameserver 192.168.3.1
        

# Apply immediately
root@rk3562:~# /etc/init.d/S40network restart
```

This static IP setting remains effective even after the mainboard is powered off and restarted.

## 1.5 WIFI

The mainboard is equipped with a 2.4G/5G dual-band WiFi module, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId17.png" width="600" title="" crop="0,0,1,1" id="udd4cf6b8" class="ne-image">

WiFi is enabled by default at system boot, and the corresponding network node is `wlan0`. The command is as follows:

```shell
root@rk3562:~# ifconfig wlan0
wlan0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether c0:f5:35:12:c5:f8  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

### 1.5.1 Connect to Hotspot

#### 1.5.1.1 Command-Line Connection

The commands are as follows:

```shell
# Scan hotspots
root@rk3562:~# iw dev wlan0 scan | grep -E "SSID|signal|freq"

# Set account and password
root@rk3562:~# vim  /etc/wpa_supplicant.conf 
ctrl_interface=/var/run/wpa_supplicant
ap_scan=1

network={
	ssid="Industio_5.8"
	psk="industio666"
	key_mgmt=WPA-PSK
}

# Connect to WiFi			
root@rk3562:~# killall wpa_supplicant
root@rk3562:~# rm -f /var/run/wpa_supplicant/wlan0
root@rk3562:~# wpa_supplicant -Dnl80211 -c /etc/wpa_supplicant.conf -i wlan0 &
root@rk3562:~# ifconfig wlan0 
wlan0     Link encap:Ethernet  HWaddr C0:F5:35:12:C5:F8  
          inet addr:192.168.0.88  Bcast:192.168.0.255  Mask:255.255.255.0
          inet6 addr: fe80::19f0:b3fd:c566:ca2f/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:638 errors:0 dropped:1 overruns:0 frame:0
          TX packets:184 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:47450 (46.3 KiB)  TX bytes:21354 (20.8 KiB)

root@rk3562:~# ping www.baidu.com -I wlan0 
PING www.wshifen.com (103.235.47.188) from 192.168.0.88 wlan0: 56(84) bytes of data.
64 bytes from 103.235.47.188 (103.235.47.188): icmp_seq=2 ttl=48 time=164 ms
64 bytes from 103.235.47.188 (103.235.47.188): icmp_seq=3 ttl=48 time=166 ms
64 bytes from 103.235.47.188 (103.235.47.188): icmp_seq=4 ttl=48 time=166 ms
```

`Industio_5.8` is the hotspot name, and `industio666` is the hotspot password.

## 1.6 Bluetooth

### 1.6.1 Enable Bluetooth

Enable Bluetooth. The command is as follows:

```shell
root@rk3562:~# hciconfig -a 
hci0:	Type: Primary  Bus: UART
	BD Address: C0:F5:35:12:C5:F9  ACL MTU: 1021:8  SCO MTU: 64:1
	UP RUNNING 
	RX bytes:885 acl:0 sco:0 events:63 errors:0
	TX bytes:3296 acl:0 sco:0 commands:63 errors:0
	Features: 0xbf 0xfe 0xcf 0xfe 0xdb 0xff 0x7b 0x87
	Packet type: DM1 DM3 DM5 DH1 DH3 DH5 HV1 HV2 HV3 
	Link policy: RSWITCH SNIFF 
	Link mode: PERIPHERAL ACCEPT 
	Name: 'BCM4345C5'
	Class: 0x000000
	Service Classes: Unspecified
	Device Class: Miscellaneous, 
	HCI Version: 4.2 (0x8)  Revision: 0x0
	LMP Version: 4.2 (0x8)  Subversion: 0x6606
	Manufacturer: Broadcom Corporation (15)
```

### 1.6.2 Scan Devices

Scan devices. The command is as follows:

```shell
root@rk3562:~# bluetoothctl 
Agent registered
root@rk3562:~# power on 
Changing power on succeeded
root@rk3562:~# scan on
```

### 1.6.3 Connect Bluetooth Device

Connect a Bluetooth device. The command is as follows:

```shell
[bluetooth]# pair CC:6B:1E:A2:90:68
Attempting to pair with CC:6B:1E:A2:90:68
hci0 device_flags_changed: CC:6B:1E:A2:90:68 (BR/EDR)
     supp: 0x00000001  curr: 0x00000000
hci0 CC:6B:1E:A2:90:68 type BR/EDR connected eir_len 22
[CHG] Device CC:6B:1E:A2:90:68 INFO: 0x0002 (2)
[CHG] Device CC:6B:1E:A2:90:68 Connected: yes
Request PIN code]#
[agent] Enter PIN code: 1234
hci0 CC:6B:1E:A2:90:68 auth failed with status 0x0b (Rejected)
Failed to pair: org.bluez.Error.AuthenticationRejected
[DEL] Device 6C:52:1F:2D:36:40 6C-52-1F-2D-36-40
[DEL] Device 5F:09:B6:3E:8D:99 5F-09-B6-3E-8D-99
[DEL] Device 59:A9:CA:A2:72:CB 59-A9-CA-A2-72-CB
[DEL] Device 43:B2:1B:89:86:19 43-B2-1B-89-86-19
[DEL] Device 4B:C8:E7:8B:CC:F9 4B-C8-E7-8B-CC-F9
hci0 CC:6B:1E:A2:90:68 type BR/EDR disconnected with reason 2

```

The PC prompts for device pairing:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId18.png" width="1282" title="" crop="0,0,1,1" id="u2f4870ee" class="ne-image">

Connection successful prompt:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId19.png" width="1282" title="" crop="0,0,1,1" id="u4fc5c1c6" class="ne-image">

## 1.7 Audio

The audio interfaces on the mainboard are shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId20.png" width="600" title="" crop="0,0,1,1" id="u9a35d61c" class="ne-image">

```shell
# View sound card devices
$ aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: rockchipes8389 [rockchip-es8389], device 0: dailink-multicodecs es8389.4-0011-0 [dailink-multicodecs es8389.4-0011-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0

# Turn on speaker switch
$ amixer -c 0 cset numid=60 on
numid=60,iface=MIXER,name='Speaker Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on

# Turn on headphone switch
$ amixer -c 0 cset numid=59 on
numid=59,iface=MIXER,name='Headphone Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on

# Modify audio playback gain
# Left channel
$ amixer -c 0 cset numid=51 191
numid=51,iface=MIXER,name='DACL Playback Volume'
  ; type=INTEGER,access=rw---R--,values=1,min=0,max=255,step=0
  : values=191
  | dBscale-min=-95.50dB,step=0.50dB,mute=0
# Right channel
$ amixer -c 0 cset numid=52 191
numid=52,iface=MIXER,name='DACR Playback Volume'
  ; type=INTEGER,access=rw---R--,values=1,min=0,max=255,step=0
  : values=191
  | dBscale-min=-95.50dB,step=0.50dB,mute=0
```

### 1.7.1 Speaker

The dual-channel Lineout interface is located at J14, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId21.png" width="600" title="" crop="0,0,1,1" id="u64e1233b" class="ne-image">

Play audio. The command is as follows:

```shell
root@rk3562:/root# aplay  -Dhw:0,0 ./xihuang.wav
```

### 1.7.2 MIC

The MIC is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId22.png" width="600" title="" crop="0,0,1,1" id="ua110124a" class="ne-image">

Record. The command is as follows:

```shell
root@rk3562:~# arecord -D hw:0,0 -r 48000 -c 2 -f S16_LE test.wav

# Record via headset mic
# Turn on headset mic switch
root@rk3562:~# amixer -c 0 cset numid=62 on
numid=62,iface=MIXER,name='Headset Mic Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on
# Recording test
root@rk3562:~# arecord -D hw:0,0 -r 48000 -c 2 -f S16_LE test.wav
```

### 1.7.3 Headphone

The headphone jack is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId23.png" width="600" title="" crop="0,0,1,1" id="u6feadf9d" class="ne-image">

Play audio. The command is as follows:

```shell
root@rk3562:~# aplay -D hw:0,0 ./xinhuan.wav
```

## 1.8 Camera

The mainboard has two cameras, models ov13855 (J6) and sc850 (J7), as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId24.png" width="600" title="" crop="0,0,1,1" id="ud581c71a" class="ne-image">

### 1.8.1 SC850

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId25.png" width="3836" title="" crop="0,0,1,1" id="u51039f8e" class="ne-image">

#### 1.8.1.1 Preview

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# gst-launch-1.0 v4l2src device=/dev/video29 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=30/1 ! videoconvert ! autovideosink
```

#### 1.8.1.2 Capture

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# v4l2-ctl -d /dev/video29 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-to=/tmp/output.yuv --stream-count=1 --stream-skip=30
```

### 1.8.2 OV13855

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId26.png" width="4492" title="" crop="0,0,1,1" id="u97eb1a05" class="ne-image">

#### 1.8.2.1 Preview

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# gst-launch-1.0 v4l2src device=/dev/video22 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=30/1 ! videoconvert ! autovideosink
```

#### 1.8.2.2 Capture

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# v4l2-ctl -d /dev/video22 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-to=/tmp/output.yuv --stream-count=1 --stream-skip=30
```

## 1.9 LED

The mainboard has three LEDs on the back, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId27.png" width="770" title="" crop="0,0,1,1" id="u4851c763" class="ne-image">

| No. | Name | Position | Color | Function |
| :---: | :---: | :---: | :---: | :---: |
| 1 | User-defined LED | LED1 | Green | Always on by default; control node:<br/>/sys/class/leds/sys_led/brightness |
| 2 | Power LED | LED2 | Red | Always on |
| 3 | System indicator LED | LED3 | Yellow | Blinking indicates the system is running normally |

```shell
# LED on
echo 1 > /sys/class/leds/sys_led/brightness
# LED off
echo 0 > /sys/class/leds/sys_led/brightness
```

## 1.10 RTC

The mainboard has an external RTC. The corresponding device node in the system is `/dev/rtc0`. The RTC battery holder is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId28.png" width="600" title="" crop="0,0,1,1" id="u97fac1b4" class="ne-image">

### 1.10.1 Read RTC Time

Read the RTC time. The command is as follows:

```shell
root@rk3562:~# hwclock -r
Fri Aug  4 09:02:38 2017  0.000000 seconds
```

### 1.10.2 Set RTC Time

Set the RTC time. The command is as follows:

```shell
root@rk3562:~# date -s '2024-8-22 15:30:00'
Tue Aug 22 15:30:00 UTC 2024
root@rk3562:~# hwclock -w
root@rk3562:~# hwclock -r
Tue Aug 22 15:30:05 2024  0.000000 seconds
```

## 1.11 Hard Disk

The mainboard has one hard disk interface (M.2), located at J5 on the back, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId29.png" width="600" title="" crop="0,0,1,1" id="u402aed6a" class="ne-image">

**<font style="color:#DF2A3F;">Note:</font>** PCIE currently conflicts with the network card. If this function is needed, contact our sales department to modify the hardware.

## 1.12 Display

### 1.12.1 HDMI

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId30.png" width="753" title="" crop="0,0,1,1" id="ud637726a" class="ne-image">

### 1.12.2 MIPI

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId31.png" width="709" title="" crop="0,0,1,1" id="u469cccf2" class="ne-image">

# 2. IDO-EVB6208-Debian System

## 2.1 Debug

### 2.1.1 Serial Debug

The mainboard debug serial port is located at J10. It is recommended to use the bundled USB-to-serial tool, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId32.png" width="600" title="" crop="0,0,1,1" id="u5d4a776d" class="ne-image">

1. Open MobaXterm. The download link is as follows:

Dropbox:EVB6208/4.Software information/Tools/Serial Debug Tool

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId34.png" width="500" title="" crop="0,0,1,1" id="hUZ0j" class="ne-image">

1. Select sessionSerial, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId35.png" width="500" title="" crop="0,0,1,1" id="aomrk" class="ne-image">

2. Change Serial port to the COM port found in Device Manager.
3. Set Speed(bps) to 1500000.
4. Click the [OK] button, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId36.png" width="500" title="" crop="0,0,1,1" id="emwuO" class="ne-image">

The result is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId37.png" width="833.8166666666666" title="" crop="0,0,1,1" id="XROtp" class="ne-image">

### 2.1.2 ADB Debug

The mainboard ADB interface is located at J3, the same interface as the flashing interface, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId38.png" width="600" title="" crop="0,0,1,1" id="vbvYK" class="ne-image">

ADB logs in with the root account by default, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId39.png" width="716.2166666666667" title="" crop="0,0,1,1" id="HYXMv" class="ne-image">

### 2.1.3 SSH Debug

The mainboard supports SSH debug. The default login credentials are:

1. Account: `linaro`
2. Password: `123456`
3. Port: `22`

SSH debug is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId40.png" width="745.6166666666667" title="" crop="0,0,1,1" id="Rb7R4" class="ne-image">

## 2.2 USB

The mainboard has three USB interfaces, labeled USB1-3, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId41.png" width="600" title="" crop="0,0,1,1" id="u747752db" class="ne-image">

| No. | Interface Location | Type |
| :---: | :---: | :---: |
| USB1 | J3 | OTG |
| USB2 | J4 lower | USB2.0 HOST |
| USB3 | J4 upper | USB2.0 HOST |

When USB1 is connected to a PC and powered on, it defaults to device mode (ADB debug available); when connected to a USB flash drive or other storage device and powered on, it defaults to host mode (USB drive readable).

When a USB host is connected to a USB flash drive or other storage device, it is mounted to `/mnt/udisk` by default. The command is as follows:

```shell
root@rk3562:~# mount
/dev/mmcblk0p8 on / type ext4 (rw,relatime)
...
/dev/sda1 on /mnt/udisk type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=936,iocharset=utf8,shortname=mixed,errors=remount-ro)
```

USB power control is shown in the table below:

| **<font style="color:black;">USB Port</font>** | **<font style="color:black;">Default State</font>** | Action | **<font style="color:black;">Command</font>** |
| :---: | :---: | :---: | :---: |
| <font style="color:black;">USB2</font> | <font style="color:black;">On</font> | Power off | echo 0 > /sys/class/leds/usb_vbus1_en/brightness |
| | | Power on | echo 1 > /sys/class/leds/usb_vbus1_en/brightness |
| USB3 | On | Power off | echo 0 > /sys/class/leds/usb_vbus2_en/brightness |
| | | Power on | echo 1 > /sys/class/leds/usb_vbus2_en/brightness |

Power control description: write "0" to the device node to power off, and write "1" to power on.

## 2.3 Micro SD

The mainboard has one Micro SD interface. After an SD card is inserted, it is mounted to `/mnt/sdcard` by default, as shown below:

```shell
root@rk3562:~# fdisk -l 
Disk /dev/ram0: 4 MiB, 4194304 bytes, 8192 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
...
Device         Boot Start      End  Sectors  Size Id Type
/dev/mmcblk1p1       8192 30449663 30441472 14.5G  c W95 FAT32 (LBA)

root@rk3562:~# mount
/dev/mmcblk0p8 on / type ext4 (rw,relatime)
...
/dev/mmcblk1p1 on /mnt/sdcard type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=936,iocharset=utf8,shortname=mixed,errors=remount-ro)
```

## 2.4 Ethernet

The mainboard has two Gigabit Ethernet interfaces, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId42.png" width="600" title="" crop="0,0,1,1" id="TYuSA" class="ne-image">

| No. | Interface Location | Rate | Network Node |
| :---: | :---: | :---: | :---: |
| 1 | J17 | Gigabit | eth0 |
| 2 | J8 | Gigabit | eth1 |

DHCP is enabled by default to obtain an IP dynamically. You can use the `ifconfig` command to set a temporary static IP. The command is as follows:

```shell
root@rk3562:~# ifconfig eth0 192.168.3.123
```

To set a permanent static IP, add `/etc/network/interfaces`. The command is as follows:

```shell
root@rk3562:~# cat /etc/network/interfaces 
# interface file auto-generated by buildroot

auto lo
iface lo inet loopback

auto eth0
        iface eth0 inet static
        address 192.168.3.123
        netmask 255.255.255.0
        gateway 192.168.3.1
        nameserver 192.168.3.1
        

# Apply immediately
root@rk3562:~# systemctl restart networking
```

This static IP setting remains effective even after the mainboard is powered off and restarted.

## 2.5 WIFI

The mainboard is equipped with a 2.4G/5G dual-band WiFi module, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId43.png" width="600" title="" crop="0,0,1,1" id="povHG" class="ne-image">

WiFi is enabled by default at system boot, and the corresponding network node is `wlan0`. The command is as follows:

```shell
root@rk3562:~# ifconfig wlan0
wlan0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether c0:f5:35:12:c5:f8  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

### 2.5.1 Connect to Hotspot

#### 2.5.1.1 Command-Line Connection

The commands are as follows:

```shell
# Scan hotspots
root@rk3562:~# iwlist wlan0 scan

# Set account and password
root@rk3562:~# vim  /etc/wpa_supplicant.conf 
ctrl_interface=/var/run/wpa_supplicant
ap_scan=1

network={
	ssid="Industio_5.8"
	psk="industio666"
	key_mgmt=WPA-PSK
}

# Connect to WiFi			
root@rk3562:~# killall wpa_supplicant
root@rk3562:~# rm -f /var/run/wpa_supplicant/wlan0
root@rk3562:~# wpa_supplicant -Dnl80211 -c /etc/wpa_supplicant.conf -i wlan0 &
# Manually obtain IP
root@rk3562:~# dhclient wlan0
root@rk3562:~# ifconfig wlan0 
wlan0     Link encap:Ethernet  HWaddr C0:F5:35:12:C5:F8  
          inet addr:192.168.0.88  Bcast:192.168.0.255  Mask:255.255.255.0
          inet6 addr: fe80::19f0:b3fd:c566:ca2f/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:638 errors:0 dropped:1 overruns:0 frame:0
          TX packets:184 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:47450 (46.3 KiB)  TX bytes:21354 (20.8 KiB)

root@rk3562:~# ping www.baidu.com -I wlan0 
PING www.wshifen.com (103.235.47.188) from 192.168.0.88 wlan0: 56(84) bytes of data.
64 bytes from 103.235.47.188 (103.235.47.188): icmp_seq=2 ttl=48 time=164 ms
64 bytes from 103.235.47.188 (103.235.47.188): icmp_seq=3 ttl=48 time=166 ms
64 bytes from 103.235.47.188 (103.235.47.188): icmp_seq=4 ttl=48 time=166 ms
```

`Industio_5.8` is the hotspot name, and `industio666` is the hotspot password.

## 2.6 Bluetooth

### 2.6.1 Enable Bluetooth

Enable Bluetooth. The command is as follows:

```shell
root@rk3562:~# hciconfig -a 
hci0:	Type: Primary  Bus: UART
	BD Address: C0:F5:35:12:C5:F9  ACL MTU: 1021:8  SCO MTU: 64:1
	UP RUNNING 
	RX bytes:885 acl:0 sco:0 events:63 errors:0
	TX bytes:3296 acl:0 sco:0 commands:63 errors:0
	Features: 0xbf 0xfe 0xcf 0xfe 0xdb 0xff 0x7b 0x87
	Packet type: DM1 DM3 DM5 DH1 DH3 DH5 HV1 HV2 HV3 
	Link policy: RSWITCH SNIFF 
	Link mode: PERIPHERAL ACCEPT 
	Name: 'BCM4345C5'
	Class: 0x000000
	Service Classes: Unspecified
	Device Class: Miscellaneous, 
	HCI Version: 4.2 (0x8)  Revision: 0x0
	LMP Version: 4.2 (0x8)  Subversion: 0x6606
	Manufacturer: Broadcom Corporation (15)
```

### 2.6.2 Scan Devices

Scan devices. The command is as follows:

```shell
root@rk3562:~# bluetoothctl 
Agent registered
root@rk3562:~# power on 
Changing power on succeeded
root@rk3562:~# scan on
```

### 2.6.3 Connect Bluetooth Device

Connect a Bluetooth device. The command is as follows:

```shell
[bluetooth]# pair CC:6B:1E:A2:90:68
Attempting to pair with CC:6B:1E:A2:90:68
hci0 device_flags_changed: CC:6B:1E:A2:90:68 (BR/EDR)
     supp: 0x00000001  curr: 0x00000000
hci0 CC:6B:1E:A2:90:68 type BR/EDR connected eir_len 22
[CHG] Device CC:6B:1E:A2:90:68 INFO: 0x0002 (2)
[CHG] Device CC:6B:1E:A2:90:68 Connected: yes
Request PIN code]#
[agent] Enter PIN code: 1234
hci0 CC:6B:1E:A2:90:68 auth failed with status 0x0b (Rejected)
Failed to pair: org.bluez.Error.AuthenticationRejected
[DEL] Device 6C:52:1F:2D:36:40 6C-52-1F-2D-36-40
[DEL] Device 5F:09:B6:3E:8D:99 5F-09-B6-3E-8D-99
[DEL] Device 59:A9:CA:A2:72:CB 59-A9-CA-A2-72-CB
[DEL] Device 43:B2:1B:89:86:19 43-B2-1B-89-86-19
[DEL] Device 4B:C8:E7:8B:CC:F9 4B-C8-E7-8B-CC-F9
hci0 CC:6B:1E:A2:90:68 type BR/EDR disconnected with reason 2

```

The PC prompts for device pairing:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId44.png" width="1282" title="" crop="0,0,1,1" id="AMR6J" class="ne-image">

Connection successful prompt:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId45.png" width="1282" title="" crop="0,0,1,1" id="jmUmJ" class="ne-image">

## 2.7 Audio

The audio interfaces on the mainboard are shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId46.png" width="600" title="" crop="0,0,1,1" id="atyHl" class="ne-image">

```shell
# View sound card devices
$ aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: rockchipes8389 [rockchip-es8389], device 0: dailink-multicodecs es8389.4-0011-0 [dailink-multicodecs es8389.4-0011-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0

# Turn on speaker switch
$ amixer -c 0 cset numid=60 on
numid=60,iface=MIXER,name='Speaker Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on

# Turn on headphone switch
$ amixer -c 0 cset numid=59 on
numid=59,iface=MIXER,name='Headphone Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on

# Modify audio playback gain
# Left channel
$ amixer -c 0 cset numid=51 191
numid=51,iface=MIXER,name='DACL Playback Volume'
  ; type=INTEGER,access=rw---R--,values=1,min=0,max=255,step=0
  : values=191
  | dBscale-min=-95.50dB,step=0.50dB,mute=0
# Right channel
$ amixer -c 0 cset numid=52 191
numid=52,iface=MIXER,name='DACR Playback Volume'
  ; type=INTEGER,access=rw---R--,values=1,min=0,max=255,step=0
  : values=191
  | dBscale-min=-95.50dB,step=0.50dB,mute=0
```

### 2.7.1 Speaker

The dual-channel Lineout interface is located at J14, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId47.png" width="600" title="" crop="0,0,1,1" id="euGvo" class="ne-image">

Play audio. The command is as follows:

```shell
root@rk3562:/root# aplay  -Dhw:0,0 ./xihuang.wav
```

### 2.7.2 MIC

The MIC is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId48.png" width="600" title="" crop="0,0,1,1" id="zDIlV" class="ne-image">

Record. The command is as follows:

```shell
root@rk3562:~# arecord -D hw:0,0 -r 48000 -c 2 -f S16_LE test.wav

# Record via headset mic
# Turn on headset mic switch
root@rk3562:~# amixer -c 0 cset numid=62 on
numid=62,iface=MIXER,name='Headset Mic Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on
# Recording test
root@rk3562:~# arecord -D hw:0,0 -r 48000 -c 2 -f S16_LE test.wav
```

### 2.7.3 Headphone

The headphone jack is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId49.png" width="600" title="" crop="0,0,1,1" id="ZIlsw" class="ne-image">

Play audio. The command is as follows:

```shell
root@rk3562:~# aplay -D hw:0,0 ./xinhuan.wav
```

## 2.8 Camera

The mainboard has two cameras, models ov13855 (J6) and sc850 (J7), as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId50.png" width="600" title="" crop="0,0,1,1" id="X0kPb" class="ne-image">

### 2.8.1 SC850

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId51.png" width="3836" title="" crop="0,0,1,1" id="aOpp0" class="ne-image">

#### 2.8.1.1 Preview

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# gst-launch-1.0 v4l2src device=/dev/video29 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=30/1 ! videoconvert ! autovideosink
```

#### 2.8.1.2 Capture

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# v4l2-ctl -d /dev/video29 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-to=/tmp/output.yuv --stream-count=1 --stream-skip=30
```

### 2.8.2 OV13855

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId52.png" width="4492" title="" crop="0,0,1,1" id="EWqxS" class="ne-image">

#### 2.8.2.1 Preview

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# gst-launch-1.0 v4l2src device=/dev/video22 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=30/1 ! videoconvert ! autovideosink
```

#### 2.8.2.2 Capture

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# v4l2-ctl -d /dev/video22 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-to=/tmp/output.yuv --stream-count=1 --stream-skip=30
```

## 2.9 LED

The mainboard has three LEDs on the back, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId53.png" width="600" title="" crop="0,0,1,1" id="wo4tO" class="ne-image">

| No. | Name | Position | Color | Function |
| :---: | :---: | :---: | :---: | :---: |
| 1 | User-defined LED | LED1 | Green | Always on by default; control node:<br/>/sys/class/leds/sys_led/brightness |
| 2 | Power LED | LED2 | Red | Always on |
| 3 | System indicator LED | LED3 | Yellow | Blinking indicates the system is running normally |

```shell
# LED on
echo 1 > /sys/class/leds/sys_led/brightness
# LED off
echo 0 > /sys/class/leds/sys_led/brightness
```

## 2.10 RTC

The mainboard has an external RTC. The corresponding device node in the system is `/dev/rtc0`, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId54.png" width="600" title="" crop="0,0,1,1" id="cfoyx" class="ne-image">

### 2.10.1 Read RTC Time

Read the RTC time. The command is as follows:

```shell
root@rk3562:~# hwclock -r
Fri Aug  4 09:02:38 2017  0.000000 seconds
```

### 2.10.2 Set RTC Time

Set the RTC time. The command is as follows:

```shell
root@rk3562:~# date -s '2026-8-22 15:30:00'
Tue Aug 22 15:30:00 UTC 2026
root@rk3562:~# hwclock -w
root@rk3562:~# hwclock -r
Tue Aug 22 15:30:05 2026  0.000000 seconds
```

## 2.11 Hard Disk

The mainboard has one hard disk interface (M.2), located at J5 on the back, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId55.png" width="600" title="" crop="0,0,1,1" id="QK3vQ" class="ne-image">

**<font style="color:#DF2A3F;">Note:</font>** PCIE currently conflicts with the network card. If this function is needed, contact our sales department to modify the hardware.

## 2.12 Display

### 2.12.1 HDMI

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId56.png" width="600" title="" crop="0,0,1,1" id="TNvFQ" class="ne-image">

### 2.12.2 MIPI

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId57.png" width="600" title="" crop="0,0,1,1" id="ntVSd" class="ne-image">

# 3. IDO-EVB6208-Ubuntu System

## 3.1 Debug

### 3.1.1 Serial Debug

The mainboard debug serial port is located at J10. It is recommended to use the bundled USB-to-serial tool, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId58.png" width="600" title="" crop="0,0,1,1" id="ub1db3b74" class="ne-image">

1. Open MobaXterm. The download link is as follows:

Dropbox:EVB6208/4.Software information/Tools/Serial Debug Tool

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId60.png" width="500" title="" crop="0,0,1,1" id="MWy2O" class="ne-image">

1. Select sessionSerial, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId61.png" width="500" title="" crop="0,0,1,1" id="W3MlT" class="ne-image">

2. Change Serial port to the COM port found in Device Manager.
3. Set Speed(bps) to 1500000.
4. Click the [OK] button, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId62.png" width="500" title="" crop="0,0,1,1" id="EOiDq" class="ne-image">

The result is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId63.png" width="833.8166666666666" title="" crop="0,0,1,1" id="VWYQI" class="ne-image">

### 3.1.2 ADB Debug

The mainboard ADB interface is located at J3, the same interface as the flashing interface, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId64.png" width="600" title="" crop="0,0,1,1" id="Vm7m8" class="ne-image">

ADB logs in with the root account by default, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId65.png" width="716.2166666666667" title="" crop="0,0,1,1" id="wGjPV" class="ne-image">

### 3.1.3 SSH Debug

The mainboard supports SSH debug. The default login credentials are:

1. Account: `root`
2. Password: `123456`
3. Port: `22`

SSH debug is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId66.png" width="745.6166666666667" title="" crop="0,0,1,1" id="KmA8i" class="ne-image">

## 3.2 USB

The mainboard has three USB interfaces, labeled USB1-3, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId67.png" width="600" title="" crop="0,0,1,1" id="u24edce87" class="ne-image">

| No. | Interface Location | Type |
| :---: | :---: | :---: |
| USB1 | J3 | OTG |
| USB2 | J4 lower | USB2.0 HOST |
| USB3 | J4 upper | USB2.0 HOST |

When USB1 is connected to a PC and powered on, it defaults to device mode (ADB debug available); when connected to a USB flash drive or other storage device and powered on, it defaults to host mode (USB drive readable).

When a USB host is connected to a USB flash drive or other storage device, it is mounted to `/mnt/udisk` by default. The command is as follows:

```shell
root@rk3562:~# mount
/dev/mmcblk0p8 on / type ext4 (rw,relatime)
...
/dev/sda1 on /mnt/udisk type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=936,iocharset=utf8,shortname=mixed,errors=remount-ro)
```

USB power control is shown in the table below:

| **<font style="color:black;">USB Port</font>** | **<font style="color:black;">Default State</font>** | Action | **<font style="color:black;">Command</font>** |
| :---: | :---: | :---: | :---: |
| <font style="color:black;">USB2</font> | <font style="color:black;">On</font> | Power off | echo 0 > /sys/class/leds/usb_vbus1_en/brightness |
| | | Power on | echo 1 > /sys/class/leds/usb_vbus1_en/brightness |
| USB3 | On | Power off | echo 0 > /sys/class/leds/usb_vbus2_en/brightness |
| | | Power on | echo 1 > /sys/class/leds/usb_vbus2_en/brightness |

Power control description: write "0" to the device node to power off, and write "1" to power on.

## 3.3 Micro SD

The mainboard has one Micro SD interface. After an SD card is inserted, it is mounted to `/mnt/sdcard` by default, as shown below:

```shell
root@rk3562:~# fdisk -l 
Disk /dev/ram0: 4 MiB, 4194304 bytes, 8192 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
...
Device         Boot Start      End  Sectors  Size Id Type
/dev/mmcblk1p1       8192 30449663 30441472 14.5G  c W95 FAT32 (LBA)

root@rk3562:~# mount
/dev/mmcblk0p8 on / type ext4 (rw,relatime)
...
/dev/mmcblk1p1 on /mnt/sdcard type vfat (rw,nodev,noexec,noatime,nodiratime,fmask=0022,dmask=0022,codepage=936,iocharset=utf8,shortname=mixed,errors=remount-ro)
```

## 3.4 Ethernet

The mainboard has two Gigabit Ethernet interfaces, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId68.png" width="600" title="" crop="0,0,1,1" id="n5kU1" class="ne-image">

| No. | Interface Location | Rate | Network Node |
| :---: | :---: | :---: | :---: |
| 1 | J17 | Gigabit | eth0 |
| 2 | J8 | Gigabit | eth1 |

DHCP is enabled by default to obtain an IP dynamically. You can use the `ifconfig` command to set a temporary static IP. The command is as follows:

```shell
root@rk3562:~# ifconfig eth0 192.168.3.123
```

To set a permanent static IP, add `/etc/netplan/01-netcfg.yaml`. The command is as follows:

```shell
root@ido:/# touch /etc/netplan/01-netcfg.yaml
root@ido:/# vim /etc/netplan/01-netcfg.yaml
root@ido:/# cat  /etc/netplan/01-netcfg.yaml
network:
        version: 2
        ethernets:
                eth0:
                        dhcp4: no
                        addresses: [192.168.3.121/24]
                        nameservers:
                                addresses: [192.168.3.1,8.8.8.8, 114.114.114.114]
                        routes:
                                - to: 0.0.0.0/0
                                  via: 192.168.3.1
                                  metric: 100
# Enable netplan service
root@ido:/# systemctl enable  systemd-networkd.service 
Created symlink /etc/systemd/system/dbus-org.freedesktop.network1.service → /lib/systemd/system/systemd-networkd.service.
Created symlink /etc/systemd/system/multi-user.target.wants/systemd-networkd.service → /lib/systemd/system/systemd-networkd.service.
Created symlink /etc/systemd/system/sockets.target.wants/systemd-networkd.socket → /lib/systemd/system/systemd-networkd.socket.
Unit /etc/systemd/system/systemd-networkd-wait-online.service is masked, ignoring.
root@ido:/# systemctl start  systemd-networkd.service 

# Apply immediately
root@ido:/# netplan apply 
```

This static IP setting remains effective even after the mainboard is powered off and restarted.

## 3.5 WIFI

The mainboard is equipped with a 2.4G/5G dual-band WiFi module, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId69.png" width="600" title="" crop="0,0,1,1" id="kOI3Z" class="ne-image">

WiFi is enabled by default at system boot, and the corresponding network node is `wlan0`. The command is as follows:

```shell
root@rk3562:~# ifconfig wlan0
wlan0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether c0:f5:35:12:c5:f8  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

### 3.5.1 Connect to Hotspot

#### 3.5.1.1 Command-Line Connection

The commands are as follows:

```shell
# Scan hotspots
root@rk3562:~# iwlist wlan0 scan

# Set account and password
root@rk3562:~# vim  /etc/wpa_supplicant.conf 
ctrl_interface=/var/run/wpa_supplicant
ap_scan=1

network={
	ssid="Industio_5.8"
	psk="industio666"
	key_mgmt=WPA-PSK
}

# Connect to WiFi			
root@rk3562:~# killall wpa_supplicant
root@rk3562:~# rm -f /var/run/wpa_supplicant/wlan0
root@rk3562:~# wpa_supplicant -Dnl80211 -c /etc/wpa_supplicant.conf -i wlan0 &
# Manually obtain IP
root@rk3562:~# dhclient wlan0
root@rk3562:~# ifconfig wlan0 
wlan0     Link encap:Ethernet  HWaddr C0:F5:35:12:C5:F8  
          inet addr:192.168.0.88  Bcast:192.168.0.255  Mask:255.255.255.0
          inet6 addr: fe80::19f0:b3fd:c566:ca2f/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:638 errors:0 dropped:1 overruns:0 frame:0
          TX packets:184 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:47450 (46.3 KiB)  TX bytes:21354 (20.8 KiB)

root@rk3562:~# ping www.baidu.com -I wlan0 
PING www.wshifen.com (103.235.47.188) from 192.168.0.88 wlan0: 56(84) bytes of data.
64 bytes from 103.235.47.188 (103.235.47.188): icmp_seq=2 ttl=48 time=164 ms
64 bytes from 103.235.47.188 (103.235.47.188): icmp_seq=3 ttl=48 time=166 ms
64 bytes from 103.235.47.188 (103.235.47.188): icmp_seq=4 ttl=48 time=166 ms
```

`Industio_5.8` is the hotspot name, and `industio666` is the hotspot password.

## 3.6 Bluetooth

### 3.6.1 Enable Bluetooth

Enable Bluetooth. The command is as follows:

```shell
root@rk3562:~# hciconfig -a 
hci0:	Type: Primary  Bus: UART
	BD Address: C0:F5:35:12:C5:F9  ACL MTU: 1021:8  SCO MTU: 64:1
	UP RUNNING 
	RX bytes:885 acl:0 sco:0 events:63 errors:0
	TX bytes:3296 acl:0 sco:0 commands:63 errors:0
	Features: 0xbf 0xfe 0xcf 0xfe 0xdb 0xff 0x7b 0x87
	Packet type: DM1 DM3 DM5 DH1 DH3 DH5 HV1 HV2 HV3 
	Link policy: RSWITCH SNIFF 
	Link mode: PERIPHERAL ACCEPT 
	Name: 'BCM4345C5'
	Class: 0x000000
	Service Classes: Unspecified
	Device Class: Miscellaneous, 
	HCI Version: 4.2 (0x8)  Revision: 0x0
	LMP Version: 4.2 (0x8)  Subversion: 0x6606
	Manufacturer: Broadcom Corporation (15)
```

### 3.6.2 Scan Devices

Scan devices. The command is as follows:

```shell
root@rk3562:~# bluetoothctl 
Agent registered
root@rk3562:~# power on 
Changing power on succeeded
root@rk3562:~# scan on
```

### 3.6.3 Connect Bluetooth Device

Connect a Bluetooth device. The command is as follows:

```shell
[bluetooth]# pair CC:6B:1E:A2:90:68
Attempting to pair with CC:6B:1E:A2:90:68
hci0 device_flags_changed: CC:6B:1E:A2:90:68 (BR/EDR)
     supp: 0x00000001  curr: 0x00000000
hci0 CC:6B:1E:A2:90:68 type BR/EDR connected eir_len 22
[CHG] Device CC:6B:1E:A2:90:68 INFO: 0x0002 (2)
[CHG] Device CC:6B:1E:A2:90:68 Connected: yes
Request PIN code]#
[agent] Enter PIN code: 1234
hci0 CC:6B:1E:A2:90:68 auth failed with status 0x0b (Rejected)
Failed to pair: org.bluez.Error.AuthenticationRejected
[DEL] Device 6C:52:1F:2D:36:40 6C-52-1F-2D-36-40
[DEL] Device 5F:09:B6:3E:8D:99 5F-09-B6-3E-8D-99
[DEL] Device 59:A9:CA:A2:72:CB 59-A9-CA-A2-72-CB
[DEL] Device 43:B2:1B:89:86:19 43-B2-1B-89-86-19
[DEL] Device 4B:C8:E7:8B:CC:F9 4B-C8-E7-8B-CC-F9
hci0 CC:6B:1E:A2:90:68 type BR/EDR disconnected with reason 2

```

The PC prompts for device pairing:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId70.png" width="1282" title="" crop="0,0,1,1" id="W2gAk" class="ne-image">

Connection successful prompt:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId71.png" width="1282" title="" crop="0,0,1,1" id="Ydc9s" class="ne-image">

## 3.7 Audio

The audio interfaces on the mainboard are shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId72.png" width="600" title="" crop="0,0,1,1" id="wpSf0" class="ne-image">

```shell
# View sound card devices
$ aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: rockchipes8389 [rockchip-es8389], device 0: dailink-multicodecs es8389.4-0011-0 [dailink-multicodecs es8389.4-0011-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0

# Turn on speaker switch
$ amixer -c 0 cset numid=60 on
numid=60,iface=MIXER,name='Speaker Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on

# Turn on headphone switch
$ amixer -c 0 cset numid=59 on
numid=59,iface=MIXER,name='Headphone Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on

# Modify audio playback gain
# Left channel
$ amixer -c 0 cset numid=51 191
numid=51,iface=MIXER,name='DACL Playback Volume'
  ; type=INTEGER,access=rw---R--,values=1,min=0,max=255,step=0
  : values=191
  | dBscale-min=-95.50dB,step=0.50dB,mute=0
# Right channel
$ amixer -c 0 cset numid=52 191
numid=52,iface=MIXER,name='DACR Playback Volume'
  ; type=INTEGER,access=rw---R--,values=1,min=0,max=255,step=0
  : values=191
  | dBscale-min=-95.50dB,step=0.50dB,mute=0
```

### 3.7.1 Speaker

The dual-channel Lineout interface is located at J14, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId73.png" width="600" title="" crop="0,0,1,1" id="Zi27h" class="ne-image">

Play audio. The command is as follows:

```shell
root@rk3562:/root# aplay  -Dhw:0,0 ./xihuang.wav
```

### 3.7.2 MIC

The MIC is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId74.png" width="600" title="" crop="0,0,1,1" id="p8Yy8" class="ne-image">

Record. The command is as follows:

```shell
root@rk3562:~# arecord -D hw:0,0 -r 48000 -c 2 -f S16_LE test.wav

# Record via headset mic
# Turn on headset mic switch
root@rk3562:~# amixer -c 0 cset numid=62 on
numid=62,iface=MIXER,name='Headset Mic Switch'
  ; type=BOOLEAN,access=rw------,values=1
  : values=on
# Recording test
root@rk3562:~# arecord -D hw:0,0 -r 48000 -c 2 -f S16_LE test.wav
```

### 3.7.3 Headphone

The headphone jack is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId75.png" width="600" title="" crop="0,0,1,1" id="PzaQT" class="ne-image">

Play audio. The command is as follows:

```shell
root@rk3562:~# aplay -D hw:0,0 ./xinhuan.wav
```

## 3.8 Camera

The mainboard has two cameras, models ov13855 (J6) and sc850 (J7), as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId76.png" width="600" title="" crop="0,0,1,1" id="p3I4v" class="ne-image">

### 3.8.1 SC850

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId77.png" width="3836" title="" crop="0,0,1,1" id="kr378" class="ne-image">

#### 3.8.1.1 Preview

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# gst-launch-1.0 v4l2src device=/dev/video29 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=30/1 ! videoconvert ! autovideosink
```

#### 3.8.1.2 Capture

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# v4l2-ctl -d /dev/video29 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-to=/tmp/output.yuv --stream-count=1 --stream-skip=30
```

### 3.8.2 OV13855

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId78.png" width="4492" title="" crop="0,0,1,1" id="Bi0e3" class="ne-image">

#### 3.8.2.1 Preview

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# gst-launch-1.0 v4l2src device=/dev/video22 ! video/x-raw, format=NV12, width=1920, height=1080, framerate=30/1 ! videoconvert ! autovideosink
```

#### 3.8.2.2 Capture

```shell
root@rk3562:~# export DISPLAY=:0
root@rk3562:~# v4l2-ctl -d /dev/video22 --set-fmt-video=width=1920,height=1080,pixelformat=NV12 --stream-mmap=4 --stream-to=/tmp/output.yuv --stream-count=1 --stream-skip=30
```

## 3.9 LED

The mainboard has three LEDs on the back, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId79.png" width="600" title="" crop="0,0,1,1" id="eTvgo" class="ne-image">

| No. | Name | Position | Color | Function |
| :---: | :---: | :---: | :---: | :---: |
| 1 | User-defined LED | LED1 | Green | Always on by default; control node:<br/>/sys/class/leds/sys_led/brightness |
| 2 | Power LED | LED2 | Red | Always on |
| 3 | System indicator LED | LED3 | Yellow | Blinking indicates the system is running normally |

```shell
# LED on
echo 1 > /sys/class/leds/sys_led/brightness
# LED off
echo 0 > /sys/class/leds/sys_led/brightness
```

## 3.10 RTC

The mainboard has an external RTC. The corresponding device node in the system is `/dev/rtc0`, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId80.png" width="600" title="" crop="0,0,1,1" id="Ek5mb" class="ne-image">

### 3.10.1 Read RTC Time

Read the RTC time. The command is as follows:

```shell
root@rk3562:~# hwclock -r
Fri Aug  4 09:02:38 2017  0.000000 seconds
```

### 3.10.2 Set RTC Time

Set the RTC time. The command is as follows:

```shell
root@rk3562:~# date -s '2024-8-22 15:30:00'
Tue Aug 22 15:30:00 UTC 2024
root@rk3562:~# hwclock -w
root@rk3562:~# hwclock -r
Tue Aug 22 15:30:05 2024  0.000000 seconds
```

## 3.11 Hard Disk

The mainboard has one hard disk interface (M.2), located at J5 on the back, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId81.png" width="600" title="" crop="0,0,1,1" id="XRqh8" class="ne-image">

**<font style="color:#DF2A3F;">Note:</font>** PCIE currently conflicts with the network card. If this function is needed, contact our sales department to modify the hardware.

## 3.12 Display

### 3.12.1 HDMI

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId82.png" width="600" title="" crop="0,0,1,1" id="ToED7" class="ne-image">

### 3.12.2 MIPI

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1A%20%20Linux%20User%20Manual/document_image_rId83.png" width="600" title="" crop="0,0,1,1" id="Fmz3v" class="ne-image">