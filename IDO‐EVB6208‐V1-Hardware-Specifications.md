---

# 1. <font style="color:rgb(31, 35, 40);">Technical Specifications</font>

## 1.1. <font style="color:rgb(31, 35, 40);">Hardware Parameters</font>

<font style="color:rgb(0,0,0);">The hardware parameters are listed in the table below:</font>

| <font style="color:rgb(0,0,0);">Basic Parameters</font> | |
| :---: | --- |
| <font style="color:rgb(0,0,0);">SOC</font> | <font style="color:rgb(0,0,0);">RockChip RK3562/RK3562J</font> |
| <font style="color:rgb(0,0,0);">CPU</font> | <font style="color:rgb(0,0,0);">Quad-core 64-bit Cortex-A53 processor, maximum clock frequency 2.0GHz</font> |
| <font style="color:rgb(0,0,0);">GPU</font> | <font style="color:rgb(0,0,0);">ARM G52 2EE</font><br/><font style="color:rgb(0,0,0);">Supports OpenGL ES 1.1/2.0/3.2, OpenCL 2.0, Vulkan 1.1</font><br/><font style="color:rgb(0,0,0);">Embedded high-performance 2D acceleration hardware</font> |
| <font style="color:rgb(0,0,0);">NPU</font> | <font style="color:rgb(0,0,0);">1TOPS neural network acceleration engine</font><br/><font style="color:rgb(0,0,0);">Supports integer 8, integer 16, float point 16, bfloat point 16 and tf32 neural network operations</font><br/><font style="color:rgb(0,0,0);">Supports deep learning frameworks: TensorFlow, TF-lite, Pytorch, Caffe, ONNX, MXNet, Keras, Darknet</font> |
| <font style="color:rgb(0,0,0);">VPU</font> | <font style="color:rgb(0,0,0);">Supports 4K 30fps H.265/H.264/VP9 video decoding</font><br/><font style="color:rgb(0,0,0);">Supports 1080P 60fps H.264 video encoding</font><br/><font style="color:rgb(0,0,0);">Supports 13M ISP and HDR</font> |
| <font style="color:rgb(0,0,0);">Memory</font> | <font style="color:rgb(0,0,0);">LPDDR4/LPDDR4X, 2GB/4GB by default (up to 8GB)</font> |
| <font style="color:rgb(0,0,0);">Storage</font> | <font style="color:rgb(0,0,0);">eMMC 16GB/32GB by default (16GB/32GB/64GB optional)</font> |
| <font style="color:rgb(0,0,0);">Hardware Parameters</font> | |
| <font style="color:rgb(0,0,0);">Ethernet</font> | <font style="color:rgb(0,0,0);">Supports 1 UTP port, communicating with the main controller chip through 1 RGMII interface (1000 Mbps)</font><br/><font style="color:rgb(0,0,0);">Supports 1 PCIE gigabit Ethernet port (1000 M bps) (multiplexed with the M.2 interface/USB3.0/PCIE Ethernet port)</font> |
| <font style="color:rgb(0,0,0);">Wireless Network</font> | <font style="color:rgb(0,0,0);">Integrated WIFI6 module, supporting 802.11a/b/g/n/ac/ax +Bluetooth v5.4</font> |
| <font style="color:rgb(0,0,0);">Display</font> | <font style="color:rgb(0,0,0);"></font><font style="color:rgb(0,0,0);">Video output: </font><br/><font style="color:rgb(0,0,0);">·</font><font style="color:rgb(0,0,0);"> </font><font style="color:rgb(0,0,0);">1 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">MIPI DSI</font><br/><font style="color:rgb(0,0,0);">·</font><font style="color:rgb(0,0,0);"> </font><font style="color:rgb(0,0,0);">1 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">HDMI (multiplexed with MIPI DSI, choose one of the two)</font><br/><font style="color:rgb(0,0,0);"></font><font style="color:rgb(0,0,0);">Video input: </font><br/><font style="color:rgb(0,0,0);">·</font><font style="color:rgb(0,0,0);"> </font><font style="color:rgb(0,0,0);">2 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">4 Lane MIPI CSI</font> |
| <font style="color:rgb(0,0,0);">Audio Interface</font> | <font style="color:rgb(0,0,0);">1 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">Speaker, left and right dual-channel speaker output (4</font><font style="color:rgb(0,0,0);">Ω</font><font style="color:rgb(0,0,0);">3W)</font><br/><font style="color:rgb(0,0,0);">1 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">3.5mm 4-pole headphone jack</font><br/><font style="color:rgb(0,0,0);">1 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">Mic</font> |
| <font style="color:rgb(0,0,0);">USB</font> | <font style="color:rgb(0,0,0);">1 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">Type-C (USB2.0 OTG)</font><br/><font style="color:rgb(0,0,0);">2 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">USB 2.0 HOST (standard TYPE-A)</font> |
| <font style="color:rgb(0,0,0);">Expansion Interface</font> | <font style="color:rgb(0,0,0);">1 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">Debug UART TTL</font><br/><font style="color:rgb(0,0,0);">1 </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">TP connector (I2C)</font> |
| <font style="color:rgb(0,0,0);">Other</font> | |
| <font style="color:rgb(0,0,0);">Main board dimensions</font> | <font style="color:rgb(0,0,0);">120mm </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">80mm </font><font style="color:rgb(0,0,0);">× </font><font style="color:rgb(0,0,0);">1.6mm</font> |

---

## 1.2. <font style="color:rgb(0,0,0);">Operating Environment</font>

<font style="color:rgb(0,0,0);">The operating environment is listed in the table below:</font>

| <font style="color:rgb(0,0,0);">Operating Environment</font> | |
| :---: | --- |
| <font style="color:rgb(0,0,0);">Operating temperature</font> | <font style="color:rgb(0,0,0);">0 to +70°C [RK3562]</font> |
| <font style="color:rgb(0,0,0);">Operating humidity</font> | <font style="color:rgb(0,0,0);">0 to +90% RH, non-condensing</font> |
| <font style="color:rgb(0,0,0);">Storage temperature</font> | -40～+85℃ |

---

## 1.3. <font style="color:rgb(0,0,0);">System Support</font>

<font style="color:rgb(0,0,0);">The system support is listed in the table below:</font>

| <font style="color:rgb(0,0,0);">No.</font> | <font style="color:rgb(0,0,0);">Operating System</font> | <font style="color:rgb(0,0,0);">Support</font> | <font style="color:rgb(0,0,0);">Description</font> |
| :---: | :---: | :---: | :---: |
| 1 | Android | - [x]  | / |
| 2 | Debian | - [x]  | / |
| 3 | Ubuntu | - [x]  | / |
| 4 | Buildroot | - [x]  | / |

---

# 2. <font style="color:rgb(0,0,0);">Electrical Characteristics</font>

## 2.1. <font style="color:rgb(0,0,0);">Standard Power Supply</font>

<font style="color:rgb(0,0,0);">The standard power supply is listed in the table below:</font>

| <font style="color:rgb(0,0,0);">Attribute</font> | | <font style="color:rgb(0,0,0);">Min.</font> | <font style="color:rgb(0,0,0);">Typ.</font> | <font style="color:rgb(0,0,0);">Max.</font> |
| :---: | --- | :---: | :---: | :---: |
| <font style="color:rgb(0,0,0);">Standard power supply</font> | <font style="color:rgb(0,0,0);">Voltage</font> | 9V | 12V | 26V |
| | <font style="color:rgb(0,0,0);">Current</font> | / | / | / |

## 2.2. <font style="color:rgb(0,0,0);">Bare Board Operating Current</font>

<font style="color:rgb(0,0,0);">Bare board operating current: the operating current with no peripherals connected, as listed in the table below:</font>

| <font style="color:rgb(0,0,0);">Attribute</font> | | <font style="color:rgb(0,0,0);">Typ.</font> | <font style="color:rgb(0,0,0);">Max.</font> |
| :---: | --- | :---: | :---: |
| <font style="color:rgb(0,0,0);">Standard power supply</font><br/><font style="color:rgb(0,0,0);">      (12V adapter)</font> | <font style="color:rgb(0,0,0);">Idle desktop operating current</font> | 0.190A | / |
| | <font style="color:rgb(0,0,0);">Standby current</font> | 0.029A | / |
| | <font style="color:rgb(0,0,0);">Power-off current</font> | ＜1mA | / |