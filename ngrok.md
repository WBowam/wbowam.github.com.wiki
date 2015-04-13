Date: 2014-03-08
Title: 使用ngrok将内网端口映射到外网
Tags: ngrok
Category: IT


### 1.用法一：
`./ngrok 80`  
这样会随机生成域名，若想定制域名看看方法二
### 2.用法二：
###### 登录ngrok官网，注册（可以直接用github帐号登录），获取`auth token`,如下面的`7FsiQIIGllGctZbUcERV`是我的，共享给大家使用

##### 第一次使用时，本地用如下指令specify your auth token
`ngrok -authtoken 7FsiQIIGllGctZbUcERV 80`    
生成后可以取消

##### 如下命令：映射80端口，使用二级域名：http://tulpar.ngrok.com
`./ngrok --subdomain tulpar 80`
