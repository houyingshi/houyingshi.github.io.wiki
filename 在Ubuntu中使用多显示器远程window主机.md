原来一直使用Remmina来远程工作的windows 10主机，但是只能使用一个显示器进行工作；由于一直使用两个显示器进行工作，单个显示器感觉确实很不方便，经过摸索发现使用xfreerdp可以实现。
安装xfreerdp
```
mango@mango:~$ sudo apt-get install freerdp2-x11
```

在终端中输入远程链接的命令，发现如果账户前输入域名会报错，反而直接输入账户名可以正常链接。
```
xfreerdp /multimon /u:mango /v:192.168.0.11:1234
```

Ubuntu上发现可以使用OpenConnect来代替cisco anyconnect进行VPN。

安装方法很简单，debian/ubuntu可以安装network-manager-openconnect-gnome：
```
mango@mango:~$ sudo apt install -y network-manager-openconnect-gnome

```
然后就可以直接在network-manager的图形界面添加VPN。

