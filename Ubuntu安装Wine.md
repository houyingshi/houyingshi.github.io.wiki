如果您使用的是 64 位系统，请开启 32 bit 架构支持（如果您之前没有开启的话）：

```sudo dpkg --add-architecture i386 ```
下载添加仓库密钥：

```wget -nc https://dl.winehq.org/wine-builds/winehq.key```
```sudo apt-key add winehq.key```
并添加仓库：

* For this version:	Use this command:
* Ubuntu 20.10	sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ groovy main'
* Ubuntu 20.04	sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ focal main
* Ubuntu 18.04
* Linux Mint 19.x

```sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'```
更新安装包：

```sudo apt update```
然后安装 以下任一一个安装包：

稳定分支	
```sudo apt install --install-recommends winehq-stable```
开发分支	
```sudo apt install --install-recommends winehq-devel```
Staging 分支	
```sudo apt install --install-recommends winehq-staging```
如果 apt-get 提示缺少依赖，请先安装缺少的依赖，然后重复以上两步（update 和 install）。更多故障处理技巧请参考 the FAQ entry on dependency errors。


dpkg-reconfigure wine-<branch>-amd64 wine-<branch> wine-<branch>-i386
并且对接着的三个问题回答 yes 来开启 CAP_NET_RAW。（<branch> 请对应上文使用 devel，staging 或 stable 替换。）

原文 https://wiki.winehq.org/Ubuntu_zhcn