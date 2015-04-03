Date: 2015-03-30     
Title: 代码片段   
Tags: Linux,Shell   
Category: IT   

#### `-hl` 参数
```
ls -hl
-h, --human-readable
    with -l, print sizes in human readable format (e.g., 1K 234M 2G)
```

```
$ df -hl
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda5        92G   20G   68G  23% /
none            4.0K     0  4.0K   0% /sys/fs/cgroup
udev            2.9G  4.0K  2.9G   1% /dev
tmpfs           584M  1.3M  582M   1% /run
none            5.0M     0  5.0M   0% /run/lock
none            2.9G   21M  2.9G   1% /run/shm
none            100M   32K  100M   1% /run/user
```

#### `man`命令比`help`更可阅读

#### python logging
```
import logging  
logging.basicConfig(filename = os.path.join(os.getcwd(), 'log.txt'), level = logging.DEBUG)  
logging.debug('this is a message')  
```

#### python get line num
```
f = open("test.txt")
for i, l in enumerate(f):
    print i
```

#### python 脚本基本结构
```
import sys

source_file = sys.argv[1]

if __name__ == "__main__":
     my_func(source_file)
```

#### python file
```
f = open(file, "a") ## a meaning append
f = open(file, "w") ## w meaning write
```

#### python 正则
```
import re
pattern = re.compile("[a-zA-Z]")
result = pattern.search("adsfuhefdfkj435")
print result.group()
```

#### python 下载静态文件，如,mp3
```
import urllib
urllib.urlretrieve(audio_url, "name.mp3")
```

#### shell: count files in dir
`ls -1 | wc -l`


#### shell: size of dir
`du -hl dir/`

#### 升级pip
`easy_install -U pip`

#### mysql
**change character**
```
ALTER DATABASE databasename CHARACTER SET utf8 COLLATE utf8_unicode_ci;
ALTER TABLE tablename CONVERT TO CHARACTER SET utf8 COLLATE utf8_unicode_ci;
```
**load data from file**
```
LOAD DATA INFILE "/home/paul/clientdata.csv"
INTO TABLE CSVImport
COLUMNS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
ESCAPED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES;
# 如
LOAD DATA INFILE "haici-two-all.csv" 
INTO TABLE enname.name 
COLUMNS TERMINATED BY "\t" 
(meaning, name, zh_name, sex, pronunciation, source);
```
**display history of queries**
```
cat ~/.mysql_history
```
**Show Full Column Details of a Table**
```
SHOW FULL COLUMNS FROM enname.name;
或
DESCRIBE table_name;
```
**Counting rows**
```
SELECT COUNT(*) FROM enname.name;
```
**empty a table**
```
TRUNCATE table_name;
```
**Get length of data of column**
```
SELECT char_length(meaning) FROM enname.name where name="zoe";
```
**Ubuntu中配置Mysql编码**

mysql的配置文件`/etc/mysql/my.cnf`中对应位置加入：
```
[client]                            
default-character-set = utf8

[mysql]
default-character-set=utf8

[mysqld]
collation-server = utf8_unicode_ci 
init-connect='SET NAMES utf8'      
character-set-server = utf8
```
**Adding ID (auto increment, primary key) after table exist?**
```
ALTER TABLE name add column Id INT NOT NULL AUTO_INCREMENT FIRST, ADD primary KEY Id(Id);
```
**delete duplicate rows in mysql**
```
DELETE n1 FROM name n1, name n2 WHERE n1.id > n2.id AND n1.name = n2.name;
```
**count with condition**
```
select count(*) from old_name where meaning = '';
select count(*) from old_name where meaning is not null;
```
**join and dump**
```
select * from name as n RIGHT JOIN old_name ON (old_name.name=n.name) into outfile "combined1.csv" fields terminated by '\t' lines terminated by '\r\n';
```
**copy an existing table**
```
CREATE TABLE newtable LIKE oldtable;
INSERT newtable SELECT * FROM oldtable; # if necessary
```