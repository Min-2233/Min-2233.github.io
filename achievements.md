---
title: achievements
permalink: /achievements/
layout: note
---

# achievements


# TSRC 某网站存在高危漏洞（2026_12_4）
![2026_11_29_1.png](https://fastly.jsdelivr.net/gh/Min-2233/min-2233-imag@main/2026_12_4.png)

###   原理(以脱敏)
前端源码暴露了这个站所有接口的形状，其中 `POST /api/******/***` `{obj,fun,aaa}` 是某平台的代理，`obj`、`fun` 决定调这个平台的什么方法，`aaa` 是向这个平台请求时的参数，该代理服务器将 `aaa` 整个转交给 SDK，没有做字段过滤，该 SDK 认 `options.url`，所以一旦 `aaa` 里出现 `url`，它就不发往目标平台后端，而是发往这个地址。于是出现 SSRF。
