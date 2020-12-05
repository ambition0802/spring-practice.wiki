### 制作Manjaro U盘启动盘:

https://manjaro.org/support/firststeps/#making-a-live-system

[U盘安装manjaro——抛弃Centos的旅程开始](https://www.jianshu.com/p/7cfc16dba667?utm_campaign=haruki&utm_content=note&utm_medium=reader_share&utm_source=weixin)	



### 更新镜像排名

```
sudo pacman-mirrors -i -c China -m rank //更新镜像排名
```





### 配置pacman的国内镜像源

```text
[archlinuxcn]
SigLevel = Optional TrustedOnly
Server = https://mirrors.ustc.edu.cn/archlinuxcn/$arch
```

添加清华源, 或者可以添加华为, 中科大或者163源都可以.



\2. 安装密钥包.

```text
pacman -Sy archlinuxcn-keyring
```

\3. 更新软件库.

```text
pacman -Sy
```

### 安装Vim

### 安装goole浏览器

\4. 可以安装谷歌浏览器或者其他的archlinuxcn软件库里的软件了.

```text
pacman -S google-chrome
```



###  安装谷歌拼音

```
sudo pacman -S fcitx-im 
sudo pacman -S fcitx-configtool
sudo pacman -S fcitx-googlepinyin

~/.xprofile

export LC_ALL=zh_CN.UTF-8
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS="@im=fcitx"

最后重启生效
```



https://blog.csdn.net/kfeng632/article/details/90513211



### VIM 按v是进入可视化操作

v --> 光标选择 --> y复制--->p 粘贴n



### 安装electroic ssr

```
sudo pacman -S yay
sudo pacman -S patch # 安装libappindicator-sharp时要用到
sudo pacman -S automake # 安装libappindicator-sharp时要用到
sudo pacman -S pkg-config # 安装libappindicator-sharp时要用到   
sudo pacman -S pcc # 安装libappindicator-sharp时要用到   
sudo pacman -S make # 安装libappindicator-sharp时要用到   
sudo pacman -S fakeroot # 安装libappindicator-sharp时要用到   

yay -S libappindicator-sharp # 安装ssr时要用到，一路所有选项都选n
sudo pacman -U 
```

