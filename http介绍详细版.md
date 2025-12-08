
## 1.HTTP/1.0 操作过程（非持续连接）

**传输层**：TCP  
**应用层**：HTTP  

| 步骤 | 描述 |
| ---- | ---- |
| ① | 浏览器分析 URL |
| ② | 浏览器→DNS 请求解析域名 |
| ③ | DNS 返回 IP |
| ④ | 浏览器与服务器 **新建 TCP 连接**（3-way-handshake，1 RTT） |
| ⑤ | 浏览器发送 HTTP 请求报文<br>`GET /index.html HTTP/1.0` |
| ⑥ | 服务器回送响应报文 + index.html |
| ⑦ | **立即释放 TCP 连接**（4-way-handshake，1 RTT） |
| ⑧ | 浏览器显示 HTML；若需其他资源，重复 ④-⑦ |

**缺点**  
- 每对象 = 2 RTT（TCP+HTTP）  
- 频繁新建/断开连接，CPU/内存开销大  
- 带宽利用率低  

**改善**  
HTTP/1.1 默认 **持续连接（Keep-Alive）**：一条 TCP 传多条请求，减少 RTT 与资源消耗。
  
## 2. 代理服务器（Proxy Cache）
### 场景
校园网 / 企业网，大量 PC 同时访问外网相同资源（官网 logo、Windows 更新包等），直接出口易造成高延迟与带宽浪费。

### 无代理时的痛点
- 每条 TCP 都走到公网，出口带宽瞬间打满
- 重复下载相同对象，RTT 与流量双倍浪费

### 使用代理后的 5 步流程
1. PC 与代理建立 TCP，发 HTTP 请求报文  
2. 代理检查本地缓存（Cache）  
   - **命中** → 直接构造 200 OK 响应返回给 PC（不再访问公网）  
   - **未命中** → 继续 ③  
3. 代理作为客户端，与源站（Origin Server）新建 TCP，转发请求  
4. 源站把对象封装进 HTTP 响应 → 代理  
5. 代理收到后：  
   a. 复制一份到本地磁盘 / 内存（供后续命中）  
   b. 原样回传给 PC  

### 缓存命中判定三要素
- 请求方法 = GET  
- URI 相同且 Host 头匹配  
- Cache-Control / Expires 未过期（可带 If-None-Match 再次校验）

### 收益
- 通信量局限在内网，出口带宽 ↓30-90%  
- 平均响应时间从秒级降到毫秒级（内网 RTT &lt; 1 ms）  
- 对外隐藏内部拓扑，兼具基础安全防护

### 缺点 & 注意
- 首次访问仍需回源，体验无提升  
- 动态接口（?t=xxx）或 Set-Cookie private 不能被缓存  
- 需设置合理缓存淘汰策略（LRU / LFUP）防止磁盘爆掉  
- 代理单点故障可用集群或 PAC 脚本做负载 / 容错

  # 3.HTTP 报文结构

## 一、请求报文
方法 + 空格 + URL + 空格 + 版本 CRLF  
头部字段: 值 CRLF  
...  
空行（CRLF）  
实体主体（可选）

例：  
GET /index.html HTTP/1.1  
Host: example.com  
User-Agent: curl/7.68.0  
Accept: text/html  

## 二、响应报文
版本 + 空格 + 状态码 + 空格 + 原因短语 CRLF  
头部字段: 值 CRLF  
...  
空行（CRLF）  
实体主体（可选）

例：  
HTTP/1.1 200 OK  
Content-Type: text/html  
Content-Length: 1234  

&lt;html&gt;...&lt;/html&gt;

## 三、常考状态码
# HTTP 常见状态码速记表（直接复制粘贴）

| 类别 | 状态码 | 英文短语 | 一句话记忆 |
| ---- | ------ | -------- | ---------- |
| 2xx | 200 | OK | 请求成功，实体已返回 |
| 3xx | 301 | Moved Permanently | 永久搬家，浏览器自动更新书签 |
| 3xx | 302 | Found | 临时跳转，SEO 权重不继承 |
| 3xx | 304 | Not Modified | 缓存有效，直接用本地副本 |
| 4xx | 400 | Bad Request | 请求报文语法错误 |
| 4xx | 401 | Unauthorized | 未认证，需登录（WWW-Authenticate） |
| 4xx | 403 | Forbidden | 已认证但无权限 |
| 4xx | 404 | Not Found | 资源不存在，前端常背锅 |
| 5xx | 500 | Internal Server Error | 服务端代码抛异常 |
| 5xx | 502 | Bad Gateway | 代理/网关收到上游无效响应 |
| 5xx | 503 | Service Unavailable | 服务器过载或停机维护 |

> 口诀：2 成功 3 跳转 4 客户端 5 服务端

# Session & Cookie 一对一对照（直接背）

| 维度 | Cookie | Session |
| ---- | ------ | ------- |
| 存储位置 | 客户端硬盘/内存 | 服务端内存、Redis、DB |
| 数据大小 | ≤ 4 KB | 无硬性上限（受服务器内存） |
| 安全性 | 低，可被 XSS/CSRF 窃取 | 高，敏感信息只在服务端 |
| 生命周期 | 可设 Expires/Max-Age；无声明=会话级（关浏览器失效） | 一般 30 min 无操作过期；可手动销毁 |
| 跨域共享 | 支持 domain/path；需 SameSite 防 CSRF | 与域名无关，SessionID 通过 Cookie 传递 |
| 服务器压力 | 无 | 需要存储空间，横向扩展用 Redis |
| 典型字段 | `Set-Cookie: id=123; HttpOnly; Secure` | `Set-Cookie: sessionid=abc; HttpOnly` |
| 注销方式 | 置过期时间为过去 | 服务端 `del(sessionid)` 即可一键失效 |

口诀：Cookie 存钥匙，Session 存房间；钥匙丢了换一把，房间东西立刻清。

