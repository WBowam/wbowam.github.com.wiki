Date:2015-07-07   
Title: Django 知识碎片    
Tags: Django, Snippets    
Category:IT   

##### 我写了一段如此恶心的代码：
```
channels = Channel.objects.all()
for item in channels:
    item.star_levels = 6
    item.save()
```

正确写法:
```
channels = Channel.objects.all()
channels.update(star_level=6)
```