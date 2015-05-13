Date:2015-05-13   
Title:css 垂直居中方法   
Tags: Css     
Category:IT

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
