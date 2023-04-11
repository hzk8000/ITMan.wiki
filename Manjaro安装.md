## 参考
- https://michael728.github.io/2019/08/03/linux-manjaro-install/
- https://www.4gml.com/thread-94.htm
- https://my.oschina.net/langxSpirit/blog/1647000

## 安装界面
- SSD虚拟机无需swap,无需分区

## 进入桌面后


### 网络设置,指定IP
#### 方法1：在桌面图形化界面中设置IP（推荐）
#### 方法2：临时设定网络（重启后失效）
```shell
# https://wiki.archlinux.org/index.php/Network_configuration_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)#dhcpcd
ip link set ens33 up
ip addr add 10.0.0.101/16 dev ens33
ip route add default via 10.0.0.1
```
#### 方法3：用netctl来设定静态ip
```shell
systemctl mask NetworkManager
cp /etc/netctl/examples/ethernet-static /etc/netctl/aaa
# 编辑aaa
ip link set ens33 down
netctl enable aaa
netctl restart aaa
```

### 配置国内镜像源
```shell
vim /etc/pacman.conf

# 参考 https://github.com/archlinuxcn/mirrorlist-repo

# SJTUG 软件源镜像服务 (ipv4, https) Added: 2018-05-21
[archlinuxcn]
Server = https://mirrors.sjtug.sjtu.edu.cn/archlinux-cn/$arch
# 腾讯云 (ipv4, https) Added: 2018-11-23
[archlinuxcn]
Server = https://mirrors.cloud.tencent.com/archlinuxcn/$arch

# 配置包管理器镜像源
sudo pacman-mirrors -c China -m rank # 更改源，在跳出的对话框里选择想要的源
echo -e "\n[archlinuxcn]\nSigLevel = TrustAll\nServer = [https://mirrors.cloud.tencent.com/archlinuxcn/\$arch\n](https://mirrors.cloud.tencent.com/archlinuxcn/$arch/n)" | sudo tee -a /etc/pacman.conf

```

### 更新所有包
```shell
sudo pacman -S archlinuxcn-keyring antergos-keyring
sudo pacman -Syyu

sudo pacman -S yay
yay --aururl "https://mirrors.aliyun.com/archlinuxcn" --save
sudo pacman -S open-vm-tools


```
### 常用软件
```shell
# 字体美化 参考https://michael728.github.io/2019/08/03/linux-manjaro-install/
sudo pacman -S wqy-zenhei
sudo pacman -S wqy-bitmapfont
sudo pacman -S wqy-microhei
sudo pacman -S ttf-wps-fonts
sudo pacman -S adobe-source-han-sans-cn-fonts
sudo pacman -S adobe-source-han-serif-cn-fonts


# 可选
sudo pacman -S vim code git
sudo pacman -S deepin-system-monitor
sudo pacman -S stacer baobab
sudo pacman -S sshd
```


### XRDP安装
```shell
pacman -S xrdp
yay -S xorgxrdp
systemctl enable xrdp xrdp-sesman --now
echo "allowed_users=anybody" | sudo tee /etc/X11/Xwrapper.config
```

### 共享宿主机文件夹
```shell
# by https://forum.manjaro.org/t/howto-enabling-shared-folders-on-manjaro-guest-with-vmware-fusion/114060
sudo pacman -S open-vm-tools
sudo systemctl start vmtoolsd.service
sudo systemctl start vmware-vmblock-fuse.service
sudo systemctl enable vmtoolsd.service
sudo systemctl enable vmware-vmblock-fuse.service
/usr/bin/vmhgfs-fuse -o auto_unmount,allow_other .host:/ /home/dat4
```

### 其他优化
-- vmare设置（尤其使用非SSD磁盘）
[Boost VMWare Performance by disabling vmem files.](https://gist.github.com/extremecoders-re/cf8d829c108d58bfbb2e3c1f4121d7e1)