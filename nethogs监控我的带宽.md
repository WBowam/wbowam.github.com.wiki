#### 什么是NetHogs?
开源的命令行工具，类似于Linux的top。

用来按进程或程序实时统计网络带宽使用率.

### 安装
```
$ sudo apt-get install nethogs
```

### 用法
1. 基本用法

    ```
    sudo nethogs
    ```
2. 每5秒刷新

    ```
    sudo nethogs -d 5
    ```
3. 监听指定网络接口
    ```
    $ sudo nethogs eth0   ## 默认是这个接口
    
    $ sudo nethogs eth0 eth1  ## 可以监听多个接口
    ```
###### 注意： 有用户说，我vps的带宽为什么一直是0kps，因为默认监听eth0，而vps 上eth0一般分配给内网了
4. 参数说明
    * -d : 刷新间隔
    * -h : 帮助
    * -p : [promiscious 模式](https://zh.wikipedia.org/wiki/%E6%B7%B7%E6%9D%82%E6%A8%A1%E5%BC%8F)
    * -t : trace模式 
    * -V : 版本

![Nethogs demo](http://7j1yiq.com1.z0.glb.clouddn.com/nethogs-min.png)