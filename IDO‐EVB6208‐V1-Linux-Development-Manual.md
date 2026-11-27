# 1 Quick Start Guide

## 1. Introduction

IDO-EVB6208 is equipped with Rockchip's RK3562 SoC, a high-performance, low-power quad-core application processor carefully designed for consumer electronics applications. It uses a quad-core ARMv8 architecture ARM Cortex-A53 processor with a maximum frequency of 2.0GHz, and integrates an [NPU](https://www.baidu.com/s?wd=NPU&rsv_idx=2&tn=baiduhome_pg&usm=3&ie=utf-8&rsv_pq=f72b13aa00dd73c8&oq=rk3562%E8%8A%AF%E7%89%87%E5%8F%82%E6%95%B0&rsv_t=d1c7GzbBPmT62PFQWreSb2rVSRvfGa%2FxNd9XhggraVZ9IgJYIYuxSdnCiQKDl2MSxGlM&rsv_dl=re_dqa_generate&sa=re_dqa_generate) (1TOPS computing power) and [Mali-G52 GPU](https://www.baidu.com/s?wd=Mali-G52%20GPU&rsv_idx=2&tn=baiduhome_pg&usm=3&ie=utf-8&rsv_pq=f72b13aa00dd73c8&oq=rk3562%E8%8A%AF%E7%89%87%E5%8F%82%E6%95%B0&rsv_t=d1c7GzbBPmT62PFQWreSb2rVSRvfGa%2FxNd9XhggraVZ9IgJYIYuxSdnCiQKDl2MSxGlM&rsv_dl=re_dqa_generate&sa=re_dqa_generate), supporting industrial-grade and commercial-grade application scenarios.

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image2.png" width="600" title="" crop="0,0,1,1" id="di4WS" class="ne-image">

IDO-EVB3562-V2A Front

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image3.png" width="600" title="" crop="0,0,1,1" id="pbxbX" class="ne-image">

IDO-EVB3562-V2A Back

# 2 Linux Development



## 2.1. Get SDK from Dropbox



Download path: Dropbox/EVB6208/4. Software information /SDK/



### 2.1.2. Verify MD5 Checksum



```bash

$ md5sum rk3562_linux5.10_rkr4_v1.tar.gz

```



### 2.1.3. Extract



First prepare an empty folder to store the SDK. It is recommended to use a directory under home. This document uses `~/evb6208` as an example.



```bash

 $ mkdir ~/evb3562

 $ cd ~/evb3562

 $ tar -xvf rk3562_linux5.10_rkr4_v1.tar.gz -C ./



 $ cd RK3562_Linux5.10_RKR4



# Get the code

$ git reset --hard

```



## 2.2 Get SDK from GitHub



### 2.2.1. Install the repo Tool



The evb6208 git repository contains the repo tool. First download the evb6208 git repository:



```shell

git clone https://github.com/industio/evb6208.git

```



Add the git-repo directory to PATH:



```shell

$ cd evb6208

$ echo "export PATH=$(realpath git-repo):\$PATH" >> ~/.bashrc

$ source ~/.bashrc

```



### 2.2.2. Fetch SDK



Fetch buildroot_sdk:



```shell

$ mkdir ~/evb6208_sdk

$ cd ~/evb6208_sdk

$ repo init -u https://github.com/industio/evb6208.git -b main -m manifests/evb6208.xml

$ repo sync

```



Fetch buildroot_rt_sdk:



```shell

$ mkdir ~/evb6208_sdk

$ cd ~/evb6208_sdk

$ repo init -u https://github.com/industio/evb6208.git -b main -m manifests/evb6208_preempt.xml

$ repo sync

```



Fetch debian_sdk:



```shell

$ mkdir ~/evb6208_sdk

$ cd ~/evb6208_sdk

$ repo init -u https://github.com/industio/evb6208.git -b main -m manifests/evb6208_debian.xml

$ repo sync

```



Fetch debian_rt_sdk:



```shell

$ mkdir ~/evb6208_sdk

$ cd ~/evb6208_sdk

$ repo init -u https://github.com/industio/evb6208.git -b main -m manifests/evb6208_debian_preempt.xml

$ repo sync

```


Fetch the Ubuntu SDK:


```shell

$ mkdir ~/evb6208_sdk

$ cd ~/evb6208_sdk

$ repo init -u https://github.com/industio/evb6208.git -b main -m manifests/evb6208_ubuntu.xml

$ repo sync

```


Fetch the Ubuntu RT SDK:

```shell

$ mkdir ~/evb6208_sdk

$ cd ~/evb6208_sdk

$ repo init -u https://github.com/industio/evb6208.git -b main -m manifests/evb6208_ubuntu_preempt.xml

$ repo sync

```



## 2.3. SDK Directory Introduction



```bash

$ tree -L 1 

.

├── app

├── buildroot

├── build.sh -> device/rockchip/common/scripts/build.sh

├── common -> device/rockchip/common

├── Copyright_Statement.md -> docs/licenses/LICENSE

├── debian

├── device

├── docker.sh

├── docs

├── external

├── hal

├── kernel -> kernel-5.10

├── kernel-5.10

├── Makefile -> device/rockchip/common/Makefile

├── output

├── prebuilts

├── README.md -> device/rockchip/common/README.md

├── rkbin

├── rkflash.sh -> device/rockchip/common/scripts/rkflash.sh

├── rockdev -> output/firmware

├── rootfs

├── rtos

├── tools

├── u-boot

└── yocto

```



```bash

app: Stores upper-layer application APPs, mainly some application demos.

buildroot: Root filesystem developed based on Buildroot (2021).

device/rockchip: Stores chip board-level configurations and scripts and files for SDK compilation and firmware packaging.

docs: Stores general development guides, chip platform-related documents, Linux system development documents, and other reference documents.

external: Stores third-party related repositories, including display, audio/video, camera, network, security, etc.

kernel: Stores Kernel development code.

output: Stores firmware information, compilation information, XML, host environment, etc. generated each time.

prebuilts: Stores cross-compilation toolchains.

rkbin: Stores Rockchip-related binaries and tools.

rockdev: Stores compiled output firmware, actually soft-linked to output/firmware.

tools: Stores common tools for Linux and Windows operating systems.

u-boot: Stores U-Boot code developed based on v2017.09.

rtos: Stores rtos-related source code.

yocto: Stores yocto-related compilation scripts and code.

```



**<font style="color:#DF2A3F;">Note:</font>**



1. The SDK uses cross-compilation, so use the SDK on an X86_64 computer. Do not download the SDK to the board.

2. Use Ubuntu 22.04 (physical machine or virtual machine) for the compilation environment. Using other versions may cause compilation errors.

3. Do not store or extract the SDK in a virtual machine shared folder or a non-English directory.

4. Use a normal user throughout SDK acquisition and compilation. Root privileges are neither allowed nor required (unless apt software installation is needed).



## 2.4. Configuration File Introduction



In the `device/rockchip/rk3562` directory, there are configuration files for different board types (`xxxx_defconfig`), used to manage the compilation configuration of each stage of the SDK. `ido-evb6208-v1*_defconfig` serves as the base configuration. Configuration files for other board types reference `ido-evb6208-v1*_defconfig` and override some of its variable configurations. Take `ido-evb6208-v1a-mipi_defconfig` as an example:



```bash

RK_WIFIBT_CHIP="AP6256"

RK_UBOOT_SPL=y

RK_KERNEL_CFG="rockchip_linux_defconfig"							# kernel compilation configuration

RK_KERNEL_DTS_NAME="ido-evb6208-v1a-mipi"		# board dts name

RK_PARAMETER="parameter-evb3562.txt"									# partition table used for packaging

RK_USE_FIT_IMG=y

RK_ROOTFS_SYSTEM_BUILDROOT=y													# rootfs type used

```



## 2.5 Partition Description



The `parameter-flash.txt` file contains the firmware partition information. Take `parameter-evb3562.txt` as an example:



```bash

FIRMWARE_VER: 1.0

MACHINE_MODEL: RK3562

MACHINE_ID: 007

MANUFACTURER: RK3562

MAGIC: 0x5041524B

ATAG: 0x00200800

MACHINE: 0xffffffff

CHECK_MASK: 0x80

PWR_HLD: 0,0,A,0,1

TYPE: GPT

GROW_ALIGN: 0

CMDLINE: mtdparts=:0x00002000@0x00004000(uboot),0x00002000@0x00006000(misc),0x00020000@0x00008000(boot),0x00040000@0x00028000(recovery),0x00010000@0x00068000(backup),0x00400000@0x00078000(userdata),0x00040000@0x00478000(oem),-@0x004B8000(rootfs:grow)

uuid:rootfs=614e0000-0000-4b53-8000-1d28000054a9

```



The CMDLINE attribute is what we focus on. Taking uboot as an example, in `0x00002000@0x00002000(uboot)`, `0x00002000` is the starting position of the uboot partition, and `0x00004000` is the partition size, and so on.


# 3. Compilation

## 3.1. Select Project

```bash
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ ./build.sh lunch
Log colors: message notice warning error fatal

Log saved at /mnt/work1/ydh/ljh/rk3562/rk3562_linux5.10_rkr4_v1/output/sessions/2026-07-20_10-39-53
Pick a defconfig:

1. rockchip_defconfig
2. ido-evb6208-v1a-hdmi_buildroot_defconfig
3. ido-evb6208-v1a-hdmi_debian_defconfig
4. ido-evb6208-v1a-hdmi_ubuntu_defconfig
5. ido-evb6208-v1a-mipi_buildroot_defconfig
6. ido-evb6208-v1a-mipi_debian_defconfig
7. ido-evb6208-v1a-mipi_ubuntu_defconfig
Which would you like? [1]: 2

```

Select the corresponding number.

**<font style="color:#DF2A3F;">Note:</font>**

1. Project naming rules:

```bash
Mainboard silkscreen: ido-evb6208-v1a.
Display interface and screen resolution: mipi-1920x1200, hdmi-1920x1080.
Supported filesystem list: buildroot, debian, Ubuntu.
```

## 3.2. Automatic Compilation

```bash
$ ./build.sh
```

Firmware generation path after compilation: `rockdev/update.img`

## 3.3. Step-by-Step Compilation

### 3.3.1. Compile U-Boot

```bash
./build.sh uboot
```

Firmware generation path after compilation: `rockdev/uboot.img`

### 3.3.2. Compile Kernel

```bash
./build.sh kernel
```

Firmware generation path after compilation: `rockdev/boot.img`

### 3.3.3. Compile Buildroot System

```bash
./build.sh buildroot
```

Firmware generation path after compilation: `rockdev/rootfs.img`

### 3.3.4. Compile Ubuntu Image

```bash
./build.sh ubuntu
```

### 3.3.5. Compile Debian Image

```bash
./build.sh debian
```

### 3.3.6. Compile Recovery

```bash
./build.sh recovery
```

Firmware generation path after compilation: `rockdev/recovery.img`

### 3.3.7. Firmware Packaging

```bash
./build.sh updateimg
```

# 4 Flashing Instructions

**<font style="color:#DF2A3F;">Note:</font>** The board needs to enter flashing mode. For the specific method, refer to "IDO-EVB6208-V1 Development Board Firmware Flashing Manual".

## 4.1. Full Package Flashing

### 4.1.1. Run RK Development Tool

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image4.png" width="856.8333333333334" title="" crop="0,0,1,1" id="u3216dc33" class="ne-image">

### 4.1.2. Click Upgrade Firmware

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image5.png" width="856.8333333333334" title="" crop="0,0,1,1" id="u5ab8c9a6" class="ne-image">

### 4.1.3. Click Firmware

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image6.png" width="856.8333333333334" title="" crop="0,0,1,1" id="ue8eb0268" class="ne-image">Select: `rockdev/update.img`

### 4.1.4. Click Upgrade

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image7.png" width="856.8333333333334" title="" crop="0,0,1,1" id="ubb6c4803" class="ne-image">After clicking Upgrade, the firmware download starts on the right side; after the download is complete, the board boots automatically.

## 4.2. Partitioned Flashing

### 4.2.1. Update Download Address

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image8.png" width="856.8333333333334" title="" crop="0,0,1,1" id="ubdec127e" class="ne-image"><img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image9.png" width="848.8833333333333" title="" crop="0,0,1,1" id="u4acd6d17" class="ne-image"><img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image10.png" width="851.5333333333333" title="" crop="0,0,1,1" id="u50959d66" class="ne-image">

### 4.2.2. Flash

1. Check the box in front of the corresponding partition.
2. Then click on the right side to select the corresponding image.
3. Click Execute to start flashing.

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Linux%20Development%20Manual/image11.png" width="856.8333333333334" title="" crop="0,0,1,1" id="u441ed1cb" class="ne-image">

# 5. Driver Development

## 5.1. Ethernet

#### Common Configuration

`kernel/arch/arm/boot/dts/rk3562.dtsi`

```bash
gmac0: ethernet@ffa80000 {
		compatible = "rockchip,rk3562-gmac", "snps,dwmac-4.20a";
		reg = <0x0 0xffa80000 0x0 0x10000>;
		interrupts = <GIC_SPI 73 IRQ_TYPE_LEVEL_HIGH>,
			     <GIC_SPI 70 IRQ_TYPE_LEVEL_HIGH>;
		interrupt-names = "macirq", "eth_wake_irq";
		rockchip,grf = <&sys_grf>;
		rockchip,php_grf = <&ioc_grf>;
		clocks = <&cru CLK_GMAC_125M_CRU_I>, <&cru CLK_GMAC_50M_CRU_I>,
			 <&cru PCLK_GMAC>, <&cru ACLK_GMAC>;
		clock-names = "stmmaceth", "clk_mac_ref",
			      "pclk_mac", "aclk_mac";
		resets = <&cru SRST_A_GMAC>;
		reset-names = "stmmaceth";
		rockchip,csu = <&csu CSU_GMAC_ACLK>, <&csu CSU_GMAC_PCLK>;
		rockchip,csu-names = "aclk", "pclk";

		snps,mixed-burst;
		snps,tso;

		snps,axi-config = <&gmac0_stmmac_axi_setup>;
		snps,mtl-rx-config = <&gmac0_mtl_rx_setup>;
		snps,mtl-tx-config = <&gmac0_mtl_tx_setup>;
		status = "disabled";

		mdio0: mdio {
			compatible = "snps,dwmac-mdio";
			#address-cells = <0x1>;
			#size-cells = <0x0>;
		};

		gmac0_stmmac_axi_setup: stmmac-axi-config {
			snps,wr_osr_lmt = <4>;
			snps,rd_osr_lmt = <8>;
			snps,blen = <0 0 0 0 16 8 4>;
		};

		gmac0_mtl_rx_setup: rx-queues-config {
			snps,rx-queues-to-use = <1>;
			queue0 {};
		};

		gmac0_mtl_tx_setup: tx-queues-config {
			snps,tx-queues-to-use = <1>;
			queue0 {};
		};
	};
```

#### Board-Level Configuration

```bash
&gmac0 {
	phy-mode = "rgmii";
	clock_in_out = "input";

	snps,reset-gpio = <&gpio3 RK_PC1 GPIO_ACTIVE_LOW>;
	snps,reset-active-low;
	/* Reset time is 20ms, 100ms for rtl8211f */
	snps,reset-delays-us = <0 50000 100000>;

	//RTL8811
	// tx_delay = <0x3c>;
	// rx_delay = <0x2f>;

	tx_delay = <0x2c>;
	rx_delay = <0x35>;

	pinctrl-names = "default";
	pinctrl-0 = <&rgmiim0_miim
		     &rgmiim0_tx_bus2
		     &rgmiim0_rx_bus2
		     &rgmiim0_rgmii_clk
		     &rgmiim0_rgmii_bus
			 &rgmiim0_clk>;

	phy-handle = <&rgmii_phy>;
	status = "okay";
};

&mdio0 {
	rgmii_phy: phy@1 {
		compatible = "ethernet-phy-ieee802.3-c22";
		reg = <0x1>;
	};
};
```

## 5.2. LCD

IDO-EVB6208-V1A has one MIPI display interface and one HDMI display interface.

#### Enable MIPI Display:

```bash
// SPDX-License-Identifier: (GPL-2.0+ OR MIT)
/*
 * Copyright (c) 2022 Rockchip Electronics Co., Ltd.
 *
 */

#include <dt-bindings/display/drm_mipi_dsi.h>
#include <dt-bindings/gpio/gpio.h>
#include <dt-bindings/pinctrl/rockchip.h>

#include "rk3562.dtsi"
#include "rk3562-linux.dtsi"
#include "rk3562-rk809.dtsi"
#include <dt-bindings/sensor-dev.h>
#include <dt-bindings/input/input.h>


/ {
	backlight: backlight {
		compatible = "pwm-backlight";
		//pwms = <&pwm4 0 25000 0>;
		pwms = <&pwm12 0 25000 0>;
		brightness-levels = <
			  0  20  20  21  21  22  22  23
			 23  24  24  25  25  26  26  27
			 27  28  28  29  29  30  30  31
			 31  32  32  33  33  34  34  35
			 35  36  36  37  37  38  38  39
			 40  41  42  43  44  45  46  47
			 48  49  50  51  52  53  54  55
			 56  57  58  59  60  61  62  63
			 64  65  66  67  68  69  70  71
			 72  73  74  75  76  77  78  79
			 80  81  82  83  84  85  86  87
			 88  89  90  91  92  93  94  95
			 96  97  98  99 100 101 102 103
			104 105 106 107 108 109 110 111
			112 113 114 115 116 117 118 119
			120 121 122 123 124 125 126 127
			128 129 130 131 132 133 134 135
			136 137 138 139 140 141 142 143
			144 145 146 147 148 149 150 151
			152 153 154 155 156 157 158 159
			160 161 162 163 164 165 166 167
			168 169 170 171 172 173 174 175
			176 177 178 179 180 181 182 183
			184 185 186 187 188 189 190 191
			192 193 194 195 196 197 198 199
			200 201 202 203 204 205 206 207
			208 209 210 211 212 213 214 215
			216 217 218 219 220 221 222 223
			224 225 226 227 228 229 230 231
			232 233 234 235 236 237 238 239
			240 241 242 243 244 245 246 247
			248 249 250 251 252 253 254 255
		>;
		default-brightness-level = <200>;
	};

	vcc3v3_lcd_n: vcc3v3-lcd0-n {
		compatible = "regulator-fixed";
		regulator-name = "vcc3v3_lcd_n";
		regulator-boot-on;
		regulator-state-mem {
			regulator-off-in-suspend;
		};
	};
};

&display_subsystem {
	status = "okay";
};

&dsi {
	status = "okay";
	//rockchip,lane-rate = <1454>;
	dsi_panel: panel@0 {
		status = "okay";
		compatible = "simple-panel-dsi";
		reg = <0>;
		power-supply = <&vcc3v3_lcd_n>;
		pinctrl-names = "default";
		backlight = <&backlight>;
		pinctrl-0 = <&panel_gpio>;
		reset-gpios  = <&gpio0 RK_PC6 GPIO_ACTIVE_LOW>;
		reset-delay-ms = <60>;
		enable-delay-ms = <60>;
		prepare-delay-ms = <60>;
		unprepare-delay-ms = <60>;
		disable-delay-ms = <60>;
		init-delay-ms = <60>;


		dsi,flags = <(MIPI_DSI_MODE_VIDEO | MIPI_DSI_MODE_VIDEO_BURST |
			MIPI_DSI_MODE_LPM | MIPI_DSI_MODE_EOT_PACKET)>;



		dsi,format = <MIPI_DSI_FMT_RGB888>;
		dsi,lanes  = <4>;
		
		panel-init-sequence = [
			
			05 78 01 11
			05 14 01 29
		];


		panel-exit-sequence = [
			05 00 01 28    /* Display Off */
			05 00 01 10    /* Sleep In */
		];



		disp_timings0: display-timings { 
			native-mode = <&dsi_timing0>;
			dsi_timing0: timing0 {

			clock-frequency = <150000000>;
                	hactive = <1200>;
                	vactive = <1920>;
	                hback-porch = <120>;
        	        hfront-porch = <10>;
                	vback-porch = <10>;
                	vfront-porch = <14>;
                	hsync-len = <24>;
                	vsync-len = <20>;
                	hsync-active = <0>;
                	vsync-active = <0>;
                	de-active = <0>;
                	pixelclk-active = <0>;

			};
		};

		ports {
			#address-cells = <1>;
			#size-cells = <0>;

			port@0 {
				reg = <0>;
				panel_in_dsi: endpoint {
					remote-endpoint = <&dsi_out_panel>;
				};
			};
		};
	};

	ports {
		#address-cells = <1>;
		#size-cells = <0>;

		port@1 {
			reg = <1>;
			dsi_out_panel: endpoint {
				remote-endpoint = <&panel_in_dsi>;
			};
		};
	};
};

&display_subsystem {
        status = "okay";
};

&route_dsi {
	status = "okay";
};

&dsi_in_vp0 {
	status = "okay";
};

&video_phy {
	status = "okay";
};

&pwm12 {
        pinctrl-0 = <&pwm12m1_pins>;
        status = "okay";
};

&i2c3 {
	status = "okay";
	pinctrl-names = "default";
	pinctrl-0 = <&i2c3m0_xfer>;

	gt911@14 {
			compatible = "goodix,gt9xx";
			reg = <0x14>;
			pinctrl-names = "default";
	//		pinctrl-0 = <&touch_gpio>;
			goodix_irq_gpio = <&gpio0 RK_PC7 IRQ_TYPE_LEVEL_LOW>;
			goodix_rst_gpio = <&gpio0 RK_PC4 GPIO_ACTIVE_LOW>;
//			touchscreen-inverted-y;
//			touchscreen-swapped-x-y;
			status = "okay";
	};
};



&pinctrl {
	panel_pins {
		panel_gpio: panel-gpio {
			rockchip,pins = <0 RK_PC6 RK_FUNC_GPIO &pcfg_pull_none>;
		};
	};
};
```

#### Disable MIPI Display:

```bash
&dsi {
	status = "disabled";
  ...
}

&video_phy {
	status = "disabled";
};

&dsi_in_vp0 {
	status = "disabled";
};

&route_dsi {
	status = "disabled";
};
```

Set these statuses to `disabled` to turn off the display.

#### Notes

When configuring MIPI DSI, if abnormal phenomena occur, such as a black screen, stretched image, or noise in the display, check the following:

1. Whether the display timing is configured correctly, especially the DCLK configuration.
2. Whether the power-on/off timing is correct. In the `panel_simple_prepare` and `panel_simple_unprepare` functions in `kernel/drivers/gpu/drm/panel/panel-simple.c`, the power-on/off timing and GPIO ports configured in the device tree are called.

If you choose to enable the boot logo in the U-Boot stage, you also need to check the `panel_simple_prepare` and `panel_simple_unprepare` functions in `u-boot/drivers/video/drm/rockchip_panel.c`.

3. Use an oscilloscope to check whether the power-on timing is correct, mainly to confirm whether the timing between the LCD enable pin, reset pin, and screen power-on commands is correct.

#### Debugging Method

Obtain information about the Video Port currently in use in the system (and the connected display controller):

```bash
root@rk3562:/# cat /sys/kernel/debug/dri/0/summary
Video Port0: ACTIVE
    Connector:DSI-1	Encoder: DSI-127
	bus_format[100a]: RGB888_1X24
	overlay_mode[0] output_mode[0] color_space[0], eotf:0
    Display mode: 800x1280p60
	clk[73400] real_clk[73400] type[48] flag[a]
	H: 800 852 856 868
	V: 1280 1340 1358 1408
    Esmart0-win0: ACTIVE
	win_id: 0
	format: XR24 little-endian (0x34325258) SDR[0] color_space[0] glb_alpha[0xff]
	rotate: xmirror: 0 ymirror: 0 rotate_90: 0 rotate_270: 0
	csc: y2r[0] r2y[0] csc mode[0]
	zpos: 0
	src: pos[0, 0] rect[800 x 1280]
	dst: pos[0, 0] rect[800 x 1280]
	buf[0]: addr: 0x00000000fa82a000 pitch: 3200 offset: 0
```

Generally, if you encounter a problem where the screen cannot display, you need to run the above command first to check whether the connection status and resolution are correct.

### 5.4. RTC

IDO-EVB6208-V1 uses the HYM8563 as the RTC (_Real Time Clock_). An RTC battery must be connected to power the RTC chip to ensure that the RTC can run normally after a short period of system power loss.

DTS configuration reference: `kernel/arch/arm/boot/dts/ido-evb6208-v1a-mipi.dts`

Driver reference: `kernel/drivers/rtc/rtc-hym8563.c`

The usage of RTC under Linux is as follows:

```bash
# Synchronize network time
$ ntpdate cn.pool.ntp.org

# View the current RTC date and time:
$ cat /sys/class/rtc/rtc1/date
2021-01-01

$ cat /sys/class/rtc/rtc1/time
17:18:14

$ View system time
$ date 
Wed Mar 12 18:46:59 CST 2025

# Set system time
$ date -s "2024-10-09 14:02:30"

# Adjust the RTC time to be consistent with the current system time
$ hwclock -w

# Get the current hardware RTC time (the time read after power-off restart has no large deviation)
$ hwclock -r 
2024-10-09 14:02:35.945604+00:00

# Set the RTC time to the system time
hwclock --systohc
```

### 5.5. UART

##### DTS Configuration

```bash
&uart3 {
	status = "okay";
	pinctrl-names = "default";
	pinctrl-0 = <&uart3m1_xfer>;
};
```

After the serial port is configured, the corresponding software node for the hardware interface is:

```bash
UART3:   /dev/ttyS3
```

##### Send/Receive Test

Use `microcom` to perform a serial port send/receive test. The command is as follows:

```bash
root@rk3562:~# microcom -s 115200 /dev/ttyS3
```

**<font style="color:#DF2A3F;">Note:</font>** After the test is complete, press Ctrl+x to exit.