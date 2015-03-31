Date: 2015-03-31    
Title:　Linux分割文件
Tags: Linux, Python
Category: IT

#### 闲聊
抓取回来的英文资料需要翻译，当然用google翻译API　　　
一行行的翻译，一行大概687ms，两万多行，　　
汗！！需要几个小时啊！！不能接受！我要并发！！！！
要分割文件了，要知道我刚刚才合并过的
***

####　这次不饶弯路了,用shell命令`split`
```
＃分割成10个文件
split -n 10 all.txt seg-
# 或　按行分割，每500行
split -l 500 all.txt seg-
```
