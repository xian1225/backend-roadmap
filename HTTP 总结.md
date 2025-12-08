# HTTP 核心知识点速览

## 1. 概述
**无状态应用层协议**（RFC 9110/9111/9112/9113）
默认端口：HTTP 80，HTTPS 443
基于 TCP，HTTP/3 改为 QUIC（UDP）

## 2. 报文结构
请求：请求行 + 头部 + 空行 + 实体
响应：状态行 + 头部 + 空行 + 实体

常用方法：GET / POST / PUT / DELETE / PATCH / HEAD / OPTIONS  
常用状态码：  
2xx 成功（200 OK、204 No Content）  
3xx 重定向（301 永久、302 临时、304 Not Modified）  
4xx 客户端（400 Bad Request、401 Unauthorized、403 Forbidden、404 Not Found）  
5xx 服务器（500 Internal Server Error、502 Bad Gateway、503 Service Unavailable）

## 3. 无状态解决方案
机制:Cookie 
存储位置:客户端（4 KB） 
特点:自动随请求头携带，可设 HttpOnly、Secure、SameSite 

机制:Session  
存储位置:服务端（Redis/MySQL） 
特点:依赖 Cookie 传 SessionID，注销即失效 

机制:JWT 
存储位置:客户端（自包含） 
特点:无状态签名，防 CSRF，需解决续签与撤销 

## 4. 连接管理
1. **HTTP/1.0**：每次请求新建 TCP，成本 2×RTT
2. **HTTP/1.1**：默认 keep-alive，管道化（实际弃用）
3. **HTTP/2**：多路复用（Stream）、头部压缩 HPACK、服务器推送
4. **HTTP/3**：QUIC + UDP，0-RTT 握手，连接迁移，无队头阻塞

## 5. 缓存机制
1. 强制缓存（Cache-Control: max-age=31536000, Expires）
2. 对比缓存（ETag / Last-Modified + If-None-Match / If-Modified-Since → 304）
3. 刷新策略：F5 带 max-age=0；Ctrl+F5 强制 no-cache

## 6. HTTPS 安全
**TLS 1.3 握手 1-RTT**（PSK 可 0-RTT）
证书链验证 → 密钥交换 → 对称加密传输
附加特性：OCSP Stapling、HSTS、ALPN（协商 h2/http/1.1）

## 7. 范围请求与断点续传
Range: bytes=500-999 → 206 Partial Content
多线程下载工具并行拉不同 Range，提速 3-5×

## 8. 内容协商
Accept / Accept-Encoding / Accept-Language
服务端返回 Vary 头，缓存按协商维度区分

## 9. 常见痛点速查
现象:首次 200，刷新 304            可能原因:对比缓存生效 

现象:大量 302                      可能原因:未启用 HSTS，HTTP→HTTPS 跳 

现象:同域 6 个并发限制              可能原因:HTTP/1.1 连接数上限

现象:握手 2-RTT                     可能原因:旧 TLS1.2 或未复用会话 

## 10. 调试命令
```bash
curl -I https://example.com          # 只看响应头
curl -H "Accept-Encoding: gzip" --compressed -o page.html https://example.com
openssl s_client -connect example.com:443 -tls1_3  # 查看 TLS 握手
