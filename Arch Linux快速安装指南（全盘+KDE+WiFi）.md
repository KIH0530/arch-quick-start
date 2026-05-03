# Arch Linux快速安装指南（全盘\+KDE\+WiFi）

核心结论：推荐使用官方 `archinstall` 脚本，全程约10\-15分钟，一键完成全盘分区、KDE桌面与WiFi配置；同时提供手动安装步骤，供进阶用户参考学习。

# 一、准备工作

## 1\. 下载镜像

从Arch Linux官网（[https://archlinux\.org/download/](https://archlinux.org/download/)）或国内镜像源（清华、中科大）获取最新ISO镜像文件，优先选择国内镜像，下载速度更快。

## 2\. 制作启动U盘

不同系统制作方法不同，具体命令和工具如下：

```bash
# Linux/macOS系统，使用dd命令（替换/dev/sdX为你的U盘设备名，注意备份U盘数据）
dd if=archlinux-*.iso of=/dev/sdX bs=4M status=progress && sync
```

Windows系统：使用Rufus工具，选择下载好的ISO镜像，分区类型设为GPT，目标系统类型设为UEFI，模式选择DD模式，点击开始制作即可。

## 3\. BIOS设置

- 禁用安全启动（Secure Boot），否则可能无法正常启动Arch Live环境。

- 将制作好的U盘设置为第一启动项，确保电脑从U盘启动。

- 启用UEFI模式（推荐），部分旧电脑不支持UEFI可选择Legacy模式，对应调整后续分区步骤。

# 二、快速安装（archinstall脚本，推荐新手）

## 1\. 启动与联网

将U盘插入电脑，重启后进入Arch Live环境（开机时按对应快捷键进入启动选择界面，选择U盘启动），进入后先连接WiFi，步骤如下：

```bash
# 进入iwctl交互式WiFi管理工具
iwctl
# 查看无线设备名称（通常为wlan0，记好设备名）
device list
# 扫描附近可用WiFi
station wlan0 scan
# 连接目标WiFi（替换SSID为你的WiFi名称，输入密码时无回显，正常输入即可）
station wlan0 connect SSID
# 退出iwctl工具
exit
# 测试网络连接是否正常
ping -c 3 archlinux.org
```

若ping通，说明网络连接成功；若未ping通，检查WiFi密码或重新扫描连接。

## 2\. 启动安装脚本

网络正常后，直接输入以下命令启动官方安装脚本，全程图形化交互式操作，简单便捷：

```bash
archinstall
```

## 3\. 关键配置步骤（其余选项保持默认即可）

脚本启动后，按以下建议配置，确保实现全盘安装、KDE桌面和WiFi正常使用：

|配置步骤|配置选项|建议配置值|
|---|---|---|
|语言设置|选择安装语言|English（推荐英文，避免部分中文显示异常）|
|镜像源选择|选择镜像区域|中国（China），脚本会自动筛选国内优质镜像源|
|磁盘配置|选择目标磁盘|你的电脑硬盘（如/dev/sda，注意区分U盘和硬盘，避免误删数据）|
||分区方案|引导式（全盘使用），脚本会自动创建EFI引导分区和根分区，无需手动分区|
||文件系统|ext4（稳定可靠，适合日常使用，无需选择其他文件系统）|
|引导程序|选择引导程序|GRUB（UEFI模式），适配大多数电脑，兼容性最好|
|系统配置|主机名|自定义（如myarch、archkde，无需特殊字符，便于识别）|
||时区|Asia/Shanghai（上海时区，确保系统时间准确）|
||键盘布局|us（美式键盘，若使用中文键盘，可后续配置）|
||根密码|设置强密码（至少8位，包含字母、数字和特殊字符，记好密码）|
|用户账户|创建普通用户|勾选sudo权限，设置用户名和密码（日常使用普通用户，避免root权限误操作）|
|桌面环境|选择桌面环境|KDE Plasma（完整桌面环境，美观易用，适合新手）|
|内核选择|选择系统内核|linux（稳定版内核，兼容性最好，无需选择其他内核）|
|网络配置|选择网络管理工具|NetworkManager（图形化管理，后续登录后可通过托盘图标快速连接WiFi）|

## 4\. 执行安装与重启

所有配置确认无误后，脚本会自动开始安装，全程无需手动干预，等待10\-15分钟（取决于网络速度和电脑配置）。

安装完成后，输入`reboot`命令重启电脑，重启时拔掉U盘，电脑会自动从硬盘启动，进入KDE登录界面。

# 三、手动安装（进阶用户，深入学习系统架构）

## 1\. 联网（与快速安装步骤一致）

```bash
iwctl
device list
station wlan0 scan
station wlan0 connect SSID
exit
ping -c 3 archlinux.org
```

## 2\. 磁盘分区（全盘GPT方案，UEFI模式）

手动分区需谨慎，以下命令会清除目标硬盘所有数据，确保选择正确的硬盘（如/dev/sda）：

```bash
# 清除磁盘所有分区和数据（谨慎操作！）
sgdisk --zap-all /dev/sda
# 创建EFI引导分区（512MB，类型为ef00）
sgdisk -n 1:0:+512M -t 1:ef00 /dev/sda
# 创建根分区（占用剩余所有空间，类型为8300）
sgdisk -n 2:0:0 -t 2:8300 /dev/sda
# 格式化EFI分区（FAT32格式）
mkfs.fat -F32 /dev/sda1
# 格式化根分区（ext4格式）
mkfs.ext4 /dev/sda2
# 挂载根分区到/mnt目录
mount /dev/sda2 /mnt
# 挂载EFI分区到/mnt/boot目录（用于存放引导程序）
mount --mkdir /dev/sda1 /mnt/boot
```

## 3\. 安装基础系统

安装基础包、内核和必要工具，确保系统能正常启动和联网：

```bash
# 安装基础系统包（base、内核、固件、sudo、编辑器、网络管理工具）
pacstrap -K /mnt base linux linux-firmware sudo vim networkmanager
# 生成挂载配置文件（自动写入分区挂载信息，避免重启后无法挂载）
genfstab -U /mnt >> /mnt/etc/fstab
# 进入新安装的系统环境
arch-chroot /mnt
```

## 4\. 系统基础配置

```bash
# 配置时区（上海时区）
ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
# 同步系统时间到硬件时钟
hwclock --systohc
# 配置本地化（启用中英文支持）
echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen
echo "zh_CN.UTF-8 UTF-8" >> /etc/locale.gen
# 生成本地化文件
locale-gen
# 设置系统默认语言（推荐en_US.UTF-8，避免中文显示异常）
echo "LANG=en_US.UTF-8" > /etc/locale.conf

# 配置主机名（自定义，如myarch）
echo "myarch" > /etc/hostname
# 配置hosts文件，确保主机名能正常解析
echo "127.0.0.1 localhost" >> /etc/hosts
echo "::1       localhost" >> /etc/hosts
echo "127.0.1.1 myarch.localdomain myarch" >> /etc/hosts

# 设置root用户密码（输入密码时无回显，记好密码）
passwd

# 创建普通用户（替换username为自定义用户名，如archuser）
useradd -m -G wheel -s /bin/bash username
# 设置普通用户密码
passwd username
# 授予普通用户sudo权限（编辑sudo配置文件）
EDITOR=vim visudo
# 找到“%wheel ALL=(ALL:ALL) ALL”这一行，取消前面的注释（删除#），保存退出
```

## 5\. 安装KDE桌面与引导程序

```bash
# 安装KDE桌面环境（xorg为显示服务，plasma为KDE核心，kde-applications为常用软件，sddm为登录管理器）
pacman -S xorg plasma kde-applications sddm

# 安装GRUB引导程序（UEFI模式）
pacman -S grub efibootmgr
# 安装引导程序到EFI分区
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
# 生成GRUB配置文件
grub-mkconfig -o /boot/grub/grub.cfg

# 启用NetworkManager服务（开机自动启动，管理WiFi和网络）
systemctl enable NetworkManager
# 启用sddm服务（开机自动启动登录界面）
systemctl enable sddm

# 退出chroot环境
exit
# 卸载所有挂载的分区
umount -R /mnt
# 重启电脑
reboot
```

# 四、后续配置（优化使用体验）

## 1\. WiFi连接

重启后进入KDE登录界面，输入普通用户密码登录，点击桌面右上角系统托盘的网络图标，选择需要连接的WiFi，输入密码即可完成连接。

## 2\. 中文支持

默认语言为英文，如需设置中文，步骤如下：

- 打开系统设置（System Settings），找到“区域设置”（Regional Settings）。

- 在“语言”（Language）选项中，点击“添加”，选择“Chinese \(Simplified\)”，添加后设为默认语言。

- 安装中文字体，避免中文显示乱码：

```bash
sudo pacman -S wqy-microhei wqy-zenhei
```

安装完成后，注销重新登录，中文设置即可生效。

## 3\. 中文输入法

KDE默认无中文输入法，安装fcitx5输入法套件，步骤如下：

```bash
# 安装fcitx5及中文输入法插件、配置工具
sudo pacman -S fcitx5 fcitx5-chinese-addons fcitx5-configtool
# 配置环境变量，确保输入法正常生效
echo "GTK_IM_MODULE=fcitx5" >> ~/.pam_environment
echo "QT_IM_MODULE=fcitx5" >> ~/.pam_environment
echo "XMODIFIERS=@im=fcitx5" >> ~/.pam_environment
```

配置完成后，注销重新登录，按Ctrl\+Space切换输入法，打开fcitx5配置工具，可自定义输入法快捷键和皮肤。

# 五、常见问题排查

## 1\. 安装失败

大概率是网络问题，检查WiFi连接是否正常，可更换国内镜像源后重新安装；同时确保目标硬盘空间充足（至少20GB）。

## 2\. WiFi无法连接

确认安装了`linux\-firmware`（无线网卡固件），若仍无法连接，检查无线网卡型号，安装对应的驱动（如Intel网卡安装`iwlwifi`，Realtek网卡安装`rtl88xxau`等）。

## 3\. 启动黑屏

多为显卡驱动问题：Intel核显用户安装`xf86\-video\-intel`；NVIDIA独立显卡用户安装`nvidia`驱动；AMD显卡用户安装`xf86\-video\-amdgpu`，安装后重启即可。

## 4\. 中文显示乱码

确认已安装中文字体，且系统语言设置为中文，若仍乱码，检查`/etc/locale\.conf`文件，确保`LANG`参数为`zh\_CN\.UTF\-8`，注销重新登录即可。

# 六、补充提示

1\. 新手优先选择`archinstall`脚本安装，操作简单、不易出错，节省时间；进阶用户可尝试手动安装，深入了解Arch Linux的系统架构和配置逻辑。

2\. 安装完成后，建议更新系统：`sudo pacman \-Syu`，确保所有软件包为最新版本，提升系统稳定性和安全性。

3\. Arch Linux为滚动更新系统，定期执行`sudo pacman \-Syu`即可保持系统最新，无需重新安装系统。

> （注：文档部分内容可能由 AI 生成）
