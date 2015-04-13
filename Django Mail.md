Date: 2014-07-07   
Title: Django 使用邮件服务  
Tags: Django   
Category: It
我个人使用gmail的邮件服务器，不过经常会被墙，因此下面讲解使用qq邮箱服务器。

***
### django settings.py
```
DEFAULT_FROM_EMAIL='49244564@qq.com'
#django 要求这里的“发送者”邮箱必须和超级管理员的邮箱一致，而且不能为空
EMAIL_USE_TLS = True
EMAIL_HOST = 'smtp.qq.com'
EMAIL_PORT = 587
##此处用的是SMTP的SSL加密方式，所以使用587或465端口号，不然可以用25端口。
EMAIL_HOST_USER = '49244564@qq.com'
EMAIL_HOST_PASSWORD = 'wodeqqyouxiangmima'
```

### 开启qq邮箱SMTP服务
设置——账户——开启服务————打勾“POP3/SMTP服务和IMAP/SMTP服务“  

