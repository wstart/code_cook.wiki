- 开发工具包 
```
yum groupinstall 'Development Tools'
```
- python 3.6 
```
wget https://sec.ly.com/mirror/Python-3.6.5.tar.xz && tar xvf Python-3.6.5.tar.xz && cd Python-3.6.5 && ./configure && make -j $(nproc) && make install
```

- 某端口连接不上
    - 关闭 selinux
        - vi /etc/selinux/config  disable
    -  关闭防火墙 
        - systemctl stop firewalld
        - service iptables stop 
