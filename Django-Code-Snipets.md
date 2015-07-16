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

#### django 用migrate新加字段

```
## Initialize migrations for your existing models:
./manage.py makemigrations myapp

## Fake migrations for existing models:
./manage.py migrate --fake myapp

## Add the new field to myapp.models:
from django.db import models

class MyModel(models.Model):
... #existing fields
newfield = models.CharField(max_length=100) #new field

##Run makemigrations again (this will add a new migration file in migrations folder that add the newfield to db):
./manage.py makemigrations myapp
## Run migrate again:

./manage.py migrate myapp
```

```
fields = model._meta.fields()
blank = [f.blank for f in fields]
model._meta.get_field('g').get_internal_type
```