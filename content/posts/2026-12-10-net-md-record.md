---
title: "net md录歌"
date: 2026-12-06
tags:
  - "md" 
draft: false
---

之前一直用小红书上网友推荐的web minidisc作为界面驱动net MD来录歌。由于录的碟都是
用千禧年之后发布的MD来听，所以没有出现啥卡顿的状况。和豆包沟通了好久，得出的结论
可能是netmd录歌时没有遵循SONY之前的协议，导致歌曲存储位置在碟片各处跳动。由于老
机型读碟能力弱，无法迅速快速寻址，同时缓存较小，各种原因导致播放卡顿。另外web 
minidisc 采用的开源驱动属于网友破解sony的协议，兼容性较差，也是导致卡顿的原因。

豆包给出规避措施：

- 减小歌曲名长度较小元数据所占空间

- 使用非net录音而是直录

- 使用SONY自家的sonicstage软件来录歌

在讨论的过程中，豆包也认为台式机的光头寿命更长。但是台式机的MD出碟依赖皮带，容易
损坏，台式机基本都是110V的，需要变压器，支持netMD的台式机基本1K了，所以先暂时不
考虑购买台式机录歌。

心里想着要不换成sonic stage试试。经过与豆包的讨论，在win11上安装最好安装虚拟机，
B站有UP主也给出了win11直接安装的方案，但是考虑到我已经在win11上安装WebMiniDisc
依赖的Zadig驱动，担心二者冲突问题，所以决定采用虚拟机方案。利用workbuddy来部署
windowsXP。由于Sonic Stage和WinXP的ISO服务器都在国外，所以workbuddy只能求助我来
科学上网。将所有需要的ISO下载后，把本地的地址告诉给workbuddy。但XP和sonic stage
都部署后，结果XP中无法识别到netmd设备，告诉workbuddy XP无法识别直通的USB设备后，
它给出了根因：N505 是 USB 1.1 Full Speed 设备，之前虚拟机只开了 EHCI（USB 2.0），
把 OHCI（USB 1.1）关了，所以主机层显示“Captured”，但 XP 的 USB 栈根本看不到它。
workbuddy把 OHCI 和 EHCI 都打开，虚拟机重启，这时任务栏弹出熟悉的找到新设备的
通知。打开sonic stage顺利地找到我的保姆机: MZ N505。利用Sonic Stage录完歌后，心情
忐忑地把MD碟插入MZ E50这种老机器播放，卡顿已经解决了，心上悬着的石头总算放下来了。
