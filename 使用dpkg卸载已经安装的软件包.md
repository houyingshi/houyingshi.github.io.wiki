查询已经安装的软件包的名称
```
mango@mango:~/Downloads$ sudo dpkg -l | grep weixin
iU  deepin.com.weixin.work:i386                2.8.10.2010deepin0                  i386         Tencent WeChat Work Client on Deepin Wine
```
通过软件包的名称卸载软件包
```
mango@mango:~/Downloads$ sudo dpkg -r deepin.com.weixin.work:i386
(Reading database ... 230326 files and directories currently installed.)
Removing deepin.com.weixin.work:i386 (2.8.10.2010deepin0) ...
Processing triggers for hicolor-icon-theme (0.17-2) ...
Processing triggers for gnome-menus (3.36.0-1ubuntu1) ...
Processing triggers for desktop-file-utils (0.24-1ubuntu4) ...
Processing triggers for mime-support (3.64ubuntu1) ...
```
如果提示dpkg: warning: ignoring request to remove deepin.com.weixin.work which isn't installed，可以使用下边的命令清除
```
sudo apt-get purge '^deepin*'
```
