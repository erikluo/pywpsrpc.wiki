以下操作在ubuntu-18上进行，ubuntu-20会报错。

## install pkgs
```
sudo apt-get install g++ qt5-default xserver-xorg-video-dummy -y
wget https://wps-linux-personal.wpscdn.cn/wps/download/ep/Linux2019/11704/wps-office_11.1.0.11704_amd64.deb
chmod +x wps-office_11.1.0.11704_amd64.deb
./wps-office_11.1.0.11704_amd64.deb
```

## install python pkgs
ps： 安装完sip 后，sip-*相关的工具安装到了 ~/.local/bin目录下，要把该路径添加到环境变量PATH中，否则后面用直接用绝对路径调用命令行会因为找不到sip-distinfo出错。
```
python3 -m pip install sip
```

## 编译安装
ps：直接安装运行会报错，因为默认对qt版本的要求为QT5.12， 而后者似乎可用的安装包只有商业版本。

```
sip-build
sip-wheel
``` 
可以通过添加--verbose参数，显示具体的编译文件信息。
```
sip-build --verbose
sip-wheel --verbose
``` 
## 运行
WPS需要弹框接受EULA（许可协议）， 但Server端没有图形界面
可以在启动用户的配置文件（~/.config/Kingsoft/Office.conf）中添加如下内容：
common\AcceptedEULA=true
参考
- [getWpsApplication() fail](https://github.com/timxx/pywpsrpc/issues/29)
- [docker 中使用 pywpsrpc](https://hacktech.cn/2023/08/02/2023-08-02-docker-%E4%B8%AD%E4%BD%BF%E7%94%A8-pywpsrpc/)
