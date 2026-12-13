---
title: 'XDSEC赛题归档管理方案'
date: 2026-12-13
authors: 林林
slug: /xdsec-ctf-file-archive/
---

## 前言

故事是这样的，协会的 CopperKoi 同学问有没有适合存题的地方，而且最好限制内部访问。一个比较简单的方法就是用现成的西电 CTF 终端，创建一个隐藏的训练场，把希望能访问的人加到“赛事管理员”里面。但事情如果是这样的话，这篇文章到这里就结束了。

过了几分钟，CopperKoi 跟我说上传失败了，一看上传的附件有 17GB……因为这个附件实在大，学校的防火墙可能会把上传和下载请求掐了。虽然能分卷压缩，一片一片传上去，再一片一片下载下来。但挺麻烦的。那要不传网盘？我问 rx 学长的意见也是传网盘。但不小心多问了一句“后面还会有归档赛题吗”。

> 后面还会有归档赛题吗   
> 会   
> 多吗，大概就是pwn和reverse的题目？   
> 并不一定，会很多

那这样网盘就不是最好的选择了，后面传得频繁，一是时间长，二这些赛题数据跟着人走，人走了网盘链接失效等等就不太好找到对应的人，找到了也不一定能解决，说不定是误删了呢。我想着协会要不买个群晖，弄点硬盘，整个 NAS 吧。虽然也有被误删的风险，但至少有运维当背锅侠了（🤪）。

> 要不协会弄台NAS？   
> 感觉不如 server   
> 存储不是什么大问题   
> 那问题是什么👀   
> 是性能差   
> 当然也受制于存储，我们那个固态太小，io 速度也一般   
> 如果我们有nas我当场卖了换服务器   
> 把pve的盘换一换吗   
> 感觉这是最低要求   
> 最好再买张卡换cpu

这边说的 pve 是协会目前正在运行的一台服务器，有运行几年的机械硬盘，还有一块比较小的固态硬盘，性能不是很好。其实原本我也有想过在 pve 里面创建一个服务器用来存这些赛题，考虑到硬盘空间和性能的原因只好作罢。pve 扩容这件事说得轻松，其实这件事最难的地方是~~我不会~~，其实是 pve 停不了机。上面运行着一些值钱的服务，我如果把工作站的壳子一拆开，机器就立即断电并报警……

然后自然而然想到协会还有三台机器空闲着，一年多了也没人去看看啥样。晚上就从协会桌子底下把三台服务器/工作站抬出来，一个是戴尔的伺服器，不知道怎么开，也不知道怎么连，应该没办法连到屏幕上，二是一个工作站，没有 HDMI 的接口，三是一个“游戏机箱？”。把“游戏机箱”拆开后发现里面有 RTX 2080，还有几块固态硬盘，有 HDMI 接口，通上电进去看看，Windows 的登录界面亮了起来。

找学长要了密码进去看看配置：

- 物理内存 64GB
- RTX 2080 Ti，显存 11GB
- 显示的磁盘空间 2.73TB，后面装 Ubuntu 的时候发现还有 1TB 固态（应该是之前 Windows 做了 RAID 阵列，把两块 1TB 的三星固态弄成一个了）
- AMD Ryzen 9 3950X 16-Core Processor

我到协会一年半了，从来都不知道协会曾经这么辉煌。那另外购买 NAS 就不必了，就用这台服务器了。

## 刷机

这台机器打算用来做：

- 协会私有云盘，归档赛题和资料
- 协会内部靶场，归档的赛题可以加到靶场里
- 成员可以在里面跑脚本，利用资源

原先 DeepSeek 推荐刷成 PVE。但考虑到每个成员用 PVE 都要自己创建一个虚拟机，经历比较漫长的 Linux 安装过程，重复安装系统会占用更多的资源，不如刷一个 Ubuntu Server 供大家一起用。

用 Rufus 把 Ubuntu Server 写到 U 盘里，再到工作站 BIOS 里面启动。之前给自己的笔记本装过 Ubuntu Desktop 双系统，所以这一块没有什么问题。

刷机的过程中选了其中一块三星作为系统盘，刷完之后把影驰的固态挂载进来，另一块三星暂时不挂载，说不定后面有用。挂载的时候不知道是不是图片识别的问题，Deepseek 认错系统盘了，发了一个“格式化系统盘”的指令。

> sda才是系统盘吧   
> 你是完全正确的，我刚才看走眼了，非常抱歉！差点把你坑了，千万别按我上一条的盘符去格。

![挂载过程中的小插曲](./attachments/deepseek-fault.png)

```bash
sudo mkfs.ext4 /dev/nvme0n1
sudo mkdir -p /data
sudo blkid # 看uuid
sudo nano /etc/fstab
# 加一行 UUID=xxx /opt/docker ext4 defaults 0 2
# 或者按照文件格式把 UUID=xxx 写成 /dev/disk/by-uuid/xxxx
```

后面就没啥了，更新软件，安装smb，然后给工作站接上 UPS 和网线（原本是无线连接）。

## 配置

内部靶场感觉目前没有什么需求，主要给一个私有云盘可以存赛题就 ok。

服务器开一个 smb 到 /data 文件夹。

```bash
sudo apt install samba -y
sudo nano /etc/samba/smb.conf

sudo smbpasswd -a somebody
sudo systemctl restart smbd
sudo systemctl enable smbd

sudo chown -R somebody:somebody /data
sudo chmod -R 775 /data
```

```conf
[CTF_Share]
   comment = XDSEC Shared Folder
   path = /data
   browseable = yes
   read only = no
   writeable = yes
   guest ok = yes
   create mask = 0664
   directory mask = 0775
   force user = somebody
```

现在就可以在 Windows 资源管理器访问`\\192.168.114.51`了。

后面用 filex 来做网页的应用，原本用过 Cloudreve 但它没办法让所有用户都能看到同一个文件夹。

```bash
sudo docker run -d \
  --name filex \
  --restart=always \
  -p 5212:5212 \
  -e FILEX_DEFAULT_STORAGE_DRIVER=local \
  -e FILEX_DEFAULT_STORAGE_PATH=/srv/files \
  -v filex-data:/data \
  -v /data:/srv/files \
  ghcr.io/brf-tech/filex:latest
```

运行登录后在管理后台把 Storage 的 RBAC 关掉，这样就可以让所有用户都能看到这个文件夹里面的内容了。

![Storage RBAC](./attachments/filex-rbac.png)

这么一番下来，《协会公共资源》文档又多了两个章节：

> ## 赛题归档   
> 协会私有共享云盘   
> http://192.168.114.51:5212/ （在协会内网访问，账号找xx要）   
> 打比赛之后可以把赛题放到里面收藏，赛前练题或组会讲题的时候可以在里面找题目。   
> 或可以使用smb来传输文件，将文件传给或交给（物理上）xxx，由他上传至服务器   
> \\192.168.114.51   
> ## PVE 和共享计算环境   
> 协会目前用两台工作站来搭建 PVE 和共享计算环境，如果性能要求不高，可以使用 PVE，如果任务对显卡、CPU、内存、硬盘等的要求比较高（如密码学、AI等），需要在共享计算环境工作站里运行。      
> 共享计算环境：运行 Ubuntu Server 26.04 LTS，需要的时候找xxx创建用户