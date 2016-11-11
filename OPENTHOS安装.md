# 存在linux情况下安装openthos
（win下安装方式相同，差别在于分区等工具略有不同，可在网络上查找windows下相关工具）  
单独安装openthos也俺如下方式操作

一.分区  
 1.打开系统分区工具，例如磁盘工具（gparted）：  
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/1.png)
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/2.png)
 2.为OPENTHOS预留3个分区（此处为/dev/sda3 /dev/sda11 /dev/sda12）  
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/3.png)
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/4.png)
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/5.png)

建议的分区大小可以如下表：

|大小   |文件系统格式|用途|
|:----:|:-----:|:----:|
| 8G   | FAT32 |openthos EFI分区|
|2G|ext4|openthos system分区|
|40G|ext4|openthos data 分区|

二.重启系统，按F10 进入启动选择菜单（根据自身机器决定快捷键），  根据U盘选择 UEFI U盘启动

![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/6.JPG)

三.开始安装
  选择OTO install（Normal install）
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/7.JPG)
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/7.JPG)
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/7.JPG)
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/7.JPG)
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/7.JPG)
![](https://github.com/openthos/community-analysis/blob/master/pic/installOPENTHOS_pic/7.JPG)