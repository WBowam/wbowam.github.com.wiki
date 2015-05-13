Date:2015-05-13   
Title: Css 知识碎片      
Tags: Css, Snippets       
Category:IT

#### inline 与 inline-block
`a` `span`之类默认都是`inline` .`width`属性对他们无效

有时候需要对他们指定`width`,将他们`display=inline-block`即可

#### css clear float
```
.clearfix:after {content:"\200B"; display:block; height:0; clear:both; }
.clearfix { *zoom:1; }

```

#### css垂直居中方法
如，实现son在father的正中间(垂直方向上)    

`.html`
```
<div class="father">
    <div class="son"></div>
</div>
```
`.css`  

```
.father {
    position: relative;
    height: 40px;
}
.son {
    position: absolute;
    height: 24px;
    top: 50%;
    margin-top: -12px;
}
```