# 安装

Webui2 是 Shinken 的 Web 界面（在 shinken.io 可以找到）。最简单的安装 Shinken webui2 的方法是使用shinken CLI 命令（必须作为shinken用户执行）。

切换到 shinken 用户：

> su - shinken
```
初始化 shiken 配置文件，下面的命令将会创建一个新的配置文件.shinken.ini：
```
> shinken --init
```
Creating ini section paths
Creating ini section shinken.io
Saving the new configuration file /home/shinken/.shinken.ini
```

接下来用 shinken CLI 命令来安装webui2：

shinken install webui2
