# 1. Introduction

This document demonstrates how to install Docker on Ubuntu/Debian systems based on the RK3562 series mainboards. The method applies to the entire RK3562 product series.

**<font style="color:#DF2A3F;">Note:</font>** The evb6208-v1 Ubuntu firmware supports Docker by default.

# 2. Kernel Configuration

**<font style="color:#DF2A3F;">Note:</font>** This operation is performed under the SDK.

Use the `check_config.sh` script to check whether the current kernel configuration is suitable for Docker. The script can be downloaded from GitHub: [https://github.com/opencontainers/runc/blob/main/script/check-config.sh](https://github.com/opencontainers/runc/blob/main/script/check-config.sh)

Usage example:

```plain
# ./check_config.sh ./kernel/.config
info: reading kernel config from ./kernel/.config ...

Generally Necessary:
- cgroup hierarchy: properly mounted [/sys/fs/cgroup]
- apparmor: enabled and tools installed
- CONFIG_NAMESPACES: enabled
- CONFIG_NET_NS: enabled
- CONFIG_PID_NS: enabled
- CONFIG_IPC_NS: enabled
- CONFIG_UTS_NS: enabled
- CONFIG_CGROUPS: enabled
- CONFIG_CGROUP_CPUACCT: enabled
- CONFIG_CGROUP_DEVICE: enabled
- CONFIG_CGROUP_FREEZER: enabled
- CONFIG_CGROUP_SCHED: enabled
- CONFIG_CPUSETS: enabled
- CONFIG_MEMCG: missing
- CONFIG_KEYS: enabled
- CONFIG_VETH: missing
- CONFIG_BRIDGE: missing
- CONFIG_BRIDGE_NETFILTER: missing
- CONFIG_IP_NF_FILTER: missing
- CONFIG_IP_NF_TARGET_MASQUERADE: missing
- CONFIG_NETFILTER_XT_MATCH_ADDRTYPE: missing
- CONFIG_NETFILTER_XT_MATCH_CONNTRACK: missing
- CONFIG_NETFILTER_XT_MATCH_IPVS: missing
- CONFIG_IP_NF_NAT: missing
- CONFIG_NF_NAT: missing
- CONFIG_POSIX_MQUEUE: missing

Optional Features:
- CONFIG_USER_NS: enabled
- CONFIG_SECCOMP: enabled
- CONFIG_SECCOMP_FILTER: enabled
- CONFIG_CGROUP_PIDS: missing
- CONFIG_MEMCG_SWAP: missing
- CONFIG_MEMCG_SWAP_ENABLED: missing
- CONFIG_BLK_CGROUP: missing
- CONFIG_BLK_DEV_THROTTLING: missing
- CONFIG_CGROUP_PERF: missing
- CONFIG_CGROUP_HUGETLB: missing
- CONFIG_NET_CLS_CGROUP: missing
- CONFIG_CGROUP_NET_PRIO: missing
- CONFIG_CFS_BANDWIDTH: enabled
- CONFIG_FAIR_GROUP_SCHED: enabled
- CONFIG_RT_GROUP_SCHED: missing
- CONFIG_IP_NF_TARGET_REDIRECT: missing
- CONFIG_IP_VS: missing
- CONFIG_IP_VS_NFCT: missing
- CONFIG_IP_VS_PROTO_TCP: missing
- CONFIG_IP_VS_PROTO_UDP: missing
- CONFIG_IP_VS_RR: missing
- CONFIG_SECURITY_SELINUX: missing
- CONFIG_SECURITY_APPARMOR: missing
```

**<font style="color:#DF2A3F;">Note</font>** The path of the configuration file to be checked must be specified here, for example: `./kernel/.config` is the current kernel configuration.

For options marked "missing", enter the `kernel` directory and enable them with `make ARCH=arm menuconfig` until `check_config.sh` no longer reports missing items.

```plain
# ./build.sh kernel
```

# 3. Install Docker

**<font style="color:#DF2A3F;">Note:</font>** This operation is performed on the development board.

Run the following commands on the mainboard to install Docker:

```plain
root@industio:~$ apt-get update
root@industio:~$ apt install docker.io
```

After installation is complete, check the Docker version:

```plain
root@industio:~$ docker -v
Docker version 24.0.2, build cb74dfc
root@industio:~$
```

# 4. Verification

If a running error occurs:

<img src="https://github.com/industio/evb6208/blob/main/img/IDO-EVB6208-V1%20%20Docker%20Container%20Installation%20and%20Usage%20Manual/image2.png" width="1294.0833333333333" title="" crop="0,0,1,1" id="u87a129ab" class="ne-image">

Solution:

```shell
$ touch /etc/docker/daemon.json 
$ vim /etc/docker/daemon.json
{
"registry-mirrors": [
"https://do.nark.eu.org",
"https://dc.j8.work",
"https://docker.m.daocloud.io",
"https://dockerproxy.com",
"https://docker.mirrors.ustc.edu.cn",
"https://docker.nju.edu.cn"
]
}
```

Restart to take effect.

```plain
root@linaro-alip:/# docker run hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (arm64v8)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

If an error occurs when running the test program again, such as:

```bash
Job for docker.service failed because the control process exited with error code.
See "systemctl status docker.service" and "journalctl -xe" for details.
```

Run the following commands:

```bash
rm /var/lib/docker 
systemctl enable docker
systemctl start docker
systemctl status docker

sudo docker run hello-world
```

The prompt "Hello from Docker!" indicates that Docker verification has passed.