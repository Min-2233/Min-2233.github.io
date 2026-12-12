---
title: WebSocket 安全
date: 2026-12-10
---
# WebSockets 安全

## 为什么需要 WebSockets

### HTTP 是请求-响应模型
http是后端无法主动给前端发信息的，只有前端主动向后端询问，后端才能返回响应。

### 轮询：短轮询与长轮询
所以如果有一个业务需要后端主动向前端发送数据，最简单的就是以轮询的方式，轮询分为长轮询和短轮询。
短轮询就是在相隔较短的时间内，前端自动向后端发送请求，内容是问后端有没有信息要给前端提供。这个短轮询时间间隔短，请求多，所以出现了长轮询。
长轮询也是前端主动发送请求，不过后端收到请求之后不会马上响应，而是等一下，看看是否真的没有要提供的数据，然后到时间后就返回响应，有数据就包含数据，没有就没有。

### 轮询的代价
但无论短轮询或长轮询本质都是http请求：短轮询是请求数量多导致负载高；长轮询请求数少了，但每条请求被服务端挂起不返回，一直占着连接和线程，用户一多耗的是并发连接。

### WebSocket
所以为了解决这一痛点，就出现了web socket，这样就可以后端主动发包，省掉反复建连和重复请求头；压力不是消失了，而是每用户要维持一条长连接，占内存和文件描述符。

## WebSocket 连接是如何建立的？

### ws 与 wss 的区别

WebSocket 分为 ws 和 wss，区别是 ws 是明文传输，wss 是 TLS 加密传输（两者都基于 TCP）。

### 客户端创建

WebSocket 连接通常通过客户端 JavaScript 创建，具体如下：

​```js
var ws = new WebSocket("wss://normal-website.com/chat");
​```

### 握手的过程

为了建立连接，浏览器和服务器会通过 HTTP 进行 WebSocket 握手。浏览器会发出如下 WebSocket 握手请求：

​```http
GET /chat HTTP/1.1
Host: normal-website.com
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: wDqumtseNBJdhkihL6PW7w==
Connection: keep-alive, Upgrade
Cookie: session=KOsEJNuflw4Rd9BDNrVmvwBF9rEijeE2
Upgrade: websocket
​```

如果服务器接受连接，它会返回如下 WebSocket 握手响应：

​```http
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Accept: 0FFP+2nmNIf/h+4BP36k9uzrYGk=
​```

此时，网络连接保持开放状态，可用于双向发送 WebSocket 消息。
