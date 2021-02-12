> from https://www.linuxidc.com/Linux/2009-01/18094.htm

# 在Linux中部署UPnP支持

我们假设该Linux的内核版本是2.4.x，使用拨号上网，外网接口是`ppp0`，内网接口是`eth0`，并且已经启用iptables设定了 NAT。

在Linux中部署UPnP主要使用2个软件的配合：[UPnP SDK for Linux](https://github.com/xiyusullos/upnpsdk)和[LinuxIGD](https://github.com/xiyusullos/linux-igd)。

## 安装UPnP SDK

1. 下载UPnP SDK

```bash
git clone https://github.com/xiyusullos/upnpsdk
```



2. 修改源代码

   为了能够使Windows MSN Messenger在UPnP下正常通讯，所以必须修改源代码：

```bash
cd upnpsdk
vi src/ssdp/ssdplib.c
# 将第406行的：
# SelfAddr.sin_addr.s_addr = inet_addr(SSDP_IP);
# 改为：
# SelfAddr.sin_addr.s_addr = htonl(INADDR_ANY);
```

3. 编译安装

```bash
make
make install
```

## 安装LinuxIGD

1. 下载LinuxIGD

```bash
git clone https://github.com/xiyusullos/linux-igd
```

2. 编译安装

```bash
cd linux-igd
make
make install
```

## 配置

1. 增加广播路由

```bash
route add -net 239.0.0.0 netmask 255.0.0.0 eth0
```

2. 为iptables建议一个软链接

```bash
cd /usr/sbin
ln -s /sbin/iptables ./
```

3. 启动UPnP

```bash
upnpd ppp0 eth0
```

4. 诊断UPnP运行状态

```bash
tail /var/log/messages
```

如果能够看到：

```
Dec  14 16:01:49 doorway -- MARK --
Dec  14 16:02:15 doorway upnpd: The Linux UPnP Internet Gateway Device Ver 0.92 by Dime (dime@gulfsales.com)
Dec  14 16:02:15 doorway upnpd: Special Thanks for Intel's Open Source SDK and original author Genmei Mori's work.
```

则说明UPnP已经成功启动。

5. 测试

以www.britepic.org支持UPnP的P2P网络电视PPLive为例，在PPLive中打开UPnP支持选项，然后连接一个频道。

在Linux中执行：

```bash
tail /var/log/debug -f
```

如果能看到：

```
Dec  14 16:56:33 doorway upnpd: AddPortMap: RemoteHost: (null) Prot: 17 ExtPort: 3226 Int: 10.0.0.2.3226
Dec  14 16:56:33 doorway upnpd: AddPortMap: RemoteHost: (null) Prot: 6 ExtPort: 3226 Int: 10.0.0.2.3226
Dec  14 16:56:33 doorway upnpd: AddPortMap: RemoteHost: (null) Prot: 6 ExtPort:  3156 Int: 10.0.0.2.3156
Dec  14 16:56:33 doorway upnpd: AddPortMap: RemoteHost: (null) Prot: 6 ExtPort:  3156 Int: 10.0.0.2.3156
```

则说明PPLive已经向UPnP请求进行端口映射了。只要看到这样的字样，就说明UPnP已经完全工作起来了。