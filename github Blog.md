Date: 2013-11-08
Title: Github上搭博客
Tags: 博客
Category: Life


Github上搭博客
***
### 1.过程概要
* 在Github上创建工程
* 安装配置pelican和git，以及准备工作
* 开始写博客

### 2.详细步骤
### 在GitHub上创建工程
注册，配置github的过程略过
##### 创建一个tulpar008.github.com的库（tulpar008是用户名必须是用户名）

##### 安装配置pelican，以及准备工作
#### pelican的安装
`sudo pip install pelican`  
#### 电脑上创建一个blog目录，用来存放你的博客文件(我这里目录名直接用的“blog”)
```
mkdir blog
cd blog
pelican-quickstart
```
这个时候你会看到blog目录下多了几个Pelican生成的文件，其中的pelicanconf.py就是配置文件

### 开始写博客
现在，就可以用Pelican开始写博客了，具体怎么写可参看Pelican的文档，这里我用Markdown举例。

#### 进入content目录，用编辑器创建一个文件，写入博客内容并保存为md文件：
```
Date: 2013-06-06 #日期
Title: My Super Beginng #标题
Tags: Writing, Life #标签
Category: Life #分类
文章内容
```
#### 写好之后，回到blog目录，将md文件翻译成html静态页面：
```
cd ..
make html
```
###### 你还可以用这条命令编译：
`pelican content`

#### 进入content目录，内容上传至github
```
cd content

git init
git add .
git commit -m "first commit"
git remote add origin git@github.com:tulpar008/tulpar008.github.com.git
git push -u origin master
```

***
That's all 去访问你的博客吧，[我的](http://tulpar008.github.com)

***
## 后续：
### 更换主题
#### 把github上pelican的主题全都clone下来
`git clone git://github.com/getpelican/pelican-themes.git`   
在里面找到一个你喜欢的主题，假如这个主题的目录是 ~/pelican-themes/bootstrap2 ，
#### 使用pelican-themes安装这个主题
`sudo pelican-themes -i  ~/pelican-themes/bootstrap2`   
###### 随后就可以用pelican-themes查看已安装的主题
`pelican-themes --list --verbose`   

#### 要在你的博客中使用安装好的主题，直接在pelicanconf.py文件中修改或者添加THEME项为想要的主题名,例如
```
THEME = "bootstrap2"
```
#### 然后执行
`make html`
