Nginx配置说明

1.添加Nginx的状态统计

a.--with-http_stub_status_module模块开启

b.写入要访问的server标签中

        location /nginx_status {
            stub_status on;
            access_log off;
        }

c.访问http://IP/nginx_status

Active connections: 3 当前的活动连接数

server accepts handled requests 已经处理的连接信息

 5 5 36  已处理的连接数 成功的TCP握手次数 已记录的请求数

Reading: 0 Writing: 1 Waiting: 2 

2.目录保护

a.在需要验证的location标签中添加认证信息

            auth_basic "Welcome to nginx_status";
            auth_basic_user_file /usr/local/nginx/html/htpasswd.nginx;

b.使用httppasswd生成用户密码

yum -y install httpd

htpasswd -c /usr/local/nginx/html/htpasswd.nginx www

New password: qwer1234

Re-type new password: qwer1234

Adding password for user www

c.reload nginx再次访问页面，需要验证

3.nginx的虚拟主机

a.准备2个网站域名，规划2个网站存放目录

域名                         目录

cloud.study.com            html/com

cloud.study.cn             html/cn

mkdir /usr/local/nginx/html/{com,cn}

b.配置http下2个server标签

    server {
        listen 80;
        root html/cn;
        server_name  cloud.study.cn;
        access_log  logs/cn.access.log;
        index index.php index.html index.htm;
    }

4.nginx反向代理

再nginx服务器的配置文件中增加location标签

    server {
        listen 80;
        root html/cn;
        server_name  cloud.study.cn;
        access_log  logs/cn.access.log;
        index index.php index.html index.htm;
        location / {
            proxy_pass http://106.12.73.109:80;
        }
    }

5.负载均衡（Load Balance）

a.使用默认的rr算法,再server标签前添加

再server标签前添加

    upstream lb {
        server 10.10.10.10:80;
        server 10.10.10.11:80;
    }
    server{
    ......;
        location / {
            proxy_pass http://lb;
    		proxy_set_header Host $host;
        }
    }

6.nginx实现https(ttl+rewrite)

a.开启--with-http_ssl_module模块

b.创建存放证书的目录

mkdir /usr/local/nginx/cert

c.在需要加密的server标签中开启SSL

server {

    ssl on; 
    listen 443;
    server_name cloud.study.cn;
    ssl_certificate                /usr/local/nginx/cert/cloud.study.cn.crt;
    ssl_certificate_key            /usr/local/nginx/cert/cloud.study.cn.key;
    ssl_dhparam                   /usr/local/nginx/cert/cloud.study.cn.pem;
    ssl_session_timeout 5m;
    ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE:ECDH:AES:HIGH:!NULL:!aNULL:!MD5:!ADH:!RC4;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_prefer_server_ciphers on;

}

server {

    listen 80;
    server_name cloud.study.cn;
    rewrite ^(.*)$ https://cloud.study.cn permanent;
    root html/cn;
    index index.html index.php index.htm;
    location / {
            return 301 https://cloud.study.cn:443$request_uri;
     }

}

安装openssl工具

yum install openssl openssl-devel

生成证书

进入证书目录

cd /usr/local/nginx/cert

创建本地私有密钥

openssl genrsa -out cloud.study.cn.key 2048

openssl req -new -key cloud.study.cn.key -out cloud.study.cn.csr

创建证书crt

openssl x509 -req -days 36500 -in cloud.study.cn.csr -signkey cloud.study.cn.key -out cloud.study.cn.crt

创建证书pem

openssl dhparam -out cloud.study.cn.pem 2048
