---
title: data://
date: 2026-12-15
---
# data://

## data://是 PHP中的流封装器
- 作用：把 URL 里的那串字符当成一个文件的内容来“读”，不去访问网络和磁盘
- 用法：data://<类型>,<内容>

## 例题：

![2026_11_29_1.png](https://testingcf.jsdelivr.net/gh/Min-2233/min-2233-imag@main/2026_12_15_1.png)

观察源码发现，我们要上传一个ac的变量，它不能为空，还要上传一个fn的变量，它会读取一个文件的内容，最后还会和ac做比对，一样就给flag。
遇到的问题是，无法进行变量覆盖，还有后端的文件内容不可知。所以可以考虑使用data://伪协议


![2026_11_29_1.png](https://testingcf.jsdelivr.net/gh/Min-2233/min-2233-imag@main/2026_12_15_2.png)
