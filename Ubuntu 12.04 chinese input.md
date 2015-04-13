Date: 2014-08-21     
Title: Ubuntu 12.04中文输入法的安装    
Tags: Ubuntu,Linux  
Category: It  

Ubuntu上的输入法主要有小小输入平台（支持拼音/二笔/五笔等），Fcitx，Ibus，Scim等。    
其中Scim和Ibus是输入法框架。    
在Ubuntu的中文系统中自带了中文输入法，通过Ctrl+Space可切换中英文输入法。    
假设我们装了Ubuntu英文系统，或系统自带输入法损坏，，，，，，，   

***
#### 1.安装语言包
System Settings-->Language Support-->Install/Remove Languages  
![Install /Remove Languages](http://tulparblog.qiniudn.com/ubuntu20120728104525690.png)
#### 2.安装并启动IBus框架
安装Ibus框架：
```
sudo apt-get install ibus ibus-clutter ibus-gtk ibus-gtk3 ibus-qt4
```
启动IBus框架：
`im-switch -s ibus`      
注销系统，保证更改立即生效。  
#### 3.安装拼音引擎
有下面几种常用选择：    
IBus拼音：`sudo apt-get install ibus-pinyin`   
IBUS五笔：`sudo apt-get install ibus-table-wubi`    
谷歌拼音输入法：`sudo apt-get install ibus-googlepinyin`    
Sun拼音输入法：`sudo apt-get install ibus-sunpinyin`      
#### 4.设置IBus框架
`ibus-setup`     
此时，IBus Preference设置被打开。我们在Input Method选项卡中，选择自己喜欢的输入方式，并配置自己喜欢的快捷键即可。如下图所示：![Input](http://tulparblog.qiniudn.com/ubuntu20120728104528231.png)

#### 5.如果Ibus的图标不在右上角显示，可以使用如下命令找回
`ibus-daemon -drx`

***
Thats all
