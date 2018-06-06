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
