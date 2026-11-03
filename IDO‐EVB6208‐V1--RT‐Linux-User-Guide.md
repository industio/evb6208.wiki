# 1. Preempt-RT

## 1.1 Configuration and Compilation

### 1.1.1 Switch Branch

```bash
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ git checkout EVB6208-Buildroot2024-Debian12-Ubuntu20-Preempt-RT 
M	rkbin/idblock.img
Already on 'EVB6208-Buildroot2024-Debian12-Ubuntu20-Preempt-RT'
Your branch is up to date with 'origin/EVB6208-Buildroot2024-Debian12-Ubuntu20-Preempt-RT'.
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ git branch 
  EVB6208-Buildroot2024-Debian12-Ubuntu20
* EVB6208-Buildroot2024-Debian12-Ubuntu20-Preempt-RT
  EVB6208-Buildroot2024-Debian12-Ubuntu20-XENOMAI-RT
  master

```

### 1.1.2 Select Project

```bash
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ ./build.sh lunch
Log colors: message notice warning error fatal

Log saved at /mnt/5c953a98-9ee6-45b9-8cea-a2898eb313d7/mhk/rk/rk3562/rk3562_linux-250415/output/sessions/2025-05-21_18-07-11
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

### 1.1.3 Compile

```bash
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ ./build.sh
```

## 1.2 Test Real-Time Performance

### 1.2.1 Test Preparation

```bash
root@rk3562:/# echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor

root@rk3562:/# echo 2 > /proc/sys/vm/overcommit_memory
```

### 1.2.2 <font style="color:rgb(0,0,0);">No-Load Test</font>

```bash
root@rk3562:/# cyclictest -c 0 -m -t 4 -p 99
```

### <font style="color:rgb(0,0,0);">1.2.3 Stress Test</font>

```bash
root@rk3562:/# stress -c 4 --io 2 --vm 1 --vm-bytes 256M --timeout 1000000s &
root@rk3562:/# cyclictest -c 0 -m -t 4 -p 99
```

### <font style="color:rgb(0,0,0);">1.2.4 </font>Test Results

No-load test for half an hour:

```bash
T: 0 (  782) P:99 I:1000 C:2324331 Min:      3 Act:    3 Avg:    3 Max:      29
T: 1 (  783) P:99 I:1500 C:1549549 Min:      3 Act:    3 Avg:    3 Max:      35
T: 2 (  784) P:99 I:2000 C:1162158 Min:      3 Act:    3 Avg:    3 Max:      33
T: 3 (  785) P:99 I:2500 C: 929724 Min:      3 Act:    5 Avg:    3 Max:      52
```

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20RT-Linux%20User%20Guide/image2.png" width="550.4333333333333" title="" crop="0,0,1,1" id="u493fc1ff" class="ne-image">

Stress test for 4 hours:

```bash
T: 0 ( 1361) P:99 I:1000 C:14462201 Min:      3 Act:    5 Avg:    4 Max:      30
T: 1 ( 1362) P:99 I:1500 C:9641460 Min:      3 Act:    6 Avg:    4 Max:      37
T: 2 ( 1363) P:99 I:2000 C:7231082 Min:      3 Act:    3 Avg:    4 Max:      24
T: 3 ( 1364) P:99 I:2500 C:5784858 Min:      3 Act:    4 Avg:    4 Max:      37
```

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20RT-Linux%20User%20Guide/image3.png" width="588" title="" crop="0,0,1,1" id="u6ea94438" class="ne-image">

# 2. Xenomai-RT

## 2.1 Configuration and Compilation

### 2.1.1 Switch Branch

```bash
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ git checkout EVB6208-Buildroot2024-Debian12-Ubuntu20-XENOMAI-RT 
M	rkbin/idblock.img
Already on 'EVB6208-Buildroot2024-Debian12-Ubuntu20-XENOMAI-RT'
Your branch is up to date with 'origin/EVB6208-Buildroot2024-Debian12-Ubuntu20-XENOMAI-RT'.
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ git branch 
  EVB6208-Buildroot2024-Debian12-Ubuntu20
  EVB6208-Buildroot2024-Debian12-Ubuntu20-Preempt-RT
* EVB6208-Buildroot2024-Debian12-Ubuntu20-XENOMAI-RT
  master
```

### 2.1.2 Select Project

```bash
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ ./build.sh lunch
Log colors: message notice warning error fatal

Log saved at /mnt/5c953a98-9ee6-45b9-8cea-a2898eb313d7/mhk/rk/rk3562/rk3562_linux-250415/output/sessions/2025-05-21_18-07-11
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

### 2.1.3 Compile Buildroot

```bash
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ ./build.sh buildroot

```

### 2.1.4 Compile Kernel

```bash
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ cd kernel

mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ ../buildroot/output/rockchip_rk3562/build/xenomai-v3.2.2/scripts/prepare-kernel.sh --arch=arm64
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415/kernel$ cd -
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ ./build.sh kernel
```

### 2.1.5 Compile Full Package

```bash
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ ./build.sh
```

## 2.2 Test Real-Time Performance

### 2.2.1 Test Preparation

```bash
root@rk3562:/# echo performance > /sys/devices/system/cpu/cpufreq/policy0/scaling_governor


root@rk3562:/# echo 2 > /proc/sys/vm/overcommit_memory
root@rk3562:/# echo 0 > /proc/xenomai/latency
```

### 2.2.2 <font style="color:rgb(0,0,0);">No-Load Test</font>

```bash
# Calibrate
root@rk3562:/# echo 0 > /proc/xenomai/latency

root@rk3562:/# /usr/demo/cyclictest -c 0 -m -t 4 -p 99
```

### <font style="color:rgb(0,0,0);">2.2.3 Stress Test</font>

```bash
# Calibrate
root@rk3562:/# echo 0 > /proc/xenomai/latency

root@rk3562:/# stress -c 4 --io 2 --vm 1 --vm-bytes 256M --timeout 1000000s &
root@rk3562:/# /usr/demo/cyclictest -c 0 -m -n -t 4 -p 99
```

### <font style="color:rgb(0,0,0);">2.2.4 </font>Test Results

Stress test:

```bash
T: 0 ( 1124) P:99 I:1000 C:3382436 Min:      1 Act:    3 Avg:    3 Max:      41
T: 1 ( 1125) P:99 I:1500 C:2254949 Min:      2 Act:    3 Avg:    3 Max:      34
T: 2 ( 1126) P:99 I:2000 C:1691206 Min:      2 Act:    4 Avg:    4 Max:      24
T: 3 ( 1127) P:99 I:2500 C:1352960 Min:      2 Act:    5 Avg:    4 Max:      32
```

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20RT-Linux%20User%20Guide/image4.png" width="543.0833333333334" title="" crop="0,0,1,1" id="u72c508bc" class="ne-image">

# 3. CPU Isolation

## 3.1 Modify DTS Configuration

```shell
mhkwork@dell-PowerEdge-R430:~/work/rk/rk3562/rk3562_linux-250415$ vim kernel/arch/arm64/boot/dts/rockchip/rk3562-linux.dtsi
/ {
        aliases {
                mmc0 = &sdhci;
                mmc1 = &sdmmc0;
                mmc2 = &sdmmc1;
        };

        chosen: chosen {
                bootargs = "earlycon=uart8250,mmio32,0xff210000 console=ttyFIQ0 root=PARTUUID=614e0000-0000 rw rootwait isolcpus=3";
        };
```

Add the parameter `isolcpus=3`		// Isolates the fourth CPU core

Recompile the kernel:

```shell
$ ./build.sh kernel
```

## 3.2 Check Isolated CPU

Flash the compiled kernel again and boot it, then check the isolated CPU:

```shell
root@rk3562:/# cat /sys/devices/system/cpu/isolated 
3
```

## 3.3 CPU Isolation Test

### 3.3.1 Preempt-RT

```shell
root@rk3562:/# taskset -c 3 cyclictest -t 1 -p 99 -m -S -D 1d
# /dev/cpu_dma_latency set to 0us
policy: fifo: loadavg: 0.33 0.14 0.05 1/230 1471

T: 0 ( 1470) P:99 I:1000 C:   3845 Min:      3 Act:    5 Avg:    3 Max:       7
```

### 3.3.2 Xenomai-RT

```bash
root@rk3562:/# taskset -c 3 /usr/demo/cyclictest -c 0 -m -n -t 1 -p 99
# /dev/cpu_dma_latency set to 0us
policy: fifo: loadavg: 7.21 3.41 1.33 8/171 1188

T: 0 ( 1187) P:99 I:1000 C:   3677 Min:      2 Act:    2 Avg:    3 Max:      13
```

## 3.4 Advantages of CPU Isolation

1. **Significantly Improved Latency Stability**
    - The isolated CPU will not be preempted by other system tasks (including background processes and kernel threads).
    - The `Max` latency of cyclictest can usually be reduced from tens of microseconds to within 5~10us.
2. **Enhanced Predictability of Real-Time Tasks**
    - Place real-time tasks on the isolated CPU to ensure that their period and execution are not disturbed.
3. **Higher Determinism Combined with PREEMPT-RT**
    - Running `SCHED_FIFO` or `SCHED_DEADLINE` tasks on the isolated CPU can achieve near hard real-time performance.