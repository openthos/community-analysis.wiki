<p>
&nbsp;&nbsp;&nbsp;&nbsp;本文大致说明PC安装系统时，需要了解的一些基本知识，以便于安装系统前，能够清楚即将安装的系统，对我们的机器会做那些更改，避免数据的丢失等不必要的麻烦。<br/>

&nbsp;&nbsp;&nbsp;&nbsp;本文重点介绍每一部分的所作的最重要的事和用户安装时需要关心的点，如果有错误和不准确的地方，希望指出并修改，谢谢。
</p>
1.BIOS和bootloader

  BIOS（Basic Input Output System）每一个PC都有一个烧录到固件的BIOS程序，没有它，我们安装系统将会复杂的多（如某些嵌入式设备安装，需手动或专用工具烧录），所以首先我们要了解它能为我们做些什么， 每个BIOS都会提供一个用户设置的界面，进入BIOS的设置界面，一般在开机时会显示一次，如果不显示，可以尝试按f2-f12或del快捷键尝试，如果都无法进入，可以借助网络和说明书等查询。BIOS的程序一般是在主板的一块ROM中存储的。

  bootloader即是引导系统启动前的一段程序。通常我们用到的grub、uboot、refind等都bootloader的超级（但不准确，某些嵌入式设备可能把BIOS也算作bootloader的一部分，这里不做区分，只管功能），包含但不限于bootloader基本功能。这段程序一般是随系统安装放在硬盘上的。

  在PC端，我们按下电源键，在BIOS中选择从硬盘或者U盘启动系统，然后bios去找用户的bootloader（在硬盘/优盘中查找），找到后启动用户的程序，BIOS功能完成，因为用户的bootloader部分（如grub）是随系统安装，知道kernel、initrd（linux为例）等文件位置，并已经配置或程序内写好了启动传递给kernel的参数，因此可以很容易的找到要启动的系统，然后一系列的操作，对硬件的控制权就全部移交给操作系统来处理。

2.UEFI和legacy，启动项的选择

  关于UEFI和legacy，可以去百度百科查看下UEFI的词条[UEFI](http://baike.baidu.com/link?url=bdOn2PzRgdzSEM9qX4bUnjK0QmzsxBpn55sPKqP1yJb_bngqSzSPDrKVyizv4loiBdlzNw-m6Fs8mpXXoFv2qK)

  简单来说就是UEFI是较新的一个引导方式的标准，legacy是较旧的遗留下来的引导方式（BIOS中 支持CSM 即为支持此种模式），UEFI引导方式依赖硬盘上一个文件系统为vfat（fat32、fat16）的EFI分区，多数情况下能更快的引导系统启动。

  另外个人认为UEFI方式对GPT的硬盘有更好的支持，而legacy有时会用到mbr（msdos分区表前1024字节），所以用GPT分区表的硬盘时有时会多些麻烦（即便GPT分区表前1024字节未用也未定义）。

2.磁盘分区和文件系统

  PC磁盘分区最常用的为msdos和GPT，这里要注意的是msdos最多只能有3个主分区一个逻辑分区，而GPT没有限制。另外legacy的引导方式往往去写mbr（msdos分区表，前1024字节），而GPT并没有mbr，所以往往在legacy引导时用msdos分区表能减少出现问题的可能（当然每种方式都能实现，只是怕有时候并不支持此种方式），EFI引导时无所谓，但需要更多的分区（EFI分区）。  

  文件系统：  
  EFI：vfat（fat32、fat16）  
  android system、data：ext4 ext3  
  windows：ntfs fat  
3.u盘启动盘的制作  
  linux常用命令：dd if=xxx.iso of=/dev/sdxy bs=2M  && sync  
  win 如uartiso等  