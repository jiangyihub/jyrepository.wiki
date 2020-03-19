  # 一:LVS – NAT 模式集群构建

（支持端口映射 Port）

 负载调度器

开启路由转发功能

vim /etc/sysctl.conf		

net.ipv4.ip_forward=1

sysctl -p

service iptables start

service iptables on

iptables -F

添加防火墙记录，当源地址是 内网网段 并且出口网卡为 eth0 的时候进行 SNAT 转换，转换源地址为外网卡地址

iptables -t nat -A POSTROUTING -s 192.168.2.0/24 -o eth0  -j SNAT --to-source 192.168.1.10 	

service iptables save

chkconfig iptables on

查看记录是否保存成功

iptables -t nat -L	

添加 ipvsadm TCP 集群

ipvsadm -A -t 192.168.1.10:80 -s rr		

添加 ipvsadm 节点	(-m nat模式)

ipvsadm -a -t 192.168.1.10:80 -r 192.168.2.11:80 -m

ipvsadm -a -t 192.168.1.10:80 -r 192.168.2.12:8080 -m	

ipvsadm -Ln 

保存 ipvs 集群设置到文件进行持久化

service ipvsadm save && chkconfig ipvsadm on

	

真实服务器

关闭网卡守护进程

service NetworkManager stop && chkconfig NetworkManager off

指定网关至负载调度器

echo "GATEWAY=192.168.2.10" >> /etc/sysconfig/network-scripts/ifcfg-eth0

service network restart

route add default gw 192.168.2.10

route add default gw IP地址		

service httpd start		

chkconfig httpd on

 # 二:LVS – DR 模式集群构建 (不支持端口映射)

虚拟机模拟构建环境

VMware® Workstation 15 Pro

硬件环境：网卡选择（仅主机模式），如选择网卡驱动器（VMware Virtual Ethernet Adapter for VMnet1）并设定固定IP （高级中添加）

主机（服务器）     	   操作系统(OS)	                          IP地址	                                             所需软件服务

LVS_DR1_Keepalived	CentOS release 6.10 (Final)      eth0   192.168.2.10（）                    LVS+keepalived

                                                    eth0:0 VIP 192.168.2.200

LVS_DR2_Keepalived	CentOS release 6.10 (Final)	    eth0   192.168.2.13                      LVS+keepalived

                                                    eth0:0 VIP 192.168.2.200

RealServer1	        CentOS release 6.10 (Final)	    eth0   192.168.2.11	                                 Nginx

                                                   lo:0   192.168.2.200

RealServer1	        CentOS release 6.10 (Final)	       eth0   192.168.2.12	                          Nginx

                                                    lo:0   192.168.2.200

VIP	    192.168.2.200



负载调度器

关闭网卡守护进程

service NetworkManager stop && chkconfig NetworkManager off

	

cd /etc/sysconfig/network-scripts/

拷贝 eth0 网卡子接口充当集群入口接口

cp ifcfg-eth0 ifcfg-eth0:0	

			

vim ifcfg-eth0:0					

DEVICE=eth0

ONBOOT=yes

BOOTPROTO=static

IPADDR=192.168.2.200

NETMASK=255.255.255.255

ifup eth0:0

关闭网卡重定向功能

vim /etc/sysctl.conf

关闭网卡eth0重定向功能

net.ipv4.conf.all.send_redirects = 0

net.ipv4.conf.default.send_redirects = 0

net.ipv4.conf.eth0.send_redirects = 0

sysctl -p

安装 ipvsadm 命令行工具

yum -y install ipvsadm

重载 ipvs 模块

modprobe ip_vs		

[root@bogon ~]# ipvsadm -A -t 192.168.2.200:80 -s rr

[root@bogon ~]# ipvsadm -a -t 192.168.2.200:80 -r 192.168.2.11:80 -g

[root@bogon ~]# ipvsadm -a -t 192.168.2.200:80 -r 192.168.2.12:80 -g

[root@bogon ~]# ipvsadm -Ln

IP Virtual Server version 1.2.1 (size=4096)

Prot LocalAddress:Port Scheduler Flags

  -> RemoteAddress:Port           Forward Weight ActiveConn InActConn

TCP  192.168.2.200:80 rr

  -> 192.168.2.11:80              Route   1      0          0         

  -> 192.168.2.12:80              Route   1      0          0         

ing IPVS table to /etc/sysconfig/ipvsadm: [确定]

[root@bogon ~]# chkconfig ipvsadm on

cat /etc/sysconfig/ipvsadm

-A -t 192.168.2.200:80 -s rr

-a -t 192.168.2.200:80 -r 192.168.2.11:80 -g -w 1

-a -t 192.168.2.200:80 -r 192.168.2.12:80 -g -w 1

ipvsadm -v 	# 查看当前 ipvs 集群内容

ipvsadm -A -t 虚拟IP:80 -s rr	# 添加 ipvs TCP 集群

ipvsadm -a -t 虚拟IP:80 -r 网站1:80 -g	# 添加 ipvsadm 集群子节点

ipvsadm -a -t 虚拟IP:80 -r 网站2:80 -g

ipvsadm -Ln

service ipvsadm save	# 保存 ipvs 集群内容至文件，进行持久化存储

chkconfig ipvsadm on	# 设置为开机自启

	

真实服务器（RS）

关闭网卡守护进程

service NetworkManager stop		

cd /etc/sysconfig/network-scripts/

拷贝回环网卡子接口

cp ifcfg-lo ifcfg-lo:0

vim /etc/sysconfig/network-scripts/ifcfg-lo:0	

	

DEVICE=lo:0

IPADDR=192.168.2.200

NETMASK=255.255.255.255

NETWORK=127.0.0.0

BROADCAST=127.255.255.255

ONBOOT=yes

NAME=loopback

关闭对应 ARP 响应及公告功能

vim /etc/sysctl.conf

net.ipv4.conf.all.arp_ignore = 1

net.ipv4.conf.all.arp_announce = 2

net.ipv4.conf.default.arp_ignore = 1

net.ipv4.conf.default.arp_announce = 2

net.ipv4.conf.lo.arp_ignore = 1

net.ipv4.conf.lo.arp_announce = 2

sysctl -p

	

ifup lo:0		

	

route add -host 虚拟IP dev lo:0	

添加路由记录，当访问 VIP 交给 lo:0 网卡接受

route add -host 192.168.2.200 dev lo:0

echo "route add -host 192.168.2.200 dev lo:0" /etc/rc.local

开启 Apache 服务器

service httpd start

echo "this is server 1" >> /var/www/html/index.html

echo "this is server 2" >> /var/www/html/index.html


