![语言](https://img.shields.io/badge/语言-verilog_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-vivado-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">FPGA高端项目：解码索尼IMX327 MIPI相机+2路视频融合叠加，提供开发板+工程源码+技术支持</span>
===========================

# 1、前言

FPGA图像采集领域目前协议最复杂、技术难度最高之一的应该就是MIPI协议了，MIPI解码难度之高，令无数英雄竞折腰，以至于Xilinx官方不得不推出专用的IP核供开发者使用，不然太高端的操作直接吓退一大批FPGA开发者，就没人玩儿了。

本设计基于Xilinx的Kintex7-325T中端FPGA开发板，采集2路IMX327 MIPI摄像头的4 Lane MIPI视频，IMX327 摄像头配置为 MIPI4 Lane RAW12模式，输出有效分辨率为1920x1080@60Hz；

IMX327 MIPI摄像头引脚经过权电阻方案分出LP电路后接入FPGA的HS BANK的LVDS差分IO；

采用自定义的MIPI CSI RX解码IP实现MIPI的D_PHY+CSI_RX功能，输出AXI4-Stream格式的RAW12格式视频，该IP由本博免费提供；

至此，MIPI视频解码工作完成，但此时的视频还是原始的RAW12格式，远远达不到输出显示要求，所以还需进行图像处理操作，也就是图像ISP操作；

本博提供及其完整的图像ISP，具体流程包括Bayer转RGB888、自动白平衡、色彩校正、伽马校正、RGB888转YCrCb444、图像增强、YCrCb444转RGB888、AE自动曝光等一系列操作；

经过ISP处理后的图像颜色饱满、画质清晰，输出RGB888格式的视频；

然后再使用Xilinx官方的VDMA图像缓存架构将视频缓存到板载的DDR3中，为了降低延时，仅缓存了1帧，其中一路VDMA配置为读写模式，另一路VDMA配置为只写模式，两路VDMA缓存图像的地址不一样；

多路视频融合叠加采用HLS方案，底层视频为输入的第1路视频，叠加层视频为第2路视频经过缩放后得到，2路视频融合在一起输出，可通过SDK软件动态配置2路视频融合的透明度、叠加层视频的缩放大小、叠加层视频的显示位置等信息；

然后在VGA时序的控制下将缓存视频从DDR3中读出，再使用本博常用的HDMI输出模块将图像输出到显示器显示即可；

针对目前市面上主流的索尼IMX系列相机，本方案一共移植了1套工程源码，详情如下：

工程源码1：Xilinx Kintex7-325T FPGA 解码索尼的 IMX327 MIPI相机，IMX327 被配置为 4 Lane RAW12 1080P分辨率；

经FPGA解码、ISP图像处理、图像缓存、视频融合叠加、VGA时序同步、HDMI视频输出等操作后，通过板载的HDMI接口输出显示器；

本工程的相机接在配套FPGA开发板的P4接口；

IMX327-MIPI相机在FPGA开发板P3口和P4口的连接方式如下图：

![](https://i-blog.csdnimg.cn/blog_migrate/93aed72f177cb5887fc93f08cc480192.png)

# 2、相关方案推荐

## 本博主所有FPGA工程项目–>汇总目录

其实一直有朋友反馈，说我的博客文章太多了，乱花渐欲迷人，自己看得一头雾水，不方便快速定位找到自己想要的项目，所以写了一篇汇总目录的博文并置顶，列出我目前已有的所有项目，并给出总目录，每个项目的文章链接，当然，本博文实时更新。

博客链接如下： 点击直接前往

## 我这里已有的 MIPI 编解码方案

我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，后续还将继续推出更过国产FPGA的MIPI解码方案，毕竟目前国产化方案才是未来主流，后续也将推出更多MIPI编码的DSI方案，努力将FPGA的MIPI编解码方案做成白菜价。

基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下： 点击直接前往专栏

# 3、本 MIPI CSI-RX IP 介绍

本设计采用本博自研的MIPI CSI RX解码IP实现MIPI的D_PHY+CSI_RX功能，输出AXI4-Stream格式的RAW12颜色视频，该IP由本博免费提供；

该IP目前只适用于Xilinx A7及其以上系列器件，支持的 4 lane RAW12图像，输入分辨率最高支持4K @30帧；

IP UI配置界面如下： 该自定义IP只提供网表不提供源码，但用户依然可以自由使用，和使用Xilixn官方的 MIPI CSI-2 RX Subsystem一样，没有本质区别，因为MIPI CSI-2 RX Subsystem也是看不到源码的；

MIPI CSI-RX IP资源消耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/7953f18db78567a51bc595b6f16f99bf.png)

![](https://i-blog.csdnimg.cn/blog_migrate/52949b27328ec1f76404983de694facc.png)

# 4、个人 FPGA高端图像处理开发板简介

本博客提供的工程源码需配合本博提供的FPGA高端图像处理开发板才能使用，亦或者读者自己拿去移植，但本博推荐使用本博客提供的工程源码需配合本博提供的FPGA高端图像处理开发板，该开发板截图如下： 此开发板专为高端FPGA图像处理设计，适合公司项目研发、研究所项目预研、高校项目开发、个人学习进步等场景需求，本博之前专门写过一篇博文详细介绍了该开发板的情况，感兴趣的请移步那篇博文，博客地址如下： 点击直接前往

![](https://i-blog.csdnimg.cn/blog_migrate/9795f4669aa697cbf00eb9014881bf8f.png)

# 5、详细设计方案

## 设计原理框图

工程源码的设计原理框图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/a338ab4d429719e3e1049d6439d9db3a.png)

## IMX327 及其配置

本设计使用本博提供的专用SONY公司的 IMX327 MIPI相机，该相机输出分辨率达到了1920x1080，采用焦距可调的镜头，清晰度极高，适用于高端项目开发，相机截图如下： IMX327 MIPI相机需要 i2c配置才能正确使用，本设计调用本博自定义的i2c主机IP实现对IMX327的配置，该IP挂载与AXI-Lite总线上，通过MicroBlaze软核运行的C语言代码实现配置，此外，本博还设计了自动曝光程序，实时读取IMX327 RAW12像素，通过写IMX327对应寄存器的方式实现实时的自动曝光算法，使得IMX327在暗黑的环境下也能输出明亮的图像；

![](https://i-blog.csdnimg.cn/blog_migrate/dc3185f82f662486f571411cdd8b62b0.png)

本博提供的FPGA开发板有两个MIPI CSI-RX接口，分别位于P3、P4接口，因此可以接两个MIPI相机，其中，P4接口的相机采用螺丝固定方式连接，适用于FPGA开发板需要移动的项目，如小车等；

P3接口的相机采用FPC软排线方式连接，适用于FPGA开发板不需要移动的项目，如固定检测等，具体连接方式如下图：

![](https://i-blog.csdnimg.cn/blog_migrate/a4c13a5cc120ba9fd79ee37020232244.png)

## MIPI CSI RX

本设计采用自定义的MIPI CSI RX解码IP实现MIPI的D_PHY+CSI_RX功能，输出AXI4-Stream格式的RAW12颜色视频，该IP由本博免费提供；

该IP目前只适用于Xilinx A7及其以上系列器件，支持的 4 lane RAW12图像，输入分辨率最高支持4K @30帧；

IP UI配置界面如下： 该自定义IP只提供网表不提供源码，但用户依然可以自由使用，和使用Xilixn官方的 MIPI CSI-2 RX Subsystem一样，没有本质区别，因为MIPI CSI-2 RX Subsystem也是看不到源码的；

![](https://i-blog.csdnimg.cn/blog_migrate/d097c3e95319a273685293ad5462d4e9.png)

## 图像 ISP 处理

本博提供及其完整的图像ISP，具体流程包括Bayer转RGB888、自动白平衡、色彩校正、伽马校正、RGB888转YCrCb444、图像增强、YCrCb444转RGB888、AE自动曝光等一系列操作；

经过ISP处理后的图像颜色饱满、画质清晰，输出YCrCb422格式的视频；

图像 ISP 处理在工程 Block Design中如图： 这些IP均为Xilinx的免费IP，有的需要配置才能使用，在MicroBlaze软核运行的C语言代码已经提供了配置程序；

其中AE自动曝光采用SDK C语言AE算法实现，FPGA实时读取IMX327的亮度值，然后与AE模型进行比较，亮度不足则补光，亮度太高则降光，通过控制IMX327内部寄存器实现，C代码需要在MicroBlaze软核运行；

![](https://i-blog.csdnimg.cn/blog_migrate/49aaa84f95dad35c101ecb102d296da3.png)

## HLS多路视频融合叠加

多路视频融合叠加设计框图如下如所示： 多路视频融合叠加由底层视频和叠加层视频融合叠加而成，底层视频为输入的第1路视频，叠加层视频为第2路视频经过缩放后得到，两路视频融合在一起输出，可通过SDK软件动态配置2路视频融合的透明度、叠加层视频的缩放大小、叠加层视频的显示位置等信息；

设计加采用HLS方案C++代码实现，并综合成RTL后封装为IP，可在vivado中调用该IP，关于这个方案详情，请参考我之前的博客，博客链接如下： 点击直接前往 该IP在vivado中的综合资源占用情况如下： HLS多路视频融合叠加需要在SDK中运行驱动和用户程序才能正常工作，我在工程中给出了C语言程序，具体参考工程源码；

![](https://i-blog.csdnimg.cn/blog_migrate/51975662319f7212d6ba43768efac438.png)

![](https://i-blog.csdnimg.cn/blog_migrate/e5c6b8104d7d7f32b22b519f6e413caf.png)

## 图像缓存

工程使用VDMA图像缓存方案，VDMA架构使用Xilinx官方力推的VDMA图像缓存架构实现图像1帧缓存，VDMA图像缓存架构由Video In to AXI4-Stream、VDMA、Video Timing Controller、AXI4-Stream To Video Out构成；

其在Block Design中如下： VDMA需要驱动才能正常工作，本工程提供C语言驱动；

![](https://i-blog.csdnimg.cn/blog_migrate/0eb639d15203838de8cb2a127d13d5ae.png)

## HDMI输出

HDMI输出架构由VGA时序和HDMI输出模块构成，VGA时序负责产生输出的1920x1080@60Hz的时序，并控制FDMA数据读出，HDMI输出模块负责将VGA的RGB视频转换为差分的TMDS视频，代码架构如下： HDMI输出模块采用verilog代码手写，可以用于FPGA的HDMI发送应用，关于这个模块，请参考我之前的博客，博客地址：点击直接前往

![](https://i-blog.csdnimg.cn/blog_migrate/6cc9172ba5ebda852cdb9cca5a64dd74.png)

## 工程源码架构

工程源码的vivado Block Design设计截图如下： 工程源码截图如下： 工程源码需要运行MicroBlaze软核，用于配置ISP、VDMA等；

SDK工程架构如下： SDK代码中配置如下，用户可根据自己的需求任意修改；

第1路视频为底层视频，分辨率为1920x1080；

第2路视频为叠加层视频，分辨率为1920x1080，从叠加层视频坐标（760,340）处为原点取一块600x600的区域作为叠加融合视频；

将上一步取到的600x600的叠加融合视频进行图像缩放，缩放为960x540；

将上一步960x540的叠加融合视频从底层视频的（0,0）坐标开始叠加，底层与叠加层的透明度设置为40；

![](https://i-blog.csdnimg.cn/blog_migrate/3fbb3af3f09c5d2c311e87272d690b30.png)

![](https://i-blog.csdnimg.cn/blog_migrate/84d01f5e1f3aa59e983a79bf42c871b3.png)

![](https://i-blog.csdnimg.cn/blog_migrate/344ed29244b338daa51cc4963fcb9b47.png)

## 时序约束

由于本工程使用的时钟较多，有MIPI输入的差分时钟，有MIG使用的差分时钟，有MIPI相机使用的像素时钟，有HDMI模块使用的差分时钟，所以必须做时序分组约束，在代码的XDC文件里已经做好；

此外，由于MIG输出的用户时钟达到了200M，所以整个系统的时钟太高，又加之整个工程使用的AXI总线较多，就导致时序很不收敛，所以我们将MIPI解码输出的时钟控制在100M，这样一来，图像从MIPI解码到VDMA之间时钟保持在100M的较低频率下，而软核控制的AXI总线系统依然跑200M，所以时序就收敛很多；

如果不做上述时序约束，会导致MicroBlaze软核程序直接跑飞，整个系统无法运行吗，甚至在SDK里都无法进入DEBUG；

# 6、工程源码1详解–>IMX327解码+2路视频融合叠加+HDMI输出

开发板FPGA型号：Xilinx–Kintex7–xc7k325tffg676-2；

开发环境：Vivado2019.1；

输入1：IMX327 MIPI相机，4 Lane，分辨率1920x1080@60Hz；

输入2：IMX327 MIPI相机，4 Lane，分辨率1920x1080@60Hz；

输出：HDMI，分辨率1920x1080@60Hz下叠加缩放后的图像输出；

多路视频融合叠加：自研HLS方案；

图像缓存方案：VDMA方案；

图像缓存路径：DDR3；

工程作用：此工程目的是让读者掌握FPGA实现IMX327相机MIPI解码+图像缩放+转HDMI的设计能力，以便能够移植和设计自己的项目；

工程Block Design和工程代码架构请参考第5章节“工程源码架构“小节内容；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/blog_migrate/7f5e1236c1da1585b2c21dcba8dc5331.png)

# 7、工程移植说明

## vivado版本不一致处理

1：如果你的vivado版本与本工程vivado版本一致，则直接打开工程；

2：如果你的vivado版本低于本工程vivado版本，则需要打开工程后，点击文件–>另存为；

但此方法并不保险，最保险的方法是将你的vivado版本升级到本工程vivado的版本或者更高版本；

3：如果你的vivado版本高于本工程vivado版本，解决如下： 打开工程后会发现IP都被锁住了，如下： 此时需要升级IP，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA型号不一致处理

如果你的FPGA型号与我的不一致，则需要更改FPGA型号，操作如下： 更改FPGA型号后还需要升级IP，升级IP的方法前面已经讲述了；

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## 其他注意事项

1：由于每个板子的DDR不一定完全一样，所以MIG IP需要根据你自己的原理图进行配置，甚至可以直接删掉我这里原工程的MIG并重新添加IP，重新配置；

2：根据你自己的原理图修改引脚约束，在xdc文件中修改即可；

3：纯FPGA移植到Zynq需要在工程中添加zynq软核；

# 8、上板调试验证

## 准备工作

需要准备的器材如下： 本博提供的FPGA开发板；

本博提供的IMX327 MIPI相机；

HDMI显示器；

我的开发板了连接如下：

![](https://img-blog.csdnimg.cn/direct/862e2782995e45b6af72ec41000a1742.png)

## 视频输出演示

[点击前往观看](https://live.csdn.net/v/embed/375171)

# 9、福利：工程代码的获取

福利：工程代码的获取 代码太大，无法邮箱发送，以某度网盘链接方式发送， 资料获取方式：私，或者文章末尾的V名片。

网盘资料如下： 此外，有很多朋友给本博主提了很多意见和建议，希望能丰富服务内容和选项，因为不同朋友的需求不一样，所以本博主还提供以下服务：

![](https://i-blog.csdnimg.cn/blog_migrate/f1d66ff701d8607fd004bbc974024a47.png)

![](https://i-blog.csdnimg.cn/blog_migrate/3822b51eedd8e3bf90dbed737ac4a2e1.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=779131375002)

# 相关链接
我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

我的淘宝（阿里巴巴集团）店铺：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361

<span id="en">FPGA High-end Project: Decoding Sony IMX327 MIPI Camera + 2-Channel Video Blending & Overlay, with Development Board + Project Source Code + Technical Support</span>
===========================

# 1. Background

In the FPGA image acquisition field, the most complex protocol and one of the highest technical difficulties should be the MIPI protocol. The difficulty of MIPI decoding is so high that countless heroes have been overwhelmed, so Xilinx had to launch a dedicated IP core for developers, otherwise the too-high-end operation would directly scare away a large number of FPGA developers and no one would play anymore.

This design is based on the Xilinx Kintex7-325T mid-range FPGA development board, collecting 2 channels of 4-Lane MIPI video from IMX327 MIPI cameras. The IMX327 camera is configured in MIPI-4 Lane RAW12 mode, with an effective output resolution of 1920x1080@60Hz;

The IMX327 MIPI camera pins pass through a resistor-network scheme to separate the LP circuit, and then connect to the HS BANK LVDS differential IO of the FPGA;

A self-defined MIPI CSI RX decoding IP is used to implement the D_PHY + CSI_RX functions of MIPI, outputting AXI4-Stream format RAW12 video. This IP is provided free of charge by this blog;

At this point, the MIPI video decoding work is completed, but the video at this time is still in the original RAW12 format, which is far from meeting the output display requirements, so image processing operations, namely image ISP operations, are still needed;

This blog provides a very complete image ISP, with a specific flow including Bayer to RGB888, auto white balance, color correction, gamma correction, RGB888 to YCrCb444, image enhancement, YCrCb444 to RGB888, AE auto exposure and a series of operations;

After ISP processing, the image colors are saturated and the picture quality is clear, outputting RGB888 format video;

Then the Xilinx official VDMA image buffering architecture is used to buffer the video into the onboard DDR3. To reduce latency, only 1 frame is buffered; one VDMA is configured in read/write mode and the other VDMA is configured in write-only mode, and the two VDMA channels buffer images at different addresses;

Multi-channel video blending and overlay uses the HLS scheme. The background video is the first input video channel, and the overlay video is obtained by scaling the second video channel. The two video channels are blended and output together, and the transparency of the two-channel video blending, the scaling size of the overlay video, the display position of the overlay video and other information can be dynamically configured through SDK software;

Then under the control of VGA timing, the buffered video is read out from DDR3, and the commonly used HDMI output module of this blog is used to output the image to the monitor for display;

For the mainstream Sony IMX series cameras currently on the market, this scheme has ported 1 set of project source code in total, as follows:

Project Source 1: Xilinx Kintex7-325T FPGA decodes the Sony IMX327 MIPI camera, and the IMX327 is configured to 4 Lane RAW12 1080P resolution;

After FPGA decoding, ISP image processing, image buffering, video blending and overlay, VGA timing synchronization, HDMI video output and other operations, it is output to the monitor through the onboard HDMI interface;

The camera of this project is connected to the P4 port of the supporting FPGA development board;

The connection of the IMX327-MIPI camera at the P3 and P4 ports of the FPGA development board is as follows:

![](https://i-blog.csdnimg.cn/blog_migrate/93aed72f177cb5887fc93f08cc480192.png)

# 2. Related Solutions

## Master Index of All My FPGA Projects

In fact, many friends have been saying that I have too many blog articles and cannot quickly locate the project they want, so this post is pinned to list all the projects I currently have, along with the master index and the article link of each project. This post is updated in real time.

The blog address is as follows: Click to go directly

## MIPI Encode/Decode Solutions I Already Have

I currently have rich FPGA-based MIPI encode/decode solutions, mainly MIPI decoding, including both pure VHDL MIPI decoding and MIPI decoding using Xilinx official IPs, both 2-lane MIPI decoding and 4-lane MIPI decoding, both 4K resolution MIPI decoding and 720P resolution MIPI decoding, both Xilinx platform FPGA MIPI decoding and Altera platform FPGA MIPI decoding;

So I built a dedicated MIPI encode/decode column and put all MIPI encode/decode blogs into it. Friends who have project needs or learning interest in FPGA MIPI encode/decode can visit my column. The column address is as follows: Click to go to the column

# 3. Introduction to This MIPI CSI-RX IP

This design uses the self-developed MIPI CSI RX decoding IP of this blog to implement the D_PHY + CSI_RX functions of MIPI, outputting AXI4-Stream format RAW12 color video. This IP is provided free of charge by this blog;

This IP is currently only applicable to Xilinx A7 and above series devices. It supports 4-lane RAW12 images, and the input resolution supports up to 4K@30fps;

The IP UI configuration interface is as follows: This custom IP only provides a netlist and no source code, but users can still use it freely, the same as using the Xilinx official MIPI CSI-2 RX Subsystem. There is no essential difference, because the source code of the MIPI CSI-2 RX Subsystem is also invisible;

The MIPI CSI-RX IP resource consumption is as follows:

![](https://i-blog.csdnimg.cn/blog_migrate/7953f18db78567a51bc595b6f16f99bf.png)

![](https://i-blog.csdnimg.cn/blog_migrate/52949b27328ec1f76404983de694facc.png)

# 4. Introduction to My FPGA High-end Image Processing Development Board

The project source code provided by this blog must be used with the FPGA high-end image processing development board provided by this blog, or readers can port it themselves. However, this blog recommends using the project source code provided by this blog with the FPGA high-end image processing development board provided by this blog. The screenshot of the development board is as follows: This development board is specially designed for high-end FPGA image processing, suitable for company project research and development, research institute project pre-research, university project development, personal learning and progress and other scenarios. This blog has previously written a blog post introducing the development board in detail. Interested friends please move to that blog post. The blog address is as follows: Click to go directly

![](https://i-blog.csdnimg.cn/blog_migrate/9795f4669aa697cbf00eb9014881bf8f.png)

# 5. Detailed Design Scheme

## Design Block Diagram

The design block diagram of the project source code is as follows:

![Design block diagram](./figures/fig02_block_diagram_EN.png)

## IMX327 and Its Configuration

This design uses the dedicated SONY IMX327 MIPI camera provided by this blog. The camera output resolution reaches 1920x1080, uses an adjustable-focus lens, and has extremely high definition, suitable for high-end project development. The camera screenshot is as follows: The IMX327 MIPI camera requires i2c configuration to be used correctly. This design calls the self-defined i2c host IP of this blog to implement the configuration of the IMX327. This IP is mounted on the AXI-Lite bus and is configured through the C language code running on the MicroBlaze soft core;

![](https://i-blog.csdnimg.cn/blog_migrate/dc3185f82f662486f571411cdd8b62b0.png)

The FPGA development board provided by this blog has two MIPI CSI-RX interfaces, located at the P3 and P4 ports respectively, so two MIPI cameras can be connected. Among them, the camera at the P4 port is connected by screw fixing, which is suitable for projects where the FPGA development board needs to move, such as a car;

The camera at the P3 port is connected by an FPC flexible flat cable, which is suitable for projects where the FPGA development board does not need to move, such as fixed inspection, etc. The specific connection is as follows:

![](https://i-blog.csdnimg.cn/blog_migrate/a4c13a5cc120ba9fd79ee37020232244.png)

## MIPI CSI RX

This design uses a self-defined MIPI CSI RX decoding IP to implement the D_PHY + CSI_RX functions of MIPI, outputting AXI4-Stream format RAW12 color video. This IP is provided free of charge by this blog;

This IP is currently only applicable to Xilinx A7 and above series devices. It supports 4-lane RAW12 images, and the input resolution supports up to 4K@30fps;

The IP UI configuration interface is as follows: This custom IP only provides a netlist and no source code, but users can still use it freely, the same as using the Xilinx official MIPI CSI-2 RX Subsystem. There is no essential difference, because the source code of the MIPI CSI-2 RX Subsystem is also invisible;

![](https://i-blog.csdnimg.cn/blog_migrate/d097c3e95319a273685293ad5462d4e9.png)

## Image ISP Processing

This blog provides a very complete image ISP, with a specific flow including Bayer to RGB888, auto white balance, color correction, gamma correction, RGB888 to YCrCb444, image enhancement, YCrCb444 to RGB888, AE auto exposure and a series of operations;

After ISP processing, the image colors are saturated and the picture quality is clear, outputting YCrCb422 format video;

The image ISP processing in the project Block Design is as follows: These IPs are all free Xilinx IPs. Some need configuration to be used, and the C language code running on the MicroBlaze soft core already provides the configuration program;

Among them, AE auto exposure is implemented by the SDK C language AE algorithm. The FPGA reads the brightness value of the IMX327 in real time, then compares it with the AE model. If the brightness is insufficient, light is added; if the brightness is too high, light is reduced. This is achieved by controlling the internal registers of the IMX327, and the C code needs to run on the MicroBlaze soft core;

![](https://i-blog.csdnimg.cn/blog_migrate/49aaa84f95dad35c101ecb102d296da3.png)

## HLS Multi-Channel Video Blending & Overlay

The design block diagram of multi-channel video blending and overlay is as follows: The multi-channel video blending and overlay is formed by blending the background video and the overlay video. The background video is the first input video channel, and the overlay video is obtained by scaling the second video channel. The two video channels are blended and output together, and the transparency of the two-channel video blending, the scaling size of the overlay video, the display position of the overlay video and other information can be dynamically configured through SDK software;

The design uses the HLS scheme, implemented in C++ code, synthesized into RTL and then packaged as an IP, which can be called in vivado. For details of this scheme, please refer to my previous blog, the blog link is as follows: Click to go directly. The synthesis resource consumption of this IP in vivado is as follows: HLS multi-channel video blending and overlay needs to run the driver and user program in the SDK to work properly. I have provided the C language program in the project, please refer to the project source code for details;

![](https://i-blog.csdnimg.cn/blog_migrate/51975662319f7212d6ba43768efac438.png)

![](https://i-blog.csdnimg.cn/blog_migrate/e5c6b8104d7d7f32b22b519f6e413caf.png)

## Image Buffering

The project uses the VDMA image buffering scheme. The VDMA architecture uses the VDMA image buffering architecture strongly promoted by Xilinx to implement 1-frame image buffering. The VDMA image buffering architecture consists of Video In to AXI4-Stream, VDMA, Video Timing Controller, and AXI4-Stream To Video Out;

In the Block Design it is as follows: VDMA needs a driver to work properly, and this project provides a C language driver;

![](https://i-blog.csdnimg.cn/blog_migrate/0eb639d15203838de8cb2a127d13d5ae.png)

## HDMI Output

The HDMI output architecture consists of VGA timing and an HDMI output module. The VGA timing is responsible for generating the 1920x1080@60Hz output timing and controlling the FDMA data readout. The HDMI output module is responsible for converting the VGA RGB video into differential TMDS video. The code architecture is as follows: The HDMI output module is handwritten in Verilog code and can be used for FPGA HDMI transmission applications. For this module, please refer to my previous blog. The blog address is: Click to go directly

![](https://i-blog.csdnimg.cn/blog_migrate/6cc9172ba5ebda852cdb9cca5a64dd74.png)

## Project Source Architecture

The Vivado Block Design screenshot of the project source code is as follows: The project source code screenshot is as follows: The project source code needs to run the MicroBlaze soft core, which is used to configure ISP, VDMA, etc.;

The SDK project architecture is as follows: The configuration in the SDK code is as follows, and users can modify it freely according to their own needs;

The first video channel is the background video, with a resolution of 1920x1080;

The second video channel is the overlay video, with a resolution of 1920x1080. From the coordinate (760,340) of the overlay video as the origin, a 600x600 area is taken as the overlay blending video;

The 600x600 overlay blending video obtained in the previous step is scaled to 960x540;

The 960x540 overlay blending video obtained in the previous step is overlaid starting from the coordinate (0,0) of the background video, and the transparency of the background and overlay layers is set to 40;

![](https://i-blog.csdnimg.cn/blog_migrate/3fbb3af3f09c5d2c311e87272d690b30.png)

![](https://i-blog.csdnimg.cn/blog_migrate/84d01f5e1f3aa59e983a79bf42c871b3.png)

![](https://i-blog.csdnimg.cn/blog_migrate/344ed29244b338daa51cc4963fcb9b47.png)

## Timing Constraints

Since this project uses many clocks, including the differential clock of the MIPI input, the differential clock used by the MIG, the pixel clock used by the MIPI camera, and the differential clock used by the HDMI module, timing grouping constraints must be made, which have been done in the XDC file of the code;

In addition, since the user clock output by the MIG reaches 200M, the clock of the whole system is too high, and in addition, the whole project uses many AXI buses, which leads to poor timing convergence. Therefore, we control the clock output by the MIPI decoding at 100M. In this way, the clock between the MIPI decoding and the VDMA is kept at a lower frequency of 100M, while the AXI bus system controlled by the soft core still runs at 200M, so the timing converges much better;

If the above timing constraints are not made, the MicroBlaze soft core program will run away directly, the whole system cannot run, and even DEBUG cannot be entered in the SDK;
# 6. Project Source 1 Details -> IMX327 Decoding + 2-Channel Video Blending & Overlay + HDMI Output

Development board FPGA model: Xilinx - Kintex7 - xc7k325tffg676-2;

Development environment: Vivado2019.1;

Input 1: IMX327 MIPI camera, 4 Lane, resolution 1920x1080@60Hz;

Input 2: IMX327 MIPI camera, 4 Lane, resolution 1920x1080@60Hz;

Output: HDMI, output with the blended and scaled image overlaid on a 1920x1080@60Hz background;

Multi-channel video blending and overlay: self-developed HLS scheme;

Image buffering scheme: VDMA scheme;

Image buffering path: DDR3;

Project purpose: The purpose of this project is to let readers master the design ability of FPGA implementing IMX327 camera MIPI decoding + image scaling + HDMI output, so as to be able to port and design their own projects;

For the project Block Design and project code architecture, please refer to the "Project Source Architecture" subsection in Chapter 5;

The resource consumption and power consumption of the project are as follows:

![](https://i-blog.csdnimg.cn/blog_migrate/7f5e1236c1da1585b2c21dcba8dc5331.png)

# 7. Project Porting Instructions

## Vivado Version Mismatch Handling

1: If your vivado version is the same as the project vivado version, open the project directly;

2: If your vivado version is lower than the project vivado version, open the project and click File -> Save As;

But this method is not reliable. The most reliable method is to upgrade your vivado version to the project vivado version or higher;

3: If your vivado version is higher than the project vivado version, the solution is as follows: After opening the project, you will find that the IPs are all locked, as follows: At this time, the IP needs to be upgraded, as follows:

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA Model Mismatch Handling

If your FPGA model is different from mine, you need to change the FPGA model, as follows: After changing the FPGA model, you also need to upgrade the IP. The IP upgrade method has been described above;

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## Other Notes

1: Since the DDR of each board is not necessarily the same, the MIG IP needs to be configured according to your own schematic. You can even delete the MIG of my original project and re-add the IP and reconfigure it;

2: Modify the pin constraints according to your own schematic; just modify the xdc file;

3: To port from pure FPGA to Zynq, you need to add a Zynq soft core to the project;

# 8. On-Board Debug and Verification

## Preparation

The equipment to be prepared is as follows: The FPGA development board provided by this blog;

The IMX327 MIPI camera provided by this blog;

HDMI monitor;

The connection of my development board is as follows:

![](https://img-blog.csdnimg.cn/direct/862e2782995e45b6af72ec41000a1742.png)

## Video Output Demo

[Click to watch](https://live.csdn.net/v/embed/375171)

# 9. Bonus: Obtaining the Project Code

Bonus: Obtaining the project code. The code is too large to be sent by email, so it is sent via a Baidu Netdisk link. Data acquisition method: private message, or the business card at the end of the article.

The Netdisk materials are as follows: In addition, many friends have given this blogger a lot of opinions and suggestions, hoping to enrich the service content and options. Because different friends have different needs, this blogger also provides the following services:

![](https://i-blog.csdnimg.cn/blog_migrate/f1d66ff701d8607fd004bbc974024a47.png)

![](https://i-blog.csdnimg.cn/blog_migrate/3822b51eedd8e3bf90dbed737ac4a2e1.png)

The project code can be purchased directly on Taobao (Alibaba Group);

The purchase link is as follows:

[Click to purchase](https://item.taobao.com/item.htm?ft=t&id=779131375002)

# Related Links

Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361
