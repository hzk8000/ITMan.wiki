## Archlinux/manjaro pacman包的查询及清理
参考 https://zhuanlan.zhihu.com/p/162793801
```shell

#列出所有本地软件包（-Q,query查询本地；-q省略版本号）
pacman -Qq (列出有816个包)

#列出所有显式安装（-e,explicitly显式安装；-n忽略外部包AUR）
pacman -Qqe (列出200个包)

#列出自动安装的包（-d,depends作为依赖项）
pacman -Qqd (列出616个)

#列出孤立的包（-t不再被依赖的"作为依赖项安装的包"）
pacman -Qqdt (列出35个)
#注意：通常这些是可以妥妥的删除的。
sudo pacman -Qqdt | sudo pacman -Rs -
```


## 清理/var/log
```shell
su - root
journalctl --disk-usage 
journalctl --vacuum-time=2d
```

## 清理/var/cache/pacman
```shell
# Check how many cached packages
sudo ls /var/cache/pacman/pkg/ | wc -l
#Check disk usage
du -sh /var/cache/pacman/pkg/
#Delete all packages
Paccache -rk0
Pacman -Scc
```

## 其他清理方式
- 使用baobab查看磁盘占用
- 使用stacer一键清理cache，trash,log