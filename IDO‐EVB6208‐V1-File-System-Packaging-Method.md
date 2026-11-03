# 1. System Packaging

**<font style="color:#DF2A3F;">Note:</font>** This operation is performed on the board.

## 1.1 View System Partitions

```shell
root@rk3562:/# fdisk -l
Found valid GPT with protective MBR; using GPT

Disk /dev/mmcblk0: 61071360 sectors, 1148M
Logical sector size: 512
Disk identifier (GUID): 14350000-0000-405e-8000-7ffb00006066
Partition table holds up to 128 entries
First usable sector is 34, last usable sector is 61071326

Number  Start (sector)    End (sector)  Size Name
     1           16384           24575 4096K uboot
     2           24576           32767 4096K misc
     3           32768          163839 64.0M boot
     4          163840          425983  128M recovery
     5          425984          491519 32.0M backup
     6          491520         4685823 2048M userdata
     7         4685824         4947967  128M oem
     8         4947968        61071295 26.7G rootfs
root@rk3562:/# df -h 
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        27G  1.4G   24G   6% /
devtmpfs        1.9G  8.0K  1.9G   1% /dev
tmpfs           2.0G  204K  2.0G   1% /tmp
tmpfs           2.0G  376K  2.0G   1% /run
tmpfs           2.0G  172K  2.0G   1% /var/log
tmpfs           2.0G     0  2.0G   0% /dev/shm
/dev/mmcblk0p7  124M   12M  109M  10% /oem
/dev/mmcblk0p6  2.0G  388K  2.0G   1% /userdata
```

## 1.2 Mount Root File System

```shell
root@rk3562:/# mount /dev/mmcblk0p8 /mnt/udisk/
```

## 1.3 Compress

```shell
root@rk3562:/# cd /mnt/udisk/
root@rk3562:/mnt/udisk# ls 
bin		  info	      mnt	     run	  tmp	    xihuang
busybox.fragment  lib	      oem	     sbin	  udisk
data		  lib64       opt	     sdcard	  userdata
dev		  linuxrc     proc	     serial_test  usr
etc		  lost+found  rockchip-test  sys	  var
home		  media       root	     system	  vendor

root@rk3562:/mnt/udisk# tar -zcvf rootfs.tar.gz ./*
```

## 1.4 Unmount Root File System

```shell
root@rk3562:/mnt/udisk# cd /
root@rk3562:/# umount  /mnt/udisk/
```

Take the compressed `rootfs.tar.gz` out via a USB flash drive or other means and place it on the virtual machine.

# 2. Build System Image

**<font style="color:#DF2A3F;">Note:</font>** This operation is performed on an Ubuntu virtual machine.

## 2.1 Extract

```shell
$ mkdir -p evb3562
$ cp rootfs.tar.gz evb3562/
$ cd evb3562/
```

## 2.2 Create Script

```shell
$ touch build.sh
$ chmod a+x build.sh
```

The content of `build.sh` is as follows:

```shell
#!/bin/bash

DATETIME=`date +"%Y%m%d_%H%M%S"`
IMG_DATETIME=`date +"%Y%m%d"`
TARGET_ROOTFS_DIR=./mount
MOUNTPOINT=./rootfs
ROOTFSIMAGE=./rootfs.img

echo "Date:${DATETIME}"
echo Making rootfs!

if [ ! -d ${TARGET_ROOTFS_DIR} ];then
        sudo mkdir -p ${TARGET_ROOTFS_DIR}
        sudo tar -xf rootfs.tar.gz -C ./${TARGET_ROOTFS_DIR}
fi

if [ -e ${ROOTFSIMAGE} ]; then
        sudo rm ${ROOTFSIMAGE}
fi
if [ -e ${MOUNTPOINT} ]; then
        sudo rm -r ${MOUNTPOINT}
fi

# Create directories
mkdir ${MOUNTPOINT}
dd if=/dev/zero of=${ROOTFSIMAGE} bs=1M count=10240

finish() {
        sudo umount ${MOUNTPOINT} || true
        echo -e "\e[31m MAKE ROOTFS FAILED.\e[0m"
        exit -1
}

echo Format rootfs to ext4
mkfs.ext4 ${ROOTFSIMAGE}

echo Mount rootfs to ${MOUNTPOINT}
sudo mount  ${ROOTFSIMAGE} ${MOUNTPOINT}
trap finish ERR

echo Copy rootfs to ${MOUNTPOINT}
sudo cp -rfp ${TARGET_ROOTFS_DIR}/*  ${MOUNTPOINT}

echo Umount rootfs
sudo umount ${MOUNTPOINT}

echo Rootfs Image: ${ROOTFSIMAGE}

e2fsck -p -f ${ROOTFSIMAGE}
resize2fs -M ${ROOTFSIMAGE}
```

## 2.3 Build

```shell
$ ./build.sh
Date:20250411_140639
Making rootfs!
10240+0 records in
10240+0 records out
10737418240 bytes (11 GB, 10 GiB) copied, 16.9593 s, 633 MB/s
Format rootfs to ext4
mke2fs 1.46.5 (30-Dec-2021)
Discarding device blocks: done
Creating filesystem with 2621440 4k blocks and 655360 inodes
Filesystem UUID: 67a8def6-c985-4e21-b42a-d4c3494d260a
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632

Allocating group tables: done
Writing inode tables: done
Creating journal (16384 blocks): done
Writing superblocks and filesystem accounting information: done

Mount rootfs to ./rootfs
Copy rootfs to ./rootfs
Umount rootfs
Rootfs Image: ./rootfs.img
./rootfs.img: 23663/655360 files (0.1% non-contiguous), 329918/2621440 blocks
resize2fs 1.46.5 (30-Dec-2021)
Resizing the filesystem on ./rootfs.img to 465697 (4k) blocks.
The filesystem on ./rootfs.img is now 465697 (4k) blocks long.

$ ls -alh rootfs.img
-rw-rw-r-- 1 industio industio 1.8G  Apr 11 14:07 rootfs.img
```

The script will package and generate a `rootfs.img` system image.

# 3. Package into SDK

**<font style="color:#DF2A3F;">Note:</font>**

1. This operation is performed under the SDK.

## 3.1 Ubuntu

### 3.1.1 Compile

Copy the packaged `rootfs.img` system image to `$sdk/rootfs/ubuntu20.04`.

Enter the SDK:

```shell
$ ./build.sh ubuntu
```

### 3.1.2 Package

```shell
$ ./build.sh updateimg
```

The compiled full package image is saved at: `rockdev/update.img`.

## 3.2 Buildroot

### 3.2.1 Compile

Copy the packaged `rootfs.img` system image to `$sdk/`.

Create a packaging script:

```shell
$ touch package.sh && chmod a+x package.sh
```

The content of `package.sh` is as follows:

```shell
#!/bin/bash

current_dir=$(pwd)
echo "Current path: $current_dir"

buildroot_dir=rootfs/buildroot
if [ ! -d ${buildroot_dir} ];then
	mkdir -p rootfs/buildroot
fi

mv rootfs.img ${buildroot_dir}

ln -sf ../../${buildroot_dir}/rootfs.img rockdev/rootfs.img

ls -alh rockdev/rootfs.img
```

Run the script:

```shell
$ ./package.sh
```

### 3.2.2 Package

```shell
$ ./build.sh updateimg
```

The compiled full package image is saved at: `rockdev/update.img`.

## 3.3 Debian

### 3.3.1 Compile

Copy the packaged `rootfs.img` system image to `$sdk/rootfs/debian11`.

Enter the SDK:

```shell
$ ./build.sh debian
```

### 3.3.2 Package

```shell
$ ./build.sh updateimg
```

The compiled full package image is saved at: `rockdev/update.img`.