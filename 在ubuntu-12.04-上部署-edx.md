### 我的服务器配置

###### ubuntu 12.04 64位

###### 4核CPU 16G内存

### 部署
```
export OPENEDX_RELEASE=named-release/cypress
wget https://raw.githubusercontent.com/edx/configuration/$OPENEDX_RELEASE/util/install/sandbox.sh -O - | bash
```

上述脚本执行过程中，会断(因为很多数据在国外，访问失败)

失败时，配好`梯子`

继续跑上述脚本....

### 配置site_name
将`lms.env.json`和`cms.env.json`中的`SITE_NAME`配置成你自己的域名

重启服务
```
/edx/bin/supervisorctl restart edxapp:
```

### 添加superuser  
```
cd /edx/app/edxapp/edx-platform
sudo -u www-data /edx/bin/python.edxapp ./manage.py lms --settings aws shell
from django.contrib.auth.models import User
u = User.objects.get(username="mtax")
u.is_superuser = True
u.save()
```

### 配置优酷视频云
#### 安装（平台级别的设置）
*  sudo su edxapp -s /bin/bash
*  cd ~
*  source edxapp_env
*  pip install git+https://github.com/wwj718/youkuXBlock.git
*  在/edx/app/edxapp/cms.envs.json 添加 `"ALLOW_ALL_ADVANCED_COMPONENTS": true,` 到FEATURES
*  sudo /edx/bin/supervisorctl restart edxapp:

#### 在studio中设置(课程级别的设置)
进入到"Settings" ⇒ "Advanced Settings",将"youku"添加到Advanced Module List

#### 使用方法（结合优酷）
参考文章:[在edx中使用优酷视频服务](http://wwj718.github.io/edx-use-youku.html)
