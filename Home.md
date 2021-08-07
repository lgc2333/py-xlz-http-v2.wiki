视频教程
----

[点这里](https://www.bilibili.com/video/BV1qy4y1L7q3/)

简单使用教程
----

首先下载本项目，直接克隆或者从releases里下载都行，这里我选择下载zip

![R4uTgS.png](https://z3.ax1x.com/2021/07/05/R4uTgS.png)

把包解压出来

![R4uqBj.png](https://z3.ax1x.com/2021/07/05/R4uqBj.png)

整一个启动脚本，负责收消息以及加载插件等工作，这里我选择我写的tornado服务器，你也可以自己写

![R4ujNq.png](https://z3.ax1x.com/2021/07/05/R4ujNq.png)

新建批处理文件（文本文件），负责启动脚本

![R4KpgU.png](https://z3.ax1x.com/2021/07/05/R4KpgU.png)

启动批处理文件，这样项目就启动成功了（需要在插件端进行简单的配置才能接收消息）

![R4KPu4.png](https://z3.ax1x.com/2021/07/05/R4KPu4.png)

可以放入插件（重启项目生效，原理是直接import）

![R4KAER.png](https://z3.ax1x.com/2021/07/05/R4KAER.png)

实在不想写了，随便写点算了，反正也看得懂，看不懂直接加群问我吧