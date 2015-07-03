Date:2014-07-03     
Title: 部署我的服务器    
Tags:Django,Mysql,Shell
Category:It

部署我的ubuntu服务器是时,总是在报这个错误：

`error: Setup script exited with error: command 'x86_64-linux-gnu-gcc' failed with exit status `

目前较好的解决方案是，装上如下包：
```
sudo apt-get install libxml2-dev
sudo apt-get install libxslt1-dev 
sudo apt-get install python-dev
```