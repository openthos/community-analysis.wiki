# openthos安装
## oto_img 镜像安装
<p id="install1" name="install1">
 1. 下载镜像
</p>

## iso 镜像安装
<p id="install2" name="install2">
 1. 下载镜像
</p>

## qemu 虚拟机安装
<p id="install3" name="install3">
 1. 下载iso镜像 
</p> 
  - 创建虚拟磁盘：  
    `qemu-img create a.raw +20G`  
  - 手动格式化磁盘：  
    parted a.raw  
        `mklabel msdos`  
        `mkpart p ext4 1 20G`  
        `quit` 
  - 启动虚拟机，默认从cdrom启动：  
    `qemu-system-x86_64 -hda a.raw -enable-kvm -m 2048 -cdrom you-download.iso -boot once=d`  
    启动后选择安装…… 选择第一个安装grub，第二个安装grub2选择skip，其它随意
  - 安装后直接虚拟硬盘启动：
    `qemu-system-x86_64 -hda a.raw -enable-kvm -m 2048`
