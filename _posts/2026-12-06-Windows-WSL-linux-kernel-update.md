---
layout: post
title:  "Windows WSL linux kernel update"
date:   2026-12-06
category: linux
tags:   windows wsl kernel
---

上一篇文章<https://gengxiuli.com/posts/Build-and-run-the-Linux-kernel-on-QEMU/>展示了如何在linux下编译linux kernel和rootfs，并且在QEMU中启动系统。在Windows下如果想做Linux Kernel的开发，其实还有另一种方式，那就是使用WSL(Windows Subsystem for Linux )。

首先确认自己的电脑是否安装了WSL，方式是在命令行提示符下输入wsl --version,如果提示没有安装，则需要使用命令wsl --install进行安装。稍等一段时间安装完毕后就可以使用WSL了，如果网络状况不佳，可能会遇到一些问题。

除了上述Windows自己默认安装的WSL以及自带的Ubuntu版本外，现在Ubuntu发布的时候已经自带wsl镜像了，可以从<https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/>或<https://mirrors.ustc.edu.cn/help/ubuntu-releases.html>下载发行版本对应的wsl文件。下载完成后在Windows下可以直接双击安装，就像安装一个程序一样，完成之后就可以使用了。

我因为之前自己在WSL中编译过特定版本的内核，并手动在配置文件.wslconfig中覆盖了系统自带的内核版本，因此无论怎么升级wsl还是新安装wsl都是那个特定版本，想恢复成Windows系统默认的内核版本，需要将.wslconfig文件中[wsl2]下的"kernel="那一样开头加个#，然后关闭wsl后重新启动即可。如果自己又编译了新的内核，则删除#打开那一行即可。