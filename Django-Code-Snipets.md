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


##### django model 中create_time and datetime的最佳方案
之前用django datetime过程中各种揪心

于是，决定用如下方案
```
import datetime

class User(models.Model):
    created     = models.DateTimeField(editable=False)
    modified    = models.DateTimeField()

    def save(self, *args, **kwargs):
        ''' On save, update timestamps '''
        if not self.id:
            self.created = datetime.datetime.today()
        self.modified = datetime.datetime.today()
        return super(User, self).save(*args, **kwargs)
```