CentOS-7 Web平台搭建-LNMP（集成redis模块）
一.环境准备和配置yum源
OS:CentOS Linux release 7.7.1908 (Core)
关闭SELinux和firewall防火墙
sed -ri '/^SELINUX=/cSELINUX=disabled' /etc/selinux/config
systemctl stop firewall
systemctl disable firewall

yum源配置
mkdir /etc/yum.repos.d/backup && mv /etc/yum.repos.d/CentOS-* /etc/yum.repos.d/backup/
1.配置base和epel源
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
wget -O /etc/yum.repos.d/epel.repo http://mirrors.aliyun.com/repo/epel-7.repo
sed -i -e '/mirrors.cloud.aliyuncs.com/d' -e '/mirrors.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo
yum clean all && yum makecache && yum update
yum -y install gcc gcc-c++ pcre-devel openssl openssl-devel zlib zlib-devel ncurses-devel cmake bison libxml2-devel libpng-devel
mkdir /opt/installdata/
cd /opt/installdata/
wget https://www.php.net/distributions/php-7.2.28.tar.gz

二.设定主机名
hostnamectl set-hostname cloud.study
echo "cloud.study 192.168.195.100" >>/etc/hosts

1.Nginx
1.1下载Nginx源码包
wget http://nginx.org/download/nginx-1.16.1.tar.gz
1.2 创建用于运行Nginx的用户www
useradd -r -s /sbin/nologin www
1.3解压源码进行安装
./configure  --user=www --group=www --prefix=/usr/local/nginx  --with-http_stub_status_module --with-http_ssl_module --with-http_gzip_static_module && make && make install

编写一个nginx的启动脚本
vim nginx
#!/bin/bash
# Author:jiangyi
# Description: nginx server script 

nginx="/usr/local/nginx/sbin/nginx"
nginx_pid="/usr/local/nginx/logs/nginx.pid"

case "$1" in
    start)
              $nginx -t &>/dev/null
              if [ $? -eq 0 ];then
                          $nginx
                          echo "nginx_php start success"
              else
                          $nginx -t
              fi 
         ;;
    stop) 
              if [ -f $nginx_pid ];then
                          kill -s QUIT $(cat $nginx_pid)
                          echo "nginx stop success"
              else
                          echo "nginx is stopping "
              fi
              ;;
    restart)
              $0 stop
              $0 start
              ;;
    status)
              if [ -f $nginx_pid ];then
                          echo "nginx is running"
              else
                          echo "nginx is stopping"
              fi
              ;;
    reload)
              $nginx -t &>/dev/null
              if [ $? -eq 0 ];then
                          kill -s HUP $(cat $nginx_pid)
                          echo "nginx reload success!"
              else
                          $nginx -t
              fi
              ;;
         *)
              echo "please input stop|start|restart|status|reload :"
              exit 1
              ;;
esac

2.mysql
2.1 由于CentOS 的yum源中没有mysql，需要到mysql的官网下载yum repo配置文件。
下载命令：
wget https://dev.mysql.com/get/mysql57-community-release-el7-9.noarch.rpm
rpm -ivh mysql57-community-release-el7-9.noarch.rpm

执行完成后会在/etc/yum.repos.d/目录下生成两个repo文件mysql-community.repo mysql-community-source.repo
2.2 启动yum缓存功能,缓存下载的mysql的相关的rpm包，以便后续进行yum本地安装
sed -i -e "s/keepcache=0/keepcache=1/g" /etc/yum.conf && yum clean all && yum -y update
2.3 yum安装mysql
yum install mysql-server
yum完成后把安装的Mysql相关的rpm包放入一个安装记录目录下
find /var/cache/yum/x86_64/7/ -iname "*.rpm" -exec cp -rf {} /opt/installdata/mysql_rpm \;

2.4 启动msyql：
systemctl start mysqld
获取安装时的临时密码（在第一次登录时就是用这个密码）：
grep 'temporary password' /var/log/mysqld.log
倘若没有获取临时密码，修改mysql的root用户密码
mysqladmin -uroot password

2.5 删除原来安装过的mysql残留的数据
rm -rf /var/lib/mysql
再启动mysql
systemctl start mysqld 
以root用户登录mysql，修改root用户密码
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY '@abCD123456';
Query OK, 0 rows affected (0.02 sec)
mysql> set global validate_password_policy=LOW;
Query OK, 0 rows affected (0.00 sec)
mysql> set global validate_password_length=6; 
Query OK, 0 rows affected (0.00 sec)
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'qwer1234';
Query OK, 0 rows affected (0.00 sec)


3.php

./configure --prefix=/usr/local/php --with-config-file-path=/usr/local/php/etc/ --with-mysqli --enable-soap --enable-mbstring=all --enable-sockets --with-pdo-mysql --with-gd --without-pear --enable-fpm  --enable-ftp --with-openssl
make && make install
cp php.ini-development /usr/local/php/etc/php.ini
cp /usr/local/php/etc/php-fpm.conf.default /usr/local/php/etc/php-fpm.conf
cp /usr/local/php/etc/php-fpm.d/www.conf.default /usr/local/php/etc/php-fpm.d/www.conf

3.2 创建软连接，使用php相关命令
ln -s /usr/local/php/bin/* /usr/local/bin/
ln -s /usr/local/php/sbin/* /usr/local/bin/
3.3 配置Nginx连接php
vim /usr/local/php/etc/php-fpm.conf
pid = run/php-fpm.pid
vim /usr/local/php/etc/php-fpm.d/www.conf.default
user = www
group = www

3.3修改Nginx配置文件，使其识别.php后缀的文件
        location ~ \.php$ {
            root           html;
            fastcgi_pass   127.0.0.1:9000;
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
            include        fastcgi.conf;
        }

vim /usr/local/nginx/html/index.php
<?php
       phpinfo();
？>

4.Redis
wget http://download.redis.io/releases/redis-5.0.8.tar.gz
wget https://github.com/phpredis/phpredis/archive/5.2.0.tar.gz
make
指定安装位置
make PREFIX=/usr/local/redis install 
mkdir /usr/local/redis/etc
cp redis.conf /usr/local/redis/etc/
修改为后台启动
vim /usr/local/redis/etc/redis.conf
daemonize yes

创建启动软连接
ln -s /usr/local/redis/bin/* /usr/local/bin/

让php支持redis
yum -y install autoconf
[root@cloud phpredis-5.2.0]# phpize 
Configuring for:
PHP Api Version:         20170718
Zend Module Api No:      20170718
Zend Extension Api No:   320170718

./configure --with-php-config=/usr/local/php/bin/php-config
make && make install
修改php主配置文件
echo "extension=redis.so" >>/usr/local/php/etc/php.ini

启动服务
/usr/local/redis/bin/redis-server /usr/local/redis/etc/redis.conf
客户端连接
/usr/local/redis/bin/redis-cli
-h IP:连接指定的redis服务器
-p 6379:指定redis服务器的端口
-a 密码：使用密码登录
-n 数据库号: 指定连接哪个数据库
--raw: redis 支持储存中文
停止Redis
/usr/local/redis/bin/redis-cli shutdown

Redis配置主从复制：
1.主服务器配置号密码认证
2.slave上修改配置
vim /usr/local/redis/etc/redis.conf
#bind 127.0.0.1
replicaof <masterip><masterport>
masterauth <masterpassword>

redis数据持久化
vim /usr/local/redis/etc/redis.conf
appendonly yes