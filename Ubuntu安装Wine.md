如果您使用的是 64 位系统，请开启 32 bit 架构支持（如果您之前没有开启的话）：

sudo dpkg --add-architecture i386 
下载添加仓库密钥：

wget -nc https://dl.winehq.org/wine-builds/winehq.key
sudo apt-key add winehq.key
并添加仓库：

For this version:	Use this command:
Ubuntu 20.10	sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ groovy main'
Ubuntu 20.04	sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ focal main
Ubuntu 18.04
Linux Mint 19.x

sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'
更新安装包：

sudo apt update
然后安装 以下任一一个安装包：

稳定分支	
sudo apt install --install-recommends winehq-stable
开发分支	
sudo apt install --install-recommends winehq-devel
Staging 分支	
sudo apt install --install-recommends winehq-staging
如果 apt-get 提示缺少依赖，请先安装缺少的依赖，然后重复以上两步（update 和 install）。更多故障处理技巧请参考 the FAQ entry on dependency errors。

如果您之前使用过来自发行版自己打包的安装包，您会发现它们和 WineHQ 提供的有以下不同：
文件被安装在 /opt/wine-devel 或 /opt/wine-staging。
没有为 Wine 的内置程序（winecfg 等等）创建菜单项，并且如果您是从发行版自己打包的安装包升级上来的，原来的菜单项也会被删除。您可以使用菜单编辑器自己再次创建。
没有添加 Binfmt_misc 注册项。如果您想手动添加，请查看您使用的发行版关于 update-binfmts 的文档。
WineHQ 当前没有提供 wine-gecko 和 wine-moon 的安装包。所以当创建新的 wine 配置目录时，您将会被询问是否下载这些组建。为了得到更好的兼容性，我们建议您选择“安装”。如果下载过程发生出错，请查看 Gecko 和 Mono 的 wiki 页面来进行手动安装。
从 Wine 5.7 开始，WineHQ 的 Ubuntu 安装包有一个 debconf 选项用于开启 CAP_NET_RAW 以兼容需要发送和接收 raw IP 包的应用程序。由于具有潜在的安全风险，并且大多数应用程序不需要该功能，该功能默认被关闭。需要该功能运行应用程序的用户可以在安装 Wine 之后运行
dpkg-reconfigure wine-<branch>-amd64 wine-<branch> wine-<branch>-i386
并且对接着的三个问题回答 yes 来开启 CAP_NET_RAW。（<branch> 请对应上文使用 devel，staging 或 stable 替换。）

原文 https://wiki.winehq.org/Ubuntu_zhcn