
# 1. Board Introduction

IDO-EVB6208-V1A is an evaluation board designed with Rockchip's new-generation 64-bit processor RK3562 (Quad-core ARM Cortex-A53, max frequency 2.0GHz). It supports up to 8GB RAM and has a built-in independent NPU, which can be used for lightweight AI applications. RK3562 has various interfaces such as PCIE2.1 / USB3.0 OTG / dual Ethernet, supports multiple video input/output interfaces, and can be used in IoT gateways, tablet computers, smart home, educational electronics, industrial display, industrial control, and other customized markets.

The front interface diagram of IDO-EVB6208-V1A is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId6.png" width="965" title="" crop="0,0,1,1" id="ub55d9fdc" class="ne-image">

The rear interface diagram of IDO-EVB6208-V1A is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId7.png" width="800" title="" crop="0,0,1,1" id="u999826ce" class="ne-image">

# 2. Display Connection

## 2.1 MIPI Display

MIPI display, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId8.png" width="827" title="" crop="0,0,1,1" id="u6cfd7ff4" class="ne-image">

**<font style="color:#DF2A3F;">Note:</font>** The display FPC connects upward, and the TP FPC connects downward.

## 2.2 HDMI Display

HDMI display, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId9.png" width="600" title="" crop="0,0,1,1" id="Y5M8w" class="ne-image">

# 3. Debug UART Connection

The mainboard reserves a DEBUG UART interface, which can be used to view log information output by UBOOT, the kernel, and system software. Without a display, you can modify and deploy system software through the debug UART terminal.

## 3.1 USB-to-UART Driver Installation

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId10.png" width="600" title="" crop="0,0,1,1" id="u3a16d4ad" class="ne-image">

USB-to-UART module driver and driver installation video.

Please obtain it from the following path: `https://www.dropbox.com/home/EVB6208/4.Software%20information/Tools`

## 3.2 USB-to-UART Connection

The connection method between the debug serial port and the USB-to-UART module is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId11.png" width="600" title="" crop="0,0,1,1" id="u64c96f23" class="ne-image">

After connection, click Host Device Manager -> Ports to view the recognized corresponding port number, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId12.png" width="775" title="" crop="0,0,1,0.5867" id="HSBqh" class="ne-image">

# 4. Power-On and Precautions

Rated voltage of the mainboard: 12V.

Current requirement: not less than 1A.

Connect the power adapter through the J2 DC005 jack (inner diameter 2mm, outer diameter 6mm), as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId13.png" width="600" title="" crop="0,0,1,1" id="u82016159" class="ne-image">

**<font style="color:#DF2A3F;">When using the mainboard, please pay special attention to the following matters:</font>**

1. After removing the mainboard from the package, confirm that there are no pins or other short circuits caused by transportation before powering on.
2. Electronic products are very sensitive to static electricity. Before handling the mainboard, wear an anti-static wrist strap or anti-static gloves to discharge static electricity from your body.
3. Insert and remove components only when powered off. Before connecting the power connector to the mainboard, confirm that the power supply is off to avoid instantaneous power surges damaging sensitive components.
4. When connecting peripherals through cables, ensure that the pin definitions of the peripherals match the mainboard interface to avoid short circuits or board damage caused by incorrect wire sequence.
5. When connecting peripherals such as USB/expansion sockets, pay attention to current limits.
6. When connecting serial ports and CAN ports, pay attention to whether the serial port level matches, and avoid connecting UART to RS232 or RS485 levels. For UART/RS232, note RX-TX cross connection. For RS485/CAN interfaces, note A-A/B-B and H-H/L-L.
7. When selecting a power supply, ensure that the voltage and current meet the power requirements of the mainboard and peripherals.
8. When designing the complete product, consider mainboard heat dissipation and height restrictions.
9. When the mainboard is not in use, place it on an anti-static desk mat or seal it in an anti-static bag.

# 5. Debug Tool Installation

## 5.1 Install Debug Terminal Tool

Install MobaXterm. Please obtain it from the following path: `https://www.dropbox.com/home/EVB6208/4.Software%20information/Tools`

## 5.2 Install ADB Tool

Please obtain the ADB tool package from the following path: `https://www.dropbox.com/home/EVB6208/4.Software%20information/Tools`. For specific usage of the ADB tool, refer to `readme.txt` under the compressed package.

# 6. Debug Methods

## 6.1 Serial Debug

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId14.png" width="643.2" title="" crop="0,0,1,1" id="u55fe50ca" class="ne-image">

1. Change Serial port to the COM port found in Device Manager.
2. Set Speed(bps) to 1500000.
3. Click the [OK] button, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId15.png" width="643.2" title="" crop="0,0,1,1" id="u46d11fa2" class="ne-image">

The result is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId16.png" width="515.2000122070312" title="" crop="0,0,1,1" id="uf0d3bb22" class="ne-image">

## 6.2 ADB Debug

1. Use a TYPE-A to TYPE-C <font style="color:#DF2A3F;">data cable</font> to connect the USB OTG interface (J1) in the red box below to the USB interface on the PC, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId17.png" width="600" title="" crop="0,0,1,1" id="u5b893d0e" class="ne-image">

2. Connect power to the mainboard. After the system boots, an Android Device will be recognized in Device Manager, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId18.png" width="500" title="" crop="0,0,1,1" id="hNfnk" class="ne-image">

## 6.3 SSH Debug

The Linux system on the mainboard supports SSH debug. The default login account and password are:

1. Account: `root`
2. Password: `123456`
3. Port: `22`

SSH debug is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId19.png" width="1000" title="" crop="0,0,1,1" id="ua3a46fec" class="ne-image">

# 7. Firmware Flashing

## 7.1 Driver Installation

Win10/Win11 is recommended.

1. Driver software `DriverAssitant_v5.11.zip`, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId20.png" width="500" title="" crop="0,0,1,1" id="uji4b" class="ne-image">

2. After downloading, first unzip `DriverAssitant_v5.11.zip`, enter the unzipped directory, and double-click to run `DriverInstall.exe`, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId21.png" width="500" title="" crop="0,0,1,1" id="i41Lw" class="ne-image">

3. In the pop-up window, click the [Driver Installation] button, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId22.png" width="500" title="" crop="0,0,1,1" id="jOB6d" class="ne-image">

4. The pop-up window indicates installation is complete. Click the [OK] button. The driver installation completion is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId23.png" width="500" title="" crop="0.0267,0.0043,0.8367,0.8526" id="eVpLL" class="ne-image">

## 7.2 RK Flashing Tool

1. Flashing software `RKDevTool_Release_v2.95.zip`, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId24.png" width="500" title="" crop="0,0,1,1" id="LN8Jh" class="ne-image">

2. Unzip `RKDevTool_Release_v2.95.zip`, enter the unzipped directory, and double-click to run `RKDevTool.exe`, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId25.png" width="500" title="" crop="0,0,1,1" id="x2BIL" class="ne-image">

3. After running successfully, the flashing software interface pops up, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId26.png" width="500" title="" crop="0,0,1,1" id="SgQVP" class="ne-image">

## 7.3 Enter Flashing Mode

There are three methods to enter flashing mode below; choose one.

### 7.3.1 Loader Mode

**<font style="color:#DF2A3F;">Note:</font>** Enter LOADER mode only when the mainboard has already been flashed with firmware and the firmware can run normally.

1. Disconnect power from the device (9-26V), as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId27.png" width="600" title="" crop="0,0,1,1" id="FYAU0" class="ne-image">

2. Use a TYPE-A to TYPE-C <font style="color:#DF2A3F;">data cable</font> to connect one end to the host and the other end to the development board, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId28.png" width="600" title="" crop="0,0,1,1" id="BiaQr" class="ne-image">

3. Press and hold the RECOVERY key on the device, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId29.png" width="600" title="" crop="0,0,1,1" id="ue4511a90" class="ne-image">

4. Connect power to the device. After about two seconds, the flashing software will recognize "**Found one LOADER device**", as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId30.png" width="500" title="" crop="0,0,1,1" id="JEzjt" class="ne-image">

### 7.3.2 Command Mode

**<font style="color:#DF2A3F;">Note:</font>** Enter LOADER mode only when the mainboard has already been flashed with firmware and the firmware can run normally.

1. Use a TYPE-A to TYPE-C <font style="color:#DF2A3F;">data cable</font> to connect one end to the host and the other end to the development board, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId31.png" width="600" title="" crop="0,0,1,1" id="QajyH" class="ne-image">

2. Connect power to the device (9-26V), as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId32.png" width="600" title="" crop="0,0,1,1" id="GZ1No" class="ne-image">

3. In the terminal, enter `adb devices` to confirm connection to the device, then enter `adb reboot loader` to enter flashing mode, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId33.png" width="771" title="" crop="0,0,1,1" id="i8xCn" class="ne-image">

### 7.3.3 Maskrom Mode

This method is mainly the last resort when the system cannot boot and cannot enter Loader mode.

1. Disconnect power from the device.
2. Use a TYPE-A to TYPE-C <font style="color:#DF2A3F;">data cable</font> to connect one end to the host and the other end to the development board, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId34.png" width="600" title="" crop="0,0,1,1" id="aisS8" class="ne-image">

**<font style="color:#DF2A3F;">Note:</font>** The USB OTG interface supports USB2.0/3.0 male-to-male data cables.

3. Short the test point on the mainboard and hold it; the location is shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId35.png" width="600" title="" crop="0,0,1,1" id="ue5d3706d" class="ne-image">

4. Connect power and power on the development board. After recognition, you can release the short point and correctly recognize "**Found one MASKROM device**", as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId36.png" width="500" title="" crop="0,0,1,1" id="iLTjj" class="ne-image">

## 7.4 Flashing Steps

### 7.4.1 Firmware Selection

Click [Upgrade Firmware] -> [Firmware] to select the firmware to flash, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId37.png" width="500" title="" crop="0,0,1,1" id="vBCbo" class="ne-image">

Select firmware; here, the Buildroot full package firmware is used as an example, as shown below:

<font style="color:#DF2A3F;">The corresponding firmware network disk path is `SDK/EVB3562-Linux/Buildroot`</font>

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId38.png" width="500" title="" crop="0,0,1,1" id="qrGTD" class="ne-image">

### 7.4.2 Firmware Flashing

After firmware loading is complete, chip information will be displayed. Confirm that the development board and chip information match, then click [Upgrade], as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId39.png" width="500" title="" crop="0,0,1,1" id="S4tMv" class="ne-image">

After flashing is complete, a download success prompt will appear on the right. After the mainboard finishes flashing, wait for the system to boot completely; the bottom of the software will display "**Found one ADB device**", indicating successful flashing, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId40.png" width="500" title="" crop="0,0,1,1" id="lf23X" class="ne-image">

### 7.4.3 Erase (Optional)

If the above methods cannot flash normally, try erasing the storage and then flashing again.

Click [Advanced], then click the [Erase All] button, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId41.png" width="500" title="" crop="0,0,1,1" id="dSDi2" class="ne-image">

**<font style="color:#DF2A3F;">Note:</font>** Erase flashing will clear data written by RK write-number tools such as SN and MAC address. Do not erase unless necessary!

# 8. Camera Connection

The onboard MIPI CSI Camera interfaces are located at J6 and J7, as shown below:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId42.png" width="826" title="" crop="0,0,1,1" id="u77cc5d4f" class="ne-image">

Corresponding camera models: ov13855 (J6) and sc850 (J7).

Camera connection methods are shown below:

SC850:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId43.png" width="3836" title="" crop="0,0,1,1" id="paqhR" class="ne-image">

OV13855:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO%E2%80%90EVB6208%E2%80%90V1%20Development%20Board%20Quick%20Start%20Guide/document_image_rId44.png" width="4492" title="" crop="0,0,1,1" id="tJL8G" class="ne-image">