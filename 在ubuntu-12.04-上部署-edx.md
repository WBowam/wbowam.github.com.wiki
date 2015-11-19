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

### 配置优酷视频云
```

```

