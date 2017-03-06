#下载nginx_mod_h264_streaming
wget http://h264.code-shop.com/down ... ar.gz
tar -zxvf nginx_mod_h264_streaming-2.2.7.tar.gz
#下载nginx-0.7
wget http://nginx.org/download/nginx-0.7.9.tar.gz
tar zxvf nginx-0.7.9.tar.gz
cd nginx-0.7.9
#编译安装nginx，因为之前安过，所以新的放在nginx2
./configure --add-module=/usr/local/src/nginx_mod_h264_streaming-2.2.7 --sbin-path=/usr/local/sbin --with-debug --prefix=/usr/local/nginx2
make && make install
#修改nginx配置
vim /usr/local/nginx2/conf/nginx.conf
#启动nginx
/usr/local/sbin/nginx

#清空iptables
iptables -F
