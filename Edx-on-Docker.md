Date: 2015-05-15   
Title: 基于docker搭建Edx教学平台  
Tags: Edx, Docker   
Category: IT   


#### 一键拉去docker镜像
```
docker run -i -t -d -P appsembler/edx-lite:aspen-1.03
```
edx项目端口是`18010`, `18020`, `80`

上述镜像默认会做端口映射，具体端口查看用`ps`,如下
```
$ sudo docker ps -a
c3cb3217b471        appsembler/edx-lite:aspen-1.03   "/sbin/my_init --ena   2 minutes ago       Up 2 minutes        0.0.0.0:49162->18010/tcp, 0.0.0.0:49163->18020/tcp, 0.0.0.0:49164->80/tcp   evil_wright

```