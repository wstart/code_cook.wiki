##  一句话安装 python3 

 yum install  zlib-devel wget gcc make -y &&  wget https://www.python.org/ftp/python/3.6.1/Python-3.6.1.tar.xz &&  xz -d Python-3.6.1.tar.xz && tar -xvf Python-3.6.1.tar &&  cd Python-3.6.1 &&  ./configure --prefix=/usr/local/python3  --enable-optimizations  --with-ssl  && make && make install 



## 安装pip

```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py

python get-pip.py
```
## mysql

## pyldap

pip ldap 的时候一直报错 
error: command 'clang' failed with exit status 1 
```
Maybe this helps someone else: turns out my problem was that I had installed Oracle InstantClient headers -- which include an ldap.h file -- into /usr/local/include.

After deleting the /usr/local/include/ldap.h file I no longer have this issue. So the 'upstream-bug' label can be removed (how about 'pebkac' 😅).
```


## 日期的最最开始一天和最后一天·


```
import calendar
calendar.monthrange(2002,1)
```
