Welcome to the cmd wiki!
***************************************
显示mac地址所对映的交换机端口
dis mac-add XXXX
***************************************
Windows下添加删除路由
route add -p 192.0.0.0 mask 255.0.0.0 193.168.121.169
route add -p 202.0.0.0 mask 255.0.0.0 193.168.121.169
route add -p 212.0.0.0 mask 255.0.0.0 193.168.121.169
route add -p 222.0.0.0 mask 255.0.0.0 193.168.121.169

route delete 192.0.0.0
route delete 202.0.0.0
route delete 212.0.0.0
route delete 222.0.0.0
windows 下删除路由		route delete 20.20.0.0
	添加永久路由		route add -p 20.20.0.0 mask 255.255.0.0 20.20.32.1
	显示路由		route print
***************************************
Windows下修改网卡名称，设置静态IP
netsh interface set interface name=LOM1 newname="SW220 10GE4-0-18"	
netsh interface ip set address name="SW220 10GE4-0-18" source=static addr=193.168.129.178 mask=255.255.255.252	
route add -p 192.0.0.0 mask 255.0.0.0 193.168.129.177
***************************************
清空端口配置
clear configuration interface gigabitethernet 0/0/46
***************************************
盒式交换机的某些款型支持使用快捷键“Ctrl+E”进入BootROM主菜单，请根据设备的界面提示操作。
盒式交换机在V100R006C03之前的版本，BootROM默认密码为huawei；在V100R006C03及之后的版本，默认密码为Admin@huawei.com。
框式交换机在V100R006及之前的版本，BootROM默认密码为9300；在V100R006之后的版本，默认密码为Admin@huawei.com。
***************************************
Linux安装软件
#!/bin/bash
echo "please input adaptation layer name"
read adaptation_layer_name
cd /export/home/mediation
installmed.sh $adaptation_layer_name

***************************************
linux同步时间：ntpdate -u 20.20.2.6
***************************************
linux添加路由：
cd /etc/sysconfig/network/
vi routes
i
20.20.0.0 20.20.160.1 255.255.0.0
ESC :wq!
service network restart
***************************************
scp xxx@20.20.175.254:/d:/linux/linux.sh /usr/etc/linux.sh
ftp> get d:/linux/linux.sh linux.sh
***************************************
将windows20.20.175.252下d:盘文件夹0gyz挂载到linux
mkdir /usr/0gyz
mount -t cifs -o username=xxxxxx,password=xxxx //20.20.175.252/0gyz /usr/0gyz
***************************************
安装Python第三方离线包
D:\python\openpyxl-3.0.2\openpyxl-3.0.2>python setup.py install
解压下载的安装包，进入包含setup.py文件的目录，在cmd中执行命令：python setup.py install
***************************************
***************************************