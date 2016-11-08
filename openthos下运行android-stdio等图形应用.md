##openthos下chroot 到arch linux运行android stdio等图形应用

1. 准备工作  
    在安装openthos前，多分配一个分区（用于存arch linux文件系统）

    如果已经安装完openthos，可以u盘启动openthos安装程序， 选择  
 `OTO Install（Normal install）->manuall install->create/modify partitions`  
    在free 部分创建一个50G以上的分区待用，创建完成后，选择write，然后选择quite推出分区界面，此时按下ctl + alt + del重新启动系统

    进入已安装好的openthos，如未安装， 可参见[安装](https://github.com/openthos/community-analysis/wiki/%E5%AE%89%E8%A3%85)
    
用到的分区格式可以参考，如下：

|分区   |大小   |文件系统格式|用途|
|----|:----:|:-----:|:----:|
|sda1| 8G   | FAT32 |openthos EFI分区|
|sda2|2G|ext4|openthos system分区|
|sda3|40G|ext4|openthos data 分区|
|sda4|200G|ext4|arch linux 系统/数据分区|

  3.打开终端，格式化
  
  `mount /dev/sda4 /mnt`
  
  `cd /mnt`
  
  内网拷贝：`scp lh@192.168.0.180:/home/lh/archlinux.tar.gz .`
  
  网盘链接：×××
  
  `tar xvf archlinux.tar.gz`
  
  4.重启系统，进入已安装好的openthos，如未安装， 可参见[安装](https://github.com/openthos/community-analysis/wiki/%E5%AE%89%E8%A3%85)

2. 进入openthos配置和使用

  1.在/data/下创建一个挂载点， 将arch linux 分区挂载到本地路径  
  
  `mkdir /data/archlinux`
  
  `mount -t ext4 /dev/block/sda4 /data/arch`
  
  2.将/arch/data 下的配置脚本文件、应用拷贝到本地
  
  `cd /data/arch`
  
  `cp arch mount-static prearch /system/bin/`
  
  3.修改脚本内容（脚本中指定的路径和权限）
  
  `cd /system/bin/`
  
  `chmod 777 mount-static arch prearch`
  
   修改prearch脚本第一行，将sda7 改为sda4
  
  4.运行脚本chroot到 arch linux
  
  `prearch`
  
  `arch`
  
  5.在arch linux上启动图形wayland服务westen
  
  openthos 终端下`wm size`查看下当前分辨率：如结果为1920x1080
  
  `./linuxgui.sh`
  
  6.现在可以回到图形界面，启动应用进入linux环境， 打开终端，运行/opt下的android stdio吧