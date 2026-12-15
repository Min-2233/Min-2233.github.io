---
title: JS审计
date: 2026-12_15
---


# JS审计
## 例1
### html
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <style>
    body {
      background-color: rgb(255, 255, 255);
    }
  </style>
</head>
<body>
  <input id="flag" />
  <button>Check</button>
  
  
  <script src="./main.js"></script>
</body>
</html>
```
### js
```javascript
document.getElementsByTagName("button")[0].addEventListener("click", ()=>{
    if (btoa(flag.value) == 'ZmxhZ3szODQ2OWNhMGVmNWI4NDdjYzQyNDdmNDFmZjdmOWU4Mn0=') {
        alert("you got it!!!");
    } else {
        alert("fuck off !!");
    }    
})
```
### 逐行说明
- `document.getElementsByTagName("button")[0]`：按照标签名获取页面上这个标签名的元素，这里是button，就是获取button这个标签的元素，[0]就是第一个，在html的从上往下数第一个
- `.addEventListener(参数1，参数2）`：添加时间监视器，这里监视的是点击事件click，发现点击事件后触发第二个参数，这里()=>{}是个函数，fuunction(){}的简写
- `btoa()`：将里面的内容base64编码
- `flag.value`：flag是 `<input id="flag" />` 的input元素对象，然后用户输入的文字由浏览器自动存在它的 value 属性里。所以flag.value就是读取用户输入的内容
