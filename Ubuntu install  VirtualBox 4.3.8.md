Date: 2014-01-08
Title: Ubuntu 用户用命令安装 VirtualBox 4.3.8
Tags: VirtualBox
Category: IT


今天在阿里云上安装virtualbox,发现阿里的源里只有4.1版本，可我需要4.3。   
换了国内其他的源发现太慢了，，，，于是，，，，，   
wget deb 包本地安装，发现依赖很多东西，，，，  
于是，，，，，，
***
### 1.添加源
`vim /etc/apt/sources.list`  
添加：  
```
deb http://download.virtualbox.org/virtualbox/debian precise contrib
```
### 2.添加钥匙：(这一步很关键)
```
wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add -
```
### 3.更新源列表：
```
sudo apt-get update
```
### 4.安装 virtualbox
```
sudo apt-get install virtualbox-4.3
```
